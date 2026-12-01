# Linking and memory

These linker changes belong to `riscv-rt`.

## Boundary symbols

In custom linker scripts for 0.14.0, add a second leading underscore to
`_sdata`, `_edata`, `_idata`, `_sbss`, `_ebss`, `_sheap`, `_eheap`, `_estack`,
and `_sstack`.

Keep `_stext` as the configurable text start with `__stext` at the same
address. Use `__etext`, `__srodata`, and `__erodata` for the text end and
read-only data bounds.

## Heap address and alignment

From 0.14.0, use `riscv_rt::heap_start()` to initialize an allocator
because `__sheap` is private. The linker aligns `.heap` to four bytes.

## RAM initialization bounds and uninitialized storage

From 0.14.0, the linker defines `__edata` and `__ebss` outside their
respective output sections, so custom sections can be included in the
ranges that startup copies or zeroes.

From 0.16.0, place data that should survive RAM initialization in `.uninit`,
which the runtime linker script places in `REGION_BSS`.

## Optional linker inputs

From 0.15.0, enable `device` or `memory` to have `link.x` include `device.x`
or `memory.x`, respectively. Enable both when supplying both scripts for
inclusion.

```toml
[dependencies]
riscv-rt = { version = "0.15", features = ["device", "memory"] }
```

## Startup and trap fallbacks

From 0.15.0, use linker `PROVIDE` definitions for runtime fallbacks when
maintaining a custom `link.x`:

```ld
PROVIDE(abort = _default_abort);
PROVIDE(DefaultHandler = abort);
PROVIDE(ExceptionHandler = abort);
PROVIDE(_pre_init_trap = _default_abort);
PROVIDE(_start_trap = _default_start_trap);
PROVIDE(_setup_interrupts = _default_setup_interrupts);
PROVIDE(_mp_hook = _default_mp_hook);
```

The early boot trap hook `_pre_init_trap` defaults to `_default_abort`.
Both `_default_abort` and `_default_start_trap` are four-byte aligned.

## Retired startup sections

Version 0.14.0 removes `.init.rust` and drops references to `eh_frame`
from the default linker template. Version 0.15.0 removes `.init.trap`.

## Per-hart stack allocation

From 0.16.0, the default stack allocation splits available stack space
evenly across the harts. Version 0.17.0 fixes that allocation for
multi-hart targets without the M extension.

## Application code placement

From 0.16.0, the linker can place `main` and `abort` away from `_start`,
allowing application code to run from RAM with `.init` in flash or ROM.

## Linker architecture width

From 0.17.1, the build script passes `ARCH_WIDTH` to the linker template
in bytes, so width-dependent expressions receive 4 on RV32 and 8 on RV64.
