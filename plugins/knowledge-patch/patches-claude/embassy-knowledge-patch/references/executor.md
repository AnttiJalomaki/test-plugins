# Executor tasks, scheduling, and timer integration

Version numbers below refer to `embassy-executor` unless another crate or dependency is named explicitly.

## Task creation and migration

### Spawn errors move to task-token creation

In 0.10.0, calling a `#[task]` function returns the error if it cannot create a `SpawnToken`. Handle that result before passing the token to `Spawner::spawn`, which is now infallible.

```rust
use embassy_executor::{SpawnError, Spawner};

#[embassy_executor::task]
async fn worker() {}

fn start(spawner: Spawner) -> Result<(), SpawnError> {
    spawner.spawn(worker()?);
    Ok(())
}
```

### Statically allocated task pools on stable Rust

Executor 0.8.0 allocates task pools statically on stable Rust. Remove the deleted `task-arena-size-*` Cargo features when upgrading.

### Unsafe task and spawner calls

In 0.8.0, `Spawner::for_current_executor` becomes unsafe. A task declared `unsafe` also generates an unsafe function for creating its spawn token.

### Task reference lookup

Executor 0.9.0 removes `TaskRef::dangling`, so code that used it as an empty sentinel can use `Option<TaskRef>`. In 0.10.0, `TaskRef` adds a fallible waker lookup for code that may receive a waker from another executor.

## Timer-driver integration

### Timer queues move into the time driver

With `embassy-time-driver` 0.2 and `embassy-time` 0.4, the time driver owns the timer queue. Executor 0.7.0 removes `integrated-timers` and its `embassy-time-queue-driver` implementation.

### Timer-driver task payloads

Since 0.7.0, timer drivers can store payloads in task headers to build intrusive timer queues. In 0.9.0, `TimeQueueItem` moves to `embassy-executor-timer-queue`, where the `timer-item-size-X-words` features replace the executor's `timer-item-payload-size-X` features.

### Timer-queue waker hooks

Executor 0.9.0 exposes `__embassy_time_queue_item_from_waker` with the `extern "Rust"` ABI. In 0.10.0, use `__try_embassy_time_queue_item_from_waker` for wakers that may lack an Embassy timer-queue item.

## Task functions, tracing, and scheduling

### Task functions returning a future

In 0.8.0, `#[task]` also accepts an ordinary function returning `impl Future<Output = ()>`. The future constructed by that function must be `Send` when the task is spawned through a `SendSpawner`.

```rust
use core::future::{ready, Future};

#[embassy_executor::task]
fn worker() -> impl Future<Output = ()> {
    ready(())
}
```

### Task tracing and metadata

Executor 0.8.0 adds task naming for tracing and the `_embassy_trace_poll_start` and `_embassy_trace_task_end` hooks. In 0.10.0, tasks gain a metadata API and enabling `metadata-name` automatically names the main task `main`.

### Optional scheduling policies

Executor 0.10.0 adds optional highest-priority and earliest-deadline-first scheduling.

### Executor selection in the main macro

Since 0.8.0, `#[embassy_executor::main]` supports selecting the executor used by the entry point.

## Host and processor backends

### Host critical-section feature selection

Since 0.8.0, `arch-std` leaves `critical-section/std` disabled by default. Enable `std` on the `critical-section` dependency explicitly if you rely on its host implementation.

### Host executor shutdown

In 0.10.0, the `arch-std` executor adds `Executor::run_until` for host workloads that need the executor loop to return.

### Cortex-A and Cortex-R backend migration

Executor support for Cortex-A and Cortex-R starts in 0.8.0. In 0.10.0, `arch-cortex-ar` switches from `cortex-ar` to `aarch32-cpu` and drops support for legacy ARM architectures.
