# I2S, PARL_IO, LCD, and camera drivers

## I2S formats, TDM, PDM, and loopback

### I2S formats and construction

_esp-hal 1.0.0._

Configure TDM with `i2s::master::Config` after the removal of `Standard`, and provide DMA descriptors later in driver construction. ESP32 can output the main I2S clock, and ESP32-S2 adds 8-bit and 24-bit `DataFormat` widths.

### I2S TDM configuration

_esp-hal 1.2.0, `unstable` API; 2026-09-esp-rs-esp-hal-release-notes._

`I2s::new` takes `TdmConfig`. Move the `with_sample_rate`, `with_channels`, and `with_data_format` calls from the former public `Config` to that builder.

```rust
let i2s = I2s::new(
    peripherals.I2S0,
    dma,
    TdmConfig::new_tdm_philips()
        .with_sample_rate(Rate::from_hz(16_000))
        .with_data_format(DataFormat::Data16Channel16),
)?;
```

### I2S PDM mode

_esp-hal 1.2.0, `unstable` API; 2026-09-esp-rs-esp-hal-release-notes._

PDM is simplex and available on I2S0 only. Pass `PdmConfig::tx_only(...)` or `PdmConfig::rx_only(...)` to `I2s::new_pdm`, then route `with_clk` and `with_dout` or `with_din`. Use `with_din_line` for input line selection on chips that support multiple lines. Handle validation failures through `ConfigError::Pdm`, which wraps errors such as `PdmError::InvalidLine`.

### I2S loopback

_esp-hal 1.1.0._

The I2S driver supports loopback for routing transmitted data back to reception.

## I2S DMA buffer and transfer lifecycle

### I2S DMA buffer and transfer ownership

_esp-hal 1.2.0, `unstable` API; 2026-09-esp-rs-esp-hal-release-notes._

Call `.build()` on the RX or TX channel builder without passing descriptors. Allocate one-shot buffers with `dma_rx_buffer!` or `dma_tx_buffer!`, and streaming buffers with `dma_rx_stream_buffer!` or `dma_tx_stream_buffer!`. For async transfers, call `I2s::into_async()` before building the channels.

Start transfers with `read(buffer)` or `write(buffer)` in place of the old DMA methods. Each call consumes the channel and buffer and returns both in `Err((error, channel, buffer))` if starting fails. For a one-shot transfer, `wait()` or `wait_async().await` returns the completion result together with the recovered channel and buffer.

```rust
let transfer = i2s_rx.read(buffer)?;
let (result, i2s_rx, buffer) = transfer.wait();
```

### I2S DMA streaming handles

_esp-hal 1.2.0, `unstable` API; 2026-09-esp-rs-esp-hal-release-notes._

Use `I2sRxDmaTransfer` and `I2sTxDmaTransfer` in place of the old generic circular and I2S-specific async handles. The new handles dereference to the buffer view for `available_bytes()`, `pop()`, `push()`, and `push_with()`. In async streams use `wait_for_available_async().await` in place of `wait_for_data().await` and use the byte count directly from `available_bytes()`.

## Parallel I/O and display or camera configuration

### PARL_IO driver consolidation

_esp-hal 1.0.0._

Use `ParlIo` and its configuration struct in place of `ParlIoFullDuplex`, `ParlIoTxOnly`, and `ParlIoRxOnly`. The `TxPins`, `RxPins`, and `ConfigurePins` traits are public and the old `FullDuplex` trait is gone.

### LCD and camera configuration

_esp-hal 0.23.0._

Use each driver's `Config` for I8080, DPI, and camera settings and use `apply_config` for reconfiguration, including changes formerly made through the camera's `set_*` methods. `Dpi` and `DpiTransfer` now carry a mode parameter determined by the `Lcd` used to construct the driver.

### Camera pin configuration

_esp-hal 1.0.0._

Assign every LCD_CAM camera pin with the corresponding `with_*` method when constructing the driver.
