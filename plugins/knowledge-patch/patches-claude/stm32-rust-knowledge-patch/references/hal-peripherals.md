# HAL Peripheral APIs

## SPI

### F1 master and slave types

In `0.11.0-f1-hal`, use `Spi` for master mode and `SpiSlave` for slave mode.
These types replace the `OP` generic that distinguished the roles.

### F1 optional SPI pins

In `0.11.0-f1-hal`, SPI takes `Option<PIN>` for each of SCK, MISO, and MOSI.
Use `Some(pin)` for a connected signal and a peripheral-specific helper
such as `SPIx::NoSck` for an unused signal.

### F1 frame typing and embedded-hal support

In `0.11.0-f1-hal`, SPI exposes `spi::FrameSize` for frame typing. The HAL
introduces initial `embedded-hal` 1.0 support, including SPI trait
implementations.

## I2C

### F1 implementation and reset methods

In `0.11.0-f1-hal`, the F1 HAL adopts the F4 HAL's I2C implementation.
Both `I2c` and the blocking I2C interface expose reset methods.

### F4 DMA-backed I2C masters

In `0.23.0-f4-hal`, `I2cMasterDma` implements `embedded_hal::i2c::I2c`.
It can be passed to drivers requiring the blocking `embedded-hal` I2C trait.

### F4 FMPI2C timing

In `0.23.0-f4-hal`, FMPI2C timing setup accounts for the APB clock when
setting the bus rate.

## ADC

### F1 construction

In `0.11.0-f1-hal`, `Adc::new` replaces peripheral-specific `Adc::adcX`
constructors. The HAL also adds the `AdcExt` trait.

### F1 internal sensor control

In `0.11.0-f1-hal`, ADC methods let callers control the internal temperature
sensor and voltage reference. Explicit control can reduce the time spent
reading these channels.

### F1 conversion interrupts

In `0.11.0-f1-hal`, ADC methods can enable and disable end-of-conversion
(EOC) interrupts.

### F4 ADC2 and ADC3 calibration

In `0.23.0-f4-hal`, ADC2 and ADC3 satisfy the `Calibrate` trait bound with
no-op implementations.

## Timers, PWM, and QEI

### F1 QEI imports

In `0.11.0-f1-hal`, the `qei` module moves under `pwm_input`. QEI also gets
a `Direction` re-export.

### F1 buffered PWM period changes

In `0.11.0-f1-hal`, the PWM timer preloads its auto-reload value. A period
change takes effect at a timer update event.

### F4 input capture

In `0.23.0-f4-hal`, the HAL supports timer input capture for recording timer
counts at input edges.

## RTC

### F1 restoration of a running RTC

In `0.11.0-f1-hal`, use `Rtc::restore_or_new` to initialize the RTC while
preserving an RTC that is already running.

### F1 clock frequency selection

In `0.11.0-f1-hal`, `Rtc::select_frequency` selects the correct frequency
for LSI and HSE clock sources.

## Serial and DAC

### F1 UART4 and UART5

In `0.11.0-f1-hal`, `Serial` supports UART4 and UART5 on devices that provide
them.

### F1 DAC

In `0.11.0-f1-hal`, the F1 HAL supports DAC on devices that provide it.
