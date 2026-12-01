# Core WebAssembly Standard and Semantics

## Locate the current core specification

From `wasm-2.0-update-2`: starting with Wasm 2.0, the W3C Candidate
Recommendation Draft serves as the current core standard and is updated in
place for subsequent language versions. The upstream specification includes
the latest corrections.

- [W3C draft](https://www.w3.org/TR/wasm-core-2/)
- [Upstream specification](https://webassembly.github.io/spec/)

## Declare 64-bit addresses

From `wasm-3.0`: memories and tables can declare `i64` as their address type.
On the web, each 64-bit memory is capped at 16 GiB.

## Dispatch exceptions to branch labels

From `wasm-3.0`: an exception handler is a block with a dispatch list mapping
tags to branch labels and can specify a catch-all label. A tag declares the
types of the payload passed to its matching handler.

## Apply the deterministic execution profile

From `wasm-3.0`: engines that implement the deterministic profile use
prescribed behavior for otherwise nondeterministic instruction results,
including generated floating-point NaNs and relaxed SIMD edge cases.

## Carry custom text annotations

From `wasm-3.0`: the text format can carry annotations analogous to binary
custom sections. Downstream standards can define their meaning, and a Wasm
implementation can ignore them.
