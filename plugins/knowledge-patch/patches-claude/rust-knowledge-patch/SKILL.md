---
name: rust-knowledge-patch
description: Version-specific Rust and Cargo guidance for Rust 2024 migration, compiler and standard library changes, and build, testing, and target workflows.
---

# Rust knowledge patch

Load this skill when migrating Rust editions, checking behavior across Rust or Cargo releases, or diagnosing version-specific compiler, library, or toolchain behavior.

## Reference index

- [Rust 2024 Edition](references/edition-2024.md)
- [Cargo](references/cargo.md)
- [Language, Traits, Macros, and Diagnostics](references/language-and-macros.md)
- [Safety, FFI, and Low-Level Programming](references/safety-ffi-and-low-level.md)
- [Standard Library](references/standard-library.md)
- [Documentation, Tests, and Formatting](references/docs-tests-and-formatting.md)
- [Targets, Linkers, and Toolchains](references/targets-and-toolchains.md)

## Breaking changes and deprecations

- [Rust 2024 temporary scopes](references/edition-2024.md#temporary-scopes)
- [Never type and fallback](references/edition-2024.md#never-type-and-fallback)
- [Removed Cargo manifest aliases](references/edition-2024.md#removed-cargo-manifest-aliases)
- [Unsupported calling conventions are hard errors](references/safety-ffi-and-low-level.md#unsupported-calling-conventions-are-hard-errors)
- [Undefined WebAssembly symbols are link errors](references/targets-and-toolchains.md#undefined-webassembly-symbols-are-link-errors)
- [i586 Windows MSVC target](references/targets-and-toolchains.md#i586-windows-msvc-target)

### v0 symbol mangling by default
Version boundary: Changed in 1.97.0

Stable rustc now uses v0 symbol mangling by default. Backtrace formatting may change, and some debuggers and profilers may fail to demangle the new names. The legacy scheme can only be enabled on nightly.

Source: <https://blog.rust-lang.org/2026/07/09/Rust-1.97.0/>

### Gcov-style coverage flag
Version boundary: Removed in 1.84.0

The unstable `-Zprofile` flag for gcov-style coverage instrumentation is gone.

Source: <https://releases.rs/docs/1.84.0/#compatibility-notes>

### Test output capture flag
Version boundary: Deprecated in 1.88.0

Libtest deprecates `--nocapture` in favor of `--no-capture`, as in `cargo test -- --no-capture`.

Source: <https://releases.rs/docs/1.88.0/>

## Common workflows

- [Setting the edition of an individual Cargo target](references/edition-2024.md#setting-the-edition-of-an-individual-cargo-target)
- [Workspace migration and dependencies](references/edition-2024.md#workspace-migration-and-dependencies)
- [Cargo workspace publishing](references/cargo.md#cargo-workspace-publishing)
- [Workspace-only dependency trees](references/cargo.md#workspace-only-dependency-trees)
- [Cross-compiled doctests](references/docs-tests-and-formatting.md#cross-compiled-doctests)
- [Custom allocators](references/safety-ffi-and-low-level.md#custom-allocators-for-box-and-vec)

### Manifest path shorthand
Version boundary: Added in 1.97.0

Use `-m` in place of `--manifest-path`, as in `cargo check -m crates/app/Cargo.toml`.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Cargo fix target selection
Version boundary: Changed in 1.89.0

`cargo fix` and `cargo clippy --fix` now default to the same target selection as other Cargo build commands. `cargo fix --edition` still applies fixes to all targets.

Source: <https://releases.rs/docs/1.89.0/>
