# nRF peripheral driver migration

HAL release numbers below refer to `embassy-nrf`.

## Ownership, driver types, and register access

### Peripheral ownership and driver modes

In `embassy-nrf` 0.4.1, the `Peripheral` trait is removed and `PeripheralRef` becomes `Peri`. A concrete peripheral handle type is written as `Peri<'_, peripherals::UARTE0>`, and drivers with separate blocking and async modes use a `Blocking` or `Async` type parameter.

### Driver instance type parameters

In 0.8.0, drivers drop the `T: Instance` type parameter. Keep passing the hardware instance to the constructor and remove the instance type from driver fields and function signatures.

### PAC names and register layouts

The switch to chiptool-based `nrf-pac` in 0.3.0 changes peripheral and interrupt names. In 0.9.0 the PAC changes the nRF52, nRF53, and nRF91 register layouts to more closely match nRF54, so review direct register accesses when upgrading.

### Random-number and I/O trait compatibility

Version 0.4.1 adds `rand` 0.9 support, version 0.10.0 moves to `embedded-io` 0.7, and version 0.11.0 adds `rand_core` 0.10 support. Use the corresponding trait versions in code that integrates with the HAL.

## UART and serial buses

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
