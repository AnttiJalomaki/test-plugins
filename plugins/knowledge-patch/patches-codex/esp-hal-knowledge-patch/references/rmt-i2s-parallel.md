# RMT, I2S, parallel interfaces, and PWM

## RMT channel configuration and pin lifetime

### RMT channel types and configuration

HAL 1.0.0.

RMT channels and creators carry lifetimes and can be reborrowed, channel numbers are dynamic, and `TxChannelCreator` and `RxChannelCreator` use the `DriverMode` parameter in place of separate async creator traits. Call `configure_tx` or `configure_rx` in place of `configure`, and use `gpio::Level` for the level-valued fields of `TxChannelConfig` and `RxChannelConfig`.

### RMT channel configuration

HAL 1.1.0.

Pass a reference to the configuration to `configure_tx` or `configure_rx`, then attach the pin with `Channel::with_pin`. Call `Channel::apply_config` to reconfigure an existing channel and handle configuration failures through `rmt::ConfigError`.

```rust
let tx = creator.configure_tx(&tx_config).unwrap().with_pin(pin);
```

### RMT transmit pin cleanup

HAL 1.1.0.

Dropping a TX channel disconnects its output pin from the peripheral.

## RMT pulse representation and transaction types

### RMT pulse representation

HAL 1.0.0.

`PulseCode` is now a `u32`-backed type with const constructors and a `MAX_LEN` limit. TX accepts types convertible into `PulseCode`, and RX accepts types constructible from `PulseCode`.

### RMT pulse and transaction types

HAL 1.1.0.

Use `PulseCode` directly for both transmit and receive buffers, converting custom types before transmission or after reception. The single-shot handle is now `TxTransaction`.

### RMT pulse length on both phases

Source: esp-hal-core-changelog-current.

Starting in 1.1.1, each of a `PulseCode`'s two phases can use a length equal to `PulseCode::MAX_LEN`, including when both phases use that length.

## RMT transaction lifetime, errors, and recovery

### RMT transaction lifetime

HAL 1.0.0.

Use `poll` to check a blocking transaction for completion without waiting. Keep transaction handles or futures alive while operating on them because they implement `Drop` and are marked `#[must_use]`.

### RMT errors and channel recovery

HAL 1.1.0.

Some transmit errors now surface from `TxTransaction::wait()`, and continuous transmission can return `Error::EndMarkerMissing`. Blocking channel operations return the channel on failure, and requesting 0 Hz from `Rmt::new` returns `Error::UnreachableTargetFrequency`.

## RMT continuous transmission and buffering

### RMT continuous transmission

HAL 1.0.0.

Use the unified `transmit_continuously` with its `LoopStop` argument and keep finite counts within `rmt::MAX_TX_LOOPCOUNT`. `LoopCount::Finite` and `ContinuousTxTransaction::is_tx_loopcount_interrupt_set` are available on chips with hardware loop counting (all supported chips except ESP32).

### RMT buffering and received length

HAL 1.0.0.

RMT adds extended channel memory and hardware buffer wrapping for TX and RX in both driver modes, with `CHANNEL_RAM_SIZE` reporting channel memory capacity and `HAS_RX_WRAP` indicating receive wrapping support. Use the receive result as the number of codes read, and use `MAX_RX_IDLE_THRESHOLD` to bound the idle threshold.

## I2S TDM, PDM, and loopback

### I2S formats and construction

HAL 1.0.0.

Configure TDM with `i2s::master::Config` after the removal of `Standard`, and provide DMA descriptors later in driver construction. ESP32 can output the main I2S clock, and ESP32-S2 adds 8-bit and 24-bit `DataFormat` widths.

### I2S TDM configuration

HAL 1.2.0 `unstable` API migrations; source batch: 2026-09-esp-rs-esp-hal-release-notes.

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

HAL 1.2.0 `unstable` API migrations; source batch: 2026-09-esp-rs-esp-hal-release-notes.

PDM is simplex and available on I2S0 only. Pass `PdmConfig::tx_only(...)` or `PdmConfig::rx_only(...)` to `I2s::new_pdm`, then route `with_clk` and `with_dout` or `with_din`. Use `with_din_line` for input line selection on chips that support multiple lines. Handle validation failures through `ConfigError::Pdm`, which wraps errors such as `PdmError::InvalidLine`.

### I2S loopback

HAL 1.1.0.

The I2S driver supports loopback for routing transmitted data back to reception.

## I2S DMA buffer and transfer ownership

### I2S DMA buffer and transfer ownership

HAL 1.2.0 `unstable` API migrations; source batch: 2026-09-esp-rs-esp-hal-release-notes.

Call `.build()` on the RX or TX channel builder without passing descriptors. Allocate one-shot buffers with `dma_rx_buffer!` or `dma_tx_buffer!`, and streaming buffers with `dma_rx_stream_buffer!` or `dma_tx_stream_buffer!`. For async transfers, call `I2s::into_async()` before building the channels.

Start transfers with `read(buffer)` or `write(buffer)` in place of the old DMA methods. Each call consumes the channel and buffer and returns both in `Err((error, channel, buffer))` if starting fails. For a one-shot transfer, `wait()` or `wait_async().await` returns the completion result together with the recovered channel and buffer.

```rust
let transfer = i2s_rx.read(buffer)?;
let (result, i2s_rx, buffer) = transfer.wait();
```

### I2S DMA streaming handles

HAL 1.2.0 `unstable` API migrations; source batch: 2026-09-esp-rs-esp-hal-release-notes.

Use `I2sRxDmaTransfer` and `I2sTxDmaTransfer` in place of the old generic circular and I2S-specific async handles. The new handles dereference to the buffer view for `available_bytes()`, `pop()`, `push()`, and `push_with()`. In async streams use `wait_for_available_async().await` in place of `wait_for_data().await` and use the byte count directly from `available_bytes()`.

## PARL_IO driver consolidation

HAL 1.0.0.

Use `ParlIo` and its configuration struct in place of `ParlIoFullDuplex`, `ParlIoTxOnly`, and `ParlIoRxOnly`. The `TxPins`, `RxPins`, and `ConfigurePins` traits are public and the old `FullDuplex` trait is gone.

## LCD and camera configuration

### LCD and camera configuration

HAL 0.23.0.

Use each driver's `Config` for I8080, DPI, and camera settings and use `apply_config` for reconfiguration, including changes formerly made through the camera's `set_*` methods. `Dpi` and `DpiTransfer` now carry a mode parameter determined by the `Lcd` used to construct the driver.

### Camera pin configuration

HAL 1.0.0.

Assign every LCD_CAM camera pin with the corresponding `with_*` method when constructing the driver.

## LEDC and MCPWM configuration

### LEDC channel and timer configuration

HAL 1.0.0.

Use `DriveMode` in place of `ledc::channel::PinConfig` and handle `ledc::timer::Error::FrequencyUnset` for timers without a configured frequency.

### MCPWM channel B timestamp

Source: esp-hal-core-changelog-current.

Starting in 1.1.1, MCPWM's `set_timestamp_b` updates the timestamp for channel B.
