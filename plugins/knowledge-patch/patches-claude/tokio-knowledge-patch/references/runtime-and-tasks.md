# Runtime, tasks, and scheduling

## Runtime configuration and local tasks

### Unstable local runtime
Version boundary: Added in 1.41.0

The unstable `tokio::runtime::LocalRuntime` can run `!Send` tasks on the current thread. Code running on it can use `tokio::task::spawn_local` without creating a `LocalSet`.

Source: <https://raw.githubusercontent.com/tokio-rs/tokio/master/tokio/CHANGELOG.md>

### Unwind-safe runtime handles
Version boundary: Changed in 1.45.0

`tokio::runtime::Handle` implements `std::panic::UnwindSafe`, so a closure passed to `catch_unwind` can capture it by value.

Source: <https://raw.githubusercontent.com/tokio-rs/tokio/master/tokio/CHANGELOG.md>

### Alternate multi-threaded runtime
Version boundary: Removed in 1.45.0

Tokio removed the unstable alternate multi-threaded runtime.

Source: <https://raw.githubusercontent.com/tokio-rs/tokio/master/tokio/CHANGELOG.md>

### Owned options for the unstable local runtime builder
Version boundary: Changed in 1.46.0

The unstable `tokio::runtime::Builder::build_local` now takes `LocalOptions` by value.

```rust
use tokio::runtime::{Builder, LocalOptions};

fn main() -> std::io::Result<()> {
    let _runtime = Builder::new_current_thread().build_local(LocalOptions::default())?;
    Ok(())
}
```

Source: <https://github.com/tokio-rs/tokio/releases/tag/tokio-1.46.0>

### Unstable local runtime macro flavor
Version boundary: Added in 1.48.0

With unstable Tokio APIs enabled, `#[tokio::main(flavor = "local")]` selects a local runtime.

```rust
#[tokio::main(flavor = "local")]
async fn main() {
    tokio::task::spawn_local(async {}).await.unwrap();
}
```

Source: <https://github.com/tokio-rs/tokio/releases/tag/tokio-1.48.0>

### Stable runtime identifiers
Version boundary: Changed in 1.49.0

Tokio’s runtime identifier type `Id` is stable, so code that tracks multiple runtimes can use their IDs with stable Tokio APIs.

Source: <https://raw.githubusercontent.com/tokio-rs/tokio/master/tokio/CHANGELOG.md>

### Stable `LocalSet` identifiers
Version boundary: Changed in 1.49.0

`LocalSet::id()` is stable and returns the identifier of that `LocalSet`.

Source: <https://raw.githubusercontent.com/tokio-rs/tokio/master/tokio/CHANGELOG.md>

### Nonzero runtime event interval
Version boundary: Changed in 1.50.0

`tokio::runtime::Builder::event_interval(0)` panics.

Source: <https://raw.githubusercontent.com/tokio-rs/tokio/master/tokio/CHANGELOG.md>

### Default runtime thread name
Version boundary: Changed in 1.50.0

Tokio shortens the default runtime thread name to fit Linux’s thread name limit.

Source: <https://raw.githubusercontent.com/tokio-rs/tokio/master/tokio/CHANGELOG.md>

### Runtime names
Version boundary: Added in 1.51.0

Tokio supports naming individual runtime instances.

Source: <https://raw.githubusercontent.com/tokio-rs/tokio/master/tokio/CHANGELOG.md>

### Stable `LocalRuntime`
Version boundary: Changed in 1.51.0

`tokio::runtime::LocalRuntime` is now available through Tokio’s stable API.

Source: <https://raw.githubusercontent.com/tokio-rs/tokio/master/tokio/CHANGELOG.md>

### Runtime I/O poll limits
Version boundary: Changed in 1.54.0

`tokio::runtime::Builder::max_io_events_per_busy_tick` sets the I/O event limit for a busy tick. Passing zero to `Builder::max_io_events_per_tick` now panics.

Source: <https://github.com/tokio-rs/tokio/releases/tag/tokio-1.54.0>

