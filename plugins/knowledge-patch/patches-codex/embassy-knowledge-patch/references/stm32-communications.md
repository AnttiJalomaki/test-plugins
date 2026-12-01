# STM32 serial buses, audio, CAN, Ethernet, and USB

HAL release numbers below refer to `embassy-stm32`.

## I2C and UART

### I2C slave operation and byte counts

Version 0.5.0 adds slave operation on I2C v1 and `blocking_listen` for the blocking I2C driver. In 0.6.0, the v2 slave and v1 async slave methods `respond_to_write` and `respond_to_read` return actual transfer counts, which can be shorter than the supplied buffer.

### I2C v2 transaction merging

Version 0.5.0 provides contract-compliant merging of adjacent operations of the same direction in `transaction()` and `blocking_transaction()`. Version 0.6.0 resets the v2 peripheral after bus errors and arbitration loss in async DMA, blocking slave, and blocking master operation.

### Buffered UART read completion

In 0.5.0, `eager_reads` controls whether a buffered reader completes as soon as data arrives or waits for more. `BufferedUartRx` returns the available bytes up to the capacity of the caller's buffer.

### USART constructor and line configuration

In 0.3.0, pass pins before interrupt bindings to `BufferedUart` constructors. Version 0.2.0 supports configurable half-duplex I/O and readback across USART versions, and 0.5.0 adds the RS485 `de_assertion_time` and `de_deassertion_time` settings.

## SPI and audio

### SPI clockless transmit and DMA receive

Since 0.2.0, the clockless transmit-only API is limited to SPI v1. The SPI v3 receive-only DMA path requires a TX DMA stream.

### SPI slave, bidirectional, and NSS options

Version 0.5.0 adds SPI slave and bidirectional modes. Its SPI `Config` exposes `nss_output_disable` to control hardware NSS output.

### I2S startup and DMA recovery

In 0.6.0, call `start()` to enable I2S after construction and synchronize the first slave frame. DMA overrun recovery preserves frame alignment.

### I2S data pins and operation without MCK

In 0.6.0, I2S data pin bounds use `I2sSdPin`. Use `new_rxonly_nomck` or `new_full_duplex_nomck` when the connection has no MCK signal, and select the I2S driver on STM32G4 targets other than G414.

### SAI startup and frame settings

Prime SAI with an initial write before starting it on 0.2.0 and later. From 0.4.0, `NODIV` and `MCKDIV` can be set independently, and 0.5.0 accepts `frame_length` of 256.

## CAN, Ethernet, and USB

### CAN bus-off recovery and error variants

Version 0.5.0 lets FDCAN applications control automatic recovery from bus-off. In 0.6.0, update bus-error matches for the removal of `BusOFF`, `BusPassive`, and `BusWarning`.

### Standalone Ethernet station management

From 0.5.0, Ethernet and station management can be used independently. Version 0.6.0 exposes `smi::Instance` for code that abstracts over station management instances.

### USB OTG options and target support

Since 0.2.0, the Synopsys OTG driver lives in a separate crate and supports a configurable endpoint limit and full-speed ULPI. Version 0.3.0 adds USB OTG HS on STM32WBA, and 0.5.0 adds USB clock recovery synchronization on STM32C071.
