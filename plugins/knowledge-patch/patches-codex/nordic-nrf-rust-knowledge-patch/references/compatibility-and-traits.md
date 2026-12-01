# Compatibility and traits

## Embedded-hal implementations

The 0.17.0 HAL adds `embedded-hal` 1.0 trait implementations and retains 0.2
implementations behind `embedded-hal-02`. From 0.17.1, both `Twi` and `Twim`
implement the 1.0 `embedded_hal::i2c::I2c` trait.

```toml
[dependencies]
nrf9160-hal = { version = "0.17.1", features = ["embedded-hal-02"] }
```

## UARTE serial traits

UARTE implements `embedded_hal::serial` starting in 0.14.0. These are the
legacy 0.2 serial traits, so enable `embedded-hal-02` when relying on them
with the 0.17 HAL.

## Embedded I/O dependencies

The 0.19.0 HAL uses `embedded-io` 0.7.1. Use the 0.7 series in application
dependencies that call the HAL through those traits.

## Optional defmt formatting

All chip HAL crates expose an optional `defmt` feature as of 0.19.0.
This release adds formatting support for types in `ieee802154`.

## Compilation targets

From 0.12.0:

- nRF52 and newer HALs reject Thumbv6-M.
- `nrf52810-hal` rejects hard-float targets.
- `nrf51-hal` rejects Thumbv7 and newer targets.

## PAC imports

The HAL removed the PAC re-export under `target` in 0.11.0. Migrate imports
that used that alias to the device PAC.

## Sealed peripheral and PPI traits

The 0.12.0 HAL seals the peripheral `Instance` and PPI traits, reserving
implementations for HAL-provided types. `ConfigurablePpi` extends `Ppi`.
