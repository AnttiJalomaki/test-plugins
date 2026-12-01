# Devices and timing

## Chip and core support

| Chip or core | Support |
| --- | --- |
| nRF52833 | From 0.11.0 |
| nRF52811 | From 0.12.0 |
| nRF52805 | From 0.18.0 |
| nRF5340 application core | Uses `nrf5340-app-hal` from 0.14.1 |
| nRF5340 network core | Gains HAL support in 0.15.1 |

## Peripheral availability on nRF9160 and nRF52832

| Target | Peripherals | Available from |
| --- | --- | --- |
| nRF9160 | TWIM1–3 and WDT | 0.12.1 |
| nRF9160 | PWM | 0.12.2 |
| nRF9160 | GPIOTE | 0.15.0 |
| nRF9160 | All SPIM and UARTE instances | 0.16.0 |
| nRF52832 | PWM | 0.12.2 |

## Internal ADC inputs

The nRF51 ADC gains VDD sampling in 0.11.1 and additional internal VDD
channels in 0.15.1. In 0.12.1, SAADC adds the internal `vddhdiv5` channel
for measuring the divided high-voltage supply.

## Comparator and QDEC drivers

The 0.12.0 HAL adds COMP, LPCOMP, and QDEC drivers.

## RTIC monotonic clocks

Starting in 0.18.0, enable `rtic-monotonic` to use the RTC and TIMER
implementations of RTIC's `Monotonic` trait.

```toml
[dependencies]
nrf9160-hal = { version = "0.18", features = ["rtic-monotonic"] }
```

## RTC migration

The RTC API drops typestate in 0.12.0. Remove RTC state parameters from
driver types when migrating code from earlier releases.

## PPI groups and timers

In 0.12.0, PPI gains task endpoints for channel groups as well as endpoints
for timers, enabling hardware-triggered group control and timer operations.
