# Workspaces, dependencies, and metadata

## Workspace selection and manifest editing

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

### Experimental manifest schema
Version boundary: Added in 1.84.0

Cargo’s source tree includes the experimental `crates/cargo-util-schemas/manifest.schema.json` for tools that validate or autocomplete `Cargo.toml`.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

## Dependency trees

### Workspace-only dependency trees
Version boundary: Added in 1.85.0

Run `cargo tree --depth workspace` to show only dependencies that are members of the current workspace.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Public dependency trees
Version boundary: Added in 1.87.0

Run `cargo +nightly -Zpublic-dependency tree --depth public` to display public dependencies using the unstable `public-dependency` feature.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Procedural macro filtering in `cargo tree`
Version boundary: Changed in 1.90.0

`cargo tree` now keeps the `no-proc-macro` filter in effect when other edge kinds follow it, as in `cargo tree --edges no-proc-macro,normal`.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Public dependency tree filter
Version boundary: Changed in 1.92.0

With unstable `-Zpublic-dependency`, `--edges public` replaces `--depth public` for displaying public dependencies.

```console
cargo +nightly -Zpublic-dependency tree --edges public
```

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Long variable names in dependency tree formats
Version boundary: Added in 1.93.0

`cargo tree --format` accepts long forms of its template variables alongside the abbreviated forms.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

## Dependency configuration and feature selection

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

### Public dependency version selection
Version boundary: Changed in 1.92.0

With unstable `-Zpublic-dependency`, `cargo add` now takes public dependencies into account when choosing a version.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Artifact dependencies on build-time units
Version boundary: Changed in 1.93.0

With unstable `-Zbindeps`, Cargo stops propagating artifact dependencies to procedural macros or build dependencies.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

## Lockfiles and version resolution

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

### Publication cutoff for lockfile resolution
Version boundary: Added in 1.93.0

The unstable `cargo generate-lockfile --publish-time` flag excludes packages published after the specified time from dependency resolution. The flag is useful only once the registry index includes the `pubtime` field.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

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

## Publication age and dependency cooldowns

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

### Minimum publish age on nightly
Version boundary: unversioned, documented as of 2026-12-21

Unstable `-Zmin-publish-age` dropped support for `registry.min-publish-age`. When `--publish-time` is supplied, Cargo measures the minimum age relative to that timestamp.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Per-registry dependency cooldowns
Version boundary: Added in 1.100

`registries.<name>.min-publish-age` overrides `registry.global-min-publish-age` for registries that support publication times, and can also be set via `CARGO_REGISTRIES_<name>_MIN_PUBLISH_AGE`. Both age settings take `"0"` or an integer followed by `seconds`, `minutes`, `hours`, `days`, `weeks`, or `months`. The default `resolver.incompatible-publish-age = "deny"` ignores versions below the threshold unless they already appear in the lockfile.

```toml
[registries.internal]
min-publish-age = "7 days"
```

Source: <https://doc.rust-lang.org/cargo/reference/config.html>

## Metadata output

### Library-less dependencies in metadata
Version boundary: Changed in 1.35

`cargo metadata` omits dependencies without a library from `resolve.nodes.deps`. Older output represented them with a null entry.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Build target environment variable in `cargo metadata`
Version boundary: Changed in 1.87.0

`cargo metadata` now ignores `CARGO_BUILD_TARGET`.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Build directory in metadata
Version boundary: Added in 1.88.0

The JSON output of `cargo metadata` has a `build_directory` field for the intermediate build directory.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Host target filtering in `cargo metadata`
Version boundary: unversioned, documented as of 2026-01-22

Use `cargo metadata --filter-platform host-tuple` to filter for the host target triple.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>
