# Sleep and low-power wakeup

## Sleep configuration and persistent wake sources

HAL 1.2.0 `unstable` API migrations; source batch: 2026-09-esp-rs-esp-hal-release-notes.

Arm wakeup through the driver that owns the hardware, then pass `RtcSleepConfig::default()` to `sleep_light` or `RtcSleepConfig::deep()` to `sleep_deep` in place of the old source slice. Wake enables persist across sleep, deep-sleep wake, and driver drop until explicitly disabled. If no enabled source can wake the chip, light sleep returns immediately and deep sleep panics. Use `sleep_deep_with_rejection` if you need control back when hardware rejects the request because a source is already asserted.

```rust
let mut lpwr = LowPower::new(peripherals.LPWR);
lpwr.set_wakeup_deadline(Instant::now() + Duration::from_secs(5));
lpwr.sleep_deep(RtcSleepConfig::deep());
```

Replace `TimerWakeupSource` with an absolute wakeup deadline. The deadline stays armed after waking until you replace it or call `clear_wakeup_deadline`. Remove custom `WakeSource` implementations and `WakeTriggers` setup when migrating to the owning drivers.

## GPIO wakeup and low-power pads

### GPIO wakeup errors

HAL 0.23.0.

Handle the returned error from `Input::wakeup_enable` and `Flex::wakeup_enable`, which previously panicked on invalid configurations.

### Low-power pad trait and pull configuration

HAL 1.2.0 `unstable` API migrations; source batch: 2026-09-esp-rs-esp-hal-release-notes.

Use `LpPin` in bounds and trait objects such as `&mut dyn LpPin` where code used `LpPinWithResistors`. Configure a low-power pad's pulls through `Input` or `Flex`. The pad retains those pulls when it serves as a wake source.

### GPIO wake from sleep

HAL 1.2.0 `unstable` API migrations; source batch: 2026-09-esp-rs-esp-hal-release-notes.

`Input::listen` and the `wait_for` family arm both the interrupt and light-sleep wake. Replace `wakeup_enable` and `WaitForOptions` with these APIs, and use `Event::HighLevel` or `Event::LowLevel` in place of `WakeupLevel`. Deep sleep and light sleep with `pd_hp_periph` or `pd_top` require a low-power pad with the low-power path enabled.

```rust
input.apply_wakeup_config(&WakeupConfig::default().with_low_power_path(true))?;
input.listen(Event::LowLevel);
```

Remove `Ext0WakeupSource`, `Ext1WakeupSource`, and `RtcioWakeupSource`. Sleep entry assigns wake paths for all armed pins together and panics if it cannot serve the set. Configure a pull opposite the wake level or use an external resistor for level-triggered wake, including on ESP32-C2 and ESP32-C3 where `RtcioWakeupSource` previously set the pull.

`RisingEdge` wakes on high and `FallingEdge` on low. `AnyEdge` samples the pin at sleep entry and arms the opposite level. A pin already at its wake level causes sleep rejection.

## ULP and LP core wakeup

### ESP32-S2 and ESP32-S3 ULP wakeup

HAL 1.1.0.

Use `UlpWakeupSource` to let a ULP-generated interrupt wake the main chip. Pass `UlpCoreWakeupSource::Timer(UlpCoreSleepCycles)` to `UlpCore::run` to let the ULP timer wake the ULP core.

### Waking the ULP core from the high-power CPU

Source: esp-hal-core-changelog-current.

On ESP32-S2 and ESP32-S3, passing `UlpCoreWakeupSource::HpCpu` to `UlpCore::run` wakes the ULP core starting in 1.1.1.

### Wake from the ULP or LP core

HAL 1.2.0 `unstable` API migrations; source batch: 2026-09-esp-rs-esp-hal-release-notes.

On ESP32-S2 and ESP32-S3, replace `UlpWakeupSource` with `ulp_core.enable_wakeup(WakeupConfig::default())`. Remove `set_clear_interrupts_on_sleep` calls because `UlpCore::run` now clears latched wake interrupts on startup. On ESP32-C6, replace `WakeFromLpCoreWakeupSource` with `lp_core.enable_wakeup()`.

## UART wake threshold

HAL 1.2.0 `unstable` API migrations; source batch: 2026-09-esp-rs-esp-hal-release-notes.

Replace `Uart0WakeupSource` with driver-side configuration. Set the actual number of RX rising edges to wait for, converting any thresholds that were expressed as raw register values.

```rust
uart.enable_wakeup(&uart::WakeupConfig::default().with_rising_edges(3))?;
lpwr.sleep_light(RtcSleepConfig::default());
```

## Querying wakeup causes

HAL 1.2.0 `unstable` API migrations; source batch: 2026-09-esp-rs-esp-hal-release-notes.

`wakeup_cause()` returns a `WakeupReason` set of `WakeupSource` values. Use `.iter()` to enumerate causes, `.is_empty()` in place of a comparison with `WakeupReason::NoSleep`, and `.contains(WakeupSource::Timer)` to check for timer wake.

## Chip-specific low-power support

### Low-power peripherals

HAL 1.0.0.

ESP32-S2 supports light and deep sleep and uses hibernate for deep sleep with `Ext1WakeupSource`. ESP32-S3 has an `RtcI2c` driver.

### ESP32-H2 sleep and chip revision support

HAL 1.1.0.

ESP32-H2 supports light and deep sleep with timer and EXT1 wakeup sources. The HAL also supports ESP32-H2 revision 1.2.

### Wi-Fi after light sleep

HAL 1.1.0.

ESP32-S3 and ESP32-C2 can use Wi-Fi after light sleep with default settings.
