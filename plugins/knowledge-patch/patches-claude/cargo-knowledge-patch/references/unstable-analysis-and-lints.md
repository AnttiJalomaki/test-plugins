# Unstable analysis, lints, and build controls

## Warning policy and Cargo lints

### Build warning policy

**Cargo 1.96.0.** With nightly `-Zwarnings`, `build.warnings` applies only to local packages. The `allow` setting leaves denied diagnostics and hard warnings visible. The `deny` setting also turns warning summaries into errors and stops the build on denied warnings unless you pass `--keep-going`.

```toml
[build]
warnings = "deny"
```

**Cargo 1.97.0.** `build.warnings` works on stable Cargo 1.97 and defaults to `warn`. Use `CARGO_BUILD_WARNINGS` to set the policy for a single invocation.

```console
CARGO_BUILD_WARNINGS=deny cargo check
```

### Unused dependency declarations

**Cargo 1.96.0.** Nightly `-Zcargo-lints` adds the `unused_dependencies` Cargo lint for unused dependency declarations. Enable it at warning level in `Cargo.toml`.

```toml
[lints.cargo]
unused_dependencies = "warn"
```

**Cargo 1.97.0.** With nightly `-Zcargo-lints`, Cargo evaluates `unused_dependencies` independently of the level set for rustc's `unused_crate_dependencies` lint.

