# Nightly and Structured Tooling

## Cargo metadata, unit graphs, and manifest schemas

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

### Package IDs in unit graphs
Version boundary: Changed in 1.88.0

The unstable unit graph output now uses Package ID Specification syntax for package IDs.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Experimental manifest schema
Version boundary: Added in 1.84.0

Cargo’s source tree includes the experimental `crates/cargo-util-schemas/manifest.schema.json` for tools that validate or autocomplete `Cargo.toml`.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

## Nightly features and build inputs

### Restricting nightly Cargo features
Version boundary: Added in 1.53.0

Nightly Cargo accepts `-Zallow-features` to restrict which unstable features a command can use.

```sh
cargo +nightly -Zallow-features=build-std build
```

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Build plan removal
Version boundary: Removed in 1.93.0

Cargo removed the unstable `build-plan` feature entirely.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Compile-time dependencies in `cargo build`
Version boundary: Added in 1.89.0

`cargo build` accepts the permanently unstable `--compile-time-deps` option.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Artifact dependencies on build-time units
Version boundary: Changed in 1.93.0

With unstable `-Zbindeps`, Cargo stops propagating artifact dependencies to procedural macros or build dependencies.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Metadata in separate `.rmeta` files
Version boundary: Added in 1.89.0

Run `cargo +nightly -Zno-embed-metadata build` to pass `-Zembed-metadata=no` to the compiler. The compiler then stores metadata only in `.rmeta` files and omits it from `rlib` and `dylib` artifacts.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Embedded metadata on nightly
Version boundary: unversioned, documented as of 2026-12-21

The unstable Cargo option `-Zno-embed-metadata` was renamed to `-Zembed-metadata=no`, which is now the nightly default. Cargo also allows setting `-Zembed-metadata` through configuration.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

## Timing reports and build analysis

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

### Build run ID in JSON output
Version boundary: unversioned, documented as of 2026-12-21

With unstable `-Zbuild-analysis`, Cargo emits a `build-started` JSON message containing `run_id`.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

## JSON diagnostics and rustdoc output

### Compiler diagnostics in Cargo's JSON output
Version boundary: unversioned, documented as of 2026-12-20

`--message-format` accepts multiple occurrences and comma-separated values. For JSON messages, `json-diagnostic-short` selects short compiler diagnostics and `json-diagnostic-rendered-ansi` includes ANSI formatting in the rendered diagnostics.

```sh
cargo build --message-format=json,json-diagnostic-rendered-ansi
```

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Experimental JSON output from `cargo rustdoc`
Version boundary: Added in 1.77.0

`cargo rustdoc` accepts the unstable `--output-format` option for rustdoc’s experimental JSON output.

```sh
cargo +nightly rustdoc -Zunstable-options --output-format=json
```

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

## SBOM generation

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
