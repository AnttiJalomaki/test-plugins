# Builds, targets, and artifacts

## Targets, compilers, and linking

### Host target selection

**Cargo 1.91.0.** Cargo replaces the literal `host-tuple` in `--target` or `build.target` with the host machine's target triple. Use it when the same command or configuration needs to select the local host on different machines.

```console
cargo build --target host-tuple
```

### Custom JSON targets

**Cargo 1.95.0.** Use nightly `-Zjson-target-spec` when passing a custom JSON target specification to Cargo.

```console
cargo +nightly build -Zjson-target-spec --target ./custom-target.json
```

### Host build runners and linkers

**Cargo 1.95.0.** Nightly `-Zhost-config` supports `host.runner` to wrap executions of host build targets. This configuration sets an environment variable for those executions.

```toml
[host]
runner = ["env", "RUST_BACKTRACE=1"]
```

**Cargo 1.95.0.** With nightly `-Zhost-config`, `host.linker` now applies only to host build units.

### Procedural macros for host and target

The experimental nightly flag `-Zdual-proc-macros` builds procedural macros for both the host and the selected target. [#6547](https://github.com/rust-lang/cargo/pull/6547)

```console
cargo +nightly build -Zdual-proc-macros --target aarch64-unknown-linux-gnu
```

### Compiler flag precedence and query environment

**Cargo 1.85.0.** Compiler flags after `cargo rustc --` now override conflicting flags from `RUSTFLAGS`. This command compiles the library at optimization level 2.

```console
RUSTFLAGS='-Copt-level=1' cargo rustc --lib -- -Copt-level=2
```

**Cargo 1.86.0.** `cargo rustc --print` now sets up the Cargo environment before running the compiler query.

### Compiler discovery environment

Since Cargo 1.79, `RUSTC_WRAPPER`, `RUSTC_WORKSPACE_WRAPPER`, and Cargo's `[env]` configuration apply to the initial `rustc -vV` probe as well as builds. [#13659](https://github.com/rust-lang/cargo/pull/13659)

**Cargo 1.96.0.** Cargo sets `CARGO` for its `rustc -vV` target-discovery probe, so compiler wrappers can read the Cargo executable path during the probe.

### Cfg-specific linkers

**Cargo 1.92.0.** Cargo configuration accepts a `linker` under `target.<cfg>`, so one linker setting can match multiple target triples.

```toml
[target.'cfg(target_os = "linux")']
linker = "clang"
```

### Library search order and cdylib test arguments

**Cargo 1.88.0.** Cargo places library search paths inside `OUT_DIR` before external paths. This can change which library is selected when both locations contain the same name.

**Cargo 1.87.0.** Cargo now skips arguments from `cargo::rustc-link-arg-cdylib` when linking test targets.

### Dependency debug information and stripping

Cargo 1.69 disables debuginfo by default for build dependencies. Enable it explicitly in the profile's build override when debugging a build dependency. [#11252](https://github.com/rust-lang/cargo/pull/11252)

```toml
[profile.dev.build-override]
debug = true
```

Since Cargo 1.77, disabling debuginfo while leaving `strip` unset implies `strip = "debuginfo"`, which also strips debug information from prebuilt code such as the standard library. The rule covers explicit `--target` builds starting in 1.79, with Windows MSVC exempt from automatic stripping. [#13257](https://github.com/rust-lang/cargo/pull/13257) [#13618](https://github.com/rust-lang/cargo/pull/13618)

## Intermediate and final build artifacts

### Configuring the intermediate build directory

**Cargo 1.87.0.** On nightly, enable `-Zbuild-dir` to place intermediate build artifacts in the directory set by `build.build-dir`.

```toml
[build]
build-dir = "target/intermediate"
```

**Cargo 1.91.0.** `build.build-dir` now works on stable Cargo. The layout inside the configured directory may change between releases.

In `build.build-dir`, `{workspace-root}` expands to the workspace root and `{cargo-cache-home}` expands to `CARGO_HOME`. Use the latter with `{workspace-path-hash}` to place each workspace's intermediate artifacts in its own directory under a shared cache.

```toml
[build]
build-dir = "{cargo-cache-home}/build/{workspace-path-hash}"
```

**Cargo 1.88.0.** The nightly build-directory template variable `workspace-path-hash` resolves symlinks before hashing the workspace path. Opening the workspace through a symlink produces the same hash as using its resolved path.

### Build directory layout

**Cargo 1.91.0.** On nightly, opt into the new filesystem layout for intermediate build artifacts with `-Zbuild-dir-new-layout`.

```console
cargo +nightly build -Zbuild-dir-new-layout
```

**Cargo 1.95.0.** With nightly `-Zbuild-dir-new-layout`, Cargo stores artifact dependencies in the build unit directory. The build-script run entry previously named `output` is now named `stdout`.

(2026-11-cargo-release-notes)

Cargo 1.100 uses the new intermediate build layout by default, grouping files by build step and putting the build-configuration hash in the parent directory name. Scripts and tests that read files directly from the build directory may need path updates. [Release notes](https://blog.rust-lang.org/2026/11/12/Rust-1.100.0/#reducing-cargo-cache-collisions) [Migration discussion](https://github.com/rust-lang/cargo/issues/17287)

### Path remapping and dep-info paths

**Cargo 1.89.0.** The unstable `trim-paths` feature remaps paths using the intermediate directory configured by `build.build-dir`.

Use `build.dep-info-basedir` to strip a path prefix from dep-info entries for tools that require relative paths. In a workspace's `.cargo/config.toml`, this strips the workspace root prefix.

```toml
[build]
dep-info-basedir = "."
```

### macOS output synchronization

**Cargo 1.96.0.** On macOS, Cargo now marks the target directory for exclusion from iCloud Drive sync.

## Cleaning build output

### Workspace and configured-target cleanup

**Cargo 1.93.0.** Use `cargo clean --workspace` to remove build artifacts for workspace members only.

Cargo 1.97 honors the `build.target` configuration when cleaning build outputs. [#16988](https://github.com/rust-lang/cargo/pull/16988)

### Explicit target directory validation

**Cargo 1.97.0.** `cargo clean --target-dir` now requires the specified directory to look like a Cargo target directory before removing it.

Cargo 1.97 treats an explicitly selected `--target-dir` that does not exist as a successful no-op. [#16934](https://github.com/rust-lang/cargo/pull/16934)

## Tests and benchmarks

### Frozen mode and partial caches

**Cargo 1.87.0.** Cargo now honors `--frozen` wherever `--offline` or `--locked` is accepted.

**Cargo 1.95.0.** `cargo test --frozen` no longer fails on missing downloads for dependencies the selected tests do not need.

### Runtime package binaries and scratch paths

**Cargo 1.94.0.** Integration tests can now read `CARGO_BIN_EXE_<name>` at runtime with `std::env::var_os`. For a package binary named `my-tool`, this test runs the binary built by Cargo.

```rust
#[test]
fn runs_packaged_binary() {
    let binary = std::env::var_os("CARGO_BIN_EXE_my-tool").unwrap();
    let status = std::process::Command::new(binary).status().unwrap();
    assert!(status.success());
}
```

Cargo 1.54 provides `CARGO_TARGET_TMPDIR` to integration tests and benchmarks. Use `env!("CARGO_TARGET_TMPDIR")` to obtain the scratch directory under the build target directory. [#9375](https://github.com/rust-lang/cargo/pull/9375)

### Doctests and filtered example builds

Starting with Cargo 1.89, `cargo test --target <triple>` includes doctests by default for a target other than the host. The `doctest-xcompile` feature gate is no longer needed. [#15462](https://github.com/rust-lang/cargo/pull/15462)

`cargo test --doc --no-run` returns an error because Cargo does not support a compile-only run for doctests through that flag combination. [#6628](https://github.com/rust-lang/cargo/pull/6628)

A name filter such as `cargo test parse` skips building examples by default. An example marked `test = true` still builds. [#6683](https://github.com/rust-lang/cargo/pull/6683)

### Debug benchmark builds

Cargo switched benchmark targets built by `cargo build --benches` without `--release` to the `test` profile. [#6309](https://github.com/rust-lang/cargo/pull/6309)

## Documentation generation

### Cfg-specific rustdoc flags

**Cargo 1.96.0.** Set `rustdocflags` in a `target.'cfg(...)'` table in Cargo configuration to pass flags to rustdoc for targets that match the predicate.

```toml
[target.'cfg(target_os = "linux")']
rustdocflags = ["--cfg", "platform_docs"]
```

### Documentation cleanup and dependency tracking

**Cargo 1.93.0.** When a rustc version mismatch triggers cleanup, `cargo doc` now clears generated documentation only for the requested targets.

**Cargo 1.88.0.** On nightly, `-Zrustdoc-depinfo` uses rustdoc's dependency information to decide when documentation needs to be regenerated.

```console
cargo +nightly doc -Zrustdoc-depinfo
```

### Parallel cross-crate documentation

**Cargo 1.93.0.** Run `cargo +nightly doc -Zrustdoc-mergeable-info` to let Cargo run rustdoc in parallel and merge cross-crate data, such as the search index, from separate output directories.

### JSON documentation output

Unreleased nightly Cargo accepts `--output-format=json` directly on `cargo doc`. Cargo 1.77 introduced the unstable output-format option on `cargo rustdoc`. [#17025](https://github.com/rust-lang/cargo/pull/17025) [#12252](https://github.com/rust-lang/cargo/pull/12252)

```console
cargo +nightly doc -Zunstable-options --output-format=json
```

### Direct rustdoc emission

On the unreleased toolchain, pass `--emit` directly to rustdoc. Omit `-Zunstable-options` when it was supplied solely to enable `--emit`. [#17002](https://github.com/rust-lang/cargo/pull/17002)
