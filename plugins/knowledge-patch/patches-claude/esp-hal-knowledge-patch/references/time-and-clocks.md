# Time types, timers, watchdogs, and clock configuration

## Time values and timer modes

### HAL time types

_esp-hal 1.0.0._

Use `esp_hal::time::{Rate, Duration, Instant}` with HAL APIs that used the old `fugit` reexports. Replace `esp_hal::time::now()` with `Instant::now()`.

```rust
use esp_hal::time::{Duration, Instant, Rate};

let started = Instant::now();
let timeout = Duration::from_millis(10);
let bus_rate = Rate::from_hz(400_000);
```

### Timer modes and types

_esp-hal 0.23.0._

`OneShotTimer` and `PeriodicTimer` carry a driver mode parameter, erase the underlying timer type by default, and support conversion with `into_async`. Timers exposed by `TimerGroup` are also type-erased.

### Blocking one-shot timer conversion

_esp-hal-core-changelog-current._

Starting in 1.1.2, `OneShotTimer::into_blocking()` returns `OneShotTimer<'d, Blocking>`, so callers can use the result where a blocking timer is required.

## System timer units and alarms

### System timer units

_esp-hal 0.23.0._

Use `SystemTimer::unit_value(unit)` in place of `SystemTimer::now` and use `set_unit_value` and `configure_unit` to set up a timer unit. Remove uses of the old `FrozenUnit`, `AnyUnit`, `SpecificUnit`, `SpecificComparator`, and `AnyComparator` types.

### System timer alarms

_esp-hal 0.23.0._

Access the type-erased alarms directly on `SystemTimer` after the removal of `SysTimerAlarms`. A `systimer::etm::Event` can coexist with subsequent access to the alarm because it releases the alarm borrow.

### Timer tick rate and RTC elapsed time

_esp-hal 1.1.0._

`SystemTimer::ticks_per_second()` now reports the correct rate, including with uncommon crystal frequencies. Replace `Rtc::time_since_boot()` with `Rtc::time_since_power_up()`.

## Timer operations and implementations

### Timer interrupts and scheduling

_esp-hal 1.0.0._

Replace `enable_interrupt(true)` and `enable_interrupt(false)` with `listen()` and `unlisten()` and expect the timer's `wait` to block. Handle `InvalidTimeout` from one-shot `schedule` when a duration is out of range.

### Custom timer implementations

_esp-hal 0.23.0._

An implementation of `timer::Timer` must satisfy `Into<AnyTimer>`, `'static`, and `InterruptConfigurable`. Implement the new `wait`, `async_interrupt_handler`, and `peripheral_interrupt` methods.

### Watchdog initialization

_esp-hal 1.0.0._

Configure watchdogs through their drivers after the removal of `WatchdogConfig` and the watchdog settings in `esp_hal::init`.

## Clock configuration and frequency queries

### CPU and RTC API locations

_esp-hal 1.0.0._

Import the old reset and CPU-control items from `esp_hal::cpu` and pass the target CPU to `software_reset_cpu`. Use raw `u64` timestamps in RTC APIs and import `RtcClock`, `RtcFastClock`, and `RtcSlowClock` from `esp_hal::clock` with `unstable`.

### Crystal and modem clocks

_esp-hal 1.0.0._

Select the crystal frequency on ESP32 and ESP32-C2 with `ESP_HAL_CONFIG_XTAL_FREQUENCY` after the removal of `Xtal::Other`. Migrate from `RADIO_CLK` and `RadioClockController` to the modem peripheral types and `ModemClockController`.

### Clock and cache controls

_esp-hal 1.1.0._

Detailed clock configuration is available under `unstable`, and experimental low-level clock controls are under `esp_hal::clock::ll`. ESP32-S2 also exposes cache configuration options.

### Clock settings and queries removed

_esp-hal 1.1.0._

Remove `ESP_HAL_CONFIG_XTAL_FREQUENCY` from build configuration, along with uses of the removed `Clocks` fields `i2c_clock`, `pwm_clock`, and `crypto_clock`. `RtcClock::xtal_freq()`, `XtalClock`, `Rtc::estimate_xtal_frequency()`, `RtcFastClock`, and `RtcSlowClock` were removed.

### Clock frequency queries

_esp-hal 1.2.0, `unstable` API; 2026-09-esp-rs-esp-hal-release-notes._

Replace `Clocks::get()` and its fields with free functions. Use `clock::ll` for chip-specific queries and wrap the APB frequency in `Rate` when migrating code that used `apb_clock`.

```rust
use esp_hal::{clock, time::Rate};

let cpu_freq = clock::cpu_clock();
let apb_freq = Rate::from_hz(clock::ll::apb_clk_frequency());
let xtal_freq = clock::xtal_clock();
```