### Runtime builder I/O feature gate
Version boundary: Changed in 1.54.0

`tokio::runtime::Builder::enable_io` is available whenever the `rt` Cargo feature is enabled.

Source: <https://github.com/tokio-rs/tokio/releases/tag/tokio-1.54.0>

### Runtime thread creation failures
Version boundary: Changed in 1.55.0

`tokio::runtime::Builder::build()` returns an error if it cannot spawn worker threads. When thread creation fails and a blocking task's spawn is rejected, the task is removed from the queue.

Source: <https://raw.githubusercontent.com/tokio-rs/tokio/master/tokio/CHANGELOG.md>

### Unstable external event loop integration
Version boundary: Added in 1.55.0

The unstable `EventLoop` and `LocalEventLoop` types let an external event loop drive Tokio.

Source: <https://raw.githubusercontent.com/tokio-rs/tokio/master/tokio/CHANGELOG.md>

## Scheduling, parking, and blocking

### Stable cooperative budget consumption
Version boundary: Changed in 1.39.0

`tokio::task::consume_budget().await` is stable. A custom async loop can use it to yield when the task runs out of cooperative scheduling budget.

Source: <https://github.com/tokio-rs/tokio/releases/tag/tokio-1.39.0>

### Yielding inside `block_in_place`
Version boundary: Changed in 1.42.0

When a future calls `tokio::task::yield_now().await` inside `tokio::task::block_in_place`, the yield requests a wakeup immediately.

Source: <https://raw.githubusercontent.com/tokio-rs/tokio/master/tokio/CHANGELOG.md>

### Cooperative scheduling module
Version boundary: Added in 1.44.0

`tokio::task::coop` exposes utilities for making custom async code participate in Tokio’s cooperative scheduling.

Source: <https://github.com/tokio-rs/tokio/releases/tag/tokio-1.44.0>

### Cooperative wakeups inside `block_in_place`
Version boundary: Changed in 1.44.1

Tokio skips the deferred wakeup queue when a cooperative yield occurs inside `tokio::task::block_in_place`.

Source: <https://raw.githubusercontent.com/tokio-rs/tokio/master/tokio/CHANGELOG.md>

### Blocking in `LocalSet`
Version boundary: Changed in 1.46.0

Tokio disallows `tokio::task::block_in_place` while polling or dropping a `LocalSet`.

Source: <https://github.com/tokio-rs/tokio/releases/tag/tokio-1.46.0>

### Cooperative scheduling for custom futures
Version boundary: Added in 1.47.0

Use `tokio::task::coop::cooperative(future)` to make a future participate in Tokio’s cooperative scheduling. The same module exposes `poll_proceed` for checking the task’s budget inside a custom poll method.

Source: <https://github.com/tokio-rs/tokio/releases/tag/tokio-1.47.0>

### Deferred wakeups in the before-park hook
Version boundary: Changed in 1.50.0

The `current_thread` runtime skips parking when its before-park hook defers a wakeup.

Source: <https://raw.githubusercontent.com/tokio-rs/tokio/master/tokio/CHANGELOG.md>

### Deferred wakeups before `block_in_place`
Version boundary: Changed in 1.50.0

Tokio wakes tasks with deferred wakeups before entering `tokio::task::block_in_place`.

Source: <https://raw.githubusercontent.com/tokio-rs/tokio/master/tokio/CHANGELOG.md>

### Driver polling after the before-park hook
Version boundary: Changed in 1.51.4 and 1.52.4

The runtime still polls its driver when the `before_park` hook schedules work.

Source: <https://raw.githubusercontent.com/tokio-rs/tokio/master/tokio/CHANGELOG.md>

### Unstable eager driver handoff
Version boundary: Added in 1.52.0

The unstable `tokio::runtime::Builder::enable_eager_driver_handoff` setting enables handoff of the I/O and time drivers before tasks are polled.

Source: <https://raw.githubusercontent.com/tokio-rs/tokio/master/tokio/CHANGELOG.md>

