# Semihosting I/O

The guidance in this reference is attributed to batch `0.6.0-semihosting`.

## Toolchain requirement

`cortex-m-semihosting` 0.6.0 requires Rust 1.85.

## Remove the inline assembly feature

Since 0.5.0, the crate always uses inline assembly. Remove `inline-asm` from
the crate's Cargo feature list when upgrading.

## Update printing calls

From 0.4.0 onward, printing macros discard I/O errors and return `()`.
When upgrading from 0.3.7, where these macros return `Result`, remove `?`
and `.unwrap()` from their calls.

```rust
cortex_m_semihosting::hprintln!("value: {}", 42);
```

## Use the common host stream type

Version 0.4.0 merged `HStdout` and `HStderr` into
`cortex_m_semihosting::hio::HostStream`. Use `HostStream` in type annotations
and function signatures for either host stream.

## Supply I/O synchronization

Version 0.6.0 uses `critical_section::Mutex` to synchronize semihosting I/O.
Firmware that uses this I/O must provide a `critical-section` implementation
for its target.

## Disable semihosting calls

Enable the `no-semihosting` Cargo feature to disable all semihosting calls.

```toml
[dependencies]
cortex-m-semihosting = { version = "0.6.0", features = ["no-semihosting"] }
```

## Send debug output to host stderr

The crate's `dbg!` macro sends output to host stderr through `heprintln!`.

```rust
cortex_m_semihosting::dbg!(2 + 2);
```
