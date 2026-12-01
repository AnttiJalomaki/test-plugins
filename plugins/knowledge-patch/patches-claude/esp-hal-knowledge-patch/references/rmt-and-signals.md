# RMT transactions, PWM, and TWAI

## RMT channel configuration and pin ownership

### RMT channel types and configuration

_esp-hal 1.0.0._

RMT channels and creators carry lifetimes and can be reborrowed, channel numbers are dynamic, and `TxChannelCreator` and `RxChannelCreator` use the `DriverMode` parameter in place of separate async creator traits. Call `configure_tx` or `configure_rx` in place of `configure`, and use `gpio::Level` for the level-valued fields of `TxChannelConfig` and `RxChannelConfig`.

### RMT channel configuration

_esp-hal 1.1.0._

Pass a reference to the configuration to `configure_tx` or `configure_rx`, then attach the pin with `Channel::with_pin`. Call `Channel::apply_config` to reconfigure an existing channel and handle configuration failures through `rmt::ConfigError`.

```rust
let tx = creator.configure_tx(&tx_config).unwrap().with_pin(pin);
```

### RMT transmit pin cleanup

_esp-hal 1.1.0._

Dropping a TX channel disconnects its output pin from the peripheral.

## RMT pulse values and buffer limits

### RMT pulse representation

_esp-hal 1.0.0._

`PulseCode` is now a `u32`-backed type with const constructors and a `MAX_LEN` limit. TX accepts types convertible into `PulseCode`, and RX accepts types constructible from `PulseCode`.

### RMT pulse and transaction types

_esp-hal 1.1.0._

Use `PulseCode` directly for both transmit and receive buffers, converting custom types before transmission or after reception. The single-shot handle is now `TxTransaction`.

### RMT pulse length on both phases

_esp-hal-core-changelog-current._

Starting in 1.1.1, each of a `PulseCode`'s two phases can use a length equal to `PulseCode::MAX_LEN`, including when both phases use that length.

### RMT buffering and received length

_esp-hal 1.0.0._

RMT adds extended channel memory and hardware buffer wrapping for TX and RX in both driver modes, with `CHANNEL_RAM_SIZE` reporting channel memory capacity and `HAS_RX_WRAP` indicating receive wrapping support. Use the receive result as the number of codes read, and use `MAX_RX_IDLE_THRESHOLD` to bound the idle threshold.

## RMT transaction completion and failures

### RMT transaction lifetime

_esp-hal 1.0.0._

Use `poll` to check a blocking transaction for completion without waiting. Keep transaction handles or futures alive while operating on them because they implement `Drop` and are marked `#[must_use]`.

### RMT continuous transmission

_esp-hal 1.0.0._

Use the unified `transmit_continuously` with its `LoopStop` argument and keep finite counts within `rmt::MAX_TX_LOOPCOUNT`. `LoopCount::Finite` and `ContinuousTxTransaction::is_tx_loopcount_interrupt_set` are available on chips with hardware loop counting (all supported chips except ESP32).

### RMT errors and channel recovery

_esp-hal 1.1.0._

Some transmit errors now surface from `TxTransaction::wait()`, and continuous transmission can return `Error::EndMarkerMissing`. Blocking channel operations return the channel on failure, and requesting 0 Hz from `Rmt::new` returns `Error::UnreachableTargetFrequency`.

## PWM configuration and TWAI completion

### LEDC channel and timer configuration

_esp-hal 1.0.0._

Use `DriveMode` in place of `ledc::channel::PinConfig` and handle `ledc::timer::Error::FrequencyUnset` for timers without a configured frequency.

### MCPWM channel B timestamp

_esp-hal-core-changelog-current._

Starting in 1.1.1, MCPWM's `set_timestamp_b` updates the timestamp for channel B.

### TWAI async transmit completion

_esp-hal 1.0.0._

The async TWAI transmit future completes after successful transmission. Dropping the future can abort the transmission.
