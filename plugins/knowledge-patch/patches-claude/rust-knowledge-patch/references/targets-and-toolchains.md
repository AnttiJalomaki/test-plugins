# Targets, Linkers, and Toolchains

[Skill index](../SKILL.md)

## Compiler regressions and patch-release fixes

### Cross-crate WebAssembly imports (1.91.0)

Rust 1.91.0 can report an `import module mismatch` at link time or call the wrong function when multiple crates import the same symbol name from different `#[link(wasm_import_module = "...")]` modules. Upgrade to 1.91.1 for the fix.

### File descriptor leaks on WASI Preview 2 (1.93.0)

Upgrade to 1.93.1 for the fix to file descriptor leaks with the rustup-distributed `wasm32-wasip2` component. For downstream toolchain builds, check the WebAssembly dependencies used to build the component.

### Iterator inference regression in Rust 1.100.0 (2026-11-rust-release-notes)

Rust 1.100.1 restores recognition of valid `Iterator` implementations that Rust 1.100.0 could fail to infer.

### Keyword recovery crashes in 1.93.0 (1.93.0)

Upgrade to 1.93.1 if 1.93.0 crashes internally when recovering from a keyword used as an identifier, a regression that also affected rustfmt.

### LLVM optimization miscompilation (1.97.1)

Rust 1.97.1 backports a fix for an LLVM optimization that could generate incorrect code, an issue present since at least Rust 1.87. The release also disables the Rust 1.97.0 code generation change that made the miscompilation more likely.

### Thread creation on WASI Preview 1 (1.94.0)

Upgrade to 1.94.1 if you use `std::thread::spawn` on `wasm32-wasip1-threads`. It restores thread creation on that target after the 1.94.0 regression.

### Trait-object vtable miscompilation (1.98.1)

Rust 1.98.0 could emit a null pointer in a trait-object vtable where a method's function pointer should be, causing undefined behavior that could manifest as a segmentation fault. Rebuild with Rust 1.98.1 to pick up the fix.

## Compiler flags, debug information, and diagnostics

### `-Zpolymorphize` was removed (1.85.0)

Remove `-Zpolymorphize` from nightly compiler flags when moving to this compiler version.

### Custom JSON targets require nightly flags (1.95.0)

Passing a JSON target specification to rustc now requires nightly and `-Z unstable-options` alongside `--target`. With Cargo, pass `-Z json-target-spec` on nightly to have Cargo set the compiler flag.

### Direct rustc invocations must register the `test` cfg (1.85.0)

When using check-cfg with `rustc` directly, pass `--check-cfg='cfg(test)'` if `cfg(test)` should be accepted. Cargo still registers it automatically.

### DWARF version selection is stable (1.88.0)

Use `rustc -C dwarf-version=4` to select DWARF 4 when generating debug information.

### Jump-table code generation (1.93.0)

Pass `-C jump-tables=no` on stable rustc to disable compiler-generated jump tables. This replaces the nightly flag `-Zno-jump-tables`.

### Linker messages on successful links (1.97.0)

Rustc now reports output from successful links through the warn-by-default `linker_messages` lint. Set its level directly because the rustc `warnings` lint group leaves it unaffected.

```toml
# Cargo.toml
[lints.rust]
linker_messages = "allow"
```

### Linux unwind tables with aborting panics (1.92.0)

Linux builds now emit unwind tables by default with `-C panic=abort`, enabling backtraces. Pass `-C force-unwind-tables=no` to omit the tables.

### Relative paths in compiler diagnostics (1.94.0)

Paths emitted by rustc preserve their relative or absolute form and honor `--remap-path-prefix`. Downstream Cargo diagnostics can now show relative paths for workspace members and path dependencies.

### Scoped path remapping (1.95.0)

Use the stable rustc flag `--remap-path-scope` with `--remap-path-prefix` to control where the prefix substitutions apply in compiler output.

### Soft-float compiler settings (1.96.0)

Rustc removed `-Csoft-float`. Custom AArch64 soft-float JSON targets must set `"rustc_abi": "softfloat"`.

### The `-O` shorthand selects optimization level 3 (1.86.0)

`rustc -O` now selects `-C opt-level=3`. Pass `-C opt-level=2` explicitly to keep the previous setting.

