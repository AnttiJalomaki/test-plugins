# Error classification, delays, and Rust requirements

The guidance in this reference is from embedded-hal 1.0.0.

## Portable error classification

HALs can keep their own `Debug` error types and implement the peripheral's
`Error::kind()` so generic drivers can handle common failures through `ErrorKind`.
Map failures outside the defined categories to `Other`, the only digital
error kind in 1.0.

## Infallible nanosecond delays

Blocking and async delay providers implement `delay::DelayNs` with an
infallible `delay_ns(u32)` method that supplies the defaults for
`delay_us()` and `delay_ms()`.
SPI transaction delays in both crates use `Operation::DelayNs(u32)`.

## Stable Rust versions

The core `embedded-hal` crate requires Rust 1.60.0 or newer.
`embedded-hal-async` uses native async trait methods and requires
Rust 1.75 or newer on stable.

For bus error support and the bus crate's Rust requirement, see
[Bus adapters](bus-adapters.md).
