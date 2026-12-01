# Platforms and tooling

## std linker configuration

Source batch: `2026-10-probe-rs-embedded-test-release-notes`.

Starting in `embedded-test` 0.7.3, `std` builds can omit the harness
linker script from their linker configuration.

## std linker compatibility

Source batch: `2026-12-embedded-test-documentation`.

In 0.7.3, the `std` feature supports macOS and toolchains that use
linkers such as MSVC.

## Xtensa semihosting

Source batch: `on-target-harness-and-runner`.

Version 0.4.0 added the `xtensa-semihosting` feature for Xtensa targets.

## Ariel OS support

Source batch: `on-target-harness-and-runner`.

Version 0.6.1 added Ariel OS support for on-target and host `std` test runs.

## Rust version requirements

Source batch: `on-target-harness-and-runner`.

Stable Rust became supported in 0.2.2 when the crate stopped requiring
`trait_alias`. The minimum supported Rust version rose to 1.88 in 0.7.2.

## rust-analyzer Run Test

Source batch: `on-target-harness-and-runner`.

Version 0.7.2 supports the rust-analyzer **Run Test** button.
Register the `rust_analyzer` cfg in your `build.rs`:

```rust
fn main() {
    println!("cargo::rustc-check-cfg=cfg(rust_analyzer)");
}
```
