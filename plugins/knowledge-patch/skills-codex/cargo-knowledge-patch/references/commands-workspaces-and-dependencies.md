# Commands, Workspaces, and Dependencies

## Package selection and manifests

### Versionless local packages
Version boundary: Changed in 1.75.0

A manifest may omit `package.version`, in which case Cargo uses `0.0.0`. Publishing still requires an explicit `package.version`.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Missing package selections with `--workspace`
Version boundary: Changed in 1.86.0

Cargo now errors if a package named with `--package` is missing when `--workspace` is also passed.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Symlinked manifests in `cargo add`
Version boundary: Changed in 1.89.0

`cargo add` preserves the symlink when it edits a symlinked `Cargo.toml`.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Local package default in `cargo info`
Version boundary: Changed in 1.94.0

`cargo info` now defaults to inspecting the local package when no registry is explicitly specified.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### `cargo init` in the home directory
Version boundary: Changed in 1.95.0

Cargo rejects `cargo init` in the user's home directory to avoid interfering with manifest discovery.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Manifest path shorthand
Version boundary: Added in 1.97.0

Use `-m` as shorthand for `--manifest-path`, as in `cargo build -m crates/app/Cargo.toml`.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

## Automatic fixes and edition migration

### Edition migration for virtual workspace manifests
Version boundary: Changed in 1.85.0

`cargo fix --edition` also migrates workspace dependencies declared in virtual manifests when migrating to Rust 2024.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Staged changes with `cargo fix --allow-dirty`
Version boundary: Changed in 1.86.0

`cargo fix --allow-dirty` now implies `--allow-staged`, so it also permits staged changes.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Target-specific edition warnings
Version boundary: Changed in 1.87.0

Cargo now reports the deprecation of the `<target>.edition` manifest key.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Default targets for automatic fixes
Version boundary: Changed in 1.89.0

`cargo fix` and `cargo clippy --fix` now select the same default targets as `cargo check`. Pass `--all-targets` to fix all Cargo targets. Edition flags such as `--edition` and `--edition-idioms` still imply `--all-targets`.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

## Dependency trees and public dependencies

### Workspace-only dependency trees
Version boundary: Added in 1.85.0

Run `cargo tree --depth workspace` to show only dependencies that are members of the current workspace.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Procedural macro filtering in `cargo tree`
Version boundary: Changed in 1.90.0

`cargo tree` now keeps the `no-proc-macro` filter in effect when other edge kinds follow it, as in `cargo tree --edges no-proc-macro,normal`.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Long variable names in dependency tree formats
Version boundary: Added in 1.93.0

`cargo tree --format` accepts long forms of its template variables alongside the abbreviated forms.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Public dependency trees
Version boundary: Added in 1.87.0

Run `cargo +nightly -Zpublic-dependency tree --depth public` to display public dependencies using the unstable `public-dependency` feature.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Public dependency tree filter
Version boundary: Changed in 1.92.0

With unstable `-Zpublic-dependency`, `--edges public` replaces `--depth public` for displaying public dependencies.

```console
cargo +nightly -Zpublic-dependency tree --edges public
```

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Public dependency version selection
Version boundary: Changed in 1.92.0

With unstable `-Zpublic-dependency`, `cargo add` now takes public dependencies into account when choosing a version.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

## Workspace features and inheritance

### Explicit features alongside all features
Version boundary: Changed in 1.60.0

Cargo honors `--features` alongside `--all-features`, so the same command can also enable an explicit feature from another package.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Default features on inherited dependencies
Version boundary: Changed in 1.69.0

If the workspace dependency sets `default-features = false`, a member that inherits the dependency and explicitly sets `default-features = true` enables its default features.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Disabling default features on inherited dependencies
Version boundary: unversioned, documented as of 2026-12-21

A workspace member on edition 2024 or later can use `serde = { workspace = true, default-features = false }` in `[dependencies]` to disable defaults even when the workspace dependency enables them. On earlier editions, Cargo ignores this override and warns.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Workspace feature unification
Version boundary: Added in 1.86.0

The unstable `-Z feature-unification` flag enables the `resolver.feature-unification` configuration option, which controls how Cargo unifies features across a workspace.

