# Timers, clocks, and watchdogs

## HAL time types and extension methods

HAL 1.0.0.

Use `esp_hal::time::{Rate, Duration, Instant}` with HAL APIs that used the old `fugit` reexports. Replace `esp_hal::time::now()` with `Instant::now()`.

```rust
use esp_hal::time::{Duration, Instant, Rate};

let started = Instant::now();
let timeout = Duration::from_millis(10);
let bus_rate = Rate::from_hz(400_000);
```

## Timer modes, conversion, and custom implementations

### Timer modes and types

HAL 0.23.0.

`OneShotTimer` and `PeriodicTimer` carry a driver mode parameter, erase the underlying timer type by default, and support conversion with `into_async`. Timers exposed by `TimerGroup` are also type-erased.

### Custom timer implementations

HAL 0.23.0.

An implementation of `timer::Timer` must satisfy `Into<AnyTimer>`, `'static`, and `InterruptConfigurable`. Implement the new `wait`, `async_interrupt_handler`, and `peripheral_interrupt` methods.

### Blocking one-shot timer conversion

Source: esp-hal-core-changelog-current.

Starting in 1.1.2, `OneShotTimer::into_blocking()` returns `OneShotTimer<'d, Blocking>`, so callers can use the result where a blocking timer is required.

## System timer units and alarms

### System timer units

HAL 0.23.0.

Use `SystemTimer::unit_value(unit)` in place of `SystemTimer::now` and use `set_unit_value` and `configure_unit` to set up a timer unit. Remove uses of the old `FrozenUnit`, `AnyUnit`, `SpecificUnit`, `SpecificComparator`, and `AnyComparator` types.

### System timer alarms

HAL 0.23.0.

Access the type-erased alarms directly on `SystemTimer` after the removal of `SysTimerAlarms`. A `systimer::etm::Event` can coexist with subsequent access to the alarm because it releases the alarm borrow.

## Timer scheduling and watchdog initialization

### Timer interrupts and scheduling

HAL 1.0.0.

Replace `enable_interrupt(true)` and `enable_interrupt(false)` with `listen()` and `unlisten()` and expect the timer's `wait` to block. Handle `InvalidTimeout` from one-shot `schedule` when a duration is out of range.

### Watchdog initialization

HAL 1.0.0.

Configure watchdogs through their drivers after the removal of `WatchdogConfig` and the watchdog settings in `esp_hal::init`.

## CPU, RTC, and elapsed-time queries

### CPU and RTC API locations

HAL 1.0.0.

Import the old reset and CPU-control items from `esp_hal::cpu` and pass the target CPU to `software_reset_cpu`. Use raw `u64` timestamps in RTC APIs and import `RtcClock`, `RtcFastClock`, and `RtcSlowClock` from `esp_hal::clock` with `unstable`.

### Timer tick rate and RTC elapsed time

HAL 1.1.0.

`SystemTimer::ticks_per_second()` now reports the correct rate, including with uncommon crystal frequencies. Replace `Rtc::time_since_boot()` with `Rtc::time_since_power_up()`.

## Clock configuration, removed settings, and frequency queries

### Crystal and modem clocks

HAL 1.0.0.

Select the crystal frequency on ESP32 and ESP32-C2 with `ESP_HAL_CONFIG_XTAL_FREQUENCY` after the removal of `Xtal::Other`. Migrate from `RADIO_CLK` and `RadioClockController` to the modem peripheral types and `ModemClockController`.

### Clock and cache controls

HAL 1.1.0.

Detailed clock configuration is available under `unstable`, and experimental low-level clock controls are under `esp_hal::clock::ll`. ESP32-S2 also exposes cache configuration options.

### Clock settings and queries removed

HAL 1.1.0.

Remove `ESP_HAL_CONFIG_XTAL_FREQUENCY` from build configuration, along with uses of the removed `Clocks` fields `i2c_clock`, `pwm_clock`, and `crypto_clock`. `RtcClock::xtal_freq()`, `XtalClock`, `Rtc::estimate_xtal_frequency()`, `RtcFastClock`, and `RtcSlowClock` were removed.

### Clock frequency queries

HAL 1.2.0 `unstable` API migrations; source batch: 2026-09-esp-rs-esp-hal-release-notes.

Replace `Clocks::get()` and its fields with free functions. Use `clock::ll` for chip-specific queries and wrap the APB frequency in `Rate` when migrating code that used `apb_clock`.

```rust
use esp_hal::{clock, time::Rate};

let cpu_freq = clock::cpu_clock();
let apb_freq = Rate::from_hz(clock::ll::apb_clk_frequency());
let xtal_freq = clock::xtal_clock();
```
