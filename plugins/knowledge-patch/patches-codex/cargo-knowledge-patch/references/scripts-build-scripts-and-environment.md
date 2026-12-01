# Scripts, Build Scripts, and Environment

## Build script inputs, reruns, linking, and metadata

### Activated features in build scripts

(1.85.0) Cargo sets `CARGO_CFG_FEATURE` for `build.rs` with the activated features of the package being built.

### Profile debug assertions in build scripts

(1.93.0) Cargo sets `CARGO_CFG_DEBUG_ASSERTIONS` for a build script when its package's profile enables debug assertions. Check for it with `std::env::var_os("CARGO_CFG_DEBUG_ASSERTIONS").is_some()`.

### Build script reruns for configured environment changes

(1.86.0) A `cargo::rerun-if-env-changed=VAR` directive now triggers a build script rerun when `VAR` changes through Cargo's `[env]` configuration table.

### Cdylib linker arguments and tests

(1.87.0) Cargo now skips arguments from `cargo::rustc-link-arg-cdylib` when linking test targets.

### Cdylib linker arguments in build script overrides

Use `rustc-cdylib-link-arg` in a `[target.<triple>.<links>]` table to supply cdylib linker arguments when overriding a build script.

```toml
[target.x86_64-unknown-linux-gnu.foo]
rustc-cdylib-link-arg = ["-Wl,-z,now"]
```

### Multiple build scripts and output directories

(1.90.0) The nightly `multiple-build-scripts` feature lets a single package run more than one build script.

(1.92.0) With `multiple-build-scripts`, Cargo exposes each build script's output directory through `<script-name>_OUT_DIR`. For a script named `prepare` that generates `generated.rs`, the package can include it at compile time.

```rust
include!(concat!(env!("prepare_OUT_DIR"), "/generated.rs"));
```

### Metadata from any build script

(1.94.0) With nightly `-Zany-build-script-metadata`, build scripts can emit metadata even when the package has no `links` key. Cargo exposes the output to dependents as `CARGO_DEP_<name>_<key>` environment variables.

```rust
fn main() {
    println!("cargo::metadata=API_VERSION=1");
}
```

## Cargo and compiler environment

### Cargo environment for compiler queries

(1.86.0) `cargo rustc --print` now sets up the Cargo environment before running the compiler query.

### Cargo executable path

(1.87.0) External subcommands now receive the calling Cargo binary's path in the `CARGO` environment variable.

(1.88.0) Cargo sets `CARGO` without canonicalizing the executable path, so the value can retain symlink components.

(1.96.0) Cargo sets `CARGO` for its `rustc -vV` target-discovery probe, so compiler wrappers can read the Cargo executable path during the probe.

### Compiler wrappers during rustc discovery

Since Cargo 1.79, `RUSTC_WRAPPER`, `RUSTC_WORKSPACE_WRAPPER`, and Cargo's `[env]` configuration apply to the initial `rustc -vV` probe as well as builds. [#13659](https://github.com/rust-lang/cargo/pull/13659)

### Environment variables restricted in Cargo configuration

Set `CARGO_HOME`, `RUSTUP_HOME`, and `RUSTUP_TOOLCHAIN` in the invoking environment. Cargo rejects `CARGO_HOME` in its `[env]` table since 1.69 and rejects the two rustup variables there since 1.71. [#11644](https://github.com/rust-lang/cargo/pull/11644) [#12101](https://github.com/rust-lang/cargo/pull/12101) [#12107](https://github.com/rust-lang/cargo/pull/12107)

## Integration-test and benchmark paths

### Scratch paths for integration tests and benchmarks

Cargo 1.54 provides `CARGO_TARGET_TMPDIR` to integration tests and benchmarks. Use `env!("CARGO_TARGET_TMPDIR")` to obtain the scratch directory under the build target directory. [#9375](https://github.com/rust-lang/cargo/pull/9375)

### Runtime paths to package binaries

(1.94.0) Integration tests can now read `CARGO_BIN_EXE_<name>` at runtime with `std::env::var_os`. For a package binary named `my-tool`, this test runs the binary built by Cargo.

```rust
#[test]
fn runs_packaged_binary() {
    let binary = std::env::var_os("CARGO_BIN_EXE_my-tool").unwrap();
    let status = std::process::Command::new(binary).status().unwrap();
    assert!(status.success());
}
```

## Editing and building single-file scripts

### Editing dependencies in Cargo scripts

(1.85.0) With `-Zscript`, `cargo add` and `cargo remove` can edit a script's embedded manifest. Pass the script as the manifest path.

```console
cargo +nightly add -Zscript --manifest-path tool.rs anyhow
cargo +nightly remove -Zscript --manifest-path tool.rs anyhow
```

### Script editions and manifest edits

(1.85.0) `cargo fix --edition` can migrate a Cargo script's embedded manifest when `-Zscript` is enabled.

(1.96.0) With nightly `-Zscript`, `cargo fix` can add an explicit edition to the script's embedded manifest.

Unreleased nightly `-Zscript` writes an explicit edition whenever Cargo mutates the embedded manifest, including dependency edits through `cargo add` and `cargo remove`. [#17038](https://github.com/rust-lang/cargo/pull/17038)

### Release profiles for Cargo scripts

(1.85.0) With `-Zscript`, Cargo now honors the release profile when building scripts.

### Package IDs for Cargo scripts

(1.86.0) With `-Zscript`, `cargo pkgid` accepts a Cargo script as the manifest path and prints its package ID.

```console
cargo +nightly pkgid -Zscript --manifest-path tool.rs
```

### Workspace isolation and configuration discovery

(1.89.0) With nightly `-Zscript`, a Cargo script ignores any surrounding Cargo workspace.

(1.95.0) With nightly `-Zscript`, Cargo starts configuration discovery from the script's directory even when you invoke it from elsewhere.

### Embedded manifest restrictions and fences

(1.92.0) With `-Zscript`, trailing whitespace on a frontmatter fence must be horizontal. Spaces and tabs are accepted.

(1.92.0) With `-Zscript`, Cargo rejects embedded manifest fields that are unsupported in single-file scripts.

### Cargo script argument zero

(1.92.0) Cargo overrides the default `argv[0]` when it launches a `-Zscript` script. Use `std::env::current_exe()` if the script needs the compiled executable's path.

### Cargo script binary names

(1.92.0) With `-Zscript`, the binary name defaults to `package.name` in the embedded manifest. Cargo also applies less sanitization to inferred script names.

### Script lockfiles and directory paths

(1.92.0) With `-Zscript`, Cargo stores the script's lockfile in its build directory and uses build-directory templating to determine the script's target directory.

(1.95.0) With nightly `-Zscript`, each script has a lockfile whose location is independent of `build.build-dir`. Changing the build directory keeps the script on the same lockfile.

(1.93.0) With `-Zscript`, Cargo falls back to the supplied path for `workspace-path-hash` if canonicalization fails. This lets scripts backed by Linux `memfd` files run.

### Unused feature lint in Cargo scripts

(1.96.0) With nightly `-Zscript`, Cargo suppresses the `unused_features` lint for embedded manifests.

### Script edition warnings in quiet mode

(1.96.0) With nightly `-Zscript`, Cargo emits script edition warnings even in quiet mode.
