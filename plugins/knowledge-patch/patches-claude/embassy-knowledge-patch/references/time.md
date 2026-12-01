# Time arithmetic, ticks, and shared dependency features

Version numbers below refer to `embassy-time` unless another crate or dependency is named explicitly.

## Shared feature selection

### Stable Rust feature migration

Remove `nightly` and `unstable-traits` from dependency features when upgrading to `embassy-time` 0.2.0 or `embassy-sync` 0.5.0.

### Explicit critical-section selection

With `embassy-time` 0.5.0 and `embassy-sync` 0.7.0, selecting either crate's `std` feature leaves the choice of critical-section implementation to the application.

## Time-crate identity and tick rates

### Single time crate per binary

From `embassy-time` 0.1.5, Cargo's `links` key enforces one copy of the crate per binary. Align direct and transitive dependencies on the same crate source and a compatible version so the time driver and application use the same tick rate.

### Timer tick rates

`embassy-time` 0.2.0 adds tick rates in multiples of 10 kHz. Version 0.5.0 adds 133 MHz for `TIMERx` clocked from `SYSCLK`, and 0.5.1 adds 375 kHz.

## Time construction, arithmetic, and ticker futures

### Fallible time constructors

`embassy-time` 0.5.0 adds fallible `try_from_*` constructors on `Instant` and `Duration` for values that may exceed their representable range. Version 0.5.1 fills in missing `as_nanos` and `from_nanos` conversions and adds `Instant::try_from_nanos`.

### Saturating instant arithmetic

From `embassy-time` 0.5.0, `Instant::saturating_add` and `Instant::saturating_sub` clamp the result when applying a duration would exceed the representable instant range.

### Summing durations

`embassy-time` 0.5.0 implements `Sum` for `Duration`, so an iterator of durations can be summed directly.

```rust
use embassy_time::Duration;

let total: Duration = [Duration::from_millis(10), Duration::from_millis(25)]
    .into_iter()
    .sum();
```

### Send and Sync ticker waits

From `embassy-time` 0.3.1, the future returned by `Ticker::next()` is `Send + Sync`, so it can be used in a future that must be sent to another thread.
