# Unstable analysis, lints, and build controls

## Compiler and build controls

### Restricting nightly Cargo features
Version boundary: Added in 1.53.0

Nightly Cargo accepts `-Zallow-features` to restrict which unstable features a command can use.

```sh
cargo +nightly -Zallow-features=build-std build
```

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Metadata in separate `.rmeta` files
Version boundary: Added in 1.89.0

Run `cargo +nightly -Zno-embed-metadata build` to pass `-Zembed-metadata=no` to the compiler. The compiler then stores metadata only in `.rmeta` files and omits it from `rlib` and `dylib` artifacts.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Mostly-unused hint in build profiles
Version boundary: Added in 1.89.0

Cargo exposes the compiler's `-Zhint-mostly-unused` flag as an unstable build profile option.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Compile-time dependencies in `cargo build`
Version boundary: Added in 1.89.0

`cargo build` accepts the permanently unstable `--compile-time-deps` option.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Path remapping with `trim-paths`
Version boundary: Changed in 1.89.0

With unstable `trim-paths` enabled, Cargo remaps all paths to `build.build-dir`.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Configuring code generation backends
Version boundary: Changed in 1.89.0

Cargo's unstable codegen backend configuration now allows arbitrary backends.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Mostly-unused hint in package manifests
Version boundary: Added in 1.90.0

The unstable `-Zprofile-hint-mostly-unused` feature lets a package declare the `mostly-unused` hint in the `[hints]` table of its `Cargo.toml`.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Immediate-abort panic strategy
Version boundary: Added in 1.92.0

With the unstable `immediate-abort` feature, Cargo accepts `panic = "immediate-abort"` in build profiles such as `[profile.release]`.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Artifact dependencies on build-time units
Version boundary: Changed in 1.93.0

With unstable `-Zbindeps`, Cargo stops propagating artifact dependencies to procedural macros or build dependencies.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Compiler diagnostics in Cargo's JSON output
Version boundary: unversioned, documented as of 2026-12-20

`--message-format` accepts multiple occurrences and comma-separated values. For JSON messages, `json-diagnostic-short` selects short compiler diagnostics and `json-diagnostic-rendered-ansi` includes ANSI formatting in the rendered diagnostics.

```sh
cargo build --message-format=json,json-diagnostic-rendered-ansi
```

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

## SBOM output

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

## Cargo lints

### Lint for global use of `hint-mostly-unused`
Version boundary: Added in 1.92.0

A lint for global use of `hint-mostly-unused` is now available under unstable `-Zcargo-lints`.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Cargo lint groups
Version boundary: Added in 1.94.0

With unstable `-Zcargo-lints`, Clippy-style lint groups let one level setting apply to multiple Cargo lints.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### `implicit_minimum_version_req` lint
Version boundary: Added in 1.94.0

The `implicit_minimum_version_req` lint is available under unstable `-Zcargo-lints`.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### New Cargo lints
Version boundary: Added in 1.95.0

Unstable `-Zcargo-lints` adds `missing_lints_inheritance`, `unused_workspace_package_fields`, `unused_workspace_dependencies`, `redundant_homepage`, and `redundant_readme`. New naming checks include `non_kebab_case_bins`, the `non_*_case_features` family, and the mutually exclusive `non_kebab_case_packages` and `non_snake_case_packages` lints.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### MSRV checks for default Cargo lints
Version boundary: Changed in 1.95.0

With unstable `-Zcargo-lints`, Cargo skips lints that are enabled by default when the minimum supported Rust version is too old for them.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Implicit standard-library dependencies and unused-crate warnings
Version boundary: Changed in 1.96.0

When building the standard library with unstable `-Zbuild-std`, the `unused-crate-dependencies` lint ignores implicit standard-library dependencies.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Unused dependency lint
Version boundary: Added in 1.96.0

Unstable `-Zcargo-lints` adds the `unused_dependencies` lint for unused dependencies declared in the manifest.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Explicit Cargo lint levels
Version boundary: Changed in 1.97.0

With unstable `-Zcargo-lints`, explicitly configured lint levels take precedence over default levels.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Independence of the Cargo unused dependency lint
Version boundary: Changed in 1.97.0

With unstable `-Zcargo-lints`, Cargo’s `unused_dependencies` lint ignores the status of rustc’s `unused_crate_dependencies` lint.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Unused dependencies that are also transitive
Version boundary: Changed in 1.97.0

With unstable `-Zcargo-lints`, the `unused_dependencies` lint skips an unused direct dependency if it is also a transitive dependency.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Stable unused dependency warnings
Version boundary: Changed in 1.100.0

On stable Cargo, `cargo::unused_dependencies` now defaults to `warn` and is configurable in `[lints.cargo]` in `Cargo.toml`. Cargo warns only when the build covers every target that could use the dependency, and it never warns for `[dev-dependencies]`.

Source: <https://blog.rust-lang.org/2026/11/12/Rust-1.100.0/>

## Build warning policy

### Scope and failure behavior for build warnings
Version boundary: Changed in 1.96.0

With unstable `-Zwarnings`, the `build.warnings` policy skips non-local dependencies, and `build.warnings = "allow"` still displays denied diagnostics and hard warnings. `build.warnings = "deny"` also turns warning summaries into errors and stops the build on a denied warning unless `--keep-going` is set.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Stable build warning policy
Version boundary: Changed in 1.97.0

Stable Cargo now honors `build.warnings` for adjustable lint warnings in local packages. It defaults to `"warn"` and can also be set via `CARGO_BUILD_WARNINGS`.

```toml
[build]
warnings = "deny"
```

Source: <https://doc.rust-lang.org/cargo/reference/config.html#buildwarnings>
