# Nightly and Structured Tooling

- [Build timings and reports](#build-timings-and-reports)
- [Unit graphs and build plans](#unit-graphs-and-build-plans)
- [Cargo metadata and compiler diagnostics](#cargo-metadata-and-compiler-diagnostics)
- [Cargo libraries and schemas](#cargo-libraries-and-schemas)
- [Software bills of materials](#software-bills-of-materials)
- [Rustdoc output and dependency tracking](#rustdoc-output-and-dependency-tracking)
- [Nightly feature controls](#nightly-feature-controls)

## Build timings and reports

### Timings for individual compilation sections
Version boundary: Added in 1.91.0

Run `cargo +nightly -Zsection-timings build --timings` to include timings for individual rustc compilation sections in the timing report. The extra timings appear in HTML and JSON output.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Build analysis across runs
Version boundary: Added in 1.91.0

The unstable `-Zbuild-analysis` flag records build timings and rebuild reasons across Cargo runs. New commands let you query past builds.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Build timing log files
Version boundary: Changed in 1.93.0

With unstable `-Zbuild-analysis`, Cargo writes timing information to JSONL logs under `~/.cargo/log/`, with a unique log file for each invocation.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Removal of `--timings=<FMT>`
Version boundary: Removed in 1.94.0

Cargo removed the optional `--timings=<FMT>` format values. Logging with unstable `-Zbuild-analysis` is now the recommended way to get machine-readable timing data.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Reports for recorded build sessions
Version boundary: Added in 1.94.0

With unstable `-Zbuild-analysis`, `cargo report sessions` lists build session IDs and `cargo report rebuilds` analyzes why past sessions rebuilt artifacts. `cargo report timings` generates an HTML timing report from recorded data.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Canvas renderer removal from timing reports
Version boundary: Removed in 1.95.0

The HTML timing report no longer offers the canvas renderer option. The report uses SVG and supports selecting chart text.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Command field in build analysis logs
Version boundary: Added in 1.95.0

With unstable `-Zbuild-analysis`, the `BuildStarted` message now includes a `command` field.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

## Unit graphs and build plans

### Package IDs in unit graphs
Version boundary: Changed in 1.88.0

The unstable unit graph output now uses Package ID Specification syntax for package IDs.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Build plan removal
Version boundary: Removed in 1.93.0

Cargo removed the unstable `build-plan` feature entirely.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

## Cargo metadata and compiler diagnostics

### Library-less dependencies in metadata
Version boundary: Changed in 1.35

`cargo metadata` omits dependencies without a library from `resolve.nodes.deps`. Older output represented them with a null entry.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Build target environment variable in `cargo metadata`
Version boundary: Changed in 1.87.0

`cargo metadata` now ignores `CARGO_BUILD_TARGET`.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Build directory in metadata
Version boundary: Added in 1.88.0

The JSON output of `cargo metadata` has a `build_directory` field for the intermediate build directory.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Host target filtering in `cargo metadata`
Version boundary: unversioned, documented as of 2026-01-22

Use `cargo metadata --filter-platform host-tuple` to filter for the host target triple.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Compiler diagnostics in Cargo's JSON output
Version boundary: unversioned, documented as of 2026-12-20

`--message-format` accepts multiple occurrences and comma-separated values. For JSON messages, `json-diagnostic-short` selects short compiler diagnostics and `json-diagnostic-rendered-ansi` includes ANSI formatting in the rendered diagnostics.

```sh
cargo build --message-format=json,json-diagnostic-rendered-ansi
```

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

## Cargo libraries and schemas

### Experimental manifest schema
Version boundary: Added in 1.84.0

Cargo’s source tree includes the experimental `crates/cargo-util-schemas/manifest.schema.json` for tools that validate or autocomplete `Cargo.toml`.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Registry index package type
Version boundary: Added in 1.90.0

`cargo-util-schemas` exposes `IndexPackage`, the type that describes a package in a registry index.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Reqwest Git backend for Cargo as a library
Version boundary: Added in 1.90.0

Applications that use Cargo as a library can now use `gix` with its `reqwest` backend.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

## Software bills of materials

### SBOM precursor files
Version boundary: Added in 1.87.0

With the unstable `-Zsbom` flag, `build.sbom = true` generates an SBOM precursor file alongside each compiled artifact. Run `cargo +nightly -Zsbom --config build.sbom=true build`.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Package IDs in SBOM precursor files
Version boundary: unversioned, documented as of 2025-09-18

The package IDs emitted by unstable `-Zsbom` are fully qualified package ID specifications.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Empty SBOM path lists
Version boundary: Changed in 1.94.0

With unstable `-Zsbom`, Cargo leaves `CARGO_SBOM_PATH` unset when the path list is empty.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

## Rustdoc output and dependency tracking

### Experimental JSON output from `cargo rustdoc`
Version boundary: Added in 1.77.0

`cargo rustdoc` accepts the unstable `--output-format` option for rustdoc’s experimental JSON output.

```sh
cargo +nightly rustdoc -Zunstable-options --output-format=json
```

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Rustdoc dependency tracking
Version boundary: Added in 1.88.0

Run `cargo +nightly doc -Zrustdoc-depinfo` to opt in to using rustdoc’s dep-info files to decide whether to regenerate documentation.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Existing dependency docs with `--no-deps`
Version boundary: unversioned, documented as of 2025-10-30

`cargo doc --no-deps` skips generating dependency docs and keeps any previously generated dependency docs.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Documentation cleanup across targets
Version boundary: Changed in 1.93.0

When the rustc version differs, `cargo doc` clears generated documentation only for the requested targets.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Merging rustdoc indexes from separate outputs
Version boundary: Added in 1.93.0

Run `cargo +nightly doc -Zrustdoc-mergeable-info` to let Cargo run rustdoc in parallel and merge cross-crate information, such as the search and source-file indexes, from separate output directories.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Cfg-specific rustdoc flags
Version boundary: Added in 1.96.0

Cargo configuration accepts `target.'cfg(...)'.rustdocflags` to pass flags to rustdoc for matching targets.

```toml
[target.'cfg(unix)']
rustdocflags = ["--document-private-items"]
```

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

## Nightly feature controls

### Restricting nightly Cargo features
Version boundary: Added in 1.53.0

Nightly Cargo accepts `-Zallow-features` to restrict which unstable features a command can use.

```sh
cargo +nightly -Zallow-features=build-std build
```

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>
