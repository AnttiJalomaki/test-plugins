# Runtime, tasks, and scheduling

## Runtime configuration and entry

### Alternate multi-threaded runtime removed

*Tokio; batch `1.45.0`.*

Tokio removes the unstable alternate multi-threaded runtime. Switch to the regular multi-threaded runtime if your code selected the alternate scheduler.

### Positive scheduler intervals

Starting in 1.38, `tokio::runtime::Builder::global_queue_interval(0)` panics. Pass a positive number of scheduler ticks between global queue checks.

*Tokio; batch `1.50.0`.*

`tokio::runtime::Builder::event_interval(0)` now panics. Pass a positive interval when overriding the default.

### I/O events per runtime tick

*Tokio; batch `2026-10-tokio-rs-tokio-release-notes`.*

Tokio 1.54 adds `Builder::max_io_events_per_busy_tick` to limit the number of I/O events processed per tick while the scheduler is busy. Pass a positive value to the separate `Builder::max_io_events_per_tick` setting, which now panics on zero.

### I/O builder feature gate

*Tokio; batch `2026-10-tokio-rs-tokio-release-notes`.*

In Tokio 1.54, `Builder::enable_io()` is available whenever the `rt` Cargo feature is enabled.

### Thread-bound runtime entry guards

Starting in 1.29, `runtime::EnterGuard` is `!Send`. Drop guards on the thread that entered the runtime and in reverse order when entries are nested. Dropping them out of order panics.

### Shorter default runtime thread name

*Tokio; batch `1.50.0`.*

The default runtime thread name now fits Linux's thread-name limit. Update log or profiler filters that match the old default.

### Runtime names

*Tokio; batch `1.51.0`.*

Tokio runtimes can now be named so applications can identify individual instances in diagnostics.

### Detecting runtime shutdown errors

*Tokio; batch `1.50.0`.*

Use `tokio::runtime::is_rt_shutdown_err(&err)` to identify an I/O error caused by the runtime shutting down.

### Unwind-safe runtime handles

*Tokio; batch `1.45.0`.*

`tokio::runtime::Handle` is now `UnwindSafe`, so it can be moved into a `std::panic::catch_unwind` closure when the other captures also satisfy the unwind-safety bound.

## Local execution and blocking work

### LocalRuntime availability and local tasks

*Tokio; batch `1.51.0`.*

`tokio::runtime::LocalRuntime` is now available in stable builds with the `rt` feature. Code that used `--cfg tokio_unstable` solely for `LocalRuntime` can drop that flag.

*Tokio; batch `1.41.0`.*

With the `rt` feature and `--cfg tokio_unstable`, `LocalRuntime` runs tasks on the current thread. Call `tokio::task::spawn_local` inside `block_on` to spawn a task that captures `!Send` state.

```rust
let runtime = tokio::runtime::LocalRuntime::new().unwrap();
runtime.block_on(async {
    let value = std::rc::Rc::new(42);
    tokio::task::spawn_local(async move { assert_eq!(*value, 42) })
        .await
        .unwrap();
});
```

### Unstable `build_local` takes options by value

*Tokio; batch `1.46.0`.*

With `--cfg tokio_unstable`, pass `LocalOptions` by value to `tokio::runtime::Builder::build_local`.

```rust
use tokio::runtime::{Builder, LocalOptions};

let runtime = Builder::new_current_thread()
    .build_local(LocalOptions::default())
    .unwrap();
```

### Blocking restrictions during `LocalSet` polling and drop

*Tokio; batch `1.46.0`.*

`tokio::task::block_in_place` now panics while a `LocalSet` is being polled or dropped. Move blocking work that can run on another thread to `tokio::task::spawn_blocking`.

### Wakeups in and around blocking regions

*Tokio; batch `1.42.0`.*

When `tokio::task::yield_now()` is polled in the blocking region of `tokio::task::block_in_place`, it wakes the polling task immediately. This lets a synchronous executor in the blocking region continue polling.

*Tokio; batch `1.44.0`.*

Tokio 1.44.1 bypasses the deferred wakeup queue inside `block_in_place`, allowing an executor running inside that region to receive those wakeups immediately.

