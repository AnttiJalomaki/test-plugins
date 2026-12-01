# Flash operations and flash algorithm APIs

## Selecting flash contents and algorithms

### Section exclusions when flashing

(0.28.0) Use `--skip-section .my_section` on a flashing command to omit that section from programming.

### Chip erase with cargo-flash

(0.30.0) Pass `--chip-erase` to `cargo flash` to request a whole-chip erase when flashing.

### Flash algorithm selection

(0.31.0) Use `--prefer-flash-algorithm` to override the flash algorithm selected for a memory region.

### Target-assisted flash blank checks

(0.29.0) probe-rs can call a flash algorithm's `BlankCheck` routine on the target to determine whether flash is erased. This supports parts with ECC flash, where a memory comparison can give the wrong result.

### Flash verification on multicore targets

(0.30.0) Flash verification now uses the core associated with the flash operation, including when that core has an index other than zero.

## Flash progress and erase API migrations

### Flash progress API

(0.28.0) `DownloadOptions<'p>` and `FlashProgress<'p>` now carry a lifetime so progress reporting can borrow short-lived data. Update `ProgressEvent` handlers for the unified phase events, which now cover flash content verification.

### Flash progress callbacks

(0.30.0) `FlashProgress` wraps an `FnMut` callback, allowing it to update captured state. It has lost its `Clone` implementation, and flasher APIs now take it by mutable reference (`&mut progress`).

### Flash erase and blank-check ranges

(0.30.0) Use `flashing::erase` in place of `erase_sectors`. Supply address ranges to `flashing::erase` and `flashing::blank_check` when selecting the flash area.

### Flash-loader RTT output

(0.31.0) Use `--read-flasher-rtt` to collect RTT output from the flash loader. A flash algorithm's `rtt_poll_interval` defaults to 20 ms. Library callers can use `FlashLoader::read_rtt_output` and must supply a `read_flasher_rtt` argument to `probe_rs::flashing::{erase, erase_all, run_blank_check}`.

## Flash algorithm metadata and vendor functions

### Flash algorithm template fields

(0.29.0) Flash algorithm generation now preserves extra fields such as `stack_size` from `template.yaml`.

### ESP32 flash-size detection

(0.31.0) ESP32 flash-size detection runs as a custom flash algorithm function. The ESP32-specific Xtensa and RISC-V `detect_flash_size` debug sequence now takes a reference to `Core` in place of a reference to `Session`.

### Vendor-specific flash functions

(0.32.0) Replace the ESP32-specific `pc_flash_size` field in flash algorithm YAML with a `FlashSize` entry in `vendor_functions`. `target-gen` extracts ELF symbols such as `VendorFunc_FlashSize` as vendor function entry points.

```yaml
vendor_functions:
  FlashSize: 0x100
```

### Flash types and errors

(0.32.0) `ActiveFlasher` is public, and `RawFlashAlgorithm` no longer implements `Hash`. The `name` field of `FlashError::RoutineCallFailed` is now a `String`, and calls to undefined vendor functions return `FlashError::VendorFunctionMissing`.

### Flash page sizes

(0.32.0) The MCXA25x, MCXA26x, MCXA27x, and MCXA5xx algorithms use 4096-byte pages. The EFM32PG1B algorithm uses 8192-byte pages.