### v0 symbol mangling by default (1.97.0)

Stable rustc now uses v0 symbol mangling by default, which can affect debuggers and profilers with older demanglers. Selecting legacy mangling requires nightly.

## WebAssembly linking and exception ABIs

### Emscripten exception ABI and removed JavaScript fallback

(1.93.0) Emscripten builds with `panic=unwind` now use the WebAssembly exception ABI. Pass `-fwasm-exceptions` at link time when combining C or C++ objects with Rust. Nightly temporarily allowed selecting JavaScript unwinding with `-Zemscripten-wasm-eh=false -Zbuild-std`. The 1.93 release notes reverse the words in the flag name; the 1.93 compiler source defines `emscripten_wasm_eh`.

(1.98.0) Emscripten always uses the WebAssembly exception ABI. The nightly `-Zemscripten-wasm-eh=false` switch for JavaScript exceptions has been removed.

### WebAssembly C ABI compatibility is enforced (1.86.0)

The `wasm_c_abi` future-compatibility warning is now a hard error. Update `wasm-bindgen` to at least 0.2.89 to build with this release.

### WebAssembly switches to the standard C ABI (1.89.0)

`extern "C"` on `wasm32-unknown-unknown` now uses the standard WebAssembly C ABI. Rebuild Rust components that exchange C ABI calls with each other if they were compiled using the previous ABI.

### WebAssembly undefined symbols fail linking (1.96.0)

An unresolved symbol now causes a linker error. Declare intentional host imports with `#[link(wasm_import_module = "env")]` on the extern block, or set `RUSTFLAGS=-Clink-arg=--allow-undefined` to restore implicit imports from `env`.

## Native linking, musl, and LLVM requirements

### Bundled musl 1.2.5 (1.93.0)

All `*-linux-musl` targets now bundle musl 1.2.5, improving DNS handling in static binaries. Update to `libc` 0.2.146 or later if a static build fails to link because the new musl removed legacy compatibility symbols.

### Dynamic linking on Tier 3 musl targets (1.90.0)

The targets `mips64-unknown-linux-muslabi64`, `powerpc64-unknown-linux-musl`, `powerpc-unknown-linux-musl`, `powerpc-unknown-linux-muslspe`, `riscv32gc-unknown-linux-musl`, `s390x-unknown-linux-musl`, and `thumbv7neon-unknown-linux-musleabihf` now link musl dynamically by default.

### External LLVM minimum versions

(1.88.0) Building rustc against a system LLVM now requires LLVM 19 or newer.

(1.92.0) Building rustc against an external LLVM now requires LLVM 20 or newer.

(1.96.0) Building rustc against an external LLVM now requires LLVM 21 or later.

### Linking `advapi32` explicitly on Windows (1.87.0)

On Windows targets other than the Windows 7 targets, the Rust standard library has stopped linking `advapi32`. Native code that relied on that transitive link must link `advapi32` explicitly.

### Little-endian MIPS64 musl links dynamically (1.92.0)

The `mips64el-unknown-linux-muslabi64` target now links dynamically by default.

### PowerPC64 ELF ABI selection (1.95.0)

Rustc now takes the PowerPC64 ELF ABI version from the target specification, correcting the ABI selected for OpenBSD.

### SDK root and native library search (1.91.0)

When linking through `cc` on Darwin targets, rustc now always supplies the SDK root in `SDKROOT`. If a crate relies on a library in `/usr/local/lib`, explicitly add that directory in `build.rs`.

```rust
fn main() {
    println!("cargo::rustc-link-search=/usr/local/lib");
}
```

## CPU baselines and target configuration

### AIX defaults to the large code model (1.85.0)

`powerpc64-ibm-aix` now uses the large code model by default.

### LSX is enabled by default on LoongArch Linux (1.84.0)

LoongArch Linux builds can now emit LSX instructions under the default target settings.

### Mac Catalyst and simulator configuration (1.91.0)

Use `#[cfg(target_env = "macabi")]` for Mac Catalyst and `#[cfg(target_env = "sim")]` for Darwin simulator targets. Migrate existing checks that use these values with `target_abi`.