### `spawn_blocking` hang
Version boundary: Changed in 1.52.1

Tokio 1.52.1 reverts the sharded queue change from 1.52.0 that could cause `tokio::task::spawn_blocking` to hang.

Source: <https://raw.githubusercontent.com/tokio-rs/tokio/master/tokio/CHANGELOG.md>

## Timers and paused time

### Runtime association after resetting alternate timers
Version boundary: Changed in 1.53.0

With the alternate timer, calling `.reset()` keeps the timer associated with its original runtime.

Source: <https://github.com/tokio-rs/tokio/releases/tag/tokio-1.53.0>

### Cancellation and insertion in the unstable alternate timer
Version boundary: Changed in 1.53.1

Tokio fixes a race between cancellation and insertion in the unstable alternate timer.

Source: <https://github.com/tokio-rs/tokio/releases>

### Paused time and I/O wakeups
Version boundary: Changed in 1.51.6 and 1.53.3

On the `current_thread` runtime, paused time no longer auto-advances when I/O wakes a task.

Source: <https://github.com/tokio-rs/tokio/releases/tag/tokio-1.51.6>, <https://github.com/tokio-rs/tokio/releases/tag/tokio-1.53.3>

## Macros and timeouts

### Select with only an else branch
Version boundary: Changed in 1.37.0

A `tokio::select!` invocation can consist solely of an `else` branch, which runs immediately.

```rust
let value = tokio::select! {
    else => 42,
};
```

Source: <https://raw.githubusercontent.com/tokio-rs/tokio/master/tokio/CHANGELOG.md>

### Attribute order in async tests
Version boundary: Changed in 1.38.0

`#[tokio::test]` appends the generated `#[test]` after the other attributes on the test function.

Source: <https://raw.githubusercontent.com/tokio-rs/tokio/master/tokio/CHANGELOG.md>

### `IntoFuture` in timeouts and macros
Version boundary: Changed in 1.39.0

`tokio::time::timeout`, `tokio::join!`, and `tokio::select!` accept values that implement `IntoFuture` directly.

```rust
use std::future::{ready, IntoFuture, Ready};
use std::time::Duration;

struct Operation;

impl IntoFuture for Operation {
    type Output = u8;
    type IntoFuture = Ready<u8>;

    fn into_future(self) -> Self::IntoFuture {
        ready(7)
    }
}

#[tokio::main]
async fn main() {
    let result = tokio::time::timeout(Duration::from_secs(1), Operation).await;
    assert_eq!(result.unwrap(), 7);
}
```

Source: <https://github.com/tokio-rs/tokio/releases/tag/tokio-1.39.0>

### Unstable panic handling in runtime macros
Version boundary: Added in 1.39.0

The unstable `unhandled_panic` option lets `#[tokio::main]` and `#[tokio::test]` configure how the runtime responds to an unhandled task panic.

Source: <https://github.com/tokio-rs/tokio/releases/tag/tokio-1.39.0>

### Temporary lifetimes in `select!`
Version boundary: Changed in 1.39.2

`tokio::select!` again accepts branch expressions that rely on temporary lifetime extension.

Source: <https://raw.githubusercontent.com/tokio-rs/tokio/master/tokio/CHANGELOG.md>

### Clippy lint in `#[tokio::main]`
Version boundary: Changed in 1.43.0

The `#[tokio::main]` macro suppresses Clippy's `needless_return` lint.

Source: <https://raw.githubusercontent.com/tokio-rs/tokio/master/tokio/CHANGELOG.md>

### Cooperative scheduling in `select!`
Version boundary: Changed in 1.44.0

`tokio::select!` can yield before polling its branches when the enclosing task runs out of cooperative scheduling budget.

Source: <https://github.com/tokio-rs/tokio/releases/tag/tokio-1.44.0>

### Clippy lint in `#[tokio::main]`
Version boundary: Changed in 1.48.0

`#[tokio::main]` suppresses the `clippy::unwrap_in_result` lint in the macro expansion.