In Cargo 1.97, the nightly `unused_dependencies` lint skips an otherwise unused direct dependency when it is also present transitively. [#16935](https://github.com/rust-lang/cargo/pull/16935)

(2026-11-cargo-release-notes)

Cargo 1.100 enables `cargo::unused_dependencies` at `warn` by default on stable, with the level configurable in `[lints.cargo]` in `Cargo.toml`. Cargo warns only when the build covers every target that could use the dependency, so `cargo check --bin foo` can miss unused `[dependencies]` in a multi-binary package, and Cargo skips `[dev-dependencies]` entirely. [Release notes](https://blog.rust-lang.org/2026/11/12/Rust-1.100.0/#reporting-unused-dependencies-in-cargo)

### Unused crate lint with a rebuilt standard library

**Cargo 1.96.0.** When Cargo rebuilds the standard library with nightly `-Zbuild-std`, the `unused_crate_dependencies` lint skips implicit standard-library dependencies.

### Lint groups, explicit levels, and MSRV

**Cargo 1.94.0.** Nightly `-Zcargo-lints` supports lint groups so a single level setting can apply to multiple Cargo lints.

Unreleased nightly `-Zcargo-lints` adds the `cargo::default` group so a single level setting can configure the default Cargo lints. [#17033](https://github.com/rust-lang/cargo/pull/17033)

**Cargo 1.97.0.** With nightly `-Zcargo-lints`, explicitly configured Cargo lint levels take precedence over defaults.

**Cargo 1.95.0.** Nightly `-Zcargo-lints` skips a lint enabled by default when the package's minimum supported Rust version is too old for that lint.

### Dependency requirement and profile hint lints

**Cargo 1.94.0.** Nightly `-Zcargo-lints` now provides the `implicit_minimum_version_req` lint for dependency version requirements.

**Cargo 1.92.0.** With `-Zcargo-lints`, Cargo can flag global settings of `hint-mostly-unused` that apply the profile hint across packages.

### Workspace inheritance and unused declarations

**Cargo 1.95.0.** Nightly `-Zcargo-lints` adds `missing_lints_inheritance` for workspace members that omit lint inheritance. The `unused_workspace_package_fields` and `unused_workspace_dependencies` lints flag workspace declarations that no member uses.

### Naming and redundant metadata lints

**Cargo 1.95.0.** Nightly `-Zcargo-lints` adds `non_kebab_case_bins` for binary names and the `non_*_case_features` family for feature names. For package names, choose one of `non_kebab_case_packages` and `non_snake_case_packages`.

**Cargo 1.95.0.** Nightly `-Zcargo-lints` adds `redundant_homepage` and `redundant_readme` checks for package metadata.

### Text direction lint

Cargo 1.97 adds deny-by-default `text_direction_codepoint` lints under nightly `-Zcargo-lints`. [#16950](https://github.com/rust-lang/cargo/pull/16950)

## Timing reports and persistent analysis

### Timing report interfaces

**Cargo 1.91.0.** On nightly, add `-Zsection-timings` to include timings for individual rustc compilation sections in the HTML and JSON timing reports.

```console
cargo +nightly build --timings -Zsection-timings
```

**Cargo 1.94.0.** Cargo removed `--timings=<FMT>`. Use `cargo build --timings` for an HTML report of the current build or nightly `-Zbuild-analysis` logs for machine-readable timing data.

**Cargo 1.95.0.** The HTML report from `cargo build --timings` now uses SVG, so chart text can be selected. The canvas renderer option has been removed.

### Recording build analysis

**Cargo 1.91.0.** On nightly, use `-Zbuild-analysis` to record timings and rebuild reasons across invocations. Cargo can query the saved data from earlier builds.

```console
cargo +nightly build -Zbuild-analysis
```

**Cargo 1.93.0.** Nightly `-Zbuild-analysis` writes timing records as JSON Lines under `~/.cargo/log/`, with a separate log file for each Cargo invocation.

**Cargo 1.95.0.** The `BuildStarted` message recorded by nightly `-Zbuild-analysis` now includes a `command` field for the Cargo invocation.

### Querying recorded builds

**Cargo 1.94.0.** With nightly `-Zbuild-analysis`, run `cargo report sessions` to list recorded build session IDs, `cargo report rebuilds` to inspect rebuild reasons, and `cargo report timings` to replay a session as an HTML timing report.

## Standard library and compiler controls

### Building the standard library

**Cargo 1.85.0.** `-Zbuild-std` reads `metadata.std` in the target specification JSON to determine whether the target supports `std`. Set this field to `true` for a custom target that supports the standard library.

**Cargo 1.86.0.** `-Zbuild-std` and `-Zbuild-std-features` both parse their values as comma-separated lists. Use the first to select standard library crates and the second to set build features for the standard library.

```console
cargo +nightly build --target x86_64-unknown-linux-gnu -Zbuild-std=std,panic_abort -Zbuild-std-features=backtrace,panic-unwind
```

Since Cargo 1.84, nightly `-Zbuild-std` can use the default build target without an explicit `--target`. [#14317](https://github.com/rust-lang/cargo/pull/14317)

```console
cargo +nightly build -Zbuild-std
```

### Immediate-abort panic strategy

**Cargo 1.92.0.** Nightly Cargo accepts `panic = "immediate-abort"` in profiles for builds that abort at the panic site without running panic hooks. Rebuild the standard library with `-Zbuild-std` to use the same panic strategy throughout the build.

```toml
[profile.release]
panic = "immediate-abort"
```

### Compile-time dependencies and separate metadata

**Cargo 1.89.0.** Nightly `cargo build` has a permanently unstable `--compile-time-deps` mode for building only compile-time dependencies.

```console
cargo +nightly build -Zunstable-options --compile-time-deps
```

**Cargo 1.89.0.** On nightly, `-Zno-embed-metadata` stores compiler metadata only in `.rmeta` files. The corresponding `rlib` and `dylib` artifacts omit embedded metadata.

```console
cargo +nightly build -Zno-embed-metadata
```

### Unused code hints and custom codegen backends

**Cargo 1.89.0.** The nightly `hint-mostly-unused` profile option tells rustc that most of the crate's code is expected to go unused.

**Cargo 1.90.0.** With nightly `-Zprofile-hint-mostly-unused`, a package can declare that most of its code is expected to go unused by setting `mostly-unused` in its manifest's `[hints]` table.

```toml
[hints]
mostly-unused = true
```

**Cargo 1.89.0.** Nightly Cargo accepts custom compiler backends through the `codegen-backend` profile option.

### Checksum freshness and unstable-feature restrictions

Cargo 1.83 introduces nightly `-Zchecksum-freshness` to detect source changes by checksum on filesystems where modification times are unreliable. [#14137](https://github.com/rust-lang/cargo/pull/14137)

```console
cargo +nightly build -Zchecksum-freshness
```

Nightly Cargo 1.53 adds `-Zallow-features` to limit which unstable features a build can use. [#9283](https://github.com/rust-lang/cargo/pull/9283)

```console
cargo +nightly -Zallow-features=public-dependency check
```

## Machine-readable analysis artifacts

### SBOM precursor files

**Cargo 1.87.0.** With `-Zsbom`, set `build.sbom` to generate an SBOM precursor file alongside each compiled artifact.

```toml
[build]
sbom = true
```

**Cargo 1.90.0.** The package IDs in precursor files generated by `-Zsbom` are fully qualified Cargo package ID specifications and include the package source.

**Cargo 1.94.0.** With nightly `-Zsbom`, Cargo leaves `CARGO_SBOM_PATH` unset when there are no SBOM paths. Use `std::env::var_os("CARGO_SBOM_PATH")` to handle the absent value.

### Unit graph package IDs

**Cargo 1.88.0.** The `pkg_id` values in nightly `--unit-graph` JSON now use Cargo's Package ID Specification format.

### Experimental manifest schema

Since Cargo 1.84, Cargo's source ships an experimental JSON Schema for `Cargo.toml` that editors can use for validation or completion. [manifest.schema.json](https://github.com/rust-lang/cargo/blob/master/crates/cargo-util-schemas/manifest.schema.json)
