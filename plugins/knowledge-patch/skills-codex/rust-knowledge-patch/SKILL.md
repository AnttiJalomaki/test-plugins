---
name: rust-knowledge-patch
description: "Rust"
---

# Rust knowledge patch

## References

- [Cargo](references/cargo.md)
- [Documentation, Tests, and Formatting](references/docs-tests-and-formatting.md)
- [Rust 2024 Edition](references/edition-2024.md)
- [Language, Traits, Macros, and Diagnostics](references/language-and-macros.md)
- [Safety, FFI, and Low-Level Programming](references/safety-ffi-and-low-level.md)
- [Standard Library](references/standard-library.md)
- [Targets, Linkers, and Toolchains](references/targets-and-toolchains.md)

## Breaking changes to check

- [Explicit reference patterns after implicit dereferencing](references/edition-2024.md#explicit-reference-patterns-after-implicit-dereferencing)
- [Review if let rewrites that retain temporary lifetimes](references/edition-2024.md#review-if-let-rewrites-that-retain-temporary-lifetimes)
- [Tail-expression temporaries can drop at the end of a block](references/edition-2024.md#tail-expression-temporaries-can-drop-at-the-end-of-a-block)
- [Never-type fallback in pre-2024 editions](references/language-and-macros.md#never-type-fallback-in-pre-2024-editions)
- [Missing macro fragment specifiers](references/language-and-macros.md#missing-macro-fragment-specifiers)
- [Raw trait-object casts that add auto traits](references/safety-ffi-and-low-level.md#raw-trait-object-casts-that-add-auto-traits)
- [Undefined WebAssembly symbols are link errors](references/targets-and-toolchains.md#undefined-webassembly-symbols-are-link-errors)
- [Ambiguous glob imports](references/language-and-macros.md#ambiguous-glob-imports)
- [Cargo's intermediate build directory layout](references/cargo.md#cargos-intermediate-build-directory-layout)

## Deprecations and removals

- [Gcov-style coverage flag](references/docs-tests-and-formatting.md#gcov-style-coverage-flag)
- [Polymorphization flag](references/targets-and-toolchains.md#polymorphization-flag)
- [Positional token in cargo login](references/cargo.md#positional-token-in-cargo-login)
- [i586 Windows MSVC target](references/targets-and-toolchains.md#i586-windows-msvc-target)
- [Test output capture flag](references/docs-tests-and-formatting.md#test-output-capture-flag)
- [Crate attribute for documenting private items](references/docs-tests-and-formatting.md#crate-attribute-for-documenting-private-items)
- [Deprecation of `Eq::assert_receiver_is_total_eq`](references/standard-library.md#deprecation-of-eqassert_receiver_is_total_eq)
- [Removal of `-C soft-float`](references/targets-and-toolchains.md#removal-of--c-soft-float)
- [Removal of `--out-dir`](references/cargo.md#removal-of---out-dir)
- [Removal of explicit timing formats](references/cargo.md#removal-of-explicit-timing-formats)
- [Relative Cargo install roots](references/cargo.md#relative-cargo-install-roots)
- [Removal of Cargo’s build plan](references/cargo.md#removal-of-cargos-build-plan)
- [Removed Cargo manifest aliases](references/edition-2024.md#removed-cargo-manifest-aliases)

## Common workflows

- [Migrate a Cargo manifest or workspace to Rust 2024](references/edition-2024.md#cargo-manifests-and-workspaces)
- [Include Cargo configuration files](references/cargo.md#including-files-in-cargo-configuration)
- [Publish a Cargo workspace](references/cargo.md#cargo-workspace-publishing)
- [Configure dependency cooldowns](references/cargo.md#cargo-dependency-cooldowns)
- [Cross-compile doctests](references/docs-tests-and-formatting.md#cross-compiled-doctests)
- [Select a Rustfmt style edition](references/edition-2024.md#rustfmt-style-edition)
- [Review FFI signatures and layouts](references/safety-ffi-and-low-level.md#ffi-types-layouts-and-calling-conventions)
- [Check target support and platform defaults](references/targets-and-toolchains.md#target-selection-and-platform-support)
