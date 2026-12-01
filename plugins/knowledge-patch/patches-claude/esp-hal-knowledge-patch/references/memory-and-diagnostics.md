# PSRAM, allocation, memory placement, and diagnostics

## PSRAM initialization and allocator integration

### Automatic PSRAM initialization

_esp-hal 0.23.0._

With `quad-psram` or `octal-psram` enabled, startup initializes PSRAM using the settings in `esp_hal::Config`. Use `esp_hal::psram::psram_raw_parts` to obtain the memory region for an allocator after the removal of `psram_range`.

### PSRAM features and chip settings

_esp-hal 1.0.0._

Enable the `psram` feature and select `quad` or `octal` with `ESP_HAL_CONFIG_PSRAM_MODE`. ESP32 supports up to 4 MiB and exposes `PsramConfig::psram_vaddr_mode`, and ESP32-S3 uses an `Option` for `PsramConfig::core_clock`.

### PSRAM driver and allocator

_esp-hal 1.1.0._

Replace the `psram` Cargo feature with the `Psram` driver. Use `Psram::raw_parts` in place of `esp_hal::psram::psram_raw_parts` to get the memory region, or use `esp_alloc::psram_allocator!` to initialize the allocator.

### ESP32-S3 PSRAM mode

_esp-hal 1.1.0._

Remove `ESP_HAL_CONFIG_PSRAM_MODE` and use the ESP32-S3 driver's `PsramMode`, which defaults to `Auto` and detects Quad or Octal SPI PSRAM. If PSRAM detection fails, SPI1 is left uninitialized.

### PSRAM allocator inputs

_allocation-and-diagnostics._

`esp_alloc::psram_allocator!` accepts an explicit PSRAM configuration or an already configured `Psram` driver.

## Memory placement and linker integration

### RAM placement

_esp-hal 1.0.0._

Use the stable `#[ram(reclaimed)]` attribute for the `.dram2_uninit` section and enable `unstable` for other `ram` options. Configure driver placement with `ESP_HAL_CONFIG_PLACE_SPI_MASTER_DRIVER_IN_RAM` (the renamed SPI setting) or `ESP_HAL_CONFIG_PLACE_RMT_DRIVER_IN_RAM`.

### Reclaimed data-cache memory

_configuration-and-macros._

Use `#[ram(unstable(dcache_reclaimed))]` from `esp-hal-procmacros` 0.23 to place storage in memory left unused by the data cache.

```rust
#[esp_hal::ram(unstable(dcache_reclaimed))]
static mut BUFFER: core::mem::MaybeUninit<[u8; 1024]> = core::mem::MaybeUninit::uninit();
```

### Linker script hooks and ESP32-S3 memory regions

_esp-hal 1.1.0._

The HAL supports hooks into linker scripts, and the ESP32-S3 linker regions `irom_seg` and `drom_seg` each expand from 4 MB to 32 MB.

### Heap allocator macro attributes

_allocation-and-diagnostics._

Pass buffer attributes before `size:` in `esp_alloc::heap_allocator!`.

```rust
esp_alloc::heap_allocator!(#[esp_hal::ram(reclaimed)] size: 64000);
```

## Allocator selection, capabilities, and hooks

### Memory-specific allocation on stable Rust

_allocation-and-diagnostics._

Use `AnyMemory`, `InternalMemory`, or `ExternalMemory` with `allocator_api2` collections to choose where an individual collection allocates on stable Rust.

```rust
let mut bytes = allocator_api2::vec::Vec::new_in(esp_alloc::InternalMemory);
bytes.push(0_u8);
```

### DMA buffer alignment

_allocation-and-diagnostics._

Use `DmaCompatibleInternalMemory` or `DmaCompatibleExternalMemory` when a buffer needs DMA-compatible alignment in the corresponding memory region.

### Chip selection and the Rust global allocator

_allocation-and-diagnostics._

Starting with `esp-alloc` 0.11, select a chip through Cargo features. The default `global-allocator` feature installs the Rust global allocator, so disable default features if your application supplies its own.

```toml
[dependencies]
esp-alloc = { version = "0.11", default-features = false, features = ["esp32s3"] }
```

### C allocation functions

_allocation-and-diagnostics._

The default `compat` feature provides C allocation functions such as `malloc`, `calloc`, `realloc`, and `free`.

### Global heap algorithm

_allocation-and-diagnostics._

Set `ESP_ALLOC_CONFIG_HEAP_ALGORITHM` to select LLFF or TLSF for the global heap.

### Heap statistics

_allocation-and-diagnostics._

The structs returned through `esp_alloc::HEAP.stats()` now have public fields, so applications can read heap usage counters directly.

### Allocation hooks

_allocation-and-diagnostics._

Enable the `alloc-hooks` Cargo feature to use allocation callbacks. The allocator also re-exports `enumset` at `esp_alloc::export::enumset` for code that builds memory capability sets.

## Backtraces, panic handling, and exceptions

### Backtrace types

_allocation-and-diagnostics._

`esp-backtrace`'s `arch::backtrace` returns a `Backtrace`. Both `Backtrace` and `BacktraceFrame` implement `Clone` as of 0.19.

### Backtrace depth

_allocation-and-diagnostics._

Set `ESP_BACKTRACE_CONFIG_BACKTRACE_FRAMES` at build time to control stack trace length. Traces can continue through recursive calls.

```sh
ESP_BACKTRACE_CONFIG_BACKTRACE_FRAMES=16 cargo build
```

### Panic halting

_allocation-and-diagnostics._

Panic handling halts cores only when `halt-cores` is enabled. Select at most one of `halt-cores`, `custom-halt`, and `semihosting`.

### Exception handling and RISC-V panic dumps

_allocation-and-diagnostics._

Remove `exception-handler` from `esp-backtrace`'s Cargo features when upgrading to 0.18. On RISC-V, its panic handler prints a stack dump when `stack-frames` is disabled.

## Log timestamps, filtering, and critical sections

### Application-provided log timestamps

_allocation-and-diagnostics._

Enable `esp-println`'s `timestamp` feature and provide the `_esp_println_timestamp()` hook to supply timestamps. The hook also works with `defmt`.

```toml
[dependencies]
esp-println = { version = "0.18", features = ["esp32c3", "log-04", "timestamp"] }
```

### Log filtering

_allocation-and-diagnostics._

An explicitly set log level takes precedence over `ESP_LOG`, and logging rules no longer depend on their order.

### Critical sections during printing

_allocation-and-diagnostics._

With the `critical-section` feature enabled, the critical section now spans the entire `print!` invocation.

## Companion crate dependencies and targets

### Companion crate toolchain and defmt versions

_allocation-and-diagnostics._

`esp-alloc` 0.8, `esp-backtrace` 0.16, and `esp-println` 0.14 moved to Rust edition 2024 and require Rust 1.86. Their `defmt` integration moved to 1.0.

### Companion crate chip support

_allocation-and-diagnostics._

ESP32-C5 and ESP32-C61 are supported from `esp-alloc` 0.10, `esp-backtrace` 0.19, and `esp-println` 0.17. The subsequent versions 0.11, 0.20, and 0.18 add ESP32-P4 and ESP32-S31, with P4 revision 3.0 or later required by the two diagnostics crates and USB Serial/JTAG available on S31 through `esp-println`.
