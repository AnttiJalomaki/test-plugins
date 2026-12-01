# Rust HAL Compatibility

## Compiler requirements

### RP2040 minimum Rust version (0.12.0-rp2040)

Building `rp2040-hal` 0.12.0 requires Rust 1.82 or newer because its indirect
build dependency `indexmap` requires it.

### RP235x minimum Rust version (0.3.0-rp235x)

Building `rp235x-hal` 0.3.0 requires Rust 1.79 or newer.

## Dependency and trait compatibility

### PIO program types (0.12.0-rp2040)

The HAL now uses `pio` 0.3.0. Use a compatible 0.3 release for any direct
`pio` dependency whose program types you pass to the HAL.

### RNG trait bounds (0.12.0-rp2040)

The HAL now uses `rand_core` 0.9.3. Use `rand_core` 0.9 traits when writing
bounds for HAL RNGs.

### I/O error traits (0.12.0-rp2040)

The HAL now uses `embedded-io` 0.7.1. Its `ReadErrorType` implements
`core::fmt::Display` and `core::error::Error` to satisfy the updated error
trait requirements.

## Peripheral caller changes

### ADC conversion errors (0.12.0-rp2040)

ADC conversions now report errors. Update callers to handle or propagate
conversion failures when upgrading to 0.12.0.

### I²C transaction restarts (0.12.0-rp2040)

The HAL removes extra automatic repeated STARTs from its
`embedded_hal::i2c::I2c::transaction` implementation. Review transaction
sequences that relied on those extra STARTs.
