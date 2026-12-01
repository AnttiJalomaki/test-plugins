# Compatibility and targets

## Embedded-hal trait versions

The 0.17.0 HAL adds `embedded-hal` 1.0 trait implementations and retains
0.2 implementations behind `embedded-hal-02`. From 0.17.1, both `Twi` and
`Twim` implement the 1.0 `embedded_hal::i2c::I2c` trait.

```toml
[dependencies]
nrf9160-hal = { version = "0.17.1", features = ["embedded-hal-02"] }
```

## UARTE serial traits

UARTE implements `embedded_hal::serial` starting in 0.14.0. These are the
legacy 0.2 serial traits, so enable `embedded-hal-02` when relying on them
with the 0.17 HAL.

## Embedded I/O compatibility

The 0.19.0 HAL uses `embedded-io` 0.7.1. Use the 0.7 series in application
dependencies that call the HAL through those traits.

## Optional defmt formatting

All chip HAL crates expose an optional `defmt` feature as of 0.19.0.
This release adds formatting support for types in `ieee802154`.

## USB compatibility

USB support arrived in 0.13.0. The 0.18.0 HAL updates `nrf-usbd` to 0.3.0,
so align direct `nrf-usbd` dependencies with that version when integrating
with the HAL.

## RTIC monotonic clocks

Starting in 0.18.0, enable `rtic-monotonic` to use the RTC and TIMER
implementations of RTIC's `Monotonic` trait.

```toml
[dependencies]
nrf9160-hal = { version = "0.18", features = ["rtic-monotonic"] }
```

## Chip and core support

| Chip or core | Support |
| --- | --- |
| nRF52833 | Support starts in 0.11.0 |
| nRF52811 | Support starts in 0.12.0 |
| nRF52805 | Support starts in 0.18.0 |
| nRF5340 application core | Uses `nrf5340-app-hal` from 0.14.1 |
| nRF5340 network core | Gains HAL support in 0.15.1 |

## Peripheral availability on nRF9160 and nRF52832

| Chip | Peripherals | Supported from |
| --- | --- | --- |
| nRF9160 | TWIM1–3 and WDT | 0.12.1 |
| nRF9160 | PWM | 0.12.2 |
| nRF9160 | GPIOTE | 0.15.0 |
| nRF9160 | All SPIM and UARTE instances | 0.16.0 |
| nRF52832 | PWM | 0.12.2 |

## Rust compilation targets

From 0.12.0, nRF52 and newer HALs reject Thumbv6-M, `nrf52810-hal` rejects
hard-float targets, and `nrf51-hal` rejects Thumbv7 and newer targets.

## PAC re-export migration

The HAL removed the PAC re-export under `target` in 0.11.0. Migrate imports
that used that alias to the device PAC.
