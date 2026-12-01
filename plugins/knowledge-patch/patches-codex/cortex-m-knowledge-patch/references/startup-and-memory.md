# Runtime startup and memory

The guidance in this reference is attributed to batch `0.7.6-runtime`.

## Toolchain requirement

`cortex-m-rt` 0.7.6 uses the Rust 2024 edition and requires Rust 1.85 or newer.

## Deprecated startup hook

The `#[pre_init]` startup hook is deprecated in 0.7.6. Existing uses produce
deprecation warnings.

## Set the main stack limit at reset

Enable `set_msplim` to initialize the Main Stack Pointer Limit register
(MSPLIM) at reset. The linker also exposes `_stack_end` since 0.7.5 for custom
stack-limit setup.

```toml
[dependencies]
cortex-m-rt = { version = "0.7.6", features = ["set_msplim"] }
```

## Bootloader-initialized `.data`

Enable `skip-data-copy` when the bootloader has already copied `.data` to its
runtime address and the original load address may be inaccessible after
handoff. The runtime skips that copy during reset.

```toml
[dependencies]
cortex-m-rt = { version = "0.7.6", features = ["skip-data-copy"] }
```

## Paint the stack to inspect its use

Since 0.7.5, `paint-stack` fills the entire stack with a fixed value at startup
so you can inspect how much stack has been used.

```toml
[dependencies]
cortex-m-rt = { version = "0.7.6", features = ["paint-stack"] }
```

## Initialize RAM for hardware error detection

Enable `zero-init-ram`, introduced in 0.7.4, when hardware error detection
requires RAM to be initialized at startup.

```toml
[dependencies]
cortex-m-rt = { version = "0.7.6", features = ["zero-init-ram"] }
```
