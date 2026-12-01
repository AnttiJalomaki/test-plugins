# Runtime linking and trap handlers

The versions in this reference refer to `riscv-rt`.

## Linker boundary symbols

In custom linker scripts for 0.14.0, add a second leading underscore to
`_sdata`, `_edata`, `_idata`, `_sbss`, `_ebss`, `_sheap`, `_eheap`, `_estack`,
and `_sstack`. Keep `_stext` as the configurable text start with `__stext`
at the same address. Use `__etext`, `__srodata`, and `__erodata` for the text
end and read-only data bounds.

## Heap address and alignment

From 0.14.0, use `riscv_rt::heap_start()` to initialize an allocator because
`__sheap` is private. The linker aligns `.heap` to four bytes.

## RAM initialization bounds

From 0.14.0, the linker defines `__edata` and `__ebss` outside their
respective output sections, so custom sections can be included in the
ranges that startup copies or zeroes.

## Uninitialized storage

Place data that should survive RAM initialization in `.uninit`, which the
runtime linker script places in `REGION_BSS` (since 0.16.0).

## Retired startup sections

Version 0.14.0 removes `.init.rust` and drops references to `eh_frame`
from the default linker template. Version 0.15.0 removes `.init.trap`.

## Optional linker inputs

From 0.15.0, enable `device` or `memory` to have `link.x` include `device.x`
or `memory.x`, respectively. Enable both when supplying both scripts for
inclusion.

```toml
[dependencies]
riscv-rt = { version = "0.15", features = ["device", "memory"] }
```

## Linker defaults for startup and trap hooks

Use linker `PROVIDE` definitions for the runtime fallbacks when
maintaining a custom `link.x` for 0.15.0. The early boot trap hook
`_pre_init_trap` defaults to `_default_abort`, and both `_default_abort`
and `_default_start_trap` are four-byte aligned.

```ld
PROVIDE(abort = _default_abort);
PROVIDE(DefaultHandler = abort);
PROVIDE(ExceptionHandler = abort);
PROVIDE(_pre_init_trap = _default_abort);
PROVIDE(_start_trap = _default_start_trap);
PROVIDE(_setup_interrupts = _default_setup_interrupts);
PROVIDE(_mp_hook = _default_mp_hook);
```

## Application code placement

From 0.16.0, the linker can place `main` and `abort` away from `_start`,
allowing application code to run from RAM with `.init` in flash or ROM.

## Linker architecture width

From 0.17.1, the build script passes `ARCH_WIDTH` to the linker template
in bytes, so width-dependent expressions receive 4 on RV32 and 8 on RV64.

## Custom trap dispatch

Versions 0.13.0 through 0.17.x use `no-exceptions` and `no-interrupts` to
omit the default `_dispatch_exception` and `_dispatch_core_interrupt`
implementations, respectively. From 0.15.0, the corresponding standard
handler references are also omitted from the linker script. Version
0.18.0 deprecates the original feature names in favor of
`custom-exceptions` and `custom-interrupts`, respectively.

## Vectored handler generation

Enable `v-trap` for vectored interrupt handling and for
`#[riscv_rt::core_interrupt]` and `#[riscv_rt::exception]` to generate their
corresponding traps (since 0.13.0). From 0.14.0, `RISCV_RT_BASE_ISA`
configures macro generation for the base ISA, such as RV32I or RV32E.
Version 0.17.0 requires it for vectored core-interrupt trap generation.

## Handler ABI

The exception, core-interrupt, and external-interrupt attributes accept
`extern "C"` handler functions from 0.16.0.

## Default trap prelude

Enable `pre-default-start-trap` to run custom code before
`_default_start_trap` (since 0.16.0).

## Hart-specific interrupt setup

From 0.18.0, enable `custom-setup-interrupts` to omit the default
`_setup_interrupts` and make `#[riscv_rt::setup_interrupts]` available.
The replacement can take one `usize` argument containing the running
hart's ID.
