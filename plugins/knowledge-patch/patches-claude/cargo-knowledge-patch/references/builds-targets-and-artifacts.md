# Builds, targets, and artifacts

## Build directories and cleanup

### Intermediate build directory
Version boundary: Added in 1.87.0

The unstable `build-dir` feature lets you set `build.build-dir` to choose where Cargo and rustc store intermediate build artifacts. For example, run `cargo +nightly -Z build-dir --config 'build.build-dir="build-intermediates"' build`.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Symlinks in workspace path hashes
Version boundary: Changed in 1.88.0

For `workspace-path-hash` in `build-dir` templates, Cargo now resolves symlinks before hashing the workspace path.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Stable intermediate build directory
Version boundary: Changed in 1.91.0

`build.build-dir` is now stable and sets where Cargo and rustc store intermediate build artifacts. The layout inside that directory is an implementation detail and may change without notice.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Intermediate build directory templates
Version boundary: unversioned, documented as of 2026-12-20

In `build.build-dir`, `{workspace-root}` expands to the workspace root, `{cargo-cache-home}` to `CARGO_HOME`, and `{workspace-path-hash}` to a hash of the manifest path.

```toml
[build]
build-dir = "{cargo-cache-home}/build/{workspace-path-hash}"
```

Source: <https://doc.rust-lang.org/cargo/reference/config.html>

### Experimental build directory layout
Version boundary: Added in 1.91.0

The unstable `-Zbuild-dir-new-layout` flag opts into the new filesystem layout for the intermediate build directory.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Stable intermediate build directory layout
Version boundary: Changed in 1.100.0

Cargo now groups intermediate artifacts by build step and puts the build configuration hash in the parent directory name. The layout change may break build processes and tests that worked around limitations of the previous layout.

Source: <https://blog.rust-lang.org/2026/11/12/Rust-1.100.0/>

### Cleaning workspace members
Version boundary: Added in 1.93.0

Run `cargo clean --workspace` to remove build artifacts for the workspace members.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### iCloud Drive exclusion for the target directory
Version boundary: Changed in 1.96.0

On macOS, Cargo excludes the target directory from iCloud Drive sync.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Target directory validation during cleanup
Version boundary: Changed in 1.97.0

`cargo clean --target-dir` now errors if the supplied directory does not look like a Cargo target directory, preventing accidental deletion of other directories.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Cleanup of a missing target directory
Version boundary: Changed in 1.97.0

`cargo clean --target-dir` now succeeds when the explicitly specified directory is absent.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

## Compiler flags and target selection

### Trailing `cargo rustc` flag precedence
Version boundary: Changed in 1.85.0

Flags passed after `--` to `cargo rustc` now take precedence when compiler flags conflict. This behavior was nightly-only from 1.83 until it stabilized in 1.85.0.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Cargo environment for `cargo rustc --print`
Version boundary: Changed in 1.86.0

`cargo rustc --print` now sets up the Cargo environment before invoking `rustc`.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Compiler wrappers during version probing
Version boundary: Changed in 1.79.0

The initial `rustc -vV` probe now honors `RUSTC_WRAPPER`, `RUSTC_WORKSPACE_WRAPPER`, and variables set in Cargo’s `[env]` configuration.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Cargo executable during target discovery
Version boundary: Changed in 1.96.0

Cargo sets the `CARGO` environment variable when it invokes `rustc -vV` to discover the target, making the Cargo executable path available during that probe.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Host target triple in target selection
Version boundary: Added in 1.91.0

Cargo expands the literal `host-tuple` to the host machine’s target triple in both `--target` and `build.target`. Use `cargo build --target host-tuple` or set the following in Cargo configuration.

```toml
[build]
target = "host-tuple"
```

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Manifest path shorthand
Version boundary: Added in 1.97.0

Use `-m` as shorthand for `--manifest-path`, as in `cargo build -m crates/app/Cargo.toml`.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Custom JSON target specifications
Version boundary: Added in 1.95.0

The unstable `-Zjson-target-spec` flag supports builds that use a custom `.json` target specification.

```sh
cargo +nightly build -Zjson-target-spec --target ./custom-target.json
```

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Host runner and linker configuration
Version boundary: Changed in 1.95.0

With unstable `-Zhost-config`, the new `host.runner` setting wraps execution of host build targets. Cargo now applies `host.linker` only to host units.

```toml
[host]
runner = "env"
```

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Target `cfg` configuration for host artifacts
Version boundary: unversioned, documented as of 2026-12-21

With unstable `-Zhost-config`, Cargo skips `[target.'cfg(...)']` settings when building host artifacts.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Matching target configuration
Version boundary: unversioned, documented as of 2026-12-21

A JSON target spec matches a table named after its filename stem, so `--target foo/bar.json` matches `[target.bar]`. For `linker` and `runner`, a matching named target takes precedence over a `cfg()` match, and multiple matching `cfg()` entries for the same key are an error. Cargo joins matching `rustdocflags` from named and `cfg()` target entries.

Source: <https://doc.rust-lang.org/cargo/reference/config.html>

## Standard-library builds and compile-time dependencies

### Optional target selection with `-Zbuild-std`
Version boundary: Changed in 1.84.0

`--target` is now optional when using unstable `-Zbuild-std`.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Standard library support in custom target specs
Version boundary: Changed in 1.85.0

