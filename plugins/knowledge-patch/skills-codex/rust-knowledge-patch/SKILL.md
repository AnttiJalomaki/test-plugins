---
name: rust-knowledge-patch
description: "Rust"
---

# Rust knowledge patch

## Reference index

- [Rust 2024 Edition](references/edition-2024.md) — manifest migration, pattern matching, temporary lifetimes, never-type fallback, doctests, and formatting.
- [Cargo](references/cargo.md) — configuration, workspaces, build scripts, dependency resolution, packaging, and publishing.
- [Language, Traits, Macros, and Diagnostics](references/language-and-macros.md) — type inference, trait bounds, patterns, imports, macros, and lints.
- [Safety, FFI, and Low-Level Programming](references/safety-ffi-and-low-level.md) — raw pointers, pinning, ABIs, inline assembly, and memory initialization.
- [Standard Library](references/standard-library.md) — collections, iterators, ranges, const APIs, I/O, and platform-specific behavior.
- [Documentation, Tests, and Formatting](references/docs-tests-and-formatting.md) — rustdoc output and search, doctests, libtest, benchmarks, and Rustfmt.
- [Targets, Linkers, and Toolchains](references/targets-and-toolchains.md) — target support, linking, compiler flags, LLVM, and Cargo host configuration.

## Breaking changes

- For a Rust 2024 migration, see [temporary lifetimes](references/edition-2024.md#temporary-lifetimes), [explicit reference patterns](references/edition-2024.md#explicit-reference-patterns-after-implicit-dereferencing), and [removed Cargo manifest aliases](references/edition-2024.md#removed-cargo-manifest-aliases). Compare the rules for [ignored `default-features = false` on inherited dependencies](references/edition-2024.md#ignored-default-features--false-on-inherited-dependencies) and [overriding inherited default features](references/edition-2024.md#overriding-workspace-dependency-default-features).
- For compiler upgrades, see [never-type fallback in pre-2024 editions](references/edition-2024.md#never-type-fallback-in-pre-2024-editions), [missing macro fragment specifiers](references/language-and-macros.md#missing-macro-fragment-specifiers), and [unsupported ABIs in function pointer types](references/safety-ffi-and-low-level.md#unsupported-abis-in-function-pointer-types).
- For Cargo build automation, see [the intermediate build directory layout](references/cargo.md#cargos-intermediate-build-directory-layout), [removal of explicit timing formats](references/cargo.md#removal-of-explicit-timing-formats), [removal of the build plan](references/cargo.md#removal-of-cargos-build-plan), and [removal of `--out-dir`](references/cargo.md#removal-of---out-dir).
- For target and linker upgrades, see [custom JSON target specifications](references/targets-and-toolchains.md#custom-json-target-specs-require-nightly), [undefined WebAssembly symbols](references/targets-and-toolchains.md#undefined-webassembly-symbols-are-link-errors), and [v0 symbol mangling](references/targets-and-toolchains.md#v0-symbol-mangling-by-default).

## Deprecations

- For Cargo and libtest, see the [positional token in `cargo login`](references/cargo.md#positional-token-in-cargo-login), [relative Cargo install roots](references/cargo.md#relative-cargo-install-roots), and the [test output capture flag](references/docs-tests-and-formatting.md#test-output-capture-flag).
- For target support and library APIs, see the [i586 Windows MSVC target](references/targets-and-toolchains.md#i586-windows-msvc-target), [`Eq::assert_receiver_is_total_eq`](references/standard-library.md#deprecation-of-eqassert_receiver_is_total_eq), and [the end of the home-directory lookup deprecation](references/standard-library.md#home-directory-lookup-is-no-longer-deprecated).

## Common workflows

- Migrate an edition with [manifest, resolver, and target migration](references/edition-2024.md#manifest-resolver-and-target-migration) and [Cargo workspace, feature, and migration commands](references/cargo.md#workspaces-features-and-migration-commands).
- Configure builds and resolve dependencies with [Cargo configuration](references/cargo.md#configuration-and-command-line-options), [build scripts and profiles](references/cargo.md#build-scripts-profiles-and-compiler-settings), and [dependency resolution, registries, and lockfiles](references/cargo.md#dependency-resolution-registries-and-lockfiles).
- Package or publish crates with [Cargo packaging, publishing, and installation](references/cargo.md#packaging-publishing-and-installation).
- Generate documentation and run doctests with [rustdoc output and search](references/docs-tests-and-formatting.md#rustdoc-output-attributes-and-search), [doctests and cross-compilation](references/docs-tests-and-formatting.md#doctests-and-cross-compilation), and [Rust 2024 doctests and formatting](references/edition-2024.md#doctests-and-formatting).
- Check compiler regressions involving [LLVM optimization](references/targets-and-toolchains.md#llvm-optimization-miscompilation), [trait object vtables](references/safety-ffi-and-low-level.md#trait-object-vtable-generation), or [recognition of `Iterator` implementations](references/language-and-macros.md#recognition-of-existing-iterator-implementations).