### NEON on the bare-metal Arm soft-float target (1.89.0)

Enabling `neon` on `aarch64-unknown-none-softfloat` now warns because mixing code with and without the feature is unsupported.

### Non-leaf frame pointers by default (1.89.0)

AArch64 Linux and Arm64EC Windows builds now keep frame pointers in non-leaf functions by default.

### RISC-V Fuchsia CPU baseline (1.96.0)

`riscv64gc-unknown-fuchsia` now targets RVA22 with the vector extension.

### SSE2 requirements and the removed i586 Windows MSVC target

(1.86.0) Disabling SSE2 now warns on affected targets. Use an i586 target for pre-SSE2 hardware.

(1.86.0) The `i586-pc-windows-msvc` target is scheduled for removal in 1.87.0. Move to `i686-pc-windows-msvc`.

(1.87.0) Rust requires SSE2 on affected i686 targets and uses SSE2 to pass SIMD types. The `i586-pc-windows-msvc` target has been removed.

### The 32-bit Hurd CPU baseline changed (1.86.0)

The `i686-unknown-hurd-gnu` target now assumes a Pentium 4 baseline.

## Target availability and support tiers

### 32-bit Windows GNU is Tier 2 (1.88.0)

`i686-pc-windows-gnu` now gets Tier 2 testing. Its compiler and standard library are available through `rustup`.

### Bare-metal LoongArch32 targets (1.89.0)

The new Tier 3 targets are `loongarch32-unknown-none` and `loongarch32-unknown-none-softfloat`.

### Bare-metal RISC-V target (1.94.0)

`riscv64im-unknown-none-elf` is available as a Tier 3 target.

### Intel macOS support tier

(1.89.0) Rust 1.89 retains Tier 1 for `x86_64-apple-darwin` and announces a planned move to Tier 2 with host tools. The Tier 2 target will still receive compiler, Cargo, and standard library builds through `rustup`.

(1.90.0) The planned move for `x86_64-apple-darwin` takes effect in 1.90. The target loses Tier 1's automated test guarantee.

### New Tier 2 targets (1.95.0)

`powerpc64-unknown-linux-musl` is now Tier 2 with host tools. The `aarch64-apple-` targets for `tvos`, `watchos`, and `visionos` and their `-sim` variants move to Tier 2.

### New Tier 3 targets (1.86.0)

New triples include `{aarch64-unknown,x86_64-pc}-nto-qnx710_iosock` for QNX 7.1 with `io-socket`, `{aarch64-unknown,x86_64-pc}-nto-qnx800` for QNX 8.0 with `no_std`, and `{i686,x86_64}-win7-windows-gnu` for Windows 7. Other additions are `amdgcn-amd-amdhsa`, `x86_64-pc-cygwin`, `{mips,mipsel}-mti-none-elf`, `m68k-unknown-none-elf`, `aarch64-unknown-nuttx`, and `{armv7a,thumbv7a}-nuttx-{eabi,eabihf}`.

### PowerPC musl host tools (1.85.0)

`powerpc64le-unknown-linux-musl` is now Tier 2 with host tools.

### RISC-V A23 target (1.93.0)

`riscv64a23-unknown-linux-gnu` is now Tier 2 without host tools, so it has a distributed standard library for cross-compilation.

### Solaris requires 11.4 (1.85.0)

The minimum Solaris version for `sparcv9-sun-solaris` and `x86_64-pc-solaris` is now 11.4.

### Target availability (1.98.0)

`thumbv7a-none-eabi`, `thumbv7a-none-eabihf`, `thumbv7r-none-eabi`, `thumbv7r-none-eabihf`, and `thumbv8r-none-eabihf` move to Tier 2. `powerpc64-unknown-linux-gnuelfv2` and `aarch64-unknown-linux-pauthtest` are new Tier 3 targets.

### The 32-bit Redox target changed (1.86.0)

Use `i586-unknown-redox` in place of `i686-unknown-redox`.

### Windows target tiers (1.91.0)

`aarch64-pc-windows-msvc` is now Tier 1. `aarch64-pc-windows-gnullvm` and `x86_64-pc-windows-gnullvm` are now Tier 2 with host tools, with LLVM tools and MSI installers still pending.
