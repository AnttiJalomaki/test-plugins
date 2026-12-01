# Time APIs and timer queues

## Monotonic API and timer backends

In `rtic-time` 2.0.0, application code uses the `Monotonic` trait. For a
hardware backend, implement `TimerQueueBackend` in ticks and use
`TimerQueueBasedMonotonic` to translate those ticks into the `Instant`
and `Duration` types exposed through `Monotonic`.

`rtic-monotonics` 2.0.0 ports its timers to the new `rtic-time` API and
lets you choose the tick rate for most timers. Hardware-specific
configuration is in [Timer backends](timer-backends.md).

## embedded-hal 1.0 delay traits

`rtic-time` 1.3.0 and `rtic-monotonics` 1.5.0 adopt stable `embedded-hal`
1.0. Use the corresponding 1.0 delay traits when passing these monotonics
to drivers.

## Half-period counter helpers in v1

`rtic-time` 1.1.0 adds `half_period_counter` for implementing a monotonic
from a half-period counter. Version 1.2.0 changes the signature of
`half_period_counter::calculate_now` to fix a race, so update custom callers
when upgrading.

## Deprecated dequeue check in v1

`rtic-time` 1.2.0 deprecates the `Monotonic::should_dequeue_check` hook
introduced in 1.1.0.

## Duration delays in v1

With `rtic-time` 1.1.0, custom `Monotonic` implementations must provide
`const TICK_PERIOD` so duration-based delays wait at least the requested
duration. The corresponding fix for the supplied timers is in
`rtic-monotonics` 1.4.0.

## Earlier deadlines in the v1 timer queue

Starting in `rtic-time` 1.1.0, adding a deadline ahead of the current queue
head pends the monotonic interrupt so the queue can service the new head
at the earlier time.
