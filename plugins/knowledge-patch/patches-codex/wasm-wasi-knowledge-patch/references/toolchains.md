# Initial WASI Async Toolchain

## Run existing components with an async runtime

Existing 0.2 components can keep using their 0.2 imports. A 0.3 runtime can
implement those imports with 0.3 primitives at the host boundary.
`wasmtime serve` supports both versions from the same executable by
dispatching per component. (Source batch: `wasi-0.3-guide`.)

## Select runtime and binding tools

For WASI 0.3, use the following tools. (Source batch: `wasi-0.3-guide`.)

| Tool | Requirement or behavior |
| --- | --- |
| Wasmtime | Use 46 or later; WASI 0.3 and `component-model-async` are enabled by default. |
| `wkg` | Use 0.15 or later to fetch the 0.3 packages. |
| `wit-bindgen` | Use 0.46 or later and its `async` feature to generate bindings. |
| jco | Use `preview3-shim` for JavaScript hosts. |

Rust builds with `wit-bindgen` 0.58 require nightly because stable Rust
bundles an older `wasm-component-ld` that cannot link that 0.3 output.

Rust provides WASI 0.3 bindings in the `wasip3` crate. jco's WASI 0.3 shim
for Node.js is experimental. Most other toolchains still target WASI 0.2.
(Source batch: `wasi-releases`.)
[Language support](https://wasi.dev/languages)

## Meet cumulative Component Model requirements

WASI WIT interfaces can use `implements` and `map<K, V>` starting with
0.3.1. Both runtimes and toolchains must support both features to be
compatible with WASI 0.3.1 or later. (Source batch: `wasi-0.3.1`.)

Runtimes and toolchains implementing a WASI version must support the
ungated Component Model features and every feature adopted through that
version, including features still unused by the WASI APIs. WASI 0.3.1 adds
a requirement to support `external-id` on plain-named interface imports
and exports. (Source batch: `wasi-releases`.)
[Adoption record](https://github.com/WebAssembly/WASI/blob/main/docs/ComponentModelFeatures.md)

## Use gated features in stable WASI APIs

A stable WASI API marked `@since` can depend on a gated Component Model
feature only after the WASI Subgroup adopts it. Use unadopted features in
prerelease versions or in proposals that have yet to ship in a stable WASI
release. (Source batch: `wasi-releases`.)
[Adoption process](https://github.com/WebAssembly/WASI/blob/main/CONTRIBUTING.md#adopting-component-model-features)

## Pin the original Preview 2 WIT definitions

The WASI repository collected the released `@0.2.0` WIT definitions under
`preview2/`. Pin the repository to
`256b651a3108610c076a12ec1915d9f9ca46e6b9` to generate bindings against the
original release definitions. (Source batch: `wasi-0.2.0-update-2`.)

## Test runtime conformance

Use `wasi-testsuite` to test WASI 0.1 and 0.3 interfaces across runtimes.
Its runner provides adapters for Wasmtime, jco, and WAMR, among others.
(Source batch: `wasi-releases`.)
[Test suite](https://github.com/WebAssembly/wasi-testsuite)
