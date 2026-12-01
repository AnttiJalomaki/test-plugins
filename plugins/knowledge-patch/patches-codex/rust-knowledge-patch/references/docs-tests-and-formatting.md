# Documentation, Tests, and Formatting

## Doctest compilation, runners, and target selection

### Cross-compiled doctests (1.89.0)

`cargo test --doc --target <triple>` now runs doctests for the target. Set `target.<triple>.runner` in Cargo configuration to run the test binaries through an emulator or another target runner.

### Doctest attributes outside the crate root (1.89.0)

Inner `#![doc(test(attr(...)))]` attributes are now accepted outside the crate root.

### Doctest compilation flags (cargo-changelog-part-003)

`cargo test --doc --no-run` is an error. Use `cargo test --doc` to compile and run the doctests.

### Edition 2024 doctests compile separately in 1.85.0 (1.85.0)

Rustdoc falls back to compiling doctests individually in 1.85.0. Combined compilation for Edition 2024 takes effect in 1.85.1.

### Example targets when filtering tests (cargo-changelog-part-003)

A name filter such as `cargo test parser` skips building example targets unless they opt in with `test = true` in their `[[example]]` entry.

### External doctest runners (1.88.0)

Pass `--test-runtool` to rustdoc to run doctest binaries through a program such as an emulator. Pass each runner argument with `--test-runtool-arg`.

```sh
rustdoc --test --test-runtool env --test-runtool-arg RUST_BACKTRACE=1 lib.rs
```

### Scraping examples for generated documentation (cargo-changelog-part-002)

Run `cargo +nightly doc -Zrustdoc-scrape-examples` to include scraped usage examples in generated documentation. Configure participation per target in `Cargo.toml`, for example with `doc-scrape-examples = false` under the relevant `[[example]]` table.

### Target-specific doctest ignores (1.88.0)

Use a fence attribute such as `ignore-windows` to skip a doctest on targets whose names contain `windows`.

````markdown
```rust,ignore-windows
assert!(!cfg!(windows));
```
````

## Test attributes, harnesses, and runtime environment

### Cargo binary paths at test runtime (1.94.0)

Cargo exposes `CARGO_BIN_EXE_<name>` in an integration test's runtime environment. For a binary target named `my-tool`, read its path with `std::env::var_os("CARGO_BIN_EXE_my-tool")`.

### Inner test and formatting attributes are checked more strictly (1.86.0)

When `#![test]` or `#![rustfmt::skip]` is rejected in an inner position, use the outer form on the function or item it applies to.

### Invalid test attributes (1.93.0)

`#[test]` on a trait method or type is now an error, including when generating docs. Put it on a free test function.

### Test harness entry point reexport (1.96.0)

The crate attribute `#![reexport_test_harness_main = "..."]` now requires nightly.

### Test log-file option is deprecated (1.86.0)

The `--logfile` option on libtest test binaries is deprecated.

### Test output capture flag spelling (1.88.0)

Use `cargo test -- --no-capture` to stream test output. Libtest deprecates the previous spelling `--nocapture`.

### The benchmark attribute is gated (1.88.0)

On stable Rust, using `#[bench]` now produces a hard error.

## Documentation generation, paths, and output

### Crate-level rustdoc attributes are validated (1.93.0)

The deny-by-default `rustdoc::invalid_doc_attributes` lint now checks crate-level HTML settings. Give `html_favicon_url`, `html_logo_url`, `html_playground_url`, and `issue_tracker_base_url` string values, and write `#![doc(html_no_source)]` as a bare flag.

### Documentation output across toolchains (cargo-changelog-part-002)

Since Cargo 1.53, `cargo doc` clears the documentation directory when switching toolchain versions because files such as the search index are shared across crates. Use separate target directories if you need to keep output from multiple toolchains.

### JSON output from `cargo doc` (cargo-changelog)

The unreleased Cargo changelog adds `cargo doc --output-format=json` on nightly, so tooling can request JSON through `cargo doc`.

### Markdown in deprecation notes (1.96.0)

Rustdoc now renders deprecation notes as ordinary Markdown. End a line with two spaces to preserve a hard line break.

### Merging documentation across output directories (cargo-changelog)

Nightly `-Zrustdoc-mergeable-info` lets `cargo doc` merge cross-crate information such as the search index and source file index from separate output directories.

### Private items in generated documentation (1.93.0)

Replace the removed `#![doc(document_private_items)]` attribute with `cargo doc --document-private-items` or pass `--document-private-items` directly to rustdoc.

### Relative paths in compiler diagnostics (1.94.0)

Paths emitted by rustc preserve their relative or absolute form and honor `--remap-path-prefix`. Downstream Cargo diagnostics can now show relative paths for workspace members and path dependencies.

### Rustdoc output selection (1.97.0)

Stable rustdoc accepts `--emit` to select which documentation artifacts to generate. For example, `rustdoc --emit=invocation-specific lib.rs` selects the output specific to that invocation.

### Rustdoc path remapping (1.97.0)

Stable rustdoc now accepts `--remap-path-prefix`. Use `rustdoc --remap-path-prefix /checkout=/src lib.rs` to remap the checkout prefix in paths emitted by rustdoc.

### Target-specific rustdoc flags (1.96.0)

Set `rustdocflags` in a Cargo target configuration table selected by a `cfg` predicate.

```toml
[target.'cfg(unix)']
rustdocflags = ["--document-private-items"]
```

## Rustdoc navigation and search

### Collapsing implementation blocks in rustdoc (1.90.0)

Hold Shift while clicking Summary or pressing `-` to collapse `impl` blocks as well.

### Filtering deprecated rustdoc items (1.95.0)

Generated documentation has a “hide deprecated items” setting.

### Partial identifiers in rustdoc search (1.92.0)

Rustdoc search now accepts fragments of identifiers, including queries that start with a digit, such as `128`.

### Raw pointer types in rustdoc search (1.91.0)

Search for functions by raw pointer parameter or result type. For example, `*const u8 ->` searches for a raw pointer parameter.

### Rustdoc macro and import searches (1.93.0)

The `macro:` search filter now includes attribute and derive macros. The `import:` filter now includes external crate imports.

## Formatting and module discovery

### Rustfmt discovers modules declared in `cfg_select!` (1.98.0)

Rustfmt now follows module declarations inside `cfg_select!`, so it can format files it previously skipped.
