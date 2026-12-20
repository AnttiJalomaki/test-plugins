# Targets, Linkers, and Toolchains

## Target support and platform defaults

### LSX on LoongArch Linux
Version boundary: Changed in 1.84.0

LoongArch Linux targets now enable the LSX target feature by default.

Source: <https://releases.rs/docs/1.84.0/#compatibility-notes>

### Solaris minimum version
Version boundary: Changed in 1.85.0

`sparcv9-sun-solaris` and `x86_64-pc-solaris` now target Solaris 11.4 or newer.

Source: <https://releases.rs/docs/1.85.0/#compatibility-notes>

### AIX code model default
Version boundary: Changed in 1.85.0

`powerpc64-ibm-aix` now defaults to the large code model.

Source: <https://releases.rs/docs/1.85.0/#compatibility-notes>

### Host tools for little-endian PowerPC64 musl
Version boundary: Changed in 1.85.0

`powerpc64le-unknown-linux-musl` is now Tier 2 with host tools.

Source: <https://releases.rs/docs/1.85.0/#platform-support>

### SSE2 on hard-float i686 targets
Version boundary: Changed in 1.86.0

SSE2 is now required on 32-bit i686 hard-float targets. Disabling it warns and will eventually be a hard error. Use an i586 target for pre-SSE2 32-bit x86.

Source: <https://releases.rs/docs/1.86.0/>

### i586 Windows MSVC target
Version boundary: Deprecated in 1.86.0

The Tier 2 `i586-pc-windows-msvc` target is scheduled for removal in 1.87.0. Users of this target should migrate to `i686-pc-windows-msvc` before that release.

Source: <https://blog.rust-lang.org/2025/04/03/Rust-1.86.0/>

### 32-bit Windows GNU target support
Version boundary: Changed in 1.88.0

`i686-pc-windows-gnu` is now Tier 2. Rustup still distributes the compiler and standard library for this target.

Source: <https://blog.rust-lang.org/2025/06/26/Rust-1.88.0/>

### Apple simulator and Mac Catalyst cfgs
Version boundary: Added in 1.91.0

Use `#[cfg(target_env = "sim")]` for simulators and `#[cfg(target_env = "macabi")]` for Mac Catalyst. These replace the `target_abi` cfgs with the same values.

Source: <https://releases.rs/docs/1.91.0/>

### Windows GNU LLVM host tools
Version boundary: Changed in 1.91.0

`aarch64-pc-windows-gnullvm` and `x86_64-pc-windows-gnullvm` are now Tier 2 with host tools. `llvm-tools` and MSI installers will arrive in future releases.

Source: <https://releases.rs/docs/1.91.0/>

### Custom JSON target specs require nightly
Version boundary: Changed in 1.95.0

Passing a custom JSON target spec to `rustc` now requires nightly with `-Z unstable-options`. Cargo’s nightly `-Z json-target-spec` flag passes that option to `rustc` automatically when needed.

Source: <https://releases.rs/docs/1.95.0/>

### Tier 2 support for PowerPC64 musl and Apple targets
Version boundary: Changed in 1.95.0

`powerpc64-unknown-linux-musl` is now Tier 2 with host tools. `aarch64-apple-tvos`, `aarch64-apple-watchos`, and `aarch64-apple-visionos` and their `-sim` variants are now Tier 2.

Source: <https://releases.rs/docs/1.95.0/>

### ABI field for AArch64 soft-float target specs
Version boundary: Changed in 1.96.0

A custom AArch64 soft-float JSON target spec must set `"rustc_abi": "softfloat"`.

Source: <https://releases.rs/docs/1.96.0/>

### Conditional compilation for atomic alignment
Version boundary: Added in 1.97.0

Stable code can use `#[cfg(target_has_atomic_primitive_alignment = "64")]` to select targets where 64-bit atomics and their corresponding primitive integers have the same alignment.

Source: <https://releases.rs/docs/1.97.0/>

### Tier 2 support for bare-metal Arm targets
Version boundary: Changed in 1.98.0

