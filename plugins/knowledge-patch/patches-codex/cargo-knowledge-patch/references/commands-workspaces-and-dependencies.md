# Commands, Workspaces, and Dependencies

## Manifest selection and package configuration

### Manifest-path shorthand

(1.97.0) Use `-m` as a shorthand for `--manifest-path`.

```console
cargo build -m crates/app/Cargo.toml
```

### Home directory restriction for `cargo init`

(1.95.0) `cargo init` now rejects the home directory because a manifest there can interfere with project discovery in subdirectories. Run `cargo init my-project` to initialize a project inside it.

### Versionless local packages

Cargo 1.75 lets packages omit `package.version` and assigns them version `0.0.0` locally. Publishing still requires an explicit version. [#12786](https://github.com/rust-lang/cargo/pull/12786)

### Target-specific edition deprecation

(1.87.0) Cargo now warns about `edition` keys in target tables such as `[[bin]]`. Set the edition under `[package]`.

### TOML 1.1 manifests and configuration

(1.94.0) Cargo parses TOML 1.1 in manifests and configuration files. Using its new syntax in `Cargo.toml` requires Cargo 1.94 or later for development, and Cargo publishes a manifest that older TOML parsers can still read.

### Keyword-named cfgs and boolean predicates

(1.85.0) Bare keywords such as `cfg(true)` and `cfg(false)` now trigger a future-incompatibility warning in Cargo manifests and configuration. Use a raw identifier such as `cfg(r#true)` to keep matching a cfg literally named `true`.

```toml
[target.'cfg(r#true)'.dependencies]
```

(1.88.0) Cargo accepts `true` and `false` as `cfg` predicates in manifests and configuration. This dependency applies to every target.

```toml
[target.'cfg(not(false))'.dependencies]
serde = "1"
```

### Missing packages with `--workspace`

(1.86.0) When you combine `--workspace` with `--package`, Cargo errors if a package named by `--package` is missing.

## Automatic fixes and edition migration

### Default target selection for automatic fixes

(1.89.0) `cargo fix` and `cargo clippy --fix` now select the same default targets as `cargo check`. Pass `--all-targets` to fix all targets. `--edition` and `--edition-idioms` still imply `--all-targets`.

```console
cargo fix --all-targets
cargo clippy --fix --all-targets
```

### `cargo fix --allow-dirty` covers staged changes

(1.86.0) `cargo fix --allow-dirty` now implies `--allow-staged`, so one flag permits fixes in a worktree with both staged and unstaged changes.

### Edition migration for virtual workspaces

(1.85.0) `cargo fix --edition` now migrates workspace dependencies for Rust 2024 when the workspace root has a virtual manifest.

### Multi-file suggestions in automatic fixes

`cargo fix` skips compiler suggestions that require edits to more than one file. [#6402](https://github.com/rust-lang/cargo/pull/6402)

### Retaining edits after failed fixes

With `cargo fix --broken-code`, Cargo leaves applied edits on disk even if the edited code fails to compile. [#6316](https://github.com/rust-lang/cargo/pull/6316)

### Compiler wrappers during automatic fixes

Cargo added a bypass for `RUSTC_WRAPPER` during the `cargo fix` compiler pass. [#5983](https://github.com/rust-lang/cargo/pull/5983)

## Dependency edits, features, and version selection

### Symlinked manifests in `cargo add`

(1.89.0) `cargo add` now edits the linked `Cargo.toml` while preserving the symlink.

### Additional features with `--all-features`

Since Cargo 1.60, `--features` is still applied alongside `--all-features`. For a package that depends on `serde`, this builds with all of the package's features and with the dependency's `derive` feature. [#10337](https://github.com/rust-lang/cargo/pull/10337)

```console
cargo build --all-features --features serde/derive
```

### Workspace and per-package feature unification

(1.86.0) On nightly, `-Z feature-unification` enables the `resolver.feature-unification` configuration key, which controls how Cargo unifies dependency features across workspace members.

```console
cargo +nightly -Z feature-unification build
```

(1.90.0) Nightly `-Zfeature-unification` now supports unifying dependency features separately for each package, so workspace members can use different feature sets for the same dependency.

### Updating across breaking version boundaries

Cargo 1.81 introduces the unstable `cargo update --breaking` option for upgrading dependencies across semver-incompatible version boundaries. [#13979](https://github.com/rust-lang/cargo/pull/13979)

```console
cargo +nightly update -Zunstable-options --breaking
```

### Selecting yanked or prerelease versions

Stable Cargo 1.80 and later let `cargo update -p <crate> --precise <version>` select a specific yanked release. Nightly Cargo also supports explicitly selecting prereleases with `-Zprecise-pre-release`, implemented in Cargo 1.79. [#13974](https://github.com/rust-lang/cargo/pull/13974) [#13626](https://github.com/rust-lang/cargo/pull/13626)

```console
cargo +nightly update -Zprecise-pre-release -p example-crate --precise 2.0.0-beta.1
```

### Public dependencies in `cargo add` version selection

(1.92.0) With `-Zpublic-dependency`, `cargo add` takes public dependencies into account when choosing a version.

### Path bases in virtual manifest patches

(1.85.0) The unstable `path-bases` feature allows named bases for path dependencies in `[patch]` entries in virtual workspace manifests.

### Patching a named registry

A configured registry name can key a `[patch]` table. For a registry named `internal`, this resolves its `widget` package from a local checkout. [#6456](https://github.com/rust-lang/cargo/pull/6456)

```toml
[patch.internal]
widget = { path = "../widget" }
```

## Dependency trees

### Workspace-only dependency trees

(1.85.0) Use `--depth workspace` to show only dependencies that are members of the current workspace.

```console
cargo tree --depth workspace
```

### Tree format placeholders

(1.93.0) `cargo tree --format` now accepts long-form placeholder names. See `cargo help tree` for the format variables.

Cargo 1.55 adds `{lib}` to `cargo tree --format` for scripts that need the library target name alongside the package. [#9663](https://github.com/rust-lang/cargo/pull/9663)

```console
cargo tree --format '{p} {lib}'
```

### Proc-macro exclusions in dependency trees

(1.90.0) When `cargo tree --edges` combines `no-proc-macro` with other edge kinds, subsequent edge selectors preserve the proc-macro exclusion.

### Public dependency edges

(1.92.0) With `-Zpublic-dependency`, `--edges public` replaces `--depth public` for displaying public dependencies.

```console
cargo +nightly -Zpublic-dependency tree --edges public
```

(1.87.0) On nightly, use `--depth public` with `-Zpublic-dependency` to show public dependencies in `cargo tree`.

```console
cargo +nightly -Zpublic-dependency tree --depth public
```

## Lockfile formats, locations, and publication cutoffs

### Lockfile format compatibility

Cargo 1.78 can read lockfile format v4, and Cargo 1.83 makes it the default for creating and updating lockfiles. When the lockfile must work with a pre-1.78 toolchain, set `package.rust-version` to the project's actual MSRV so Cargo can select a compatible format for new lockfiles. [#12852](https://github.com/rust-lang/cargo/pull/12852) [#14595](https://github.com/rust-lang/cargo/pull/14595) [#12861](https://github.com/rust-lang/cargo/pull/12861)

Cargo 1.41 uses the merge-friendly lockfile format for newly generated `Cargo.lock` files and preserves the format of existing lockfiles. [#7070](https://github.com/rust-lang/cargo/pull/7070) [#7579](https://github.com/rust-lang/cargo/pull/7579)

### Exact lockfile versions with build metadata

Starting with Cargo 1.75, a locked dependency version selects the exact release, including any `+` build metadata. This matters when a registry carries versions that differ only in that suffix. [#12772](https://github.com/rust-lang/cargo/pull/12772)

### Relocating the lockfile

`resolver.lockfile-path` works on stable Cargo 1.97. Drop `-Zlockfile-path` when using this setting to keep the lockfile outside a read-only source tree. [#16694](https://github.com/rust-lang/cargo/pull/16694)

(1.94.0) With nightly `-Zlockfile-path`, set `resolver.lockfile-path` in Cargo configuration to select a lockfile location. This key replaces the `--lockfile-path` CLI option, which is slated for removal.

```toml
[resolver]
lockfile-path = "/tmp/my-project/Cargo.lock"
```

(1.95.0) Nightly `-Zlockfile-path` has removed its `--lockfile-path` CLI option. Use `resolver.lockfile-path` in Cargo configuration, which `cargo fix` and `cargo install` now honor.

(1.96.0) With nightly `-Zlockfile-path`, `cargo install` now ignores `resolver.lockfile-path`.

A path set through `resolver.lockfile-path` must end with the filename `Cargo.lock`.

### Publication cutoff for lockfile generation

(1.93.0) Nightly `cargo generate-lockfile` accepts `--publish-time` to exclude package versions published after the given time. The cutoff is useful once the registry index supplies `pubtime`.

## Cleaning build outputs

### Workspace cleanup

(1.93.0) Use `cargo clean --workspace` to remove build artifacts for workspace members only.

### Explicit clean directories

(1.97.0) `cargo clean --target-dir` now requires the specified directory to look like a Cargo target directory before removing it.

Cargo 1.97 treats an explicitly selected `--target-dir` that does not exist as a successful no-op. [#16934](https://github.com/rust-lang/cargo/pull/16934)

### Configured targets in `cargo clean`

Cargo 1.97 honors the `build.target` configuration when cleaning build outputs. [#16988](https://github.com/rust-lang/cargo/pull/16988)

## Test and doctest selection

### Doctests when cross-compiling

Starting with Cargo 1.89, `cargo test --target <triple>` includes doctests by default for a target other than the host. The `doctest-xcompile` feature gate is no longer needed. [#15462](https://github.com/rust-lang/cargo/pull/15462)

### Example builds with a test filter

A name filter such as `cargo test parse` skips building examples by default. An example marked `test = true` still builds. [#6683](https://github.com/rust-lang/cargo/pull/6683)

### Compile-only doctest selection

`cargo test --doc --no-run` returns an error because Cargo does not support a compile-only run for doctests through that flag combination. [#6628](https://github.com/rust-lang/cargo/pull/6628)

### Frozen tests with a partial cache

(1.95.0) `cargo test --frozen` no longer fails on missing downloads for dependencies the selected tests do not need.

## Installing and uninstalling packages

### Relative installation-root deprecation

(1.93.0) Cargo warns when `install.root` is a relative path without a trailing slash. This form currently resolves against the working directory and is slated to become config-relative.

### Installation with a missing lockfile

Since Cargo 1.51, `cargo install --locked` warns and can continue when the package has no `Cargo.lock`. Reproducing the publisher's locked dependency versions requires that the package ship the lockfile. [#9108](https://github.com/rust-lang/cargo/pull/9108)

### Previewing an installation

Cargo 1.83 adds a nightly dry run for `cargo install` that leaves the installed binaries alone. [#14280](https://github.com/rust-lang/cargo/pull/14280)

```console
cargo +nightly install -Zunstable-options --dry-run ripgrep
```

### Obsolete binaries during installation upgrades

When `cargo install` replaces an installed package, it removes previously installed binaries that the replacement no longer provides. [#7246](https://github.com/rust-lang/cargo/pull/7246)

### Uninstalling the current package

Run `cargo uninstall` from a package directory to uninstall that package without passing its name. [#5927](https://github.com/rust-lang/cargo/pull/5927)

### Installation with a non-default toolchain

(1.96.0) `cargo install` now warns when the active toolchain differs from the default toolchain.

## Command help, aliases, completion, and frozen mode

### Manpages for nested subcommands

(1.96.0) `cargo help` now accepts a nested subcommand path and displays that subcommand's manpage.

```console
cargo help report future-incompat
```

### Overriding built-in short aliases

Cargo's `[alias]` configuration can replace its built-in short aliases `b`, `r`, `t`, and `c`. [#6259](https://github.com/rust-lang/cargo/pull/6259)

```toml
[alias]
c = "check --all-targets"
```

### Shell completion

(1.87.0) Cargo's Bash completion now forwards completion requests to third-party subcommands.

(1.93.0) Cargo's Bash completions now offer values for `--config`.

(1.92.0) With `native-completions`, Cargo completes `--features` values and third-party subcommand names. Workspace completion gives the local crate and its features priority over other members.

(1.96.0) Shell completions now offer `--config` and `--color` before the subcommand. Cargo's native completions can also complete the argument to `--config`.

### Consistent frozen mode

(1.87.0) Cargo now honors `--frozen` wherever `--offline` or `--locked` is accepted.
