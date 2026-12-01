# Shared bus adapters and configuration

The guidance in this reference is from embedded-hal-bus 0.3.0.

## AtomicDevice on targets without compare-and-swap

`AtomicDevice` requires the `portable-atomic` feature on
`thumbv6m-none-eabi` and other targets without atomic compare-and-swap.

```toml
[dependencies]
embedded-hal-bus = { version = "0.3.0", features = ["portable-atomic"] }
```

## Reference-counted I2C and SPI devices

Enable the `alloc` feature to use `embedded_hal_bus::i2c::RcDevice` or
`embedded_hal_bus::spi::RcDevice`.
These are reference-counted equivalents of `RefCellDevice` that let
each device own a handle to the shared bus.

```toml
[dependencies]
embedded-hal-bus = { version = "0.3.0", features = ["alloc"] }
```

## Core error support

Bus error types that previously implemented `std::error::Error` behind
the `std` feature now implement `core::error::Error` in `no_std` builds as well.

## Minimum Rust version

The minimum supported Rust version for `embedded-hal-bus` is 1.81.
