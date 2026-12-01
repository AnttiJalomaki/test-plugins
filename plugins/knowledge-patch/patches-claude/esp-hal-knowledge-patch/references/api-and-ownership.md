# HAL setup, ownership, and target support

## Toolchain, feature selection, and entry point

### Rust and embedded-hal requirements

_esp-hal 0.23.0._

The minimum Rust version is 1.84. Update dependencies and code that rely on the HAL's removed `embedded-hal` 0.2.x implementations.

### Toolchain and runtime ownership

_esp-hal 1.0.0._

The HAL uses Rust edition 2024 and requires Rust 1.88. Libraries should disable default features on their HAL dependency so the final binary controls `rt`, the default `exception-handler` feature, and the default Xtensa `float-save-restore` feature.

```toml
[dependencies]
esp-hal = { version = "1.0.0", default-features = false }
```

### Unstable API feature

_esp-hal 0.23.0._

The HAL introduces the `unstable` Cargo feature for APIs outside the intended stable subset.

### Stable API and logging features

_esp-hal 1.0.0._

Enable `unstable` explicitly for gated APIs and settings such as `gpio::Input::wait_for` and `gpio::Event` and for APIs previously covered by separate feature flags. Replace `log` with `log-04`, use `defmt` 1.0, and remove uses of `debug` and the former public `usb_otg` and `bluetooth` features.

### Application entry point

_esp-hal 0.23.0._

Use `#[esp_hal::main]` on the application entry point in place of the old `entry` attribute. The `macros` module is now private.

```rust
#[esp_hal::main]
fn main() -> ! {
    loop {
        core::hint::spin_loop();
    }
}
```

### Prelude removal

_esp-hal 0.23.0._

Replace `esp_hal::prelude` imports with imports from the defining modules. Bring `esp_hal::time::ExtU64` and `esp_hal::time::RateExtU32` into scope for duration and rate extension methods.

## Peripheral singletons and erased driver types

### Peripheral driver types

_esp-hal 0.23.0._

Remove peripheral-instance type arguments and use the standard constructors for drivers that previously selected a peripheral instance with `new_typed`.

### Peripheral singleton lifetimes

_esp-hal 1.0.0._

Peripheral singletons now carry lifetimes and expose `reborrow`, `steal`, and `clone_unchecked`. Replace `Peripheral` and `PeripheralRef` with singleton types, use conversions in place of inherent `degrade` calls, and import the new numbered GPIO and concrete DMA channel types from `esp_hal::peripherals`.

```rust
use esp_hal::peripherals::GPIO4;

fn borrow_pin<'a>(pin: &'a mut GPIO4<'_>) -> GPIO4<'a> {
    pin.reborrow()
}
```

### Recovering erased peripheral types

_esp-hal 1.0.0._

Use `AnyPin::downcast` or `AnyPeripheral::downcast` to recover the concrete GPIO or peripheral type after erasure.

### Peripheral singleton compatibility

_esp-hal 1.1.0._

`Peripherals` is non-exhaustive, so include `..` when destructuring it. The `WIFI` singleton and `Peripherals::WIFI` field are now stable.

### Driver type imports

_esp-hal 1.0.0._

Import `AnyI2c` from `esp_hal::i2c::master`, `AnySpi` from `esp_hal::spi::master` or `esp_hal::spi::slave` as appropriate, `DataMode` from `esp_hal::spi::master`, and `AnyI2s` from `esp_hal::i2s`. Remove the peripheral type argument from `Trace`.

### SPI and driver mode names

_esp-hal 0.23.0._

Use `DataMode` and `Mode` for the former `SpiDataMode` and `SpiMode`, and update references to `SpiBitOrder`, which also drops its `Spi` prefix. The crate-root `esp_hal::Mode` is now `esp_hal::DriverMode`.

### Async driver thread affinity

_esp-hal 1.0.0._

Keep `Async` drivers on their owning thread or core because the HAL removed their `Send` implementations.

## Configuration and enum migrations

### Configuration builders

_esp-hal 0.23.0._

Start with default configuration values and use the generated builder methods for HAL and driver settings, including UART's `AtCmdConfig`. Several public I2C, SPI, and UART types are non-exhaustive, so use builders where struct literals are rejected and add a wildcard arm when matching affected enums.

### Private configuration fields

_esp-hal 1.0.0._

Use the new accessors to read configuration fields, which are now private.

### Renamed and non-exhaustive enums

_esp-hal 0.23.0._

Drop the `I` prefix from `DriveStrength` variants and the `Attenuation` prefix from ADC `Attenuation` variants, and update renamed variants in `CpuClock`, UART `DataBits`, `Parity`, and `StopBits`, and SPI `Mode`, `Address`, and `Command`. Include a wildcard in matches on the newly non-exhaustive `CpuClock` and `ClockSource` enums.

## Target support and peripheral availability

### Initial ESP32-C5 and ESP32-C61 support

_esp-hal 1.1.0._

Both targets have initial support for GPIO, UART, SPI, I2C, RNG, DMA, PSRAM, SHA, and ECC. ESP32-C5 also supports PCNT, RMT, RSA, AES, USB Serial/JTAG, PARL_IO, ASSIST_DEBUG, and ADC1.

### HAL chip support

_esp-hal 1.2.0; 2026-09-esp-rs-esp-hal-release-notes._

Version 1.2.0 adds ESP32-P4 support for silicon revision 3.0 and later, and adds ESP32-S31 support.

### Wi-Fi peripheral singleton

_esp-hal 0.23.0._

ESP32 and ESP32-S2 now expose Wi-Fi as a concrete peripheral.

### SDMMC signals on ESP32-S3

_esp-hal 0.23.0._

ESP32-S3 now exposes SDMMC signals for pin routing.