*Tokio; batch `1.50.0`.*

Tokio now delivers pending deferred wakeups before entering a `block_in_place` closure.

## Cooperative polling and wakeups

### Stable cooperative budget consumption

*Tokio; batch `1.39.0`.*

`tokio::task::consume_budget().await` is available in stable builds. Use it in work loops to yield when the task exhausts its cooperative budget.

### Cooperative scheduling for other futures

*Tokio; batch `1.44.0`.*

Use `tokio::task::coop::cooperative(future).await` around a future that does its own polling without accounting for Tokio's cooperative budget. This lets a loop over frequently ready futures yield when its budget runs out.

### Cooperative budget checks in custom polls

*Tokio; batch `1.47.0`.*

Call `tokio::task::coop::poll_proceed(cx)` before attempting work in a custom poll. Propagate `Poll::Pending` when the budget is exhausted, and call `made_progress()` on the returned guard after making progress so that dropping the guard keeps the budget charge.

```rust
use std::collections::VecDeque;
use std::future::poll_fn;
use std::task::{ready, Poll};
use tokio::task::coop::poll_proceed;

async fn pop_one<T>(queue: &mut VecDeque<T>) -> Option<T> {
    poll_fn(|cx| {
        let budget = ready!(poll_proceed(cx));
        let item = queue.pop_front();
        if item.is_some() {
            budget.made_progress();
        }
        Poll::Ready(item)
    })
    .await
}
```

### Cooperative budget in `select!`

*Tokio; batch `1.44.0`.*

`tokio::select!` can now yield before polling its branches when the task has exhausted its cooperative budget, even if a branch is ready.

### Cooperative watch and broadcast receivers

*Tokio; batch `1.41.0`.*

`watch::Receiver::changed()` and `broadcast::Receiver::recv()` now participate in cooperative scheduling. A loop receiving ready values can yield after it exhausts its task budget.

### Work scheduled by before_park and driver polling

*Tokio; batch `1.50.0`.*

The current-thread scheduler keeps running when a `Builder::before_park` callback defers a wakeup, allowing it to process the wakeup without parking first.

*Tokio; batch `1.52.0`.*

Tokio 1.52.4 polls the runtime driver even when a `Builder::before_park` callback schedules work, so it can still service I/O and timers.

### Unstable eager driver handoff

*Tokio; batch `1.52.0`.*

Enable `tokio::runtime::Builder::enable_eager_driver_handoff` to hand off the I/O and timer drivers before polling tasks.

## Joining tasks and composing futures

### Joining an entire task set

*Tokio; batch `1.40.0`.*

`set.join_all().await` consumes a `tokio::task::JoinSet` and collects outputs in completion order. A join error makes it panic and aborts the remaining tasks. Use a `join_next().await` loop to handle join errors individually.

### Extending a join set

*Tokio; batch `1.49.0`.*

`tokio::task::JoinSet` implements `Extend` for spawnable futures. Call `extend` within a runtime to spawn the futures from an iterator into an existing set.

```rust
async fn run_batch() -> Vec<u32> {
    let mut tasks = tokio::task::JoinSet::new();
    tasks.extend((0..3).map(|n| async move { n }));
    tasks.join_all().await
}
```

### Task destruction before join completion

*Tokio; batch `1.50.0`.*

When awaiting a `JoinHandle` completes, Tokio has already dropped the task's future. This also applies when awaiting the handle after calling `abort()`.

### Panic messages in join errors

*Tokio; batch `1.40.0`.*

Formatting a task's `JoinError` now includes the panic message for string payloads.

### Must-use abort handles

*Tokio; batch `1.40.0`.*

`JoinHandle::abort_handle()` now carries `#[must_use]`, so discarding its result triggers the `unused_must_use` lint.

### `IntoFuture` support

*Tokio; batch `1.39.0`.*

`tokio::time::timeout`, `tokio::join!`, and `tokio::select!` now accept `IntoFuture` values directly, so callers can pass them without an explicit `.into_future()` conversion.

### Fixed branch order in join macros

