# Backtraces, panic handling, and logging

## Backtrace types and depth

### Backtrace types

Source: allocation-and-diagnostics.

`esp-backtrace`'s `arch::backtrace` returns a `Backtrace`. Both `Backtrace` and `BacktraceFrame` implement `Clone` as of 0.19.

### Backtrace depth

Source: allocation-and-diagnostics.

Set `ESP_BACKTRACE_CONFIG_BACKTRACE_FRAMES` at build time to control stack trace length. Traces can continue through recursive calls.

```sh
ESP_BACKTRACE_CONFIG_BACKTRACE_FRAMES=16 cargo build
```

## Panic halting and exception handling

### Panic halting

Source: allocation-and-diagnostics.

Panic handling halts cores only when `halt-cores` is enabled. Select at most one of `halt-cores`, `custom-halt`, and `semihosting`.

### Exception handling and RISC-V panic dumps

Source: allocation-and-diagnostics.

Remove `exception-handler` from `esp-backtrace`'s Cargo features when upgrading to 0.18. On RISC-V, its panic handler prints a stack dump when `stack-frames` is disabled.

## Log timestamps, filtering, and printing

### Application-provided log timestamps

Source: allocation-and-diagnostics.

Enable `esp-println`'s `timestamp` feature and provide the `_esp_println_timestamp()` hook to supply timestamps. The hook also works with `defmt`.

```toml
[dependencies]
esp-println = { version = "0.18", features = ["esp32c3", "log-04", "timestamp"] }
```

### Log filtering

Source: allocation-and-diagnostics.

An explicitly set log level takes precedence over `ESP_LOG`, and logging rules no longer depend on their order.

### Critical sections during printing

Source: allocation-and-diagnostics.

With the `critical-section` feature enabled, the critical section now spans the entire `print!` invocation.

## Companion crate requirements and chip support

### Companion crate toolchain and defmt versions

Source: allocation-and-diagnostics.

`esp-alloc` 0.8, `esp-backtrace` 0.16, and `esp-println` 0.14 moved to Rust edition 2024 and require Rust 1.86. Their `defmt` integration moved to 1.0.

### Companion crate chip support

Source: allocation-and-diagnostics.

ESP32-C5 and ESP32-C61 are supported from `esp-alloc` 0.10, `esp-backtrace` 0.19, and `esp-println` 0.17. The subsequent versions 0.11, 0.20, and 0.18 add ESP32-P4 and ESP32-S31, with P4 revision 3.0 or later required by the two diagnostics crates and USB Serial/JTAG available on S31 through `esp-println`.