```console
cargo +nightly build -Z feature-unification
```

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Per-package feature unification
Version boundary: Added in 1.90.0

The unstable `-Zfeature-unification` feature supports unifying dependency features separately for each package.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

## Dependency resolution and lockfiles

### Lockfile format for new projects
Version boundary: Changed in 1.41.0

New `Cargo.lock` files use a format that should make source-control merges easier. Projects with an existing lockfile in the old format continue to use that format.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Exact dependency versions from the lockfile
Version boundary: Changed in 1.75.0

When the lockfile already specifies a dependency version, Cargo uses that exact version, including any SemVer build metadata after `+`.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Dependency resolution with incompatible Rust versions
Version boundary: Changed in 1.84

With `resolver.incompatible-rust-versions = "fallback"`, Cargo considers dependencies with incompatible `package.rust-version` values only when no compatible version matches. Override this with `--ignore-rust-version`, by setting a dependency requirement above all compatible versions, or by selecting the version with `cargo update --precise`.

Source: <https://doc.rust-lang.org/cargo/reference/config.html>

### Path bases in virtual manifest patches
Version boundary: Added in 1.85.0

With the unstable `path-bases` feature, dependency entries in `[patch]` can use path bases in a virtual workspace manifest.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Dependency patches in Cargo configuration
Version boundary: unversioned, documented as of 2026-12-20

Cargo configuration accepts manifest-style `[patch]` tables. A configuration patch takes precedence over a `Cargo.toml` patch for the same dependency, and relative dependency paths resolve relative to the configuration file that declares them.

```toml
[patch.crates-io]
foo = { path = "local/foo" }
```

Source: <https://doc.rust-lang.org/cargo/reference/config.html>

### Lockfile path in Cargo configuration
Version boundary: Added in 1.94.0

With unstable `-Zlockfile-path`, set `resolver.lockfile-path` in Cargo configuration. This key replaces the `--lockfile-path` CLI option, which will be removed in a future release.

```toml
[resolver]
lockfile-path = "/path/to/Cargo.lock"
```

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Lockfile path CLI removal and command support
Version boundary: Removed in 1.95.0

The unstable `--lockfile-path` CLI option has been removed. With `-Zlockfile-path`, `cargo fix` and `cargo install` now honor the configured lockfile path.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Configured lockfile paths during installation
Version boundary: Changed in 1.96.0

`cargo install` now ignores `resolver.lockfile-path` even with unstable `-Zlockfile-path` enabled.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Stable lockfile path configuration
Version boundary: Changed in 1.97.0

Stable Cargo now honors `resolver.lockfile-path` when resolving dependencies. This lets a build write its lockfile outside a read-only source tree.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Removal of `cargo update --breaking`
Version boundary: unversioned, documented as of 2026-12-21

Cargo removed the experimental `--breaking` option from `cargo update`.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

## Publication time and dependency cooldowns

### Publication cutoff for lockfile resolution
Version boundary: Added in 1.93.0

The unstable `cargo generate-lockfile --publish-time` flag excludes packages published after the specified time from dependency resolution. The flag is useful only once the registry index includes the `pubtime` field.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Minimum publish age on nightly
Version boundary: unversioned, documented as of 2026-12-21

Unstable `-Zmin-publish-age` dropped support for `registry.min-publish-age`. When `--publish-time` is supplied, Cargo measures the minimum age relative to that timestamp.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Dependency cooldowns
Version boundary: Added in 1.100.0

Opt in through `.cargo/config.toml` to have Cargo skip versions published more recently than the configured minimum age and report versions it held back. Versions without `pubtime` in the registry index are never held back.

```toml
[registry]
global-min-publish-age = "3 days"
```

You can override the cooldown for a single update. The selected version stays in `Cargo.lock` until a later `cargo update` re-resolves it.

```sh
CARGO_RESOLVER_INCOMPATIBLE_PUBLISH_AGE=allow cargo update clap --precise 4.6.9
```

`cargo install` ignores the cooldown for both the installed crate and its dependencies. Pin the installed version with `cargo install foo@1.2.3` if needed.

Source: <https://blog.rust-lang.org/2026/11/12/Rust-1.100.0/>

### Per-registry dependency cooldowns
Version boundary: Added in 1.100