Since 1.46, put `biased;` before the branches in `tokio::join!` or `tokio::try_join!` to poll them in declaration order. For example, `tokio::join!(biased; shutdown(), process_messages())` polls shutdown first on each pass.

### Configuring a blocking task in a join set

Since 1.38, code using the unstable task builder can configure a blocking task before adding it to a `JoinSet`. With `tracing` and `--cfg tokio_unstable`, use `set.build_task().name("index").spawn_blocking(build_index)?`.

## Task-local state and runtime macros

### Taking a task-local value back

Since 1.37, the `TaskLocalFuture` returned by `LocalKey::scope` lets you recover its scoped value with `take_value`. Keep the future pinned and await it by mutable reference so you can take the value afterward.

```rust
tokio::task_local! { static LABEL: String; }

async fn recover_label() -> Option<String> {
    let scoped = LABEL.scope(String::from("worker"), async {});
    tokio::pin!(scoped);
    scoped.as_mut().await;
    scoped.as_mut().take_value()
}
```

### Fallible task-local access

*Tokio; batch `1.48.0`.*

Use `LocalKey::try_get()` to clone a task-local value. It returns an access error when the value is outside its scope.

### Paths in runtime macro crate overrides

Since 1.27, the `crate` argument to `#[tokio::main]` accepts a path to a re-export of Tokio. A crate that exposes Tokio through `compat::tokio` can use `#[tokio::main(crate = "crate::compat::tokio")]`.

### Clippy lint in `#[tokio::main]`

*Tokio; batch `1.48.0-update-2`.*

The runtime setup generated by `#[tokio::main]` now suppresses `clippy::unwrap_in_result`, so the macro can be used on a `Result`-returning entry point with that lint denied.

### Unstable panic handling in runtime macros

*Tokio; batch `1.39.0`.*

The unstable `unhandled_panic` option can now be set in `#[tokio::main]` and `#[tokio::test]` to configure the runtime's response to an unhandled task panic.

### Unstable local runtime macro flavor

*Tokio; batch `1.48.0`.*

With the `rt` and `macros` features and `--cfg tokio_unstable`, set `flavor = "local"` on the runtime macro to run the annotated function on a `LocalRuntime`.

```rust
#[tokio::main(flavor = "local")]
async fn main() {}
```

## Identifiers, metrics, and tracing

### Stable task identifiers

*Tokio; batch `1.41.0`.*

Use `tokio::task::id()` inside a task and `JoinHandle::id()` from the spawning code to correlate activity for the same task. Use `tokio::task::try_id()` if the caller may be outside a task.

### Ordered task IDs

*Tokio; batch `1.48.0`.*

`tokio::task::Id` now implements `Ord`, so it can be used as a key in a `BTreeMap` or stored in a `BTreeSet`.

### Stable runtime identifiers

*Tokio; batch `1.49.0`.*

`tokio::runtime::Id` is available on stable builds. Use `tokio::runtime::Handle::current().id()` inside a runtime to label logs or metrics by runtime instance.

### Stable local-set identifiers

*Tokio; batch `1.49.0`.*

`tokio::task::LocalSet::id()` is available on stable builds. Use it to identify the local task set when tracing work across multiple sets.

### Worker index and stabilization

*Tokio; batch `1.51.0`.*

Call `tokio::runtime::worker_index()` from a runtime worker to identify the worker running the current code. Use the index to correlate that work with per-worker metrics.

*Tokio; batch `2026-10-tokio-rs-tokio-release-notes`.*

Starting in Tokio 1.54, `tokio::runtime::worker_index()` is available without `--cfg tokio_unstable`.

### Stable alive-task metric and concurrent estimates

*Tokio; batch `1.39.0`.*

`RuntimeMetrics::num_alive_tasks()` is available in stable builds for monitoring how many tasks are still alive on a runtime.

*Tokio; batch `1.49.0`.*

Treat `RuntimeMetrics::num_alive_tasks()` as an estimate while tasks are being spawned or completed concurrently.

### Stable global queue-depth metric

*Tokio; batch `1.41.0`.*

`runtime.metrics().global_queue_depth()` is now available in stable builds. It counts tasks queued in the runtime's global scheduler queue.

