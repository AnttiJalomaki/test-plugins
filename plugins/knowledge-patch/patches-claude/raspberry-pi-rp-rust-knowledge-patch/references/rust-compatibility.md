# Rust toolchains, dependencies, and caller compatibility

## Minimum Rust versions

Building `rp235x-hal` 0.3.0 requires Rust 1.79 or newer
(`0.3.0-rp235x`).

Building `rp2040-hal` 0.12.0 requires Rust 1.82 or newer because its indirect
build dependency `indexmap` requires it (`0.12.0-rp2040`).

## PIO program types

`rp2040-hal` 0.12.0 uses `pio` 0.3.0. Use a compatible 0.3 release for any
direct `pio` dependency whose program types you pass to the HAL
(`0.12.0-rp2040`).

## RNG trait bounds

`rp2040-hal` 0.12.0 uses `rand_core` 0.9.3. Use `rand_core` 0.9 traits when
writing bounds for HAL RNGs (`0.12.0-rp2040`).

## I/O error traits

`rp2040-hal` 0.12.0 uses `embedded-io` 0.7.1. Its `ReadErrorType` implements
`core::fmt::Display` and `core::error::Error` to satisfy the updated error
trait requirements (`0.12.0-rp2040`).

## ADC conversion failures

ADC conversions now report errors. Update callers to handle or propagate
conversion failures when upgrading `rp2040-hal` to 0.12.0
(`0.12.0-rp2040`).

## I²C transaction sequences

`rp2040-hal` 0.12.0 removes extra automatic repeated STARTs from its
`embedded_hal::i2c::I2c::transaction` implementation. Review transaction
sequences that relied on those extra STARTs (`0.12.0-rp2040`).
