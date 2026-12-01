# Nordic peripheral drivers and chip support

Version numbers below refer to `embassy-nrf` unless another crate or dependency is named explicitly.

## Peripheral ownership, PAC access, and traits

### Peripheral ownership and driver modes

In `embassy-nrf` 0.4.1, the `Peripheral` trait is removed and `PeripheralRef` becomes `Peri`. A concrete peripheral handle type is written as `Peri<'_, peripherals::UARTE0>`, and drivers with separate blocking and async modes use a `Blocking` or `Async` type parameter.

### Driver instance type parameters

In 0.8.0, drivers drop the `T: Instance` type parameter. Keep passing the hardware instance to the constructor and remove the instance type from driver fields and function signatures.

### PAC names and register layouts

The switch to chiptool-based `nrf-pac` in 0.3.0 changes peripheral and interrupt names. In 0.9.0 the PAC changes the nRF52, nRF53, and nRF91 register layouts to more closely match nRF54, so review direct register accesses when upgrading.

### Random-number and I/O trait compatibility

Version 0.4.1 adds `rand` 0.9 support, version 0.10.0 moves to `embedded-io` 0.7, and version 0.11.0 adds `rand_core` 0.10 support. Use the corresponding trait versions in code that integrates with the HAL.

## UART, I2C, and SPI

### UARTE constructor order

Starting in 0.3.1, pass the pins before the interrupt binding when constructing `Uarte` or `BufferedUarte`.

### Buffered UARTE I/O

Version 0.2.0 adds receive-only and transmit-only buffered UART operation. Version 0.3.0 adds `BufferedUarte::try_write` and `embedded-io-async` implementations for buffered UARTE.

### Buffered UARTE readiness and overrun

In 0.9.0, a buffered UARTE overrun no longer panics. When `BufferedUarte::read_ready()` returns true, a following read can proceed without blocking.

### TWIM transactions and errors

Version 0.3.0 adds transactions and removes support for consecutive `Read` operations. Version 0.3.1 makes the async wait return transfer errors that previously left it pending, and 0.10.0 initializes both SCL and SDA high.

### SPIM configuration and SPIS events

Version 0.2.0 adds configurable SPIM bit order, `OutputDrive` configuration for SPI pins, and chunked SPIM EasyDMA transfers. Version 0.9.0 exposes SPIS events for peripheral interconnect routing.

## GPIO, PWM, timers, and persistence

### GPIOTE input access and waits

In 0.9.0, `gpiote::InputChannel` exposes its input pin and adds `wait_for_high()` and `wait_for_low()`. Its `wait()` now takes `&mut self` and starts observing events when called, before its future is polled.

### Simple PWM configuration and duty updates

In 0.9.0, `SimplePwm` accepts PWM configuration at construction and supports configurable pin idle states. It also supports inverted duty-cycle polarity and setting all channels' duty cycles in one operation.

### PWM pin state on drop

Starting in 0.11.0, dropping the PWM driver places its pins in high impedance. Account for the resulting pin state if a connected load needs a defined signal after shutdown.

### Driver persistence and timer access

In 0.8.0, the timer driver gains cleanup on drop. Use `persist()` on GPIO, GPIOTE, timer, or PPI drivers when their configuration needs to survive the handle.

### Timer registers and capture/compare events

Version 0.8.0 exposes the timer's `regs` accessor and adds `clear_events` on its capture/compare channels.

### Generic timer queue feature

Starting with `embassy-nrf` 0.3.0, select `generic-queue` on `embassy-time-queue-utils`.

### Basic RTC driver

Version 0.8.0 adds an RTC driver for applications that need direct access to the RTC peripheral.

## Radio and NFC

### Radio support and IEEE 802.15.4 integration

Version 0.4.1 removes the low-level BLE radio API. Version 0.8.0 adds an `embassy-net-driver-channel` implementation for IEEE 802.15.4.

### NFC tag emulation and GPIO pins

Version 0.3.0 adds an NFC tag emulator driver. From 0.11.0, the `nfc-pins-as-gpio` feature also works on nRF54 targets.

## Chip initialization, clocks, and power

### nRF51, nRF9151, and EGU support

Version 0.2.0 adds nRF51 and nRF9151 targets and support for the event generation unit (EGU).

### nRF52 regulator and power controls

Version 0.2.0 adds a DC/DC voltage setting for the nRF52840 REG0 regulator. Version 0.3.0 adds system-off and wake-on-field operations for nRF52840 and nRF9160.

### nRF5340 peripherals and clocks

Version 0.3.0 adds reset operations on nRF5340 and SPIM4 on its application core. Version 0.4.1 adds watchdog and temperature drivers and expands the clock configuration.

### nRF54L chip and peripheral coverage

Initial nRF54L15 support in 0.3.0 covers GPIO and timers. Version 0.9.0 adds UART, GPIOTE, TWIM, TWIS, SPIM, SPIS, DPPI, PWM, SAADC, and CRACEN support for the nRF54L family and adds nRF54L10, nRF54L05, and nRF54LM20A targets.

### nRF54L initialization and clock speed

Version 0.8.0 disables glitch detection and enables DC/DC during nRF54L initialization. Version 0.9.0 adds nRF54L clock-speed configuration and applies factory trims from `FICR.TRIMCNF` during initialization on nRF53 and nRF54L.

### UICR writes

Version 0.9.0 exposes UICR write functions. On nRF53, the HAL no longer writes UICR during non-secure initialization.

## nRF54 timing, storage, analog, coprocessor, and USB

### nRF54L GRTC time driver

Version 0.9.0 introduces a basic GRTC time driver. On nRF54, 0.10.0 lets `now()` return before the system counter is enabled. Version 0.11.0 corrects system-counter initialization for the nRF54L/LM time driver and uses the last GRTC capture/compare channel.

### nRF54 buffered RRAM

Version 0.9.0 adds buffered RRAM access on nRF54.

### nRF54 SAADC oversampling

In 0.10.0, the nRF54 SAADC driver enables burst mode when oversampling is configured.

### nRF54 SQSPI

Version 0.11.0 adds support for the nRF54 SQSPI peripheral.

### nRF54 VPR coprocessor

Version 0.11.0 supports loading and running programs on the nRF54 VPR coprocessor and issuing individual opcodes.

### nRF54LM20A USB

Version 0.11.0 adds USB on nRF54LM20A through `embassy-usb-synopsys-otg`.

## Random-number generation

### CryptoCell RNG

Version 0.10.0 adds a CryptoCell RNG driver for nRF52840, nRF5340, nRF9120, and nRF9160.
