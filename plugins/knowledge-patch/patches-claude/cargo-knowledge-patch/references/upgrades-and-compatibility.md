# Upgrades and compatibility

## Platform prerequisites and security

### Unix crate extraction permissions

**Cargo 1.94.0.** On Unix-like systems, use a toolchain patched for both crate-extraction vulnerabilities that can change permissions outside the extraction directory. [CVE-2026-33055](https://github.com/advisories/GHSA-gchp-q4r4-x4ff), [CVE-2026-33056](https://github.com/advisories/GHSA-j4xf-2g29-59ph)

### Runtime libraries and FreeBSD certificates

**Cargo 1.87.0.** Cargo now depends on OpenSSL 3. Cargo binaries from the official Rust distribution require `libatomic` on 32-bit platforms.

**Cargo 1.94.0.** The Cargo 1.94 release line restores certificate handling on FreeBSD by rolling back the libcurl 8.17.0 update in 1.94.0 to 8.15.0.

## Manifest and project compatibility

### Package editions and TOML syntax

**Cargo 1.87.0.** Cargo now warns about `edition` keys in target tables such as `[[bin]]`. Set the edition under `[package]`.

**Cargo 1.94.0.** Cargo parses TOML 1.1 in manifests and configuration files. Using its new syntax in `Cargo.toml` requires Cargo 1.94 or later for development, and Cargo publishes a manifest that older TOML parsers can still read.

### Home directory initialization

**Cargo 1.95.0.** `cargo init` now rejects the home directory because a manifest there can interfere with project discovery in subdirectories. Run `cargo init my-project` to initialize a project inside it.

### Keyword-named cfgs and boolean predicates

**Cargo 1.85.0.** Bare keywords such as `cfg(true)` and `cfg(false)` now trigger a future-incompatibility warning in Cargo manifests and configuration. Use a raw identifier such as `cfg(r#true)` to keep matching a cfg literally named `true`.

```toml
[target.'cfg(r#true)'.dependencies]
```

**Cargo 1.88.0.** Cargo accepts `true` and `false` as `cfg` predicates in manifests and configuration. This dependency applies to every target.

```toml
[target.'cfg(not(false))'.dependencies]
serde = "1"
```

### Versionless local packages

Cargo 1.75 lets packages omit `package.version` and assigns them version `0.0.0` locally. Publishing still requires an explicit version. [#12786](https://github.com/rust-lang/cargo/pull/12786)

## Automatic fixes and edition migration

### Target selection for automatic fixes

**Cargo 1.89.0.** `cargo fix` and `cargo clippy --fix` now select the same default targets as `cargo check`. Pass `--all-targets` to fix all targets. `--edition` and `--edition-idioms` still imply `--all-targets`.

```console
cargo fix --all-targets
cargo clippy --fix --all-targets
```

### Dirty worktrees and virtual workspace migration

**Cargo 1.86.0.** `cargo fix --allow-dirty` now implies `--allow-staged`, so one flag permits fixes in a worktree with both staged and unstaged changes.

**Cargo 1.85.0.** `cargo fix --edition` now migrates workspace dependencies for Rust 2024 when the workspace root has a virtual manifest.

### Suggestion limits and failed fixes

`cargo fix` skips compiler suggestions that require edits to more than one file. [#6402](https://github.com/rust-lang/cargo/pull/6402)

With `cargo fix --broken-code`, Cargo leaves applied edits on disk even if the edited code fails to compile. [#6316](https://github.com/rust-lang/cargo/pull/6316)

### Compiler wrapper bypass

Cargo added a bypass for `RUSTC_WRAPPER` during the `cargo fix` compiler pass. [#5983](https://github.com/rust-lang/cargo/pull/5983)

## Removed and deprecated interfaces

### Build plans

**Cargo 1.93.0.** Nightly Cargo has removed `cargo build --build-plan`.

### Final artifact directory

**Cargo 1.95.0.** Replace the removed unstable `--out-dir` option with `--artifact-dir` to copy final build artifacts to a chosen directory.

```console
cargo +nightly build -Zunstable-options --artifact-dir dist
```

### Compiler working directory

Cargo 1.84 adds nightly `-Zroot-dir` to configure the directory from which Cargo invokes rustc. The unstable `CARGO_RUSTC_CURRENT_DIR` environment variable was removed in the same release. [#14752](https://github.com/rust-lang/cargo/pull/14752) [#14799](https://github.com/rust-lang/cargo/pull/14799)

### Relative installation roots

**Cargo 1.93.0.** Cargo warns when `install.root` is a relative path without a trailing slash. This form currently resolves against the working directory and is slated to become config-relative.

## Lockfile format compatibility

### Lockfile v4 and older toolchains

Cargo 1.78 can read lockfile format v4, and Cargo 1.83 makes it the default for creating and updating lockfiles. When the lockfile must work with a pre-1.78 toolchain, set `package.rust-version` to the project's actual MSRV so Cargo can select a compatible format for new lockfiles. [#12852](https://github.com/rust-lang/cargo/pull/12852) [#14595](https://github.com/rust-lang/cargo/pull/14595) [#12861](https://github.com/rust-lang/cargo/pull/12861)

### Preserving existing lockfile formats

Cargo 1.41 uses the merge-friendly lockfile format for newly generated `Cargo.lock` files and preserves the format of existing lockfiles. [#7070](https://github.com/rust-lang/cargo/pull/7070) [#7579](https://github.com/rust-lang/cargo/pull/7579)

### Exact versions with build metadata

Starting with Cargo 1.75, a locked dependency version selects the exact release, including any `+` build metadata. This matters when a registry carries versions that differ only in that suffix. [#12772](https://github.com/rust-lang/cargo/pull/12772)
