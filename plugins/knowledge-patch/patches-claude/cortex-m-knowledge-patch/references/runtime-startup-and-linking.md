# Runtime startup and linking

These items concern `cortex-m-rt`. Unless separately attributed, they
derive from source batch `0.7.6-runtime`.

## Set the main stack limit at reset

Enable `set_msplim` to initialize the Main Stack Pointer Limit register
(MSPLIM) at reset. The linker also exposes `_stack_end` since 0.7.5 for
custom stack-limit setup.

```toml
[dependencies]
cortex-m-rt = { version = "0.7.6", features = ["set_msplim"] }
```

## Use bootloader-initialized data

Enable `skip-data-copy` when the bootloader has already copied `.data`
to its runtime address and the original load address may be inaccessible
after handoff. The runtime skips that copy during reset.

```toml
[dependencies]
cortex-m-rt = { version = "0.7.6", features = ["skip-data-copy"] }
```

## Paint the stack to inspect use

Since 0.7.5, `paint-stack` fills the entire stack with a fixed value at
startup so you can inspect how much stack has been used.

```toml
[dependencies]
cortex-m-rt = { version = "0.7.6", features = ["paint-stack"] }
```

## Initialize RAM at startup

Enable `zero-init-ram`, introduced in 0.7.4, when hardware error detection
requires RAM to be initialized at startup.

```toml
[dependencies]
cortex-m-rt = { version = "0.7.6", features = ["zero-init-ram"] }
```

## Apply lint expectations to handlers

Since 0.7.5, entry and interrupt handlers accept the Rust `#[expect(...)]`
lint attribute.

## Use the Armv8-M interrupt capacity

Since 0.7.5, the runtime supports up to 496 interrupts on Armv8-M targets.

## Place the user HardFault handler

Since 0.7.5, the user handler symbol `_HardFault` is placed in
`.HardFault.user`. Match this input section in custom linker scripts that
place the handler explicitly.

## Install a direct HardFault handler

Since 0.7.4, use `#[exception(trampoline = false)]` to install a HardFault
handler directly. The default trampoline passes an exception frame to
the handler.

```rust
use cortex_m_rt::exception;

#[exception(trampoline = false)]
unsafe fn HardFault() -> ! {
    loop {
        core::hint::spin_loop();
    }
}
```

## Align an explicit text start address

In `cortex-m-rt` 0.7.7, the default `_stext` meets the `.text` section's
alignment requirement. If you explicitly override `_stext`, choose an
address that meets that requirement to avoid lld's section-alignment
warning.

Source batch: `2026-09-rust-embedded-cortex-m-release-notes`.
