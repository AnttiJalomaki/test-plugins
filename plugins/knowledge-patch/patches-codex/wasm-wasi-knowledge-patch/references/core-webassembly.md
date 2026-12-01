# Core WebAssembly

## Find the current core specification

Starting with Wasm 2.0, the W3C Candidate Recommendation Draft serves as the
current core standard and is updated in place for subsequent language
versions. The upstream specification includes the latest corrections.
(Source batch: `wasm-2.0-update-2`.)

[W3C draft](https://www.w3.org/TR/wasm-core-2/) ·
[Upstream specification](https://webassembly.github.io/spec/)

## Use 64-bit memories and tables

Memories and tables can declare `i64` as their address type. On the web,
each 64-bit memory is capped at 16 GiB. (Source batch: `wasm-3.0`.)

## Dispatch exceptions to labels

An exception handler is a block with a dispatch list mapping tags to branch
labels; it can also specify a catch-all label. A tag declares the types of
the payload passed to its matching handler. (Source batch: `wasm-3.0`.)

## Use the deterministic execution profile

Engines that implement the deterministic profile use prescribed behavior
for otherwise nondeterministic instruction results, including generated
floating-point NaNs and relaxed SIMD edge cases.
(Source batch: `wasm-3.0`.)

## Carry custom text annotations

The text format can carry annotations analogous to binary custom sections.
Downstream standards can define their meaning, and a Wasm implementation
can ignore them. (Source batch: `wasm-3.0`.)
