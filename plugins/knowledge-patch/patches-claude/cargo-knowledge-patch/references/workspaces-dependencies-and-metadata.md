# Workspaces, dependencies, and metadata

## Workspace selection and dependency editing

### Missing packages in workspace selections

**Cargo 1.86.0.** When you combine `--workspace` with `--package`, Cargo errors if a package named by `--package` is missing.

### Symlinked manifests in cargo add

**Cargo 1.89.0.** `cargo add` now edits the linked `Cargo.toml` while preserving the symlink.

### Named path bases and patch precedence

**Cargo 1.85.0.** The unstable `path-bases` feature allows named bases for path dependencies in `[patch]` entries in virtual workspace manifests.

A configured registry name can key a `[patch]` table. For a registry named `internal`, this resolves its `widget` package from a local checkout. [#6456](https://github.com/rust-lang/cargo/pull/6456)

```toml
[patch.internal]
widget = { path = "../widget" }
```

A `[patch]` entry in Cargo configuration takes precedence over a patch for the same dependency in `Cargo.toml`. This lets a local configuration select its own checkout.

## Dependency features and graphs

### Workspace and per-package feature unification

**Cargo 1.86.0.** On nightly, `-Z feature-unification` enables the `resolver.feature-unification` configuration key, which controls how Cargo unifies dependency features across workspace members.

```console
cargo +nightly -Z feature-unification build
```

**Cargo 1.90.0.** Nightly `-Zfeature-unification` now supports unifying dependency features separately for each package, so workspace members can use different feature sets for the same dependency.

### Additional features with all-features

Since Cargo 1.60, `--features` is still applied alongside `--all-features`. For a package that depends on `serde`, this builds with all of the package's features and with the dependency's `derive` feature. [#10337](https://github.com/rust-lang/cargo/pull/10337)

```console
cargo build --all-features --features serde/derive
```

### Workspace dependency trees

**Cargo 1.85.0.** Use `--depth workspace` to show only dependencies that are members of the current workspace.

```console
cargo tree --depth workspace
```

### Public dependency selection and tree edges

**Cargo 1.92.0.** With `-Zpublic-dependency`, `cargo add` takes public dependencies into account when choosing a version.

**Cargo 1.87.0.** On nightly, use `--depth public` with `-Zpublic-dependency` to show public dependencies in `cargo tree`.

```console
cargo +nightly -Zpublic-dependency tree --depth public
```

**Cargo 1.92.0.** With `-Zpublic-dependency`, `--edges public` replaces `--depth public` for displaying public dependencies.

```console
cargo +nightly -Zpublic-dependency tree --edges public
```

### Proc-macro exclusions and tree formatting

**Cargo 1.90.0.** When `cargo tree --edges` combines `no-proc-macro` with other edge kinds, subsequent edge selectors preserve the proc-macro exclusion.

**Cargo 1.93.0.** `cargo tree --format` now accepts long-form placeholder names. See `cargo help tree` for the format variables.

Cargo 1.55 adds `{lib}` to `cargo tree --format` for scripts that need the library target name alongside the package. [#9663](https://github.com/rust-lang/cargo/pull/9663)

```console
cargo tree --format '{p} {lib}'
```

### Artifact dependency propagation and compatibility

**Cargo 1.93.0.** With nightly `-Zbindeps`, Cargo no longer propagates artifact dependencies to proc macros or build dependencies.

Unreleased nightly Cargo removes compatibility mode for artifacts under `-Zbindeps`. [#17016](https://github.com/rust-lang/cargo/pull/17016)

## Metadata queries

### Build targets and directory metadata

**Cargo 1.87.0.** `cargo metadata` now ignores `CARGO_BUILD_TARGET`.

**Cargo 1.88.0.** With nightly `-Zbuild-dir`, `cargo metadata` reports the intermediate build directory in its `build_directory` field.

### Host-platform filtering

**Cargo 1.93.0.** Pass `host-tuple` to `cargo metadata --filter-platform` to filter the dependency graph for the current host.

```console
cargo metadata --format-version 1 --filter-platform host-tuple
```

### Public dependency status

Since Cargo 1.83, nightly `cargo metadata` reports whether dependencies are public or private when run with `-Zpublic-dependency`. [#14504](https://github.com/rust-lang/cargo/pull/14504)

## Lockfiles and version selection

### Relocating lockfiles

**Cargo 1.94.0.** With nightly `-Zlockfile-path`, set `resolver.lockfile-path` in Cargo configuration to select a lockfile location. This key replaces the `--lockfile-path` CLI option, which is slated for removal.

```toml
[resolver]
lockfile-path = "/tmp/my-project/Cargo.lock"
```

**Cargo 1.95.0.** Nightly `-Zlockfile-path` has removed its `--lockfile-path` CLI option. Use `resolver.lockfile-path` in Cargo configuration, which `cargo fix` and `cargo install` now honor.

**Cargo 1.96.0.** With nightly `-Zlockfile-path`, `cargo install` now ignores `resolver.lockfile-path`.

`resolver.lockfile-path` works on stable Cargo 1.97. Drop `-Zlockfile-path` when using this setting to keep the lockfile outside a read-only source tree. [#16694](https://github.com/rust-lang/cargo/pull/16694)

A path set through `resolver.lockfile-path` must end with the filename `Cargo.lock`.

### Breaking updates and precise version selection

Cargo 1.81 introduces the unstable `cargo update --breaking` option for upgrading dependencies across semver-incompatible version boundaries. [#13979](https://github.com/rust-lang/cargo/pull/13979)

```console
cargo +nightly update -Zunstable-options --breaking
```

Stable Cargo 1.80 and later let `cargo update -p <crate> --precise <version>` select a specific yanked release. Nightly Cargo also supports explicitly selecting prereleases with `-Zprecise-pre-release`, implemented in Cargo 1.79. [#13974](https://github.com/rust-lang/cargo/pull/13974) [#13626](https://github.com/rust-lang/cargo/pull/13626)

```console
cargo +nightly update -Zprecise-pre-release -p example-crate --precise 2.0.0-beta.1
```

### Publication cutoffs and dependency cooldowns

**Cargo 1.93.0.** Nightly `cargo generate-lockfile` accepts `--publish-time` to exclude package versions published after the given time. The cutoff is useful once the registry index supplies `pubtime`.

(2026-11-cargo-release-notes)

Cargo 1.100 can defer selecting recently published versions using `registry.global-min-publish-age` in `.cargo/config.toml`. The cooldown applies only to versions whose index entries contain `pubtime`, and `cargo install` bypasses it for both the installed crate and its dependencies. [Release notes](https://blog.rust-lang.org/2026/11/12/Rust-1.100.0/#cargo-min-publish-age-a-k-a-dependency-cooldowns)

```toml
[registry]
global-min-publish-age = "3 days"
```

To select a newer release immediately, override the cooldown for a single precise update. The selected version stays in `Cargo.lock` until an update re-resolves it.

```console
CARGO_RESOLVER_INCOMPATIBLE_PUBLISH_AGE=allow cargo update clap --precise 4.6.9
```

## Vendoring dependencies

### Archive fidelity and nested Git files

**Cargo 1.89.0.** `cargo vendor` extracts registry dependencies directly from their crate archives to preserve the original files. Vendoring also retains files with `.rej` and `.orig` suffixes.

**Cargo 1.94.0.** `cargo vendor` now filters Git attributes and ignore files in subdirectories as well as at the dependency root. This avoids checksum failures when the vendored code is committed to a Git repository.

### Multiple Git revisions and hidden entries

Since Cargo 1.68, `cargo vendor` emits a separate source-replacement entry for each Git revision it vendors from the same repository. Keep the entries for all revisions in the generated configuration. [Cargo 1.68 changes](https://github.com/rust-lang/cargo/compare/f6e737b1...rust-1.68.0)

When refreshing an existing vendor directory, `cargo vendor` preserves entries whose names start with a dot. [#7242](https://github.com/rust-lang/cargo/pull/7242)
