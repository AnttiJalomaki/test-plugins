# Bus adapters and sharing

## Dedicated and shared SPI buses

The embedded-hal 1.0.0 guidance uses `embedded-hal-bus`, which supplies
`spi::ExclusiveDevice` for a dedicated bus and mutex-backed adapters for
sharing a bus.

## AtomicDevice on targets without compare-and-swap

In embedded-hal-bus 0.3.0, `AtomicDevice` requires the `portable-atomic` feature
on `thumbv6m-none-eabi` and other targets without atomic compare-and-swap.

```toml
[dependencies]
embedded-hal-bus = { version = "0.3.0", features = ["portable-atomic"] }
```

## Reference-counted I2C and SPI devices

In embedded-hal-bus 0.3.0, enable the `alloc` feature to use
`embedded_hal_bus::i2c::RcDevice` or `embedded_hal_bus::spi::RcDevice`.
These are reference-counted equivalents of `RefCellDevice` that let each
device own a handle to the shared bus.

```toml
[dependencies]
embedded-hal-bus = { version = "0.3.0", features = ["alloc"] }
```

## Core error support and minimum Rust version

In embedded-hal-bus 0.3.0, bus error types that previously implemented
`std::error::Error` behind the `std` feature now implement `core::error::Error`
in `no_std` builds as well. The minimum supported Rust version for
`embedded-hal-bus` is 1.81.
