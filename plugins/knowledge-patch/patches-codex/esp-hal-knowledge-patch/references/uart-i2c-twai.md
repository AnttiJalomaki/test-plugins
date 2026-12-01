# UART, I2C, and TWAI

## UART reads, writes, and error handling

### UART receive behavior

HAL 0.23.0.

`Uart::read_bytes` and `UartRx::read_bytes` now wait for the full destination buffer, so migrate old FIFO-draining callers to `read_buffered_bytes`. Use `Uart::check_for_rx_errors` or `UartRx::check_for_errors` to check receive errors.

### Blocking UART and errors

HAL 1.0.0.

Use blocking `read` and `write` in place of `read_bytes` and `write_bytes` and use the returned byte count now that the HAL has removed the `embedded-hal-nb` implementations. `flush` is blocking and fallible, reads and writes have separate `RxError` and `TxError` types, and the `embedded-io` implementation uses `IoError` and supports version 0.7.

### UART async, readiness, and split halves

HAL 1.0.0.

`read_async` and `write_async` are cancellation-safe, and `read_exact_async`, `split`, and the split-half types require `unstable`. Use `read_ready` or `embedded_io::ReadReady` on `Uart` and `UartRx`, `write_ready` or `embedded_io::WriteReady` on `Uart` and `UartTx`, and `UartInterrupt::RxTimeout` for receive-timeout interrupts.

### UART readiness and LP UART configuration

HAL 1.1.0.

`read_ready` and `write_ready` are now stable and take `&self`. Configure LP UART with its own configuration type.

### UART receive threshold and async reads

Source: esp-hal-core-changelog-current.

Starting in 1.1.1, configure the RX FIFO full threshold with a nonzero value. A successful `read_async` into a nonempty buffer returns at least one byte.

## UART configuration and FIFO behavior

HAL 1.0.0.

Configure RX and TX separately for settings such as the TX FIFO empty threshold, baud-rate tolerance, and hardware or software flow control. The default `tx_idle_num` is zero so bytes start transmitting immediately, and detecting RX overflow now clears the RX FIFO.

## UART DMA through UHCI

HAL 1.0.0.

Use `uart::Uhci` to attach DMA to UART and configure it even after splitting. ESP32-C3 and ESP32-S3 remove the `UHCI1` singleton.

## UART software breaks

HAL 1.1.0.

Use blocking `send_break` to send a break and `wait_for_break` or `wait_for_break_with_timeout` to detect one. Use `RxBreakDetected` for interrupt-driven detection or `wait_for_break_async` in async code.

## I2C timeout configuration and errors

### I2C timeout and errors

HAL 0.23.0.

Specify I2C timeouts with the dedicated timeout enum. Handle errors for operations that previously could panic and update matches for renamed `i2c::master::Error` variants.

### I2C timeout configuration

HAL 1.0.0.

The hardware and software timeout settings in `i2c::master::Config` require `unstable` and default to their maximum values. ESP32-S2 supports `BusTimeout::Disabled`, and `Config::with_software_timeout` sets the software timeout that handles a stuck-low SCL.

## I2C async calls and recovery

HAL 1.0.0.

Async-mode I2C drivers expose both the blocking methods and their `_async` counterparts. Dropping an async operation cancels it, the driver clears the bus after errors when necessary, and invalid seven-bit addresses are rejected.

## TWAI async transmit completion

HAL 1.0.0.

The async TWAI transmit future completes after successful transmission. Dropping the future can abort the transmission.