The nightly `-Zbuild-std` flag checks `metadata.std` in the target specification JSON to determine whether the build target supports `std`.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Compile-time dependencies in `cargo build`
Version boundary: Added in 1.89.0

`cargo build` accepts the permanently unstable `--compile-time-deps` option.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

## Tests and profiles

### Example builds with a test filter
Version boundary: Changed in 1.35

A filtered run such as `cargo test foo` skips building examples unless they set `test = true`.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Profile for debug benchmark builds
Version boundary: unversioned, documented as of 2026-12-20

`cargo build` without `--release` builds benchmark targets with the `test` profile, which makes the benchmarks easier to debug. Earlier releases used the `bench` profile for these builds.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Cross-compiled doctests
Version boundary: Changed in 1.89.0

The `doctest-xcompile` behavior is now stable. `cargo test` automatically runs doctests when cross-compiling for a target that differs from the host, just as it does for other tests.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Binary paths at test runtime
Version boundary: Changed in 1.94.0

Cargo now provides `CARGO_BIN_EXE_<name>` at runtime as well as at compile time. An integration test for a binary named `my-tool` can read its path with `std::env::var_os("CARGO_BIN_EXE_my-tool")`.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Built-in `debug` profile
Version boundary: unversioned, documented as of 2026-12-21

`cargo build --profile debug` selects the new built-in `debug` profile. It currently has the same defaults as `dev`.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Incremental compilation in CI
Version boundary: unversioned, documented as of 2026-12-21

When `CI` is set, Cargo disables incremental compilation by default. Set `CARGO_BUILD_INCREMENTAL=true` to enable it explicitly.

Source: <https://doc.rust-lang.org/cargo/reference/config.html>

## Documentation builds

### Existing dependency docs with `--no-deps`
Version boundary: unversioned, documented as of 2025-10-30

`cargo doc --no-deps` skips generating dependency docs and keeps any previously generated dependency docs.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Documentation cleanup across targets
Version boundary: Changed in 1.93.0

When the rustc version differs, `cargo doc` clears generated documentation only for the requested targets.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Cfg-specific rustdoc flags
Version boundary: Added in 1.96.0

Cargo configuration accepts `target.'cfg(...)'.rustdocflags` to pass flags to rustdoc for matching targets.

```toml
[target.'cfg(unix)']
rustdocflags = ["--document-private-items"]
```

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Rustdoc dependency tracking
Version boundary: Added in 1.88.0

Run `cargo +nightly doc -Zrustdoc-depinfo` to opt in to using rustdoc’s dep-info files to decide whether to regenerate documentation.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Merging rustdoc indexes from separate outputs
Version boundary: Added in 1.93.0

Run `cargo +nightly doc -Zrustdoc-mergeable-info` to let Cargo run rustdoc in parallel and merge cross-crate information, such as the search and source-file indexes, from separate output directories.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Experimental JSON output from `cargo rustdoc`
Version boundary: Added in 1.77.0

`cargo rustdoc` accepts the unstable `--output-format` option for rustdoc’s experimental JSON output.

```sh
cargo +nightly rustdoc -Zunstable-options --output-format=json
```

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

## Artifacts, metadata, and diagnostics

### Removal of `--out-dir`
Version boundary: Removed in 1.95.0

Cargo removed the deprecated unstable `--out-dir` option. Use `--artifact-dir <directory>` to copy build artifacts to a specified directory.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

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

### Metadata in separate `.rmeta` files
Version boundary: Added in 1.89.0

Run `cargo +nightly -Zno-embed-metadata build` to pass `-Zembed-metadata=no` to the compiler. The compiler then stores metadata only in `.rmeta` files and omits it from `rlib` and `dylib` artifacts.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Embedded metadata on nightly
Version boundary: unversioned, documented as of 2026-12-21

The unstable Cargo option `-Zno-embed-metadata` was renamed to `-Zembed-metadata=no`, which is now the nightly default. Cargo also allows setting `-Zembed-metadata` through configuration.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Path remapping with `trim-paths`
Version boundary: Changed in 1.89.0

With unstable `trim-paths` enabled, Cargo remaps all paths to `build.build-dir`.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Path remapping for build scripts and final artifacts
Version boundary: unversioned, documented as of 2026-12-21

With unstable `-Ztrim-paths`, build scripts receive `CARGO_TRIM_PATHS_REMAP` so they can forward remap pairs to compilers that embed local paths. Cargo emits unremap files for final artifacts and removes the corresponding file during `cargo clean -p` under the new build directory layout.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Compiler diagnostics in Cargo's JSON output
Version boundary: unversioned, documented as of 2026-12-20

`--message-format` accepts multiple occurrences and comma-separated values. For JSON messages, `json-diagnostic-short` selects short compiler diagnostics and `json-diagnostic-rendered-ansi` includes ANSI formatting in the rendered diagnostics.

```sh
cargo build --message-format=json,json-diagnostic-rendered-ansi
```

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Library search precedence for `OUT_DIR`
Version boundary: Changed in 1.88.0

Cargo orders library search paths under `OUT_DIR` ahead of external library search paths.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Dynamic library search path on Haiku
Version boundary: unversioned, documented as of 2026-12-21

On Haiku, Cargo uses `LIBRARY_PATH` as the environment variable for the dynamic library search path.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>
