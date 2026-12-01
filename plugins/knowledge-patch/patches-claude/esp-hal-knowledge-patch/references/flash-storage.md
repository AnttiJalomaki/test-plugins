# Flash ownership, I/O, and dependency configuration

## Constructing storage and choosing I/O APIs

### Flash peripheral ownership

_flash-storage._

From 0.8.0, pass a `Flash` peripheral to `FlashStorage::new(flash)` when constructing storage. `FlashStorage` implements `Drop`, and its `Default` implementation was removed.

### Inherent flash I/O and opt-in storage traits

_flash-storage._

In `esp-storage` 0.10.0, call `read`, `write`, and `capacity` directly on `FlashStorage` for byte storage, and use `read_nor`, `write_nor`, and `erase` for NOR flash operations. Enable the non-default `embedded-storage` feature if your code uses its traits, keeping any existing dependency features.

```toml
[dependencies]
esp-storage = { version = "0.10", features = ["embedded-storage"] }
```

### Removed Cargo feature gates

_flash-storage._

When upgrading to 0.6.0, remove `low-level`, `storage`, and `nor-flash` from the dependency's feature list. The corresponding APIs are available unconditionally in 0.6.0.

## Encrypted access, multicore coordination, and erase validation

### Encrypted flash I/O

_flash-storage._

In 0.10.0, use `flash_encryption()` to check whether the eFuses enable flash encryption and `FlashStorage::read_encrypted` and `FlashStorage::write_encrypted` for transparent encrypted I/O. Encrypted reads and writes work on ESP32 without hanging.

### Multicore flash access

_flash-storage._

`esp-storage` 0.8.0 introduced strategies for coordinating flash access across cores. From 0.10.0, `FlashStorage::read_encrypted` also follows the multicore strategy and can return `OtherCoreRunning`.

### Erase range validation

_flash-storage._

In 0.10.0, `FlashStorage::erase` rejects ranges where `to < from`.

## Toolchain, formatting, capacity, and target support

### Rust toolchain requirements

_flash-storage._

`esp-storage` 0.5.0 requires Rust 1.84. Version 0.6.0 moves to edition 2024 and requires Rust 1.86.

### Build optimization levels

_flash-storage._

`esp-storage` 0.10.0 builds with any Cargo `opt-level`, including `0`.

### defmt formatting

_flash-storage._

Enable the `defmt` feature from 0.8.0 to format `FlashStorage` and `FlashStorageError` with defmt. The integration uses `defmt` 1.1 from 0.10.0.

### 32 MB flash support

_flash-storage._

`esp-storage` supports 32 MB flash starting in 0.5.0.

### Supported chips

_flash-storage._

`esp-storage` 0.9.0 adds ESP32-C5 and ESP32-C61 support. Version 0.10.0 adds ESP32-P4 and ESP32-S31.
