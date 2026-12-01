# Scripts, build scripts, and subcommands

## Single-file Cargo scripts

### Embedded dependencies, editions, and package IDs

**Cargo 1.85.0.** With `-Zscript`, `cargo add` and `cargo remove` can edit a script's embedded manifest. Pass the script as the manifest path.

```console
cargo +nightly add -Zscript --manifest-path tool.rs anyhow
cargo +nightly remove -Zscript --manifest-path tool.rs anyhow
```

**Cargo 1.85.0.** `cargo fix --edition` can migrate a Cargo script's embedded manifest when `-Zscript` is enabled.

**Cargo 1.86.0.** With `-Zscript`, `cargo pkgid` accepts a Cargo script as the manifest path and prints its package ID.

```console
cargo +nightly pkgid -Zscript --manifest-path tool.rs
```

**Cargo 1.96.0.** With nightly `-Zscript`, `cargo fix` can add an explicit edition to the script's embedded manifest.

Unreleased nightly `-Zscript` writes an explicit edition whenever Cargo mutates the embedded manifest, including dependency edits through `cargo add` and `cargo remove`. [#17038](https://github.com/rust-lang/cargo/pull/17038)

### Release profiles and workspace isolation

**Cargo 1.85.0.** With `-Zscript`, Cargo now honors the release profile when building scripts.

**Cargo 1.89.0.** With nightly `-Zscript`, a Cargo script ignores any surrounding Cargo workspace.

### Embedded manifest syntax and restrictions

**Cargo 1.92.0.** With `-Zscript`, trailing whitespace on a frontmatter fence must be horizontal. Spaces and tabs are accepted.

**Cargo 1.92.0.** With `-Zscript`, Cargo rejects embedded manifest fields that are unsupported in single-file scripts.

### Script executable paths and binary names

**Cargo 1.92.0.** Cargo overrides the default `argv[0]` when it launches a `-Zscript` script. Use `std::env::current_exe()` if the script needs the compiled executable's path.

**Cargo 1.92.0.** With `-Zscript`, the binary name defaults to `package.name` in the embedded manifest. Cargo also applies less sanitization to inferred script names.

### Script configuration discovery

**Cargo 1.95.0.** With nightly `-Zscript`, Cargo starts configuration discovery from the script's directory even when you invoke it from elsewhere.

### Script lockfiles and output directories

**Cargo 1.92.0.** With `-Zscript`, Cargo stores the script's lockfile in its build directory and uses build-directory templating to determine the script's target directory.

**Cargo 1.95.0.** With nightly `-Zscript`, each script has a lockfile whose location is independent of `build.build-dir`. Changing the build directory keeps the script on the same lockfile.

**Cargo 1.93.0.** With `-Zscript`, Cargo falls back to the supplied path for `workspace-path-hash` if canonicalization fails. This lets scripts backed by Linux `memfd` files run.

### Script lint and edition diagnostics

**Cargo 1.96.0.** With nightly `-Zscript`, Cargo suppresses the `unused_features` lint for embedded manifests.

**Cargo 1.96.0.** With nightly `-Zscript`, Cargo emits script edition warnings even in quiet mode.

## Build scripts

### Activated features and debug assertions

**Cargo 1.85.0.** Cargo sets `CARGO_CFG_FEATURE` for `build.rs` with the activated features of the package being built.

**Cargo 1.93.0.** Cargo sets `CARGO_CFG_DEBUG_ASSERTIONS` for a build script when its package's profile enables debug assertions. Check for it with `std::env::var_os("CARGO_CFG_DEBUG_ASSERTIONS").is_some()`.

### Reruns for configured environment changes

**Cargo 1.86.0.** A `cargo::rerun-if-env-changed=VAR` directive now triggers a build script rerun when `VAR` changes through Cargo's `[env]` configuration table.

### Multiple scripts and their output directories

**Cargo 1.90.0.** The nightly `multiple-build-scripts` feature lets a single package run more than one build script.

**Cargo 1.92.0.** With `multiple-build-scripts`, Cargo exposes each build script's output directory through `<script-name>_OUT_DIR`. For a script named `prepare` that generates `generated.rs`, the package can include it at compile time.

```rust
include!(concat!(env!("prepare_OUT_DIR"), "/generated.rs"));
```

### Metadata without a links key

**Cargo 1.94.0.** With nightly `-Zany-build-script-metadata`, build scripts can emit metadata even when the package has no `links` key. Cargo exposes the output to dependents as `CARGO_DEP_<name>_<key>` environment variables.

```rust
fn main() {
    println!("cargo::metadata=API_VERSION=1");
}
```

### Cdylib linker arguments in build-script overrides

Use `rustc-cdylib-link-arg` in a `[target.<triple>.<links>]` table to supply cdylib linker arguments when overriding a build script.

```toml
[target.x86_64-unknown-linux-gnu.foo]
rustc-cdylib-link-arg = ["-Wl,-z,now"]
```

## Commands, completions, and integrations

### Manifest-path shorthand and nested help

**Cargo 1.97.0.** Use `-m` as a shorthand for `--manifest-path`.

```console
cargo build -m crates/app/Cargo.toml
```

**Cargo 1.96.0.** `cargo help` now accepts a nested subcommand path and displays that subcommand's manpage.

```console
cargo help report future-incompat
```

### Cargo executable path for subcommands

**Cargo 1.87.0.** External subcommands now receive the calling Cargo binary's path in the `CARGO` environment variable.

**Cargo 1.88.0.** Cargo sets `CARGO` without canonicalizing the executable path, so the value can retain symlink components.

### Shell and native completions

**Cargo 1.87.0.** Cargo's Bash completion now forwards completion requests to third-party subcommands.

**Cargo 1.93.0.** Cargo's Bash completions now offer values for `--config`.

**Cargo 1.92.0.** With `native-completions`, Cargo completes `--features` values and third-party subcommand names. Workspace completion gives the local crate and its features priority over other members.

**Cargo 1.96.0.** Shell completions now offer `--config` and `--color` before the subcommand. Cargo's native completions can also complete the argument to `--config`.

### JSON diagnostic rendering and build completion

`--message-format` accepts a comma-separated list or repeated flags. In JSON mode, `json-diagnostic-short` requests short rendered diagnostics and `json-diagnostic-rendered-ansi` keeps ANSI styling in the rendered text. [#7214](https://github.com/rust-lang/cargo/pull/7214)

```console
cargo check --message-format=json,json-diagnostic-rendered-ansi
```

Cargo 1.44 emits a `build-finished` JSON message when compilation ends. Tools wrapping `cargo run` or `cargo test` can use it to stop parsing subsequent program output as Cargo build messages. [#8069](https://github.com/rust-lang/cargo/pull/8069)

## Embedding Cargo and related crates

### Artifact dependency getters

**Cargo 1.90.0.** Code that uses Cargo as a library can now inspect artifact dependency information through public getters.

### Git backend and shared global context

**Cargo 1.90.0.** Applications that embed Cargo can now use gix's reqwest backend for Git operations.

**Cargo 1.92.0.** Cargo's library type `GlobalContext` now implements `Sync`, so callers can share a reference to it across threads.

### Registry schema and terminal rendering crates

**Cargo 1.90.0.** `cargo-util-schemas` now exposes `IndexPackage`, the type that describes a package entry in a registry index.

**Cargo 1.96.0.** The published `cargo-util-terminal` crate provides Cargo's shell output, styling, and diagnostic rendering utilities.
