# Flash ownership, storage I/O, and encryption

## Flash peripheral ownership

Source: flash-storage.

From 0.8.0, pass a `Flash` peripheral to `FlashStorage::new(flash)` when constructing storage. `FlashStorage` implements `Drop`, and its `Default` implementation was removed.

## Storage operations and optional traits

### Inherent flash I/O and opt-in storage traits

Source: flash-storage.

In `esp-storage` 0.10.0, call `read`, `write`, and `capacity` directly on `FlashStorage` for byte storage, and use `read_nor`, `write_nor`, and `erase` for NOR flash operations. Enable the non-default `embedded-storage` feature if your code uses its traits, keeping any existing dependency features.

```toml
[dependencies]
esp-storage = { version = "0.10", features = ["embedded-storage"] }
```

### Removed Cargo feature gates

Source: flash-storage.

When upgrading to 0.6.0, remove `low-level`, `storage`, and `nor-flash` from the dependency's feature list. The corresponding APIs are available unconditionally in 0.6.0.

## Encryption, multicore access, and erase validation

### Encrypted flash I/O

Source: flash-storage.

In 0.10.0, use `flash_encryption()` to check whether the eFuses enable flash encryption and `FlashStorage::read_encrypted` and `FlashStorage::write_encrypted` for transparent encrypted I/O. Encrypted reads and writes work on ESP32 without hanging.

### Multicore flash access

Source: flash-storage.

`esp-storage` 0.8.0 introduced strategies for coordinating flash access across cores. From 0.10.0, `FlashStorage::read_encrypted` also follows the multicore strategy and can return `OtherCoreRunning`.

### Erase range validation

Source: flash-storage.

In 0.10.0, `FlashStorage::erase` rejects ranges where `to < from`.

## Build requirements and formatting

### Build optimization levels

Source: flash-storage.

`esp-storage` 0.10.0 builds with any Cargo `opt-level`, including `0`.

### Rust toolchain requirements

Source: flash-storage.

`esp-storage` 0.5.0 requires Rust 1.84. Version 0.6.0 moves to edition 2024 and requires Rust 1.86.

### defmt formatting

Source: flash-storage.

Enable the `defmt` feature from 0.8.0 to format `FlashStorage` and `FlashStorageError` with defmt. The integration uses `defmt` 1.1 from 0.10.0.

## Chip and capacity support

### Supported chips

Source: flash-storage.

`esp-storage` 0.9.0 adds ESP32-C5 and ESP32-C61 support. Version 0.10.0 adds ESP32-P4 and ESP32-S31.

### 32 MB flash support

Source: flash-storage.

`esp-storage` supports 32 MB flash starting in 0.5.0.