`thumbv7a-none-eabi`, `thumbv7a-none-eabihf`, `thumbv7r-none-eabi`, `thumbv7r-none-eabihf`, and `thumbv8r-none-eabihf` are now Tier 2 targets.

Source: <https://releases.rs/docs/1.98.0/>

## Linking, musl, and platform SDKs

### Windows standard library link to advapi32
Version boundary: Changed in 1.87.0

On Windows targets other than `win7`, the standard library no longer links `advapi32`. Code that relied on this link, such as a C library, may need to link `advapi32` explicitly.

Source: <https://releases.rs/docs/1.87.0/>

### Dynamic linking by default on Tier 3 musl targets
Version boundary: Changed in 1.90.0

The affected targets now link dynamically by default. They are `mips64-unknown-linux-muslabi64`, `powerpc64-unknown-linux-musl`, `powerpc-unknown-linux-musl`, `powerpc-unknown-linux-muslspe`, `riscv32gc-unknown-linux-musl`, `s390x-unknown-linux-musl`, and `thumbv7neon-unknown-linux-musleabihf`.

Source: <https://releases.rs/docs/1.90.0/>

### Apple SDK selection when linking with cc
Version boundary: Changed in 1.91.0

When linking with `cc` on Apple targets, rustc now always supplies the SDK root via `SDKROOT`. Libraries in `/usr/local/lib` may stop linking automatically, so if your crate relies on that directory, explicitly add it to the search path in `build.rs`.

```rust
fn main() {
    println!("cargo::rustc-link-search=/usr/local/lib");
}
```

Source: <https://releases.rs/docs/1.91.0/>

### Unwind tables for aborting Linux builds
Version boundary: Changed in 1.92.0

On Linux, rustc emits unwind tables by default even with `-C panic=abort`, allowing backtraces to work. Use `-C force-unwind-tables=no` to omit the tables.

Source: <https://blog.rust-lang.org/2025/12/11/Rust-1.92.0/>

### Dynamic linking on little-endian MIPS64 musl
Version boundary: Changed in 1.92.0

The `mips64el-unknown-linux-muslabi64` target now links dynamically by default.

Source: <https://releases.rs/docs/1.92.0/>

### Bundled musl 1.2.5
Version boundary: Changed in 1.93.0

All `*-linux-musl` targets now ship musl 1.2.5, primarily affecting static builds for `x86_64`, `aarch64`, and `powerpc64le`. The update removes legacy symbols that the `libc` crate stopped relying on in 0.2.146.

Source: <https://blog.rust-lang.org/2026/01/22/Rust-1.93.0/>

### Emscripten unwinding ABI
Version boundary: Changed in 1.93.0

On Emscripten, `-C panic=unwind` now uses the WebAssembly exception handling ABI, so pass `-fwasm-exceptions` to the linker when linking C or C++ object files with Rust object files. Nightly can still select the previous JavaScript ABI with `-Zwasm-emscripten-eh=false -Zbuild-std` until that fallback is removed in a future release.

Source: <https://releases.rs/docs/1.93.0/>

### Emscripten exception handling
Version boundary: Changed in 1.98.0

Emscripten now always uses the WebAssembly exception handling ABI. The `-Zemscripten-wasm-eh=false` switch for JavaScript exceptions has been removed.

Source: <https://releases.rs/docs/1.98.0/>

### Undefined WebAssembly symbols are link errors
Version boundary: Changed in 1.96.0

WebAssembly targets now fail to link on undefined symbols by default. To keep importing undefined symbols from `env`, pass `RUSTFLAGS=-Clink-arg=--allow-undefined` or mark an individual extern block with `#[link(wasm_import_module = "env")]`.

Source: <https://blog.rust-lang.org/2026/05/28/Rust-1.96.0/>

### Linker output on successful builds
Version boundary: Changed in 1.97.0

Rustc now emits linker output from successful links through the warn-by-default `linker_messages` lint, after filtering known false positives and intentional messages. The `warnings` lint group currently leaves its level untouched.

```toml
# Cargo.toml
[lints.rust]
linker_messages = "allow"
```

Source: <https://blog.rust-lang.org/2026/07/09/Rust-1.97.0/>

## Compiler flags, LLVM, and path remapping

