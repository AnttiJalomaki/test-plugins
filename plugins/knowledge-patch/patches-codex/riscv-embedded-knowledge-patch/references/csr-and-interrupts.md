# CSR access and interrupts

## Write safety and removed operations

`riscv` 0.13.0 makes CSR write APIs `unsafe` by default. Review the register
and value at existing write call sites before wrapping the call in an
`unsafe` block.

When upgrading through `riscv` 0.11.0, remove calls to user-mode trap registers,
user-level interrupt fields and cause variants, and machine environment-call
delegation in `medeleg`. FCSR register operations are also removed.

From `riscv` 0.12.0, panicking APIs gain fallible counterparts for callers
that need to handle CSR errors.

## In-memory proxies and synthetic values

Use `Mstatus::update_*` and the `Mcounteren` update helpers for in-memory
edits before a separate CSR write (`riscv` 0.12.0–0.15.0).

From `riscv` 0.12.0, `Mstatus::from(usize)` and `Mcause::from(usize)` let tests
construct synthetic register values. In 0.15.0, `Mcause::from_bits` allows
all 64 bits to be set on RV64.

## Status fields and masks

In `riscv` 0.16.1, the `mstatus` and `sstatus` APIs gain helpers for UBE, VS,
UXL, and SXL. Corrected masks preserve all legal status bits. XS and SD
become read-only summaries, so remove writes to those fields.

## Pending-interrupt clearing

In `riscv` 0.15.0, the `Mip` and `Sip` proxies have read-only fields to
prevent read-modify-write updates from clearing interrupts that arrive
between the read and write. Use the `unsafe` atomic operation
`mip::clear_pending` or `sip::clear_pending` only when both the chip and
the interrupt source support it.

## Typed core-interrupt operations

In `riscv` 0.15.0, the `mie` and `sie` enable operations and the `mip` and
`sip` pending operations gain APIs based on `riscv_pac::CoreInterruptNumber`.
The `riscv::interrupt` module exposes `is_interrupt_enabled`,
`enable_interrupt`, `disable_interrupt`, and `is_interrupt_pending`.

## Privilege-specific nested interrupts

From `riscv` 0.11.0, both `riscv::interrupt::machine` and
`riscv::interrupt::supervisor` expose `nested` for interrupt handlers that
need to allow nested interrupts. The `riscv::interrupt` module re-exports
the machine API by default and the supervisor API when the `s-mode`
Cargo feature is enabled.

## CSR macros and counter writes

From `riscv` 0.12.0, macros in `riscv::register::macros` are available to
downstream crates. Version 0.14.0 adds `write_composite_csr` for 64-bit CSR
writes on 32-bit targets and write utilities for `mcycle` and `minstret`.

## Additional register support

The following register additions are in `riscv`:

| Release | Added support |
| --- | --- |
| 0.14.0 | `senvcfg`, `scontext`, `mconfigptr`, `mtval2` |
| 0.15.0 | `mseccfg`, `mseccfgh` |
| 0.16.0 (yanked) | `vstopi`, `Mtopi`, `miselect`, `mvien`, `mvienh`, `dcsr`, `dpc`, and the debug scratch registers |
| 0.16.1 | `mtopei`, `siselect`, `vsiselect`, `stopi`, and `pmpaddr16` through `pmpaddr63` |

## Trait and macro imports

The migration from `riscv-pac` to `riscv-types`, introduced in the yanked
`riscv` 0.16.0 release, requires updated trait imports and Rust 1.81 or later.
In `riscv` 0.16.1, the crate re-exports only `pac_enum` from `riscv-macros`.
For the feature requirement on generated traps, see
[trap handling](trap-handling.md#opt-in-trap-generation).

## Built-in target configuration

`riscv` 0.15.0 removes the build script that supplied the custom `cfg(riscv)`
flag. Replace it with the built-in architecture check:

```rust
#[cfg(any(target_arch = "riscv32", target_arch = "riscv64"))]
use riscv::register;
```
