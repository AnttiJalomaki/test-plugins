# Build Configuration and Artifacts

## Configuration files and precedence

### Configuration merging for programs and arguments
Version boundary: Changed in 1.86.0

When merging configuration, Cargo takes the higher-precedence program path and its arguments as a single value. Affected keys include `registry.credential-provider`, `registries.*.credential-provider`, `target.*.runner`, `host.runner`, `credential-alias.*`, and `doc.browser`.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### `--config` precedence for non-mergeable lists
Version boundary: Changed in 1.93.0

Non-mergeable list values passed via `--config` take precedence over environment variables. A nested non-mergeable list passed this way also replaces lower-priority values as a whole.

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

### TOML 1.1 support
Version boundary: Changed in 1.94.0

Cargo parses TOML 1.1 in manifests and configuration files. Using its new syntax in `Cargo.toml` raises the minimum Rust version needed for development, while the published manifest remains readable by older TOML parsers.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Relative environment paths in included configuration
Version boundary: Changed in 1.97.0

When merging configuration through `include`, Cargo resolves relative `[env]` paths using the configuration file that supplied the value.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Relative paths in command-line configuration
Version boundary: unversioned, documented as of 2026-12-20

Cargo resolves relative paths supplied by environment variables or `--config KEY=VALUE` from the working directory. With `--config <path>`, the base for paths defined in the file is two levels up from the file itself, so `build.target-dir = "out"` in `./cfg/ci.toml` points to `./out`.

Source: <https://doc.rust-lang.org/cargo/reference/config.html>

### Include path resolution and precedence
Version boundary: unversioned, documented as of 2026-12-20

Include paths must end in `.toml` and are relative to the file containing `include`. Cargo loads includes recursively from left to right, with later files taking precedence over earlier ones, then merges the including file’s own settings at highest precedence.

```toml
include = ["defaults.toml", "team.toml"]
```

Source: <https://doc.rust-lang.org/cargo/reference/config.html>

## Target selection and target settings

### Keyword identifiers in Cargo cfg expressions
Version boundary: Changed in 1.85.0

Cargo emits a future-incompatibility warning for bare keywords such as `cfg(true)` and `cfg(false)` in manifests and Cargo configuration. Use a raw identifier such as `cfg(r#true)` to preserve the previous identifier meaning.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Boolean cfg predicates
Version boundary: Added in 1.88.0

Cargo accepts `true` and `false` as boolean `cfg` predicates in `Cargo.toml` and Cargo configuration. This manifest table applies regardless of the target.

```toml
[target.'cfg(not(false))'.dependencies]
```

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

### Target `cfg` configuration for host artifacts
Version boundary: unversioned, documented as of 2026-12-21

With unstable `-Zhost-config`, Cargo skips `[target.'cfg(...)']` settings when building host artifacts.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Matching target configuration
Version boundary: unversioned, documented as of 2026-12-21

A JSON target spec matches a table named after its filename stem, so `--target foo/bar.json` matches `[target.bar]`. For `linker` and `runner`, a matching named target takes precedence over a `cfg()` match, and multiple matching `cfg()` entries for the same key are an error. Cargo joins matching `rustdocflags` from named and `cfg()` target entries.

Source: <https://doc.rust-lang.org/cargo/reference/config.html>

### Cfg-specific rustdoc flags
Version boundary: Added in 1.96.0

Cargo configuration accepts `target.'cfg(...)'.rustdocflags` to pass flags to rustdoc for matching targets.

```toml
[target.'cfg(unix)']
rustdocflags = ["--document-private-items"]
```

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

## Standard library builds

### Optional target selection with `-Zbuild-std`
Version boundary: Changed in 1.84.0

`--target` is now optional when using unstable `-Zbuild-std`.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Standard library support in custom target specs
Version boundary: Changed in 1.85.0

The nightly `-Zbuild-std` flag checks `metadata.std` in the target specification JSON to determine whether the build target supports `std`.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Implicit standard-library dependencies and unused-crate warnings
Version boundary: Changed in 1.96.0

When building the standard library with unstable `-Zbuild-std`, the `unused-crate-dependencies` lint ignores implicit standard-library dependencies.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

## Compiler flags, profiles, and parallelism

### Trailing `cargo rustc` flag precedence
Version boundary: Changed in 1.85.0

Flags passed after `--` to `cargo rustc` now take precedence when compiler flags conflict. This behavior was nightly-only from 1.83 until it stabilized in 1.85.0.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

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

### Mostly-unused hint in build profiles
Version boundary: Added in 1.89.0

Cargo exposes the compiler's `-Zhint-mostly-unused` flag as an unstable build profile option.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Mostly-unused hint in package manifests
Version boundary: Added in 1.90.0

The unstable `-Zprofile-hint-mostly-unused` feature lets a package declare the `mostly-unused` hint in the `[hints]` table of its `Cargo.toml`.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Configuring code generation backends
Version boundary: Changed in 1.89.0

Cargo's unstable codegen backend configuration now allows arbitrary backends.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Immediate-abort panic strategy
Version boundary: Added in 1.92.0

With the unstable `immediate-abort` feature, Cargo accepts `panic = "immediate-abort"` in build profiles such as `[profile.release]`.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Profile for debug benchmark builds
Version boundary: unversioned, documented as of 2026-12-20

