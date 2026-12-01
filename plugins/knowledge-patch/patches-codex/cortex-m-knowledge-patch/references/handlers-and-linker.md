# Handlers and linker configuration

## Lint expectations on handlers

Since `cortex-m-rt` 0.7.5, entry and interrupt handlers accept the Rust
`#[expect(...)]` lint attribute (batch `0.7.6-runtime`).

## Interrupt capacity on Armv8-M

Since `cortex-m-rt` 0.7.5, the runtime supports up to 496 interrupts on Armv8-M
targets (batch `0.7.6-runtime`).

## Place the user HardFault handler

Since `cortex-m-rt` 0.7.5, the user handler symbol `_HardFault` is placed in
`.HardFault.user` (batch `0.7.6-runtime`). Match this input section in custom
linker scripts that place the handler explicitly.

## Install a direct HardFault handler

Since `cortex-m-rt` 0.7.4, use `#[exception(trampoline = false)]` to install a
HardFault handler directly (batch `0.7.6-runtime`). The default trampoline
passes an exception frame to the handler.

```rust
use cortex_m_rt::exception;

#[exception(trampoline = false)]
unsafe fn HardFault() -> ! {
    loop {
        core::hint::spin_loop();
    }
}
```

## Align the start of text

In `cortex-m-rt` 0.7.7, the default `_stext` meets the `.text` section's
alignment requirement (batch
`2026-09-rust-embedded-cortex-m-release-notes`). If you explicitly override
`_stext`, choose an address that meets that requirement to avoid lld's
section-alignment warning.
