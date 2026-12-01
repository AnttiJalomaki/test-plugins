# HAL foundations, configuration, and peripheral ownership

## Toolchain and dependency features

### Rust and embedded-hal requirements

HAL 0.23.0.

The minimum Rust version is 1.84. Update dependencies and code that rely on the HAL's removed `embedded-hal` 0.2.x implementations.

### Toolchain and runtime ownership

HAL 1.0.0.

The HAL uses Rust edition 2024 and requires Rust 1.88. Libraries should disable default features on their HAL dependency so the final binary controls `rt`, the default `exception-handler` feature, and the default Xtensa `float-save-restore` feature.

```toml
[dependencies]
esp-hal = { version = "1.0.0", default-features = false }
```

### Unstable API feature

HAL 0.23.0.

The HAL introduces the `unstable` Cargo feature for APIs outside the intended stable subset.

### Stable API and logging features

HAL 1.0.0.

Enable `unstable` explicitly for gated APIs and settings such as `gpio::Input::wait_for` and `gpio::Event` and for APIs previously covered by separate feature flags. Replace `log` with `log-04`, use `defmt` 1.0, and remove uses of `debug` and the former public `usb_otg` and `bluetooth` features.

## Application entry point and imports

### Application entry point

HAL 0.23.0.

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

HAL 0.23.0.

Replace `esp_hal::prelude` imports with imports from the defining modules. Bring `esp_hal::time::ExtU64` and `esp_hal::time::RateExtU32` into scope for duration and rate extension methods.

### Driver type imports

HAL 1.0.0.

Import `AnyI2c` from `esp_hal::i2c::master`, `AnySpi` from `esp_hal::spi::master` or `esp_hal::spi::slave` as appropriate, `DataMode` from `esp_hal::spi::master`, and `AnyI2s` from `esp_hal::i2s`. Remove the peripheral type argument from `Trace`.

### SPI and driver mode names

HAL 0.23.0.

Use `DataMode` and `Mode` for the former `SpiDataMode` and `SpiMode`, and update references to `SpiBitOrder`, which also drops its `Spi` prefix. The crate-root `esp_hal::Mode` is now `esp_hal::DriverMode`.

## Driver constructors, configuration, and enum matching

### Peripheral driver types

HAL 0.23.0.

Remove peripheral-instance type arguments and use the standard constructors for drivers that previously selected a peripheral instance with `new_typed`.

### Configuration builders

HAL 0.23.0.

Start with default configuration values and use the generated builder methods for HAL and driver settings, including UART's `AtCmdConfig`. Several public I2C, SPI, and UART types are non-exhaustive, so use builders where struct literals are rejected and add a wildcard arm when matching affected enums.

### Private configuration fields

HAL 1.0.0.

Use the new accessors to read configuration fields, which are now private.

### Renamed and non-exhaustive enums

HAL 0.23.0.

Drop the `I` prefix from `DriveStrength` variants and the `Attenuation` prefix from ADC `Attenuation` variants, and update renamed variants in `CpuClock`, UART `DataBits`, `Parity`, and `StopBits`, and SPI `Mode`, `Address`, and `Command`. Include a wildcard in matches on the newly non-exhaustive `CpuClock` and `ClockSource` enums.

## Peripheral singletons and erased types

### Peripheral singleton lifetimes

HAL 1.0.0.

Peripheral singletons now carry lifetimes and expose `reborrow`, `steal`, and `clone_unchecked`. Replace `Peripheral` and `PeripheralRef` with singleton types, use conversions in place of inherent `degrade` calls, and import the new numbered GPIO and concrete DMA channel types from `esp_hal::peripherals`.

```rust
use esp_hal::peripherals::GPIO4;

fn borrow_pin<'a>(pin: &'a mut GPIO4<'_>) -> GPIO4<'a> {
    pin.reborrow()
}
```

### Recovering erased peripheral types

HAL 1.0.0.

Use `AnyPin::downcast` or `AnyPeripheral::downcast` to recover the concrete GPIO or peripheral type after erasure.

### Wi-Fi peripheral singleton

HAL 0.23.0.

ESP32 and ESP32-S2 now expose Wi-Fi as a concrete peripheral.

### Peripheral singleton compatibility

HAL 1.1.0.

`Peripherals` is non-exhaustive, so include `..` when destructuring it. The `WIFI` singleton and `Peripherals::WIFI` field are now stable.

## Async driver thread affinity

HAL 1.0.0.

Keep `Async` drivers on their owning thread or core because the HAL removed their `Send` implementations.

## eFuse and chip-revision queries

### Chip revision and eFuse access

HAL 1.0.0.

Use the chip-revision queries available on each chip, with new chip-version eFuse accessors on ESP32, ESP32-C2, and ESP32-C3. Update affected eFuse field references and remove calls to the deleted `Efuse::read_field_be`.

### Free-standing eFuse APIs

HAL 1.1.0.

Replace `Efuse` associated functions with free functions under `esp_hal::efuse`, including `base_mac_address` in place of `read_base_mac_address` and `override_mac_address` in place of `set_mac_address`. The interface-specific `interface_mac_address` getter and `MacAddress` type are stable, and the stable `chip_revision()` query now returns `ChipRevision`.

```rust
use esp_hal::efuse::{base_mac_address, chip_revision, ChipRevision};

let mac = base_mac_address();
let revision: ChipRevision = chip_revision();
```

## Chip capabilities and startup constraints

### SDMMC signals on ESP32-S3

HAL 0.23.0.

ESP32-S3 now exposes SDMMC signals for pin routing.

### Initial ESP32-C5 and ESP32-C61 support

HAL 1.1.0.

Both targets have initial support for GPIO, UART, SPI, I2C, RNG, DMA, PSRAM, SHA, and ECC. ESP32-C5 also supports PCNT, RMT, RSA, AES, USB Serial/JTAG, PARL_IO, ASSIST_DEBUG, and ADC1.

### Chip revision and startup constraints

HAL 1.1.0.

Set the minimum supported silicon revision with `ESP_HAL_CONFIG_MIN_CHIP_REVISION`. If you supply a custom boot path, ensure the initial stack pointer is in range before calling `esp_hal::init`, which now checks it.

### HAL chip support

HAL 1.2.0 chip support; source batch: 2026-09-esp-rs-esp-hal-release-notes.

Version 1.2.0 adds ESP32-P4 support for silicon revision 3.0 and later, and adds ESP32-S31 support.
