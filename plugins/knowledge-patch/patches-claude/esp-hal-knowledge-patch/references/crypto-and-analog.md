# RNG, cryptography, ADC, sensors, and eFuse

## Random-number generation and entropy

### Random-number entropy

_esp-hal 1.0.0._

Use `TrngSource` to manage the entropy source and migrate from `Trng::new` to the fallible `Trng::try_new`. The HAL supports `rand_core` 0.9.

### RNG stability and true RNG initialization

_esp-hal 1.1.0._

`Rng`, `Rng::random`, and `Rng::read` are now stable, and the HAL supports `rand_core` 0.10. Replace the removed `Trng::default()` with explicit entropy-backed initialization.

## Cryptographic backends and context traits

### Hardware cryptography contexts

_esp-hal 1.0.0._

Use `AesBackend`, `aes::dma::AesDmaBackend`, and `AesContext` for AES, `RsaBackend` and `RsaContext` for RSA, and `ShaBackend` with the SHA context types. Build AES contexts with `aes::cipher_modes` and `aes::CipherState` and remove imports from the now-private `work_queue` module.

### Cryptographic context traits

_esp-hal 1.1.0._

`AesContext` and `RsaContext` implement `Clone`, as do the SHA contexts on chips other than ESP32. SHA contexts implement `digest::core_api::BlockSizeUser` for use with `hmac`.

## AES, RSA, and SHA operations

### AES DMA on ESP32-S2

_esp-hal 0.23.0._

ESP32-S2 now supports DMA transfers for AES.

### AES operations and DMA state

_esp-hal 1.0.0._

Switch from `Aes::process` to `encrypt` or `decrypt`, from `Mode` to `Operation`, and from byte-count key variants such as `Key16` to bit-count variants such as `Key128`. `AesDma::process` takes a `DmaCipherState` for mode state such as an IV or nonce, and `AesDma::write_key`, `AesDma::write_block`, `AesFlavour`, and the `AesX` types were removed.

### RSA initialization and controls

_esp-hal 1.0.0._

The RSA constructor waits for peripheral memory to clear, allowing callers to drop the old `Rsa::read` call. Migrate the acceleration controls to `Rsa::disable_constant_time` and `Rsa::search_acceleration`, checking the changed meaning of the constant-time flag.

### Nonblocking SHA completion

_esp-hal 1.0.0._

`ShaDigest::finish` is nonblocking, so handle the result for an operation that is still in progress.

### Exclusive SHA digest access

_esp-hal 1.1.0._

`ShaDigest` requires exclusive access to the SHA peripheral, so finish using it before attempting another borrow of the same accelerator.

## ECC configuration, arithmetic, and results

### ECC configuration and modular arithmetic

_esp-hal 1.1.0._

Supply an `ecc::Config` to `Ecc::new`, use `Ecc::apply_config` to reconfigure, and pass the curve by value. Replace `mod_operations` with `modular_addition`, `modular_subtraction`, `modular_multiplication`, or `modular_division` and provide the modulus to each call.

### ECC result handling and byte order

_esp-hal 1.1.0._

ECC operations support work queues and return handles for retrieving results. Review operand byte order when migrating code that supplied big-endian input, since the input convention changed for some operations.

## ADC and sensor behavior

### ADC capability and radio exclusion

_esp-hal 1.0.0._

On ESP32, ADC2 and the radio are mutually exclusive. Async ADC one-shot reads are supported on ESP32-C2, ESP32-C3, ESP32-C6, and ESP32-H2, with ADC calibration now available on ESP32-H2.

### ADC channels, pins, and configuration

_esp-hal 1.0.0._

Obtain the ADC channel through the trait method in place of the old `CHANNEL` constant, and update uses of `AnalogPin` for the newly supported GPIO6 on ESP32-C6 and the removed implementations for GPIO0 and GPIO21 on ESP32-S3. `adc::Resolution` is ESP32-only with `_XBit` variants, and ESP32-C2 adds `Attenuation::_2p5dB` and `Attenuation::_6dB`.

### ESP32 ADC1 reading polarity

_esp-hal 1.1.0._

ESP32 ADC1 readings now have the correct polarity, so remove any software inversion used to compensate.

### ESP32 ADC2 attenuation

_esp-hal-core-changelog-current._

Starting in 1.1.1, the ESP32 ADC2 driver correctly applies the configured attenuation. Recheck any application-side compensation for readings taken with the wrong attenuation.

### Temperature sensor on ESP32-C3 and ESP32-C6

_esp-hal 0.23.0._

Use `tsens::TemperatureSensor` on these chips to read their on-chip temperature.

### ESP32 Hall-effect sensor API removal

_esp-hal-core-changelog-current._

Remove uses of the ESP32 Hall-effect sensor API when upgrading to 1.1.1, which drops the API.

## Chip revision and MAC address APIs

### Chip revision and eFuse access

_esp-hal 1.0.0._

Use the chip-revision queries available on each chip, with new chip-version eFuse accessors on ESP32, ESP32-C2, and ESP32-C3. Update affected eFuse field references and remove calls to the deleted `Efuse::read_field_be`.

### Free-standing eFuse APIs

_esp-hal 1.1.0._

Replace `Efuse` associated functions with free functions under `esp_hal::efuse`, including `base_mac_address` in place of `read_base_mac_address` and `override_mac_address` in place of `set_mac_address`. The interface-specific `interface_mac_address` getter and `MacAddress` type are stable, and the stable `chip_revision()` query now returns `ChipRevision`.

```rust
use esp_hal::efuse::{base_mac_address, chip_revision, ChipRevision};

let mac = base_mac_address();
let revision: ChipRevision = chip_revision();
```
