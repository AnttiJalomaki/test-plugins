# Migration and critical sections

## Rust toolchain requirements

| Crate | Requirement | Source batch |
| --- | --- | --- |
| `cortex-m-semihosting` 0.6.0 | Rust 1.85 | `0.6.0-semihosting` |
| `cortex-m` 0.7.8 | Rust 2024 edition; Rust 1.85 or newer | `0.7.8-cortex-m` |
| `cortex-m-rt` 0.7.6 | Rust 2024 edition; Rust 1.85 or newer | `0.7.6-runtime` |

## Remove `inline-asm` from Cargo feature lists

For `cortex-m` 0.7.8, `inline-asm` has no effect and is slated for
removal in a future major release. Remove it from Cargo feature lists.
(Source batch: `0.7.8-cortex-m`.)

For `cortex-m-semihosting`, the crate always uses inline assembly since
0.5.0. Remove `inline-asm` from the crate's Cargo feature list when
upgrading. (Source batch: `0.6.0-semihosting`.)

## Deprecated startup hook

`#[pre_init]` is deprecated in `cortex-m-rt` 0.7.6. Existing uses produce
deprecation warnings. (Source batch: `0.7.6-runtime`.)

## Link `singleton!` with a critical-section implementation

The final binary must supply a `critical-section` implementation for
`singleton!` to link. A missing implementation can produce an undefined
`_critical_section_1_0_acquire` symbol.

Enable `critical-section-single-core` on privileged single-core targets
or choose a suitable implementation for your target, typically from its
HAL, with cross-core locking on multicore chips.

```toml
[dependencies]
cortex-m = { version = "0.7.8", features = ["critical-section-single-core"] }
```

Source batch: `0.7.8-cortex-m`.

## Synchronize semihosting I/O

`cortex-m-semihosting` 0.6.0 uses `critical_section::Mutex` to synchronize
semihosting I/O. Firmware using this I/O must provide a
`critical-section` implementation for its target.

Source batch: `0.6.0-semihosting`.
