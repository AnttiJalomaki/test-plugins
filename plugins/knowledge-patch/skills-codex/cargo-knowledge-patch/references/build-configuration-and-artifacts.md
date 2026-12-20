# Build Configuration and Artifacts

## Configuration precedence and includes

### Replacing program commands and configuration lists

(1.86.0) When Cargo merges configuration layers, the higher-priority value replaces the entire program path and argument list for `registry.credential-provider`, `registries.*.credential-provider`, `target.*.runner`, `host.runner`, `credential-alias.*`, and `doc.browser`.

(1.93.0) For config lists that are replaced as a unit, `--config` now takes precedence over environment variables. Nested lists of this kind also replace the lower-priority value as a unit.

### Including configuration files

(1.94.0) The top-level `include` key in Cargo configuration now works on stable Cargo. Drop `-Zconfig-include` from commands that use it.

(1.93.0) With nightly `-Zconfig-include`, set `optional = true` on an include to skip it silently when the file is absent.

```toml
include = [{ path = "local.toml", optional = true }]
```

(1.93.0) With `-Zconfig-include`, use an array such as `include = ["common.toml"]` in place of the removed single-string shorthand. Include paths must be literal, without globs or templates.

Include paths must end in `.toml` and resolve relative to the file containing the `include` key. Cargo processes nested includes recursively, gives later entries in the array precedence over earlier ones, and merges the including file's own settings last.