`registries.<name>.min-publish-age` overrides `registry.global-min-publish-age` for registries that support publication times, and can also be set via `CARGO_REGISTRIES_<name>_MIN_PUBLISH_AGE`. Both age settings take `"0"` or an integer followed by `seconds`, `minutes`, `hours`, `days`, `weeks`, or `months`. The default `resolver.incompatible-publish-age = "deny"` ignores versions below the threshold unless they already appear in the lockfile.

```toml
[registries.internal]
min-publish-age = "7 days"
```

Source: <https://doc.rust-lang.org/cargo/reference/config.html>

## Installing and uninstalling packages

### Locked installation without a lockfile
Version boundary: Changed in 1.51.0

`cargo install --locked` warns when it cannot find `Cargo.lock`.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Configuration for local installations
Version boundary: Changed in 1.35

`cargo install --path ./tool` loads `./tool/.cargo/config` from the directory being installed.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Relative installation roots without a trailing slash
Version boundary: Deprecated in 1.93.0

A relative `install.root` path without a trailing slash still resolves from the current working directory and now triggers a deprecation warning. Cargo will resolve this case relative to the configuration file in a future release.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Installation with a non-default toolchain
Version boundary: Changed in 1.96.0

`cargo install` now warns when it runs with a non-default toolchain.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Obsolete binaries during installation upgrades
Version boundary: unversioned, documented as of 2026-12-20

When `cargo install` replaces an older package version, it deletes previously installed binaries that the new version no longer provides.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Uninstalling the current package
Version boundary: Changed in 1.30.0

Run `cargo uninstall` from within a package to uninstall it without passing its name.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

## Tests and documentation

### Example builds with a test filter
Version boundary: Changed in 1.35

A filtered run such as `cargo test foo` skips building examples unless they set `test = true`.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Cross-compiled doctests
Version boundary: Changed in 1.89.0

The `doctest-xcompile` behavior is now stable. `cargo test` automatically runs doctests when cross-compiling for a target that differs from the host, just as it does for other tests.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Binary paths at test runtime
Version boundary: Changed in 1.94.0

Cargo now provides `CARGO_BIN_EXE_<name>` at runtime as well as at compile time. An integration test for a binary named `my-tool` can read its path with `std::env::var_os("CARGO_BIN_EXE_my-tool")`.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Existing dependency docs with `--no-deps`
Version boundary: unversioned, documented as of 2025-10-30

`cargo doc --no-deps` skips generating dependency docs and keeps any previously generated dependency docs.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Documentation cleanup across targets
Version boundary: Changed in 1.93.0

When the rustc version differs, `cargo doc` clears generated documentation only for the requested targets.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Rustdoc dependency tracking
Version boundary: Added in 1.88.0

Run `cargo +nightly doc -Zrustdoc-depinfo` to opt in to using rustdoc’s dep-info files to decide whether to regenerate documentation.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Merging rustdoc indexes from separate outputs
Version boundary: Added in 1.93.0

Run `cargo +nightly doc -Zrustdoc-mergeable-info` to let Cargo run rustdoc in parallel and merge cross-crate information, such as the search and source-file indexes, from separate output directories.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

## Help, completion, and aliases

### Bash completion for third-party subcommands
Version boundary: Added in 1.87.0

Cargo now forwards Bash completions for third-party Cargo subcommands.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Native completion for features and subcommands
Version boundary: Changed in 1.92.0

Cargo's unstable `native-completions` feature now completes `--features` values and third-party subcommand names. It shows local crates and features ahead of those from other workspace members.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Bash completion for configuration overrides
Version boundary: Added in 1.93.0

Cargo's Bash completions suggest values for `--config`.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Manpages for nested subcommands
Version boundary: Added in 1.96.0

`cargo help` can display a nested subcommand’s manpage. Run `cargo help report future-incompat`.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Completion for global options
Version boundary: Changed in 1.96.0

Shell completion now suggests `--config` and `--color` before the subcommand. The unstable `native-completions` feature also completes the argument to `--config`.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Overriding built-in short aliases
Version boundary: unversioned, documented as of 2026-12-20

User aliases may override the built-in short aliases `b`, `r`, `t`, and `c`.

```toml
[alias]
b = "build --release"
```

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>