Source: <https://github.com/tokio-rs/tokio/releases/tag/tokio-1.48.0>

### Macro hygiene in `join!` and `try_join!`
Version boundary: Changed in 1.49.0

Tokio fixes a name-resolution issue in the expansions of `tokio::join!` and `tokio::try_join!`. This can affect whether an invocation compiles in the caller's scope.

Source: <https://github.com/tokio-rs/tokio/releases/tag/tokio-1.49.0>

### Macro hygiene in `select!`
Version boundary: Changed in 1.50.0

Tokio removes most local `use` declarations from the `tokio::select!` expansion. This can affect name resolution in macro arguments.

Source: <https://raw.githubusercontent.com/tokio-rs/tokio/master/tokio/CHANGELOG.md>

### Conditional `select!` branches
Version boundary: Added in 1.55.0

Put `#[cfg(...)]` directly on a `tokio::select!` branch to compile it only for the selected configuration.

```rust
async fn platform() -> &'static str {
    tokio::select! {
        #[cfg(unix)]
        name = std::future::ready("unix") => name,
        else => "other",
    }
}
```

Source: <https://raw.githubusercontent.com/tokio-rs/tokio/master/tokio/CHANGELOG.md>

## Spawning and joining tasks

### Fallible spawning through the unstable task builder
Version boundary: Changed in 1.21.0

The unstable `tokio::task::Builder::spawn*` methods return an I/O result, so callers must handle or propagate spawn errors.

Source: <https://raw.githubusercontent.com/tokio-rs/tokio/master/tokio/CHANGELOG.md>

### Panic messages in join errors
Version boundary: Changed in 1.40.0

Printing a `JoinError` from a panicked task includes the panic message. This changes logs and assertions that use the formatted error text.

Source: <https://github.com/tokio-rs/tokio/releases/tag/tokio-1.40.0>

### Must-use abort handles
Version boundary: Changed in 1.40.0

`JoinHandle::abort_handle()` is marked `#[must_use]`. Discarding the returned handle triggers the `unused_must_use` lint.

Source: <https://github.com/tokio-rs/tokio/releases/tag/tokio-1.40.0>

### Stable task identifiers
Version boundary: Changed in 1.41.0

Tokio’s task `Id` APIs are stable. Use `tokio::task::id()` from within a Tokio task or `JoinHandle::id()` from its handle.

Source: <https://raw.githubusercontent.com/tokio-rs/tokio/master/tokio/CHANGELOG.md>

### Ordered task IDs
Version boundary: Added in 1.48.0

`tokio::task::Id` implements `Ord` and can serve as a key in a `BTreeMap` or an element in a `BTreeSet`.

Source: <https://github.com/tokio-rs/tokio/releases/tag/tokio-1.48.0>

### Extending a `JoinSet`
Version boundary: Added in 1.49.0

`tokio::task::JoinSet` implements `Extend`, so one call can spawn a collection of futures into an existing set.

```rust
use tokio::task::JoinSet;

#[tokio::main]
async fn main() {
    let mut tasks = JoinSet::new();
    tasks.extend((0..3).map(|value| async move { value }));
    while let Some(result) = tasks.join_next().await {
        println!("{}", result.unwrap());
    }
}
```

Source: <https://raw.githubusercontent.com/tokio-rs/tokio/master/tokio/CHANGELOG.md>

### Runtime shutdown errors
Version boundary: Added in 1.50.0

Tokio adds `is_rt_shutdown_err` to identify errors caused by runtime shutdown.

Source: <https://raw.githubusercontent.com/tokio-rs/tokio/master/tokio/CHANGELOG.md>

### Task drop before `JoinHandle` completion
Version boundary: unversioned, documented as of 2026-03-03

Tokio drops the spawned task’s future before its `JoinHandle` reports completion.

Source: <https://raw.githubusercontent.com/tokio-rs/tokio/master/tokio/CHANGELOG.md>

