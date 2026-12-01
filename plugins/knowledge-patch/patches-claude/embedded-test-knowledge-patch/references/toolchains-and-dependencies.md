# Toolchains, dependencies, and panic handling

## Rust version requirements

The minimum supported Rust version rose to 1.88 in embedded-test 0.7.2.

Stable Rust became supported in 0.2.2 when the crate stopped requiring
`trait_alias`.

## Rust Analyzer Run Test

Version 0.7.2 supports the rust-analyzer **Run Test** button.
Register the `rust_analyzer` cfg in your `build.rs`.

```rust
fn main() {
    println!("cargo::rustc-check-cfg=cfg(rust_analyzer)");
}
```

## Panic handler and defmt

Version 0.4.0 added the built-in handler through the default-enabled
`panic-handler` feature.

The `defmt` dependency moved from 0.3.8 to 1 in embedded-test 0.6.1.
Version 0.6.2 dropped `defmt::Display2Format` from the panic-handler
guidance.

## Dependency feature defaults

Version 0.6.2 updated `serde-json-core` to 0.6 and stopped enabling the
default features of `heapless` and `serde-json-core`.
