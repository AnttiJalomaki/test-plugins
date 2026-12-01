# PSRAM, memory placement, and allocation

## PSRAM initialization, driver, and allocator

### Automatic PSRAM initialization

HAL 0.23.0.

With `quad-psram` or `octal-psram` enabled, startup initializes PSRAM using the settings in `esp_hal::Config`. Use `esp_hal::psram::psram_raw_parts` to obtain the memory region for an allocator after the removal of `psram_range`.

### PSRAM features and chip settings

HAL 1.0.0.

Enable the `psram` feature and select `quad` or `octal` with `ESP_HAL_CONFIG_PSRAM_MODE`. ESP32 supports up to 4 MiB and exposes `PsramConfig::psram_vaddr_mode`, and ESP32-S3 uses an `Option` for `PsramConfig::core_clock`.

### PSRAM driver and allocator

HAL 1.1.0.

Replace the `psram` Cargo feature with the `Psram` driver. Use `Psram::raw_parts` in place of `esp_hal::psram::psram_raw_parts` to get the memory region, or use `esp_alloc::psram_allocator!` to initialize the allocator.

### ESP32-S3 PSRAM mode

HAL 1.1.0.

Remove `ESP_HAL_CONFIG_PSRAM_MODE` and use the ESP32-S3 driver's `PsramMode`, which defaults to `Auto` and detects Quad or Octal SPI PSRAM. If PSRAM detection fails, SPI1 is left uninitialized.

### PSRAM allocator inputs

Source: allocation-and-diagnostics.

`esp_alloc::psram_allocator!` accepts an explicit PSRAM configuration or an already configured `Psram` driver.

## RAM placement and linker hooks

### RAM placement

HAL 1.0.0.

Use the stable `#[ram(reclaimed)]` attribute for the `.dram2_uninit` section and enable `unstable` for other `ram` options. Configure driver placement with `ESP_HAL_CONFIG_PLACE_SPI_MASTER_DRIVER_IN_RAM` (the renamed SPI setting) or `ESP_HAL_CONFIG_PLACE_RMT_DRIVER_IN_RAM`.

### Linker script hooks and ESP32-S3 memory regions

HAL 1.1.0.

The HAL supports hooks into linker scripts, and the ESP32-S3 linker regions `irom_seg` and `drom_seg` each expand from 4 MB to 32 MB.

### Reclaimed data-cache memory

Source: configuration-and-macros.

Use `#[ram(unstable(dcache_reclaimed))]` from `esp-hal-procmacros` 0.23 to place storage in memory left unused by the data cache.

```rust
#[esp_hal::ram(unstable(dcache_reclaimed))]
static mut BUFFER: core::mem::MaybeUninit<[u8; 1024]> = core::mem::MaybeUninit::uninit();
```

## Heap allocator macro attributes

Source: allocation-and-diagnostics.

Pass buffer attributes before `size:` in `esp_alloc::heap_allocator!`.

```rust
esp_alloc::heap_allocator!(#[esp_hal::ram(reclaimed)] size: 64000);
```

## Memory-specific allocation and DMA alignment

### Memory-specific allocation on stable Rust

Source: allocation-and-diagnostics.

Use `AnyMemory`, `InternalMemory`, or `ExternalMemory` with `allocator_api2` collections to choose where an individual collection allocates on stable Rust.

```rust
let mut bytes = allocator_api2::vec::Vec::new_in(esp_alloc::InternalMemory);
bytes.push(0_u8);
```

### DMA buffer alignment

Source: allocation-and-diagnostics.

Use `DmaCompatibleInternalMemory` or `DmaCompatibleExternalMemory` when a buffer needs DMA-compatible alignment in the corresponding memory region.

## Chip selection, Rust global allocation, and C allocation

### Chip selection and the Rust global allocator

Source: allocation-and-diagnostics.

Starting with `esp-alloc` 0.11, select a chip through Cargo features. The default `global-allocator` feature installs the Rust global allocator, so disable default features if your application supplies its own.

```toml
[dependencies]
esp-alloc = { version = "0.11", default-features = false, features = ["esp32s3"] }
```

### C allocation functions

Source: allocation-and-diagnostics.

The default `compat` feature provides C allocation functions such as `malloc`, `calloc`, `realloc`, and `free`.

## Heap algorithm, statistics, and allocation hooks

### Global heap algorithm

Source: allocation-and-diagnostics.

Set `ESP_ALLOC_CONFIG_HEAP_ALGORITHM` to select LLFF or TLSF for the global heap.

### Heap statistics

Source: allocation-and-diagnostics.

The structs returned through `esp_alloc::HEAP.stats()` now have public fields, so applications can read heap usage counters directly.

### Allocation hooks

Source: allocation-and-diagnostics.

Enable the `alloc-hooks` Cargo feature to use allocation callbacks. The allocator also re-exports `enumset` at `esp_alloc::export::enumset` for code that builds memory capability sets.