### Panics when dropping a caught panic payload
Version boundary: Changed in 1.51.7, 1.53.4, and 1.54.2

If dropping a panic payload caught by Tokio's runtime panics, the process aborts.

Source: <https://github.com/tokio-rs/tokio/releases>

## Task-local values

### Recovering a scoped task-local value
Version boundary: Added in 1.37.0

`TaskLocalFuture::take_value()` takes the stored task-local value out of the future returned by `LocalKey::scope`.

Source: <https://raw.githubusercontent.com/tokio-rs/tokio/master/tokio/CHANGELOG.md>

### Cloneable task-local values
Version boundary: Changed in 1.38.0

`tokio::task::LocalKey::get()` can retrieve a value by cloning it. Task-local values such as `String` can now use this accessor.

Source: <https://raw.githubusercontent.com/tokio-rs/tokio/master/tokio/CHANGELOG.md>

### Fallible task-local reads
Version boundary: Added in 1.48.0

Use `tokio::task::LocalKey::try_get()` to read a task-local value with an error return when the value is unavailable in the current scope.

Source: <https://github.com/tokio-rs/tokio/releases/tag/tokio-1.48.0>

## Metrics

### Stable live task count
Version boundary: Changed in 1.39.0

`RuntimeMetrics::num_alive_tasks()` is stable and reports the number of tasks currently alive on the runtime.

Source: <https://github.com/tokio-rs/tokio/releases/tag/tokio-1.39.0>

### Live-task count consistency
Version boundary: unversioned, documented as of 2026-01-03

`RuntimeMetrics::num_alive_tasks()` is not strongly consistent when tasks are spawned or finish concurrently.

Source: <https://raw.githubusercontent.com/tokio-rs/tokio/master/tokio/CHANGELOG.md>

### Unstable runtime metrics
Version boundary: Added in 1.39.0

The unstable metrics include `spawned_tasks_count`, `worker_park_unpark_count`, and access to a worker’s thread ID.

Source: <https://github.com/tokio-rs/tokio/releases/tag/tokio-1.39.0>

### Stable global queue depth
Version boundary: Changed in 1.41.0

`RuntimeMetrics::global_queue_depth()` is stable and reports how many tasks are waiting in the runtime’s global queue.

Source: <https://raw.githubusercontent.com/tokio-rs/tokio/master/tokio/CHANGELOG.md>

### Unstable H2 histograms
Version boundary: Added in 1.41.0

The unstable runtime metrics APIs offer an H2 histogram option for finer-grained buckets.

Source: <https://raw.githubusercontent.com/tokio-rs/tokio/master/tokio/CHANGELOG.md>

### Histogram bucket count
Version boundary: Changed in 1.41.1

Tokio 1.41.1 corrects the number of buckets in the runtime metrics histogram.

Source: <https://raw.githubusercontent.com/tokio-rs/tokio/master/tokio/CHANGELOG.md>

### Stable per-worker metrics
Version boundary: Changed in 1.45.0

`RuntimeMetrics::worker_total_busy_duration`, `worker_park_count`, and `worker_unpark_count` are stable. They report time spent busy and counts of park and unpark events for an individual worker.

Source: <https://raw.githubusercontent.com/tokio-rs/tokio/master/tokio/CHANGELOG.md>

### Time-based metrics on WebAssembly
Version boundary: Changed in 1.45.1

Tokio disables time-based metrics on `wasm32-unknown-unknown`. This fixes a regression introduced in 1.45.0 where stabilizing the first time-based metric caused previously working code to panic in `Instant::now()`.

Source: <https://raw.githubusercontent.com/tokio-rs/tokio/master/tokio/CHANGELOG.md>

### Runtime worker index
Version boundary: Added in 1.51.0

`tokio::runtime::worker_index()` lets code look up the index of the current runtime worker.

Source: <https://raw.githubusercontent.com/tokio-rs/tokio/master/tokio/CHANGELOG.md>

### Stable runtime worker index
Version boundary: Changed in 1.54.0

`tokio::runtime::worker_index()` is now stable.

