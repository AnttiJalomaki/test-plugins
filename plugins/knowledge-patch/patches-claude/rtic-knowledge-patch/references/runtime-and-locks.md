# Executors and resource locks

## Executor storage and removed APIs

RTIC 2.4.0 puts each async software-task executor in static storage, so
account for its RAM under `.bss`. The release removes
`init::Context::executors_size` and the executor-allocation stack-overflow
check in `init`.

RTIC 2.4.0 also removes `AsyncTaskExecutorPtr` and the
`AsyncTaskExecutor::new_N_args` and `AsyncTaskExecutor::from_ptr_N_args`
method families used for pointer-based executor access.

These RTIC 2.4.0 changes are attributed to batch
`2026-10-rtic-release-notes`, as are the source-mask, BASEPRI, and monotonic
interrupt priority changes below.

## Static task executors

Starting in RTIC 2.1.3, the executor used for spawning must be `'static`.
Custom code that constructs an executor must give it static storage.

## Software-task wakers

RTIC 2.2.0 exposes a public executor `waker` constructor, and
`rtic-macros` 2.2.0 generates a `waker` getter for software tasks. Use the
getter when another async component needs to wake a software task.

## Shared-resource mutex handles

In `rtic-macros` 2.3.0, generated shared-resource mutex handles are
`!Send`. Keep the handles in the task that uses them.

## Source-mask lock exit

In RTIC 2.4.0, exiting a source-mask lock leaves the enable state of
interrupts outside the lock's mask alone.

## Shared accesses under BASEPRI locks

In RTIC 2.4.0, shared accesses protected by a `BASEPRI` resource lock stay
inside the critical section.

## Monotonic interrupt priority

When the device has a spare priority level, RTIC 2.4.0 sets
`RTIC_ASYNC_MAX_LOGICAL_PRIO` above the highest software-task priority.
This allows a monotonic timer interrupt to preempt a blocking software task.
