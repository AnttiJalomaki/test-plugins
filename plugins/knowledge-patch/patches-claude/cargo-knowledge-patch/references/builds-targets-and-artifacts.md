# Builds, targets, and artifacts

## Compiler flags and target selection

### Compiler wrappers during version probing
Version boundary: Changed in 1.79.0

The initial `rustc -vV` probe now honors `RUSTC_WRAPPER`, `RUSTC_WORKSPACE_WRAPPER`, and variables set in Cargo’s `[env]` configuration.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Optional target selection with `-Zbuild-std`
Version boundary: Changed in 1.84.0

`--target` is now optional when using unstable `-Zbuild-std`.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Standard library support in custom target specs
Version boundary: Changed in 1.85.0

The nightly `-Zbuild-std` flag checks `metadata.std` in the target specification JSON to determine whether the build target supports `std`.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Trailing `cargo rustc` flag precedence
Version boundary: Changed in 1.85.0

Flags passed after `--` to `cargo rustc` now take precedence when compiler flags conflict. This behavior was nightly-only from 1.83 until it stabilized in 1.85.0.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Cargo environment for `cargo rustc --print`
Version boundary: Changed in 1.86.0

`cargo rustc --print` now sets up the Cargo environment before invoking `rustc`.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Host runner and linker configuration
Version boundary: Changed in 1.95.0

With unstable `-Zhost-config`, the new `host.runner` setting wraps execution of host build targets. Cargo now applies `host.linker` only to host units.

```toml
[host]
runner = "env"
```

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Custom JSON target specifications
Version boundary: Added in 1.95.0

The unstable `-Zjson-target-spec` flag supports builds that use a custom `.json` target specification.

```sh
cargo +nightly build -Zjson-target-spec --target ./custom-target.json
```

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Cargo executable during target discovery
Version boundary: Changed in 1.96.0

Cargo sets the `CARGO` environment variable when it invokes `rustc -vV` to discover the target, making the Cargo executable path available during that probe.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

## Tests and benchmarks

### Example builds with a test filter
Version boundary: Changed in 1.35

A filtered run such as `cargo test foo` skips building examples unless they set `test = true`.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Profile for debug benchmark builds
Version boundary: unversioned, documented as of 2026-12-20

`cargo build` without `--release` builds benchmark targets with the `test` profile, which makes the benchmarks easier to debug. Earlier releases used the `bench` profile for these builds.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### `cdylib` linker arguments in tests
Version boundary: Changed in 1.87.0

Cargo now omits linker arguments from the `cargo::rustc-link-arg-cdylib` build script directive when linking tests.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Cross-compiled doctests
Version boundary: Changed in 1.89.0

The `doctest-xcompile` behavior is now stable. `cargo test` automatically runs doctests when cross-compiling for a target that differs from the host, just as it does for other tests.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Binary paths at test runtime
Version boundary: Changed in 1.94.0

Cargo now provides `CARGO_BIN_EXE_<name>` at runtime as well as at compile time. An integration test for a binary named `my-tool` can read its path with `std::env::var_os("CARGO_BIN_EXE_my-tool")`.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

## Intermediate build directories and artifacts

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

### Relative paths in dependency information files
Version boundary: unversioned, documented as of 2026-12-20

`build.dep-info-basedir` strips a path prefix from dep-info file entries. Setting it to `"."` in `.cargo/config.toml` strips the parent of `.cargo` from paths that start there.

```toml
[build]
dep-info-basedir = "."
```

Source: <https://doc.rust-lang.org/cargo/reference/config.html>

### Experimental build directory layout
Version boundary: Added in 1.91.0

The unstable `-Zbuild-dir-new-layout` flag opts into the new filesystem layout for the intermediate build directory.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### iCloud Drive exclusion for the target directory
Version boundary: Changed in 1.96.0

On macOS, Cargo excludes the target directory from iCloud Drive sync.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Stable intermediate build directory layout
Version boundary: Changed in 1.100.0

Cargo now groups intermediate artifacts by build step and puts the build configuration hash in the parent directory name. The layout change may break build processes and tests that worked around limitations of the previous layout.

Source: <https://blog.rust-lang.org/2026/11/12/Rust-1.100.0/>

## Cleaning target directories

### Cleaning workspace members
Version boundary: Added in 1.93.0

Run `cargo clean --workspace` to remove build artifacts for the workspace members.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Target directory validation during cleanup
Version boundary: Changed in 1.97.0

`cargo clean --target-dir` now errors if the supplied directory does not look like a Cargo target directory, preventing accidental deletion of other directories.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Cleanup of a missing target directory
Version boundary: Changed in 1.97.0

`cargo clean --target-dir` now succeeds when the explicitly specified directory is absent.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

## Documentation builds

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
