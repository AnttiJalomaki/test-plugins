---
name: rust-knowledge-patch
description: Consult for Rust and Cargo version changes, Rust 2024 migration, and toolchain compatibility.
---

# rust-knowledge-patch

Load this skill when migrating to Rust 2024, checking which release changed a Rust or Cargo behavior, or choosing compiler, target, or library options.

## References

- [Rust 2024 Edition](references/edition-2024.md)
- [Cargo](references/cargo.md)
- [Language, Traits, Macros, and Diagnostics](references/language-and-macros.md)
- [Safety, FFI, and Low-Level Programming](references/safety-ffi-and-low-level.md)
- [Standard Library](references/standard-library.md)
- [Documentation, Tests, and Formatting](references/docs-tests-and-formatting.md)
- [Targets, Linkers, and Toolchains](references/targets-and-toolchains.md)

## Breaking changes and deprecations

- [Rust 2024 patterns and temporary scopes](references/edition-2024.md#patterns-and-temporary-scopes)
- [Rust 2024 manifest and workspace changes](references/edition-2024.md#cargo-migration)
- [Never-type fallback across editions](references/edition-2024.md#never-type-fallback)
- [Missing macro fragment specifiers](references/language-and-macros.md#missing-macro-fragment-specifiers)
- [Implicit references through raw pointers](references/safety-ffi-and-low-level.md#implicit-references-through-raw-pointers)
- [Undefined WebAssembly symbols are link errors](references/targets-and-toolchains.md#undefined-webassembly-symbols-are-link-errors)
- [Positional token in cargo login](references/cargo.md#positional-token-in-cargo-login)
- [Test output capture flag](references/docs-tests-and-formatting.md#test-output-capture-flag)
- [Deprecation of `Eq::assert_receiver_is_total_eq`](references/standard-library.md#deprecation-of-eqassert_receiver_is_total_eq)
- [Compiler regressions](references/targets-and-toolchains.md#compiler-regressions)

## Common workflows

- [Configure Cargo](references/cargo.md#configuration-and-environment)
- [Update manifests and resolve dependencies](references/cargo.md#manifests-and-dependency-resolution)
- [Configure build scripts and manage artifacts](references/cargo.md#build-scripts-and-artifacts)
- [Package and publish crates](references/cargo.md#registries-packaging-and-publishing)
- [Select tests and benchmarks](references/docs-tests-and-formatting.md#tests-benchmarks-and-assertions)
- [Set up doctests](references/docs-tests-and-formatting.md#doctests)
- [Configure Rust 2024 doctests and formatting](references/edition-2024.md#doctests-and-formatting)
- [Check library APIs for use in const code](references/standard-library.md#const-library-operations)
- [Check target support and requirements](references/targets-and-toolchains.md#target-support-and-requirements)
- [Troubleshoot linking and unwinding](references/targets-and-toolchains.md#linking-unwinding-and-system-libraries)
