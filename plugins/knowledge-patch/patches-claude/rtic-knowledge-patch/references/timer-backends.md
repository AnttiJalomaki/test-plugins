# Timer backends

## Configurable tick rates

`rtic-monotonics` 2.0.0 ports its timers to the new `rtic-time` API and
lets you choose the tick rate for most timers. For the trait split, see
[Time APIs](time-api.md#monotonic-api-and-timer-backends).

## SysTick external clock

Starting in `rtic-monotonics` 2.2.0, you can configure the Cortex-M SysTick
monotonic to use its external clock source.

## nRF91 TrustZone features

In `rtic-monotonics` 2.2.0, choose the `-s` feature for a secure build or
`-ns` for a non-secure build. The feature pairs are:

| Device | Secure | Non-secure |
| --- | --- | --- |
| nRF9160 | `nrf9160-s` | `nrf9160-ns` |
| nRF9151 | `nrf9151-s` | `nrf9151-ns` |
| nRF9161 | `nrf9161-s` | `nrf9161-ns` |

Replace the deprecated `nrf9160` alias with `nrf9160-ns` to keep the
non-secure configuration.

```toml
[dependencies]
rtic-monotonics = { version = "2.2", features = ["nrf9151-ns"] }
```

## nRF RTC and TIMER support

`rtic-monotonics` 1.0.1 adds RTC and TIMER monotonics for nRF52, nRF5340,
and nRF9160. Version 2.2.0 adds both timer options for nRF9151 and nRF9161
using `nrf9120-pac`.

## Silicon Labs hardware timers

`rtic-monotonics` 2.2.0 adds RTCC and LETIMER monotonics for Silicon Labs
EFR32 and EFM32 chips.

## ESP32 SYSTIMER support

Use the SYSTIMER monotonic on ESP32-C3 starting in `rtic-monotonics`
2.0.2 and on ESP32-C6 starting in 2.1.0. Version 2.1.0 updates the
ESP32-C3 PAC dependency to `esp32c3` 0.28.0.

## RP2040 and RP235x PAC support

`rtic-monotonics` 2.0.0 supports the RP2040 PAC 0.6. For RP235x, use
`rtic-monotonics` 2.0.3 or later and match peripheral types to
`rp235x-pac` 0.2.0 when using `rtic-monotonics` 2.2.0.

## i.MX RT support

`rtic-monotonics` 1.3.0 adds i.MX RT support.

## STM32 timer selection and prescaler range

`rtic-monotonics` 1.2.0 adds STM32 support, and 2.0.2 makes timers with
only two compare channels usable. Version 2.2.0 adds chip feature flags
and derives the STM32 timer counter width from the selected PAC register
definition.

In `rtic-monotonics` 2.2.0, a prescaler value outside the hardware range
causes a panic. Choose a tick rate that keeps the resulting prescaler
within range for the timer's input clock.

## Public monotonic types

Starting in `rtic-monotonics` 2.0.1, the timer macros generate public
types. Code outside the module that defines a monotonic can name the
generated type through that module.

## SysTick instant width in v1

Starting in `rtic-monotonics` 1.1.0, enable the `systick-64bit` Cargo
feature to get `TimerInstantU64` from SysTick. The default type is
`TimerInstantU32`.

## SysTick and RP2040 interrupt tokens in v1

`rtic-monotonics` 1.0.1 adds interrupt tokens for the SysTick and RP2040
monotonics to ensure an interrupt handler exists.