### Polymorphization flag
Version boundary: Removed in 1.85.0

Rustc no longer accepts the unstable `-Zpolymorphize` flag.

Source: <https://releases.rs/docs/1.85.0/#compiler>

### Rustc optimization shorthand
Version boundary: Changed in 1.86.0

`rustc -O` now selects `-C opt-level=3`, matching Cargo's default release optimization level.

Source: <https://releases.rs/docs/1.86.0/>

### DWARF version selection
Version boundary: Added in 1.88.0

The stable `-C dwarf-version` flag selects which DWARF version rustc emits, as in `rustc -g -C dwarf-version=4 main.rs`.

Source: <https://releases.rs/docs/1.88.0/>

### Minimum external LLVM version
Version boundary: Changed in 1.88.0

Building rustc against an external LLVM now requires LLVM 19 or newer.

Source: <https://releases.rs/docs/1.88.0/>

### Minimum external LLVM version
Version boundary: Changed in 1.92.0

Building rustc against an external LLVM now requires LLVM 20 or newer.

Source: <https://releases.rs/docs/1.92.0/>

### Minimum external LLVM version
Version boundary: Changed in 1.96.0

Building rustc against an external LLVM now requires LLVM 21 or newer.

Source: <https://releases.rs/docs/1.96.0/>

### Rustc jump table control
Version boundary: Added in 1.93.0

Use the stable `-C jump-tables=no` flag to disable jump tables. It replaces the unstable `-Zno-jump-tables`.

Source: <https://releases.rs/docs/1.93.0/>

### Paths emitted by the compiler
Version boundary: Changed in 1.94.0

Compiler-emitted paths now preserve whether the input paths were relative and honor the original `--remap-path-prefix` mappings. In Cargo builds, downstream diagnostics now show relative paths for local path dependencies and workspace members.

Source: <https://releases.rs/docs/1.94.0/>

### Path remapping scope
Version boundary: Added in 1.95.0

Stable `rustc` accepts `--remap-path-scope` to control which paths in the resulting binary are remapped.

Source: <https://releases.rs/docs/1.95.0/>

### Removal of `-C soft-float`
Version boundary: Removed in 1.96.0

Rustc no longer accepts `-C soft-float`.

Source: <https://releases.rs/docs/1.96.0/>

### v0 symbol mangling by default
Version boundary: Changed in 1.97.0

Stable rustc now uses v0 symbol mangling by default. Backtrace formatting may change, and some debuggers and profilers may fail to demangle the new names. The legacy scheme can only be enabled on nightly.

Source: <https://blog.rust-lang.org/2026/07/09/Rust-1.97.0/>

### LLVM optimization miscompilation
Version boundary: Changed in 1.97.1

Rust 1.97.1 backports a fix for an LLVM optimization miscompilation that had been present since at least Rust 1.87. It also disables a change to the IR emitted by Rust 1.97.0 that made the miscompilation more likely.

Source: <https://blog.rust-lang.org/2026/07/16/Rust-1.97.1/>

## Cargo host and platform configuration

### Selecting Cargo’s host target
Version boundary: Added in 1.91.0

Cargo substitutes the host machine’s target triple for the literal `host-tuple` in `cargo build --target host-tuple` or `build.target = "host-tuple"` in Cargo config.

Source: <https://releases.rs/docs/1.91.0/>

### Host runner configuration
Version boundary: Added in 1.95.0

With unstable `-Zhost-config`, `host.runner` configures a wrapper for executions of host build targets.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Target cfg configuration for host artifacts
Version boundary: unversioned, documented as of 2026-12-21

With unstable `-Zhost-config`, Cargo skips `[target.'cfg(...)']` settings for host artifacts.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Dynamic library search path on Haiku
Version boundary: unversioned, documented as of 2026-12-21

On Haiku, Cargo uses `LIBRARY_PATH` as the dynamic library search path environment variable.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Windows MSVC Cargo executable manifest
Version boundary: unversioned, documented as of 2026-12-21

For Windows MSVC, the built `cargo.exe` has an application manifest that sets its code page to UTF-8 and enables long path awareness.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>
