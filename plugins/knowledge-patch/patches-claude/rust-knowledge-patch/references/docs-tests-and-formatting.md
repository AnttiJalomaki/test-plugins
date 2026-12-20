# Documentation, Tests, and Formatting

- [Tests and benchmarks](#tests-and-benchmarks)
- [Running doctests](#running-doctests)
- [Generating documentation](#generating-documentation)
- [Rustdoc searches](#rustdoc-searches)
- [Rustfmt](#rustfmt)

## Tests and benchmarks

- [Test output capture flag](../SKILL.md#test-output-capture-flag)

### Scratch directory for integration tests and benchmarks
Version boundary: Added in 1.54.0

Cargo sets `CARGO_TARGET_TMPDIR` for integration tests and benchmarks to a directory under `target` that they can use for temporary files.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Checking the test cfg
Version boundary: Changed in 1.85.0

With check-cfg enabled, rustc now requires callers to declare `test` explicitly using `--check-cfg=cfg(test)` to make it a known cfg. Cargo still declares it unconditionally in this release.

Source: <https://releases.rs/docs/1.85.0/#compatibility-notes>

### Ungated bench attributes
Version boundary: Changed in 1.88.0

Uses of `#[bench]` without `#![feature(custom_test_frameworks)]` that previously triggered a deny-by-default future-incompatibility lint now produce a hard error.

Source: <https://releases.rs/docs/1.88.0/>

### Invalid test attribute placement
Version boundary: Changed in 1.93.0

Applying `#[test]` where it was previously ignored, such as on trait methods or types, is now an error. This can also cause rustdoc to fail.

Source: <https://releases.rs/docs/1.93.0/>

### Cargo binary paths at runtime
Version boundary: Changed in 1.94.0

Cargo makes `CARGO_BIN_EXE_<crate>` available at runtime, so a test can look up the path to a binary named `my_app` with `std::env::var("CARGO_BIN_EXE_my_app")`.

Source: <https://releases.rs/docs/1.94.0/>

### Example builds when filtering tests
Version boundary: unversioned, documented as of 2026-12-20

A test-name filter such as `cargo test foo` skips building examples unless they set `test = true` in their `[[example]]` entries.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Profile for debug builds of benchmarks
Version boundary: unversioned, documented as of 2026-12-20

Building benchmarks with `cargo build --benches` without `--release` uses the `test` profile.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

## Running doctests

- [Separate builds for doctests](edition-2024.md#separate-builds-for-doctests)
- [Paths inside included Markdown doctests](edition-2024.md#paths-inside-included-markdown-doctests)

### Running doctests through another program
Version boundary: Added in 1.88.0

Rustdoc accepts `--test-runtool` to run a doctest through a program and `--test-runtool-arg` to pass an argument to that program.

```sh
rustdoc --test --test-runtool env --test-runtool-arg RUST_BACKTRACE=1 lib.rs
```

Source: <https://releases.rs/docs/1.88.0/>

### Cross-compiled doctests
Version boundary: Changed in 1.89.0

`cargo test --doc --target <triple>` now tests doctests when cross-compiling, using Cargo's configured runner for the target. A doctest can be skipped for matching targets with a code fence tag such as `ignore-x86_64`.

Source: <https://releases.rs/docs/1.89.0/> and <https://blog.rust-lang.org/2025/08/07/Rust-1.89.0/>

## Generating documentation

### Private items in binary documentation
Version boundary: Changed in 1.41.0

`cargo doc` includes private items by default when generating documentation for binaries.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Crate attribute for documenting private items
Version boundary: Removed in 1.93.0

Rustdoc removed support for `#![doc(document_private_items)]`.

Source: <https://releases.rs/docs/1.93.0/>

### Validation of crate-level rustdoc attributes
Version boundary: Changed in 1.93.0

Rustdoc now emits the deny-by-default `rustdoc::invalid_doc_attributes` lint for missing, unexpected, or wrongly typed values on crate-level `html_favicon_url`, `html_logo_url`, `html_playground_url`, `issue_tracker_base_url`, and `html_no_source` attributes.

Source: <https://releases.rs/docs/1.93.0/>

### Conditional Cargo flags for rustdoc
Version boundary: Added in 1.96.0

In `.cargo/config.toml`, `target.'cfg(...)'.rustdocflags` supplies flags to rustdoc for targets that match the predicate.

```toml
[target.'cfg(unix)']
rustdocflags = ["--cfg", "docs_unix"]
```

Source: <https://releases.rs/docs/1.96.0/>

### Markdown rendering for rustdoc deprecation notes
Version boundary: Changed in 1.96.0

Rustdoc renders deprecation notes like other documentation, so a plain newline can render as a space. End a line with two spaces before the newline to force a Markdown line break.

Source: <https://releases.rs/docs/1.96.0/>

### Stable rustdoc output selection
Version boundary: Added in 1.97.0

Rustdoc’s `--emit` option for selecting generated output is now available on stable.

Source: <https://releases.rs/docs/1.97.0/>

### Stable path remapping in rustdoc
Version boundary: Added in 1.97.0

Rustdoc now accepts `--remap-path-prefix` on stable, so documentation builds can use path remapping without a nightly toolchain.

Source: <https://releases.rs/docs/1.97.0/>

### JSON output from `cargo doc`
Version boundary: unversioned, documented as of 2026-12-20

The captured development version adds the unstable `--output-format=json` option to `cargo doc` for generating rustdoc JSON.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Rustdoc's final documentation merge
Version boundary: unversioned, documented as of 2026-12-21

With unstable `-Zrustdoc-mergeable-info`, Cargo passes rustdoc flags through to the final documentation merge. Use mergeable info separately from JSON output.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

## Rustdoc searches

### Raw pointers in rustdoc search
Version boundary: Added in 1.91.0

Rustdoc accepts raw pointers in type queries such as `*const u8 ->`. Search results also show raw pointer parameter and return types in signatures.

Source: <https://releases.rs/docs/1.91.0/>

### Identifier fragments in rustdoc search
Version boundary: Changed in 1.92.0

Rustdoc accepts queries that are valid fragments of a Rust identifier, including queries that start with a digit.

Source: <https://releases.rs/docs/1.92.0/>

## Rustfmt

- [Rustfmt style edition](edition-2024.md#rustfmt-style-edition)
- [Rustfmt sorting rules](edition-2024.md#rustfmt-sorting-rules)

### Formatting modules declared in `cfg_select!`
Version boundary: Changed in 1.98.0

Rustfmt now discovers module files declared inside `cfg_select!`, so it may format files it previously skipped.

Source: <https://releases.rs/docs/1.98.0/>