### Stable per-worker metrics

*Tokio; batch `1.45.0`.*

`RuntimeMetrics` methods `worker_total_busy_duration(worker)`, `worker_park_count(worker)`, and `worker_unpark_count(worker)` are now available on stable builds. Pass the worker index to read that worker's cumulative busy time or park and unpark counts.

### Task scheduling latency

*Tokio; batch `1.53.0`.*

Tokio adds a task scheduling latency metric for measuring the delay between scheduling a task and polling it.

### Unstable runtime metrics

*Tokio; batch `1.39.0`.*

The unstable metrics API adds `spawned_tasks_count()` for cumulative task spawns and `worker_park_unpark_count(worker)` for a worker's park and unpark count. It also exposes worker thread IDs.

### Unstable poll-time histograms

*Tokio; batch `1.41.0`.*

With `--cfg tokio_unstable`, runtime poll-time histograms can use H2 buckets for finer granularity. On the 1.41 line, use 1.41.1 for the corrected bucket count.

### Root spans for sleep and semaphore instrumentation

*Tokio; batch `1.40.0`.*

Tracing instrumentation for `Sleep` and `BatchSemaphore` now emits root spans. Look for them at the top level of the trace.

### Task size in tracing

*Tokio; batch `1.41.0`.*

Task spawn traces now include the task size, which tracing subscribers can record with the other spawn fields.

## Unstable task hooks and dumps

### Unstable task lifecycle hooks

*Tokio; batch `1.40.0`.*

With `--cfg tokio_unstable`, use `tokio::runtime::Builder::on_task_spawn` and `on_task_terminate` to register callbacks for task creation and termination.

### Unstable task poll callbacks

*Tokio; batch `1.44.0`.*

With `--cfg tokio_unstable`, use `tokio::runtime::Builder::on_before_task_poll` and `on_after_task_poll` to register callbacks around task polls, for example to measure time spent in each poll.

### Unstable task spawn locations

*Tokio; batch `1.46.0`.*

With `--cfg tokio_unstable`, runtime task hooks can read the spawn site with `meta.spawn_location()` on `TaskMeta` in 1.46.0. Tokio 1.46.1 exposes the accessor as `meta.spawned_at()` and corrects the hook location for tasks launched with `tokio::spawn`.

### Unstable task-hook scheduling latency

*Tokio; batch `2026-10-tokio-rs-tokio-release-notes`.*

Tokio 1.54 exposes task scheduling latency to unstable runtime task hooks.

### Unstable task-dump backtraces

*Tokio; batch `1.43.0`.*

The unstable task-dump API now exposes backtrace accessors for diagnostics that inspect or format captured task backtraces.

### Customizable unstable task dumps

*Tokio; batch `1.52.0`.*

The unstable task-dump API adds `trace_with` for custom task tracing. Its `impl FnMut()` argument can capture and mutate local state.

### Unstable task-dump output in 1.52.4

*Tokio; batch `1.52.0`.*

Task dumps omit crate disambiguators in 1.52.4. Update text filters or snapshots that match those disambiguators.

### Unstable task dumps on s390x

*Tokio; batch `1.53.0`.*

The unstable `taskdump` feature now supports `s390x`.

### Unstable task dump coverage

*Tokio; batch `2026-10-tokio-rs-tokio-release-notes`.*

Tokio 1.54 skips non-idle tasks in unstable task dumps.

## Paused time and timer behavior

### Paused time while blocking work runs

Since 1.24, a running `spawn_blocking` task suppresses automatic clock advancement on a paused runtime. Finish the blocking work before relying on auto-advance to drive timers in tests.

### Paused time and I/O wakeups

*Tokio; batch `2026-10-tokio-rs-tokio-release-notes`.*

Tokio 1.51.6 and 1.53.3 fix premature clock advancement on a paused current-thread runtime when I/O wakes a task. The fix is also in 1.54.

### Unstable alternate timer resets

*Tokio; batch `1.53.0`.*

With the alternate timer enabled, `Sleep::reset()` keeps the timer on its original runtime. Tokio 1.53.1 also fixes a race between timer cancellation and insertion.
