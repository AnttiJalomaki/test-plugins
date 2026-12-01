# Semihosting I/O

These items concern `cortex-m-semihosting` and derive from source batch
`0.6.0-semihosting`.

## Migrate printing calls

From 0.4.0 onward, printing macros discard I/O errors and return `()`.
When upgrading from 0.3.7, where these macros return `Result`, remove
`?` and `.unwrap()` from their calls.

```rust
cortex_m_semihosting::hprintln!("value: {}", 42);
```

## Use the common host stream type

Version 0.4.0 merged `HStdout` and `HStderr` into
`cortex_m_semihosting::hio::HostStream`. Use `HostStream` in type
annotations and function signatures for either host stream.

## Disable all semihosting calls

Enable the `no-semihosting` Cargo feature to disable all semihosting calls.

```toml
[dependencies]
cortex-m-semihosting = { version = "0.6.0", features = ["no-semihosting"] }
```

## Write debug output to host stderr

The crate's `dbg!` macro sends output to host stderr through `heprintln!`.

```rust
cortex_m_semihosting::dbg!(2 + 2);
```
