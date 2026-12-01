# Synchronization primitives and shared buses

## Stable APIs and dependency features

The formerly unstable APIs become stable in `rtic-sync` 1.3.0.
Remove `unstable` from the dependency's Cargo feature list when upgrading.

## Retained latest value with Watch

`rtic-sync` 1.5.0 adds `Watch` for sharing the latest value.
Once initialized, it returns the latest value on each read and retains it
for later reads.

## One-time Signal splitting

`rtic-sync` 1.3.0 adds `Signal`. Starting in 1.5.0, the crate enforces that
a `Signal` can be split only once.

## Channel splitting and receiver cleanup

In `rtic-sync` 1.4.0, `Channel::split()` stops panicking immediately on
repeat calls. Dropping a `Receiver` drops any items still queued in its channel.

## Channel capacity check

`rtic-sync` 1.5.0 correctly evaluates the compile-time check that a
`channel::Channel` has a capacity below 256.

## General types in the channel macro

Since `rtic-sync` 1.2.0, `make_channel!` accepts any Rust type expression,
including a tuple.

```rust
let (sender, receiver) = rtic_sync::make_channel!((u8, u16), 4);
```

## Macro name resolution

Call `make_channel!` without importing `critical_section` as of
`rtic-sync` 1.0.2 and `make_signal!` without importing `Signal` as of 1.4.0.
In 1.5.0, `make_channel!` resolves its own panic invocation even if the caller
defines a `panic!` macro.

## Blocking bus sharing during initialization

`rtic-sync` 1.4.0 adds `BlockingArbiterDevice` in both
`rtic_sync::arbiter::i2c` and `rtic_sync::arbiter::spi`.
Use the blocking `embedded-hal` traits in RTIC `init`, then convert the device
to an async `ArbiterDevice` when initialization is complete.

```rust
let async_device = blocking_device.into_non_blocking();
```

## Async I2C and SPI bus sharing

`rtic-sync` 1.1.0 adds `rtic_sync::arbiter::i2c::ArbiterDevice` and
`rtic_sync::arbiter::spi::ArbiterDevice` for sharing buses through
`embedded-hal-async` traits. Starting in 1.2.0, match the bus and driver
to `embedded-hal` 1.0.

## defmt support

`rtic-sync` 1.3.0 adds `defmt` 0.3 derives and forwards `defmt` support to
its `embedded-hal` dependencies.

## Atomics without compare-and-swap

In `rtic-sync` 1.0.3, the crate and its macros switched to `portable-atomic`
with default features disabled. Their atomic operations require no
compare-and-swap support from the target.
