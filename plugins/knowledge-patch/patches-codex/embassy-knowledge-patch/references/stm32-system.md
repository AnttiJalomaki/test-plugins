# STM32 initialization, clocks, interrupts, and low power

HAL release numbers below refer to `embassy-stm32`.

## Driver types and interrupt bindings

### STM32 driver type parameters

Version 0.2.0 removes pin parameters from GPIO types, DMA channel parameters from UART and I2C, and peripheral instance parameters from UART and CAN. I2C types use mode parameters, so update stored driver types and function signatures when migrating.

```rust
use embassy_stm32::{gpio::Output, i2c::I2c, mode::{Async, Blocking}};

type OutputPin<'d> = Output<'d>;
type BlockingBus<'d> = I2c<'d, Blocking>;
type AsyncBus<'d> = I2c<'d, Async>;
```

### EXTI pin types and interrupt bindings

In 0.5.0, `ExtiInput` requires a concrete pin and an interrupt binding. Migrate constructors that take `AnyPin` or the removed EXTI `AnyChannel`.

### Conditional interrupt bindings

Since 0.2.0, `bind_interrupts!` accepts conditional compilation attributes, allowing the bindings to follow the same Cargo features as their drivers.

```rust
embassy_stm32::bind_interrupts!(struct Irqs {
    #[cfg(feature = "uart")]
    USART1 => embassy_stm32::usart::InterruptHandler<embassy_stm32::peripherals::USART1>;
});
```

## RCC and startup configuration

### Explicit RCC settings

Since 0.2.0, specify bus dividers and clock source selections directly in the RCC configuration. Set peripheral kernel clock sources through `config.rcc.mux`, and use the public RCC API when you need to enable or disable a peripheral clock directly.

### RCC checks for overclocking

The 0.2.0 `unchecked-overclocking` Cargo feature disables RCC assertions, allowing configurations outside the validated clock limits.

### Master clock output

In 0.5.0, `Mco::new` takes a `McoConfig`, which also configures the MCO pin's drive strength.

### STM32U5 MSI calibration

Version 0.3.0 adds automatic calibration for STM32U5 MSI frequencies.

### STM32N6 clock and display support

STM32N657X0 support arrives in 0.5.0. In 0.6.0, STM32N6 exposes PLL3 and PLL4, configuration of all intermediate clock channels and the clock mux, frequency calculations for IC1 and IC2, and the LTDC display driver.

### STM32H7RS clock and flash controls

Version 0.6.0 exposes the PLL2 S and T outputs and SYSCFG configuration of internal flash on STM32H7RS.

### RNG clock requirement

Starting in 0.6.0, RNG initialization panics if the RNG clock is unset. Configure its clock source before constructing the driver.

### GPIO startup state

Version 0.6.0 makes `gpio-init-analog` opt-in. Enable the dependency feature when startup should put GPIO into analog mode.

```sh
cargo build --features embassy-stm32/gpio-init-analog
```

### STM32F1 pin remapping

Version 0.4.0 supports AFIO peripheral pin remapping on STM32F1. Version 0.6.0 adds a configuration option for remapping the JTAG pins.

## Low power, RTC, and dual-core initialization

### Low-power entry and RTC initialization

In 0.5.0, the HAL initializes the RTC in `init` when the low-power feature is enabled, replacing the `stop_with` RTC setup. Low-power applications can use `#[embassy_executor::main]` in this release.

### Low-power targets

Version 0.5.0 adds STOP support on STM32WB, low-power RTC support on STM32WLEx, and low-power support on STM32WL5x. Version 0.6.0 adds STM32WBA STOP, an LPTIM time driver for STM32WLEx, and dual-core support on STM32WL5x.

### RTC limitations on STM32L412 and STM32L422

Version 0.5.0 removes binary timer mode and underflow interrupts from the RTC capabilities exposed on STM32L412 and STM32L422.

### Dual-core RCC initialization

For dual-core targets supported since 0.2.0, initialize RCC on the first core and pass its clock state through shared memory to the second core.

### Automatic time-driver timer selection

Since 0.2.0, `time-driver-any` prefers timers with fewer features, preserving more capable timers for other drivers. STM32L0 can use TIM21 and TIM22 for the time driver.

## Cryptographic accelerators and displays

### STM32WBA cryptographic accelerators

Version 0.6.0 adds AES, SAES, and PKA drivers on STM32WBA. AES gains GMAC and CCM, and PKA supports ECDSA signing and verification, ECDH, Montgomery operations, arithmetic, and RSA.

### Display commands and LCD

Version 0.5.0 introduces an LCD peripheral driver and allows DSI `write_cmd` calls with zero parameters.