`cargo build` without `--release` builds benchmark targets with the `test` profile, which makes the benchmarks easier to debug. Earlier releases used the `bench` profile for these builds.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Built-in `debug` profile
Version boundary: unversioned, documented as of 2026-12-21

`cargo build --profile debug` selects the new built-in `debug` profile. It currently has the same defaults as `dev`.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Incremental compilation in CI
Version boundary: unversioned, documented as of 2026-12-21

When `CI` is set, Cargo disables incremental compilation by default. Set `CARGO_BUILD_INCREMENTAL=true` to enable it explicitly.

Source: <https://doc.rust-lang.org/cargo/reference/config.html>

## Intermediate build directories and final artifacts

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

### Experimental build directory layout
Version boundary: Added in 1.91.0

The unstable `-Zbuild-dir-new-layout` flag opts into the new filesystem layout for the intermediate build directory.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Stable intermediate build directory layout
Version boundary: Changed in 1.100.0

Cargo now groups intermediate artifacts by build step and puts the build configuration hash in the parent directory name. The layout change may break build processes and tests that worked around limitations of the previous layout.

Source: <https://blog.rust-lang.org/2026/11/12/Rust-1.100.0/>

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

### Removal of `--out-dir`
Version boundary: Removed in 1.95.0

Cargo removed the deprecated unstable `--out-dir` option. Use `--artifact-dir <directory>` to copy build artifacts to a specified directory.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### iCloud Drive exclusion for the target directory
Version boundary: Changed in 1.96.0

On macOS, Cargo excludes the target directory from iCloud Drive sync.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

## Path remapping

### Path remapping with `trim-paths`
Version boundary: Changed in 1.89.0

With unstable `trim-paths` enabled, Cargo remaps all paths to `build.build-dir`.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Path remapping for build scripts and final artifacts
Version boundary: unversioned, documented as of 2026-12-21

With unstable `-Ztrim-paths`, build scripts receive `CARGO_TRIM_PATHS_REMAP` so they can forward remap pairs to compilers that embed local paths. Cargo emits unremap files for final artifacts and removes the corresponding file during `cargo clean -p` under the new build directory layout.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

## Cleaning build outputs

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

## Build warning policy and Cargo lints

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

### Hyphenated lint names in manifests
Version boundary: unversioned, documented as of 2026-12-21

Cargo now warns about hyphenated names in `[lints]`. In `[lints.rust]`, for example, use `unexpected_cfgs` in place of `unexpected-cfgs`. A future edition will reject the hyphenated spelling.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### MSRV-aware compiler diagnostics
Version boundary: unversioned, documented as of 2026-12-21

Run `cargo +nightly -Zhint-msrv check` to pass the package’s `rust-version` to rustc as an MSRV hint for diagnostics.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Changes to unstable Cargo lints and groups
Version boundary: unversioned, documented as of 2026-12-21

With unstable `-Zcargo-lints`, use `manual_readme` in place of `redundant_readme`. Cargo removed `new_implicit_minimum_version_req` and the `complexity`, `perf`, and `nursery` groups. The `blanket_hint_mostly_unused` lint now requires `-Zprofile-hint-mostly-unused`.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Cargo lints during installation and under `build.warnings`
Version boundary: unversioned, documented as of 2026-12-21

With unstable `-Zcargo-lints`, `cargo install` runs Cargo lints as well as rustc lints. The `build.warnings` policy now also applies to Cargo lints.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

## Terminal output and platform support

### Build progress in terminal emulators
Version boundary: Added in 1.87.0

Set `term.progress.term-integration` to send build progress to the terminal emulator through ANSI OSC 9;4 sequences. The terminal can display this progress in places such as the taskbar.

```toml
[term.progress]
term-integration = true
```

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Default progress mode with a custom width
Version boundary: Changed in 1.87.0

`term.progress.when` can take its default value when you set `CARGO_TERM_PROGRESS_WIDTH` on its own.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Ghostty progress integration
Version boundary: Added in 1.92.0

Cargo's `OSC 9;4` terminal progress integration now supports Ghostty.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### iTerm progress detection
Version boundary: Changed in 1.95.0

With `term.progress.term-integration`, Cargo detects whether iTerm supports ANSI `OSC 9;4` progress sequences.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Ptyxis progress integration
Version boundary: Changed in 1.96.0

With `term.progress.term-integration` enabled, Cargo now detects terminal progress support in Ptyxis.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Unicode terminal output configuration
Version boundary: Added in 1.78.0

Cargo detects whether it can render non-ASCII Unicode in its output. Set `term.unicode` in Cargo configuration to override detection.

```toml
[term]
unicode = false
```

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### OpenSSL 3 and 32-bit installations
Version boundary: Changed in 1.87.0

Cargo now depends on OpenSSL 3. Cargo in the official Rust distribution consequently has a hard dependency on `libatomic` on 32-bit platforms.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### UTF-8 and long paths for Windows MSVC Cargo
Version boundary: Changed in 1.76.0

The Windows MSVC build of `cargo.exe` has an application manifest that declares UTF-8 as its active code page and opts into long-path awareness.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>
