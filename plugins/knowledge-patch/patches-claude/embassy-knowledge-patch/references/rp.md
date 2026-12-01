# RP peripheral drivers, PIO, and multicore operation

Version numbers below refer to `embassy-rp` unless another crate or dependency is named explicitly.

## DMA construction and PIO transfer integration

### DMA channel and transfer construction

Version 0.10.0 adds the DMA `Channel` driver and a byte-swap option. Use the driver API to start transfers. `Channel::regs` is private, and code outside the DMA module can no longer construct a `Transfer` directly.

### DMA discard and zero-fill operation names

In 0.10.0, replace DMA `read_repeated` with `read_discard` and `write_repeated` with `write_zeros`. For PIO DMA, replace `dma_push_repeated` with `dma_push_zeros` and `dma_pull_repeated` with `dma_pull_discard`.

### PIO FIFO addresses and DMA requests

In 0.10.0, PIO state machines expose `rx_fifo_ptr()` and `tx_fifo_ptr()` for FIFO addresses and `rx_treq()` and `tx_treq()` for the corresponding DMA request selectors. PIO DMA byte swapping is available from 0.4.0.

## PIO programs and state machines

### PIO instruction, threshold, and batch APIs

Version 0.4.0 re-exports `pio-rs` and moves instruction methods onto the state machine. It adds `get_addr`, `get_tx_threshold`, `set_tx_threshold`, `get_rx_threshold`, `set_rx_threshold`, and `set_thresholds`. The `PioBatch` interface changes in 0.10.0.

### PIO clock generation

Version 0.10.0 adds a PIO clock generator.

### PIO SPI and clockless SPI output

Version 0.9.0 adds a PIO SPI driver and supports transmit-only SPI without an SCK pin.

### PIO I2S audio

The PIO I2S program supports configurable bit depth from 0.5.0 and adds input support in 0.9.0. Version 0.10.0 adds explicit I2S start and stop operations.

### PIO 1-Wire parasite power

Version 0.9.0 adds a strong pull-up option for parasite-powered devices on the PIO 1-Wire bus.

### PIO WS2812 color formats

Version 0.5.0 supports LEDs with four color channels. Version 0.9.0 adds configurable color order to the PIO WS2812 driver.

## Peripheral ownership, pins, and I/O

### Peripheral handles

In `embassy-rp` 0.5.0, migrate `PeripheralRef` handles to `Peri` and update bounds that used the removed `Peripheral` trait.

### UART constructor and driver types

Pass pins before the interrupt binding for `BufferedUart` from 0.4.0 and for `Uart` from 0.5.0. In 0.5.0, remove the `T: Instance` parameter from `Uart` and `BufferedUart` types while still passing the hardware instance to the constructor.

### I2C internal pull-ups and address validation

Version 0.7.1 adds options to enable internal I2C pull-ups. Since 0.3.1, the driver accepts 7-bit addresses that were previously rejected because they overlap with the reserved range for 10-bit addressing.

### PWM pin state on drop

In 0.5.0, the PWM driver enables its pins' pull-down resistors on drop. On RP235x it also enables the pins' input mode while the driver is active and disables that mode on drop.

### GPIO and PIO signal inversion

Version 0.5.0 adds GPIO input and output inversion. In 0.10.0, GPIO and PIO can also invert the output-enable signal.

### Flash boot RAM constant

In 0.5.0, use `flash::BOOTRAM_BASE` in place of `flash::BOOTROM_BASE`.

### TRNG trait compatibility

Version 0.5.0 implements `rand_core::CryptoRng` for `Trng` and adds support for `rand_core` 0.9.

## Watchdog, clocks, and alarms

### Watchdog refresh and shutdown

In `embassy-rp` 0.10.0, pass a duration each time you refresh the watchdog. Use `watchdog.stop()` to stop it. Version 0.4.0 exposes the watchdog reset reason.

```rust
watchdog.feed(timeout);
```

### Clock configuration and external clock pins

Version 0.5.0 adds overclocking support for RP2040 and RP235x. Version 0.10.0 raises the maximum VCO frequency to 1600 MHz, allows LPOSC as a `gpout` clock source, and completes the RP235x `Gpin` and `GpoutPin` implementations.

### RP2350 always-on timer

Version 0.10.0 adds an AON timer driver for RP2350 with configurable clock sources and alarm wake modes.

### RTC alarm status and waiting

In 0.9.0, the RTC gains `alarm_scheduled()` to check for a scheduled alarm and `wait_for_alarm()` to wait for it.

## Multicore execution, stack guards, and reset

### Multicore executors and core identity

Version 0.5.0 adds `multicore::current_core` to identify the calling core and `spinlock_mutex` for synchronization. Version 0.10.0 adds custom multicore-ready executors.

### Multicore atomics and reset

On RP235x, 0.3.1 makes atomics work across cores and resets core 1 when core 0 resets. Version 0.9.0 replaces `atomic-polyfill` with critical sections.

### RP235x stack guard

On Arm RP235x targets, 0.9.0 moves the stack guard to `MSPLIM`, freeing the MPU region previously used by the guard.

### RP235x USB boot reset

Version 0.9.0 adds `reset_to_usb_boot` on RP235x so firmware can reboot into the USB bootloader.