Cargo 1.97 resolves a relative `[env]` path against the configuration file that defines the value when configurations are merged through `include`. It also normalizes `..` in included configuration paths. [#16957](https://github.com/rust-lang/cargo/pull/16957) [#16964](https://github.com/rust-lang/cargo/pull/16964)

### Relative paths in `--config` files

Cargo resolves config-relative paths in a file supplied with `--config <path>` from the directory two levels above the file. For example, `directory = "vendor"` for a directory source in `/project/.config/ci.toml` points to `/project/vendor`.

### Patches in Cargo configuration

A `[patch]` entry in Cargo configuration takes precedence over a patch for the same dependency in `Cargo.toml`. This lets a local configuration select its own checkout.

### Build parallelism

Cargo 1.72 accepts `jobs = "default"` in `[build]` to reset a job count inherited from other configuration. Since Cargo 1.64, a negative CLI value such as `cargo build --jobs=-2` subtracts from the available CPU count. [#12222](https://github.com/rust-lang/cargo/pull/12222) [#10844](https://github.com/rust-lang/cargo/pull/10844)

```toml
[build]
jobs = "default"
```

Set `build.jobs` to a negative integer to subtract from the logical CPU count when setting the compiler process limit. On a machine with eight logical CPUs, this config allows six compiler processes.

```toml
[build]
jobs = -2
```

## Compiler flags, targets, and linking

### Trailing `cargo rustc` flags take precedence

(1.85.0) Compiler flags after `cargo rustc --` now override conflicting flags from `RUSTFLAGS`. This command compiles the library at optimization level 2.

```console
RUSTFLAGS='-Copt-level=1' cargo rustc --lib -- -Copt-level=2
```

### Host target selection

(1.91.0) Cargo replaces the literal `host-tuple` in `--target` or `build.target` with the host machine's target triple. Use it when the same command or configuration needs to select the local host on different machines.

```console
cargo build --target host-tuple
```

### Cfg-specific linkers

(1.92.0) Cargo configuration accepts a `linker` under `target.<cfg>`, so one linker setting can match multiple target triples.

```toml
[target.'cfg(target_os = "linux")']
linker = "clang"
```

### Cfg-specific rustdoc flags

(1.96.0) Set `rustdocflags` in a `target.'cfg(...)'` table in Cargo configuration to pass flags to rustdoc for targets that match the predicate.

```toml
[target.'cfg(target_os = "linux")']
rustdocflags = ["--cfg", "platform_docs"]
```

### Host build configuration

(1.95.0) Nightly `-Zhost-config` supports `host.runner` to wrap executions of host build targets. This configuration sets an environment variable for those executions.

```toml
[host]
runner = ["env", "RUST_BACKTRACE=1"]
```

(1.95.0) With nightly `-Zhost-config`, `host.linker` now applies only to host build units.

### Library search path order

(1.88.0) Cargo places library search paths inside `OUT_DIR` before external paths. This can change which library is selected when both locations contain the same name.

## Build directories, templates, and output layout

### Configuring the intermediate build directory

(1.91.0) `build.build-dir` now works on stable Cargo. The layout inside the configured directory may change between releases.

(1.87.0) On nightly, enable `-Zbuild-dir` to place intermediate build artifacts in the directory set by `build.build-dir`.

```toml
[build]
build-dir = "target/intermediate"
```

### Build-directory templates and workspace hashes

In `build.build-dir`, `{workspace-root}` expands to the workspace root and `{cargo-cache-home}` expands to `CARGO_HOME`. Use the latter with `{workspace-path-hash}` to place each workspace's intermediate artifacts in its own directory under a shared cache.

```toml
[build]
build-dir = "{cargo-cache-home}/build/{workspace-path-hash}"
```

(1.88.0) The nightly build-directory template variable `workspace-path-hash` resolves symlinks before hashing the workspace path. Opening the workspace through a symlink produces the same hash as using its resolved path.

### Path remapping with a separate build directory

(1.89.0) The unstable `trim-paths` feature remaps paths using the intermediate directory configured by `build.build-dir`.

### Intermediate build layout

(2026-11-cargo-release-notes) Cargo 1.100 uses the new intermediate build layout by default, grouping files by build step and putting the build-configuration hash in the parent directory name. Scripts and tests that read files directly from the build directory may need path updates. [Release notes](https://blog.rust-lang.org/2026/11/12/Rust-1.100.0/#reducing-cargo-cache-collisions) [Migration discussion](https://github.com/rust-lang/cargo/issues/17287)

(1.91.0) On nightly, opt into the new filesystem layout for intermediate build artifacts with `-Zbuild-dir-new-layout`.

```console
cargo +nightly build -Zbuild-dir-new-layout
```

(1.95.0) With nightly `-Zbuild-dir-new-layout`, Cargo stores artifact dependencies in the build unit directory. The build-script run entry previously named `output` is now named `stdout`.

### Relative paths in dep-info files

Use `build.dep-info-basedir` to strip a path prefix from dep-info entries for tools that require relative paths. In a workspace's `.cargo/config.toml`, this strips the workspace root prefix.

```toml
[build]
dep-info-basedir = "."
```

### Backup and synchronization exclusions

(1.93.0) Cargo marks `target/package` with `CACHEDIR.TAG`, so backup tools that honor that marker can skip packaged archives.

(1.96.0) On macOS, Cargo now marks the target directory for exclusion from iCloud Drive sync.

## Global cache management

### Dependency cache paths change on upgrade

(1.85.0) Cargo changed the hashes in its dependency cache paths. On upgrade it downloads registry indexes and `.crate` archives again and reclones Git dependencies.

### Automatic cleanup and its cadence

(1.88.0) Cargo now removes network downloads from its global cache after three months without access and locally obtained files after one month without access. Cleanup is skipped with `--offline` or `--frozen`.

Only Cargo 1.78 and newer record the accesses used for cleanup. If you also use older Cargo versions, set this in your Cargo configuration to keep entries accessed only by those versions from expiring.

```toml
[cache]
auto-clean-frequency = "never"
```

Set `cache.auto-clean-frequency` to a duration such as `"1 week"` to control how often Cargo checks for entries to delete. The default is `"1 day"` and `"always"` checks on every eligible command.

### Global-cache configuration migration

(1.88.0) With nightly `-Zgc`, migrate the old `[gc]` table to `[cache]` and put low-level cleanup settings under `[cache.global-clean]`.

## Profiles and warning policy

### Debug information for build dependencies

Cargo 1.69 disables debuginfo by default for build dependencies. Enable it explicitly in the profile's build override when debugging a build dependency. [#11252](https://github.com/rust-lang/cargo/pull/11252)

```toml
[profile.dev.build-override]
debug = true
```

### Default debuginfo stripping

Since Cargo 1.77, disabling debuginfo while leaving `strip` unset implies `strip = "debuginfo"`, which also strips debug information from prebuilt code such as the standard library. The rule covers explicit `--target` builds starting in 1.79, with Windows MSVC exempt from automatic stripping. [#13257](https://github.com/rust-lang/cargo/pull/13257) [#13618](https://github.com/rust-lang/cargo/pull/13618)

### Profile for debug benchmark builds

Cargo switched benchmark targets built by `cargo build --benches` without `--release` to the `test` profile. [#6309](https://github.com/rust-lang/cargo/pull/6309)

### Mostly-unused code hints

(1.89.0) The nightly `hint-mostly-unused` profile option tells rustc that most of the crate's code is expected to go unused.

(1.90.0) With nightly `-Zprofile-hint-mostly-unused`, a package can declare that most of its code is expected to go unused by setting `mostly-unused` in its manifest's `[hints]` table.

```toml
[hints]
mostly-unused = true
```

### Custom codegen backends

(1.89.0) Nightly Cargo accepts custom compiler backends through the `codegen-backend` profile option.

### Immediate-abort panic strategy

(1.92.0) Nightly Cargo accepts `panic = "immediate-abort"` in profiles for builds that abort at the panic site without running panic hooks. Rebuild the standard library with `-Zbuild-std` to use the same panic strategy throughout the build.

```toml
[profile.release]
panic = "immediate-abort"
```

### Build warning configuration and scope

(1.97.0) `build.warnings` works on stable Cargo 1.97 and defaults to `warn`. Use `CARGO_BUILD_WARNINGS` to set the policy for a single invocation.

```console
CARGO_BUILD_WARNINGS=deny cargo check
```

(1.96.0) With nightly `-Zwarnings`, `build.warnings` applies only to local packages. The `allow` setting leaves denied diagnostics and hard warnings visible. The `deny` setting also turns warning summaries into errors and stops the build on denied warnings unless you pass `--keep-going`.

```toml
[build]
warnings = "deny"
```
