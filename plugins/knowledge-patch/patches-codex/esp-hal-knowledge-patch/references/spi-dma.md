# SPI transfers and DMA ownership

## SPI transfer APIs, line modes, and cancellation

### SPI transfers and pin assignment

HAL 0.23.0.

`Spi` implements `embedded-hal-async` and exposes `transfer_in_place_async`, while the old `read_byte` and `write_byte` helpers are removed. Assign the SIO1 line with `with_sio1` after the split from `with_miso`.

### SPI transfer and line modes

HAL 1.0.0.

With the slice return value removed from `Spi::transfer`, read incoming bytes from the supplied receive buffer. The master supports 3-wire SPI and exposes `with_sio*` builders for octal data lines.

### SPI cancellation and DMA interrupts

HAL 1.0.0.

Dropping a `Spi::transfer_in_place_async` future stops its transfer. `SpiDma<Async>` waits on the SPI interrupt for completion, so interrupt setups that previously relied on the DMA interrupt must account for the SPI interrupt.

### SPI transfer behavior

HAL 1.1.0.

The blocking and async `SpiBus::transfer` implementations no longer emit excess data. Calling `Spi::half_duplex_read` or `Spi::half_duplex_write` no longer aborts a previous write.

## SPI DMA lengths, buffer management, and completion

### SPI DMA transfer lengths

HAL 0.23.0.

Pass an explicit transfer length alongside the DMA buffer when starting a `SpiDma` transfer. The `DmaRxBuffer` and `DmaTxBuffer` traits drop their `length` method.

### Switching SPI DMA buffer management

HAL 0.23.0.

Use `SpiDmaBus::split` to switch from bus-managed DMA buffers to manual DMA buffer management.

### DMA buffer ownership and lengths

HAL 1.0.0.

Custom `DmaTxBuffer` and `DmaRxBuffer` implementations must declare a `Final` associated type, which is what `from_view` returns. `SpiDmaBus` leaves configured DMA buffer lengths in place across transfers.

### SPI DMA transfer resource cleanup

Source: esp-hal-core-changelog-current.

Starting in 1.1.1, dropping a SPI DMA transfer object also drops the bus and buffer it owns. Keep the transfer object through completion if you need to recover those resources.

### Unified SPI DMA driver

HAL 1.2.0 `unstable` API migrations; source batch: 2026-09-esp-rs-esp-hal-release-notes.

`SpiDma::with_buffers(rx_buf, tx_buf)` now returns `SpiDma`, which implements the blocking and async `SpiBus` traits directly. Replace the former buffer-owning `SpiDma` methods `read`, `write`, `transfer`, `half_duplex_read`, and `half_duplex_write` with `read_buffer`, `write_buffer`, `transfer_buffers`, `half_duplex_read_buffer`, and `half_duplex_write_buffer`, respectively. Remove `SpiDmaBus` and recover buffers through `SpiDmaTransfer::wait()` on transfers started by the buffer methods in place of `SpiDmaBus::split()`.

## DMA channel ownership, halves, and compatibility bounds

### DMA channel ownership

HAL 0.23.0.

Take DMA channel singletons from `Peripherals` and pass them to peripheral drivers by value or by mutable borrow. With the driver now managing the `Channel`, remove uses of `Dma`, `configure`, and `configure_for_async`.

### DMA halves and channel constraints

HAL 0.23.0.

Use `DmaChannel::split` to obtain halves on ESP32-C6, ESP32-H2, and ESP32-S3 after the removal of the `rx` and `tx` fields, and use `PeripheralDmaChannel` aliases or `DmaChannelFor` bounds to express peripheral compatibility. On GDMA devices, priority can be set with `set_priority` on the channel or its RX or TX half.

### DMA driver migrations

HAL 1.0.0.

Use the ownership-based DMA APIs for SPI slave, DMA memcpy, and PARL_IO transfers, and remove calls to the old `DmaChannel::set_priority`. DMA memcpy is now supported on ESP32-S2.

### Driver-specific DMA channel bounds

HAL 1.2.0 `unstable` API migrations; source batch: 2026-09-esp-rs-esp-hal-release-notes.

Replace `DmaEligible`, `DmaChannelFor`, `RxChannelFor`, `TxChannelFor`, and the `PeripheralDmaChannel`, `PeripheralRxChannel`, and `PeripheralTxChannel` aliases with the channel traits exposed by the driver, such as `SpiDmaChannel` or `I2sDmaChannel`.

## DMA buffer burst configuration

HAL 0.23.0.

Set burst behavior with the device-specific `BurstConfig` and `set_burst_config` on `DmaRxBuf`, `DmaTxBuf`, or `DmaRxTxBuf`. `DmaTxBuf` drops `new_with_block_size`, `compute_chunk_size`, and `compute_descriptor_count`.

## Memory-to-memory DMA channels and empty buffers

### DMA memory-to-memory numbering and empty buffers

HAL 1.1.0.

Update references to the `MEM2MEM` singletons, which are now numbered 0 through 8, and to the renamed `DmaPeripheral::Mem2mem0` through `Mem2mem8` variants. DMA buffer constructors now accept empty slices.

### Memory-to-memory DMA channels

HAL 1.2.0 `unstable` API migrations; source batch: 2026-09-esp-rs-esp-hal-release-notes.

`Mem2Mem::new` requires a `Mem2MemCapableChannel`. On ESP32-C5, ESP32-C6, ESP32-C61, and ESP32-H2, remove the `MEM2MEMn` singleton argument and use a memory-to-memory-capable channel, for example `Mem2Mem::new(peripherals.DMA_CH0)`. On ESP32-C3 and ESP32-S3, keep passing a DMA peripheral such as `SPI2` as the second argument.

## Erased DMA channel names

HAL 1.2.0 `unstable` API migrations; source batch: 2026-09-esp-rs-esp-hal-release-notes.

Use `AhbGdmaChannel`, `AhbGdmaRxChannel`, and `AhbGdmaTxChannel` in place of the corresponding `AnyGdma` types. Drop the `Any` prefix from the erased I2S and SPI DMA channel, RX, and TX type names. Replace `DmaChannelConvert::degrade()` with `channel.into()` or the target type's `From` conversion.