Source: <https://github.com/tokio-rs/tokio/releases/tag/tokio-1.54.0>

### Task scheduling latency
Version boundary: Added in 1.53.0

Tokio exposes a metric for how long a scheduled task waits before it runs.

Source: <https://github.com/tokio-rs/tokio/releases/tag/tokio-1.53.0>

### Unstable per-worker poll metrics
Version boundary: Changed in 1.55.0

The unstable `worker_poll_count` and poll time histogram count each LIFO poll separately.

Source: <https://raw.githubusercontent.com/tokio-rs/tokio/master/tokio/CHANGELOG.md>

## Task hooks and tracing

### Unstable task lifecycle hooks
Version boundary: Added in 1.40.0

The unstable `tokio::runtime::Builder` methods `on_task_spawn` and `on_task_terminate` register callbacks for task spawn and termination.

Source: <https://github.com/tokio-rs/tokio/releases/tag/tokio-1.40.0>

### Root spans for sleep and semaphore tracing
Version boundary: Changed in 1.40.0

Tokio’s `Sleep` and batch semaphore instrumentation emit explicit root spans, so those spans start at the root of their own trace hierarchy.

Source: <https://raw.githubusercontent.com/tokio-rs/tokio/master/tokio/CHANGELOG.md>

### Task size in tracing
Version boundary: Changed in 1.41.0

Tokio’s task tracing instrumentation records task size, so it can be inspected in traces.

Source: <https://raw.githubusercontent.com/tokio-rs/tokio/master/tokio/CHANGELOG.md>

### Unstable task poll callbacks
Version boundary: Added in 1.44.0

The unstable runtime API lets callers register callbacks to run before and after Tokio polls a task.

Source: <https://github.com/tokio-rs/tokio/releases/tag/tokio-1.44.0>

### Public unstable task tracing
Version boundary: Changed in 1.44.0

Tokio exposes the task tracing API to callers who opt into unstable APIs.

Source: <https://github.com/tokio-rs/tokio/releases/tag/tokio-1.44.0>

### Spawn locations in unstable runtime task hooks
Version boundary: Added in 1.46.0

The unstable `TaskMeta::spawn_location` lets runtime task hooks inspect where a task was spawned.

Source: <https://github.com/tokio-rs/tokio/releases/tag/tokio-1.46.0>

### Corrected spawn locations in unstable task-hook metadata
Version boundary: Changed in 1.46.1

In 1.46.1 the unstable spawn-location accessor is `TaskMeta::spawned_at`. The correction for tasks started through `tokio::spawn` applies only to the location in this task-hook metadata.

Source: <https://raw.githubusercontent.com/tokio-rs/tokio/master/tokio/CHANGELOG.md>

### Scheduling latency in unstable task hooks
Version boundary: Added in 1.54.0

The unstable runtime task hooks now expose task scheduling latency.

Source: <https://github.com/tokio-rs/tokio/releases/tag/tokio-1.54.0>

## Task dumps

### Unstable task dump backtraces
Version boundary: Added in 1.43.0

The unstable task dump API exposes backtraces through accessor methods.

Source: <https://raw.githubusercontent.com/tokio-rs/tokio/master/tokio/CHANGELOG.md>

### Unstable customized task dumps
Version boundary: Added in 1.52.0

The unstable `Trace::trace_with` customizes task dumps and accepts an `impl FnMut()` callback, which can mutate captured state.

Source: <https://raw.githubusercontent.com/tokio-rs/tokio/master/tokio/CHANGELOG.md>

### Unstable task dumps on s390x
Version boundary: Added in 1.53.0

Tokio adds `s390x` to the architectures supported by its unstable task dumps.

Source: <https://github.com/tokio-rs/tokio/releases/tag/tokio-1.53.0>

### Unstable task dump coverage
Version boundary: Changed in 1.54.0

Unstable task dumps skip non-idle tasks.

Source: <https://github.com/tokio-rs/tokio/releases/tag/tokio-1.54.0>
