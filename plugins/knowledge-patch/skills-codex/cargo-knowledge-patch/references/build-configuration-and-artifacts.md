# Build Configuration and Artifacts

- [Configuration files and precedence](#configuration-files-and-precedence)
- [Build directories and artifacts](#build-directories-and-artifacts)
- [Cleaning build artifacts](#cleaning-build-artifacts)
- [Target selection and the standard library](#target-selection-and-the-standard-library)
- [Compiler flags and build dependencies](#compiler-flags-and-build-dependencies)
- [Build jobs and profiles](#build-jobs-and-profiles)

## Configuration files and precedence

### Relative paths in command-line configuration
Version boundary: unversioned, documented as of 2026-12-20

Cargo resolves relative paths supplied by environment variables or `--config KEY=VALUE` from the working directory. With `--config <path>`, the base for paths defined in the file is two levels up from the file itself, so `build.target-dir = "out"` in `./cfg/ci.toml` points to `./out`.

Source: <https://doc.rust-lang.org/cargo/reference/config.html>

### `--config` precedence for non-mergeable lists
Version boundary: Changed in 1.93.0

Non-mergeable list values passed via `--config` take precedence over environment variables. A nested non-mergeable list passed this way also replaces lower-priority values as a whole.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Configuration merging for programs and arguments
Version boundary: Changed in 1.86.0

When merging configuration, Cargo takes the higher-precedence program path and its arguments as a single value. Affected keys include `registry.credential-provider`, `registries.*.credential-provider`, `target.*.runner`, `host.runner`, `credential-alias.*`, and `doc.browser`.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Optional configuration includes and path restrictions
Version boundary: Changed in 1.93.0

With unstable `-Zconfig-include`, set `optional = true` on an include entry to silently skip a missing file. Cargo rejects the single-string shorthand for `include` and glob or template syntax in `include.path`.

```toml
include = [{ path = "local.toml", optional = true }]
```

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Stable configuration includes
Version boundary: Changed in 1.94.0

The top-level `include` key can now load additional configuration files on stable Cargo. Drop `-Zconfig-include` when using it.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Include path resolution and precedence
Version boundary: unversioned, documented as of 2026-12-20

Include paths must end in `.toml` and are relative to the file containing `include`. Cargo loads includes recursively from left to right, with later files taking precedence over earlier ones, then merges the including file’s own settings at highest precedence.

```toml
include = ["defaults.toml", "team.toml"]
```

Source: <https://doc.rust-lang.org/cargo/reference/config.html>

### Relative environment paths in included configuration
Version boundary: Changed in 1.97.0

When merging configuration through `include`, Cargo resolves relative `[env]` paths using the configuration file that supplied the value.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### TOML 1.1 support
Version boundary: Changed in 1.94.0

Cargo parses TOML 1.1 in manifests and configuration files. Using its new syntax in `Cargo.toml` raises the minimum Rust version needed for development, while the published manifest remains readable by older TOML parsers.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

## Build directories and artifacts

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

### Relative paths in dependency information files
Version boundary: unversioned, documented as of 2026-12-20

`build.dep-info-basedir` strips a path prefix from dep-info file entries. Setting it to `"."` in `.cargo/config.toml` strips the parent of `.cargo` from paths that start there.

```toml
[build]
dep-info-basedir = "."
```

Source: <https://doc.rust-lang.org/cargo/reference/config.html>

### Removal of `--out-dir`
Version boundary: Removed in 1.95.0

Cargo removed the deprecated unstable `--out-dir` option. Use `--artifact-dir <directory>` to copy build artifacts to a specified directory.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### iCloud Drive exclusion for the target directory
Version boundary: Changed in 1.96.0

On macOS, Cargo excludes the target directory from iCloud Drive sync.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

## Cleaning build artifacts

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

## Target selection and the standard library

### Optional target selection with `-Zbuild-std`
Version boundary: Changed in 1.84.0

`--target` is now optional when using unstable `-Zbuild-std`.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Standard library support in custom target specs
Version boundary: Changed in 1.85.0

The nightly `-Zbuild-std` flag checks `metadata.std` in the target specification JSON to determine whether the build target supports `std`.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Host target triple in target selection
Version boundary: Added in 1.91.0

Cargo expands the literal `host-tuple` to the host machine’s target triple in both `--target` and `build.target`. Use `cargo build --target host-tuple` or set the following in Cargo configuration.

```toml
[build]
target = "host-tuple"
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

### Custom JSON target specifications
Version boundary: Added in 1.95.0

The unstable `-Zjson-target-spec` flag supports builds that use a custom `.json` target specification.

```sh
cargo +nightly build -Zjson-target-spec --target ./custom-target.json
```

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Implicit standard-library dependencies and unused-crate warnings
Version boundary: Changed in 1.96.0

When building the standard library with unstable `-Zbuild-std`, the `unused-crate-dependencies` lint ignores implicit standard-library dependencies.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

## Compiler flags and build dependencies

### Trailing `cargo rustc` flag precedence
Version boundary: Changed in 1.85.0

Flags passed after `--` to `cargo rustc` now take precedence when compiler flags conflict. This behavior was nightly-only from 1.83 until it stabilized in 1.85.0.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Metadata in separate `.rmeta` files
Version boundary: Added in 1.89.0

Run `cargo +nightly -Zno-embed-metadata build` to pass `-Zembed-metadata=no` to the compiler. The compiler then stores metadata only in `.rmeta` files and omits it from `rlib` and `dylib` artifacts.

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

### Artifact dependencies on build-time units
Version boundary: Changed in 1.93.0

With unstable `-Zbindeps`, Cargo stops propagating artifact dependencies to procedural macros or build dependencies.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

## Build jobs and profiles

### Resetting configured build parallelism
Version boundary: Added in 1.72.0

Set `build.jobs` to `"default"` to restore Cargo’s default parallelism after an earlier configuration sets a job count.

```toml
[build]
jobs = "default"
```

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Negative build job counts
Version boundary: unversioned, documented as of 2026-12-20

A negative `build.jobs` value is added to the number of logical CPUs to set the compiler process limit. For example, `build.jobs = -2` sets a limit of six on a machine with eight logical CPUs. The configured value should not be zero.

Source: <https://doc.rust-lang.org/cargo/reference/config.html>

### Profile for debug benchmark builds
Version boundary: unversioned, documented as of 2026-12-20

`cargo build` without `--release` builds benchmark targets with the `test` profile, which makes the benchmarks easier to debug. Earlier releases used the `bench` profile for these builds.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Mostly-unused hint in build profiles
Version boundary: Added in 1.89.0

Cargo exposes the compiler's `-Zhint-mostly-unused` flag as an unstable build profile option.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Mostly-unused hint in package manifests
Version boundary: Added in 1.90.0

The unstable `-Zprofile-hint-mostly-unused` feature lets a package declare the `mostly-unused` hint in the `[hints]` table of its `Cargo.toml`.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Immediate-abort panic strategy
Version boundary: Added in 1.92.0

With the unstable `immediate-abort` feature, Cargo accepts `panic = "immediate-abort"` in build profiles such as `[profile.release]`.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>
