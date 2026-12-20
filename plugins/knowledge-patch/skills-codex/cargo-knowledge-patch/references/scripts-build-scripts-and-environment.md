# Scripts, Build Scripts, and Environment

- [Cargo script manifests and commands](#cargo-script-manifests-and-commands)
- [Cargo script configuration and build paths](#cargo-script-configuration-and-build-paths)
- [Build script inputs and metadata](#build-script-inputs-and-metadata)
- [Multiple build scripts](#multiple-build-scripts)
- [Build script linkage](#build-script-linkage)
- [Cargo and compiler environment](#cargo-and-compiler-environment)

## Cargo script manifests and commands

### Cargo script manifest editing
Version boundary: Added in 1.85.0

With nightly’s `-Zscript`, Cargo can add and remove dependencies in script manifests and migrate those manifests across editions.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Release profile for Cargo scripts
Version boundary: Changed in 1.85.0

With nightly’s `-Zscript`, Cargo no longer overrides the release profile for scripts.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Package IDs for Cargo scripts
Version boundary: Added in 1.86.0

With the unstable `-Zscript` flag, `cargo pkgid` can print the package ID of a Cargo script.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Cargo script frontmatter validation
Version boundary: Changed in 1.92.0

With unstable `-Zscript`, only horizontal whitespace may follow a frontmatter fence. Cargo also rejects manifest fields that are unsupported in scripts.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Cargo script binary name
Version boundary: Changed in 1.92.0

With unstable `-Zscript`, `bin.name` defaults to `package.name`.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Edition insertion when fixing Cargo scripts
Version boundary: Changed in 1.96.0

With unstable `-Zscript`, `cargo fix` inserts an edition into scripts that lack one.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Unused feature lint in Cargo scripts
Version boundary: Changed in 1.96.0

With unstable `-Zscript`, Cargo suppresses the `unused_features` lint for embedded manifests.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Cargo script edition warnings in quiet mode
Version boundary: Changed in 1.96.0

With unstable `-Zscript`, Cargo emits script edition warnings even in quiet mode.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

## Cargo script configuration and build paths

### Workspace lookup for Cargo scripts
Version boundary: Changed in 1.89.0

With unstable `-Zscript`, Cargo scripts now ignore workspaces.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Cargo script lockfiles and target directories
Version boundary: Changed in 1.92.0

With unstable `-Zscript`, Cargo stores the script's lockfile in its build directory. Cargo uses build-directory templating to determine the script's target directory.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Cargo scripts with paths that cannot be canonicalized
Version boundary: Changed in 1.93.0

With unstable `-Zscript`, Cargo can use the original path for `workspace-path-hash` if canonicalization fails. This lets scripts with paths such as `memfd` work.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Cargo script configuration lookup
Version boundary: Changed in 1.95.0

With unstable `-Zscript`, Cargo loads configuration relative to the script's directory.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Cargo script lockfiles and build directories
Version boundary: Changed in 1.95.0

With unstable `-Zscript`, each script's lockfile is specific to the script and independent of the configured build directory.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

## Build script inputs and metadata

### Activated features in build scripts
Version boundary: Added in 1.85.0

Cargo sets `CARGO_CFG_FEATURE` for build scripts. It contains each activated feature of the package being built.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Build script rebuilds for Cargo-configured environment variables
Version boundary: Changed in 1.86.0

`rerun-if-env-changed` now detects changes to the watched variable from Cargo's `[env]` configuration table.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Debug assertions in build scripts
Version boundary: Added in 1.93.0

Cargo sets `CARGO_CFG_DEBUG_ASSERTIONS` for build scripts when the build profile enables debug assertions.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Metadata from any build script
Version boundary: Added in 1.94.0

With unstable `-Zany-build-script-metadata`, any build script can emit `cargo::metadata=KEY=VALUE`. Cargo exposes the value to dependents through `CARGO_DEP_<name>_<key>` environment variables.

```rust
fn main() {
    println!("cargo::metadata=API_VERSION=1");
}
```

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

## Multiple build scripts

### Multiple build scripts in one package
Version boundary: Added in 1.90.0

The unstable `multiple-build-scripts` feature allows a package to use more than one build script.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Output directories for multiple build scripts
Version boundary: Changed in 1.91.0

With the unstable `multiple-build-scripts` feature, Cargo makes each build script’s `OUT_DIR` accessible in build-script order.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Per-script `OUT_DIR` variables
Version boundary: Added in 1.92.0

With the unstable `multiple-build-scripts` feature, each build script's `OUT_DIR` is available via `<script-name>_OUT_DIR`, such as `prepare_OUT_DIR` for a script named `prepare`.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

## Build script linkage

### Build script overrides for native libraries
Version boundary: unversioned, documented as of 2026-12-20

A `[target.<triple>.<links>]` table supplies settings for the package with that `links` value and skips its build script. The table can set `rustc-cdylib-link-arg` and provide custom metadata keys alongside normal library linkage settings.

```toml
[target.x86_64-unknown-linux-gnu.foo]
rustc-link-lib = ["foo"]
rustc-link-search = ["/opt/foo/lib"]
rustc-cdylib-link-arg = ["-Wl,-rpath,/opt/foo/lib"]
include_dir = "/opt/foo/include"
```

Source: <https://doc.rust-lang.org/cargo/reference/config.html>

### `cdylib` linker arguments in tests
Version boundary: Changed in 1.87.0

Cargo now omits linker arguments from the `cargo::rustc-link-arg-cdylib` build script directive when linking tests.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Library search precedence for `OUT_DIR`
Version boundary: Changed in 1.88.0

Cargo orders library search paths under `OUT_DIR` ahead of external library search paths.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

## Cargo and compiler environment

### Cargo home in configured environment variables
Version boundary: Changed in 1.69.0

Cargo rejects `CARGO_HOME` in the configuration file’s `[env]` table. Previously, a value there affected recursive Cargo calls while the original invocation ignored it.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Rustup variables in Cargo configuration
Version boundary: Changed in 1.71.0

Cargo rejects `RUSTUP_HOME` and `RUSTUP_TOOLCHAIN` in the configuration file’s `[env]` table.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Compiler wrappers during version probing
Version boundary: Changed in 1.79.0

The initial `rustc -vV` probe now honors `RUSTC_WRAPPER`, `RUSTC_WORKSPACE_WRAPPER`, and variables set in Cargo’s `[env]` configuration.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Cargo environment for `cargo rustc --print`
Version boundary: Changed in 1.86.0

`cargo rustc --print` now sets up the Cargo environment before invoking `rustc`.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Cargo executable path for external subcommands
Version boundary: Changed in 1.87.0

The `CARGO` environment variable now points external subcommands to the correct Cargo binary. The variable is intended to identify the Cargo executable. General-purpose wrapping falls outside that purpose.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Executable path in `CARGO`
Version boundary: Changed in 1.88.0

Cargo sets `CARGO` without canonicalizing the executable path, so the path can retain symlinks.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Binary paths at test runtime
Version boundary: Changed in 1.94.0

Cargo now provides `CARGO_BIN_EXE_<name>` at runtime as well as at compile time. An integration test for a binary named `my-tool` can read its path with `std::env::var_os("CARGO_BIN_EXE_my-tool")`.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Cargo executable during target discovery
Version boundary: Changed in 1.96.0

Cargo sets the `CARGO` environment variable when it invokes `rustc -vV` to discover the target, making the Cargo executable path available during that probe.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>
