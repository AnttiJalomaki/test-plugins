---
name: cargo-knowledge-patch
description: Version-specific Cargo guidance for upgrades, configuration, builds, dependencies, and publishing.
---

# Cargo knowledge patch

Load this skill when upgrading Cargo or checking which rules apply to the Cargo version used by a project.

## References

- [Builds, targets, and artifacts](references/builds-targets-and-artifacts.md) for target selection, tests, build directories, cleanup, and rustdoc.
- [Configuration, networking, and cache](references/configuration-networking-and-cache.md) for merging settings, includes, environment variables, Git, HTTP, credentials, and cache cleanup.
- [Packaging, publishing, and registries](references/packaging-publishing-and-registries.md) for package verification, workspace releases, archives, vendoring, and registry operations.
- [Scripts, build scripts, and subcommands](references/scripts-build-scripts-and-subcommands.md) for Cargo scripts, native linking, external subcommands, and completion.
- [Unstable analysis, lints, and build controls](references/unstable-analysis-and-lints.md) for compiler controls, timings, SBOMs, Cargo lints, and build warning policy.
- [Upgrades and compatibility](references/upgrades-and-compatibility.md) for manifest syntax, platform support, project creation, and installation.
- [Workspaces, dependencies, and metadata](references/workspaces-dependencies-and-metadata.md) for feature selection, dependency trees, version resolution, lockfiles, and metadata.

## Breaking changes and deprecations

- [Manifest syntax changes and warnings](references/upgrades-and-compatibility.md#project-creation-and-manifest-syntax), including keyword identifiers in Cargo cfg expressions.
- [Published crate archive changes](references/packaging-publishing-and-registries.md#published-crate-archives) and [the intermediate build directory layout](references/builds-targets-and-artifacts.md#stable-intermediate-build-directory-layout).
- [Timing format and renderer removals](references/unstable-analysis-and-lints.md#timing-reports-and-build-analysis).
- [Lockfile path CLI removal and command support](references/workspaces-dependencies-and-metadata.md#lockfile-path-cli-removal-and-command-support).

### Build plan removal
Version boundary: Removed in 1.93.0

Cargo removed the unstable `build-plan` feature entirely.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Removal of `--out-dir`
Version boundary: Removed in 1.95.0

Cargo removed the deprecated unstable `--out-dir` option. Use `--artifact-dir <directory>` to copy build artifacts to a specified directory.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Target-specific edition warnings
Version boundary: Changed in 1.87.0

Cargo now reports the deprecation of the `<target>.edition` manifest key.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### `cargo publish --token`
Version boundary: Deprecated in 1.92.0

The `--token` option for `cargo publish` is soft-deprecated and remains available.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Relative installation roots without a trailing slash
Version boundary: Deprecated in 1.93.0

A relative `install.root` path without a trailing slash still resolves from the current working directory and now triggers a deprecation warning. Cargo will resolve this case relative to the configuration file in a future release.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

## Common workflows

- [Load additional Cargo configuration files](references/configuration-networking-and-cache.md#precedence-includes-and-paths).
- [Publish multiple workspace packages](references/packaging-publishing-and-registries.md#stable-multi-package-publishing).
- [Use dependency cooldowns](references/workspaces-dependencies-and-metadata.md#dependency-cooldowns).
- [Configure the build warning policy](references/unstable-analysis-and-lints.md#build-warning-policy) and [check unused dependency warnings](references/unstable-analysis-and-lints.md#stable-unused-dependency-warnings).

### Manifest path shorthand
Version boundary: Added in 1.97.0

Use `-m` as shorthand for `--manifest-path`, as in `cargo build -m crates/app/Cargo.toml`.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Host target triple in target selection
Version boundary: Added in 1.91.0

Cargo expands the literal `host-tuple` to the host machine’s target triple in both `--target` and `build.target`. Use `cargo build --target host-tuple` or set the following in Cargo configuration.

```toml
[build]
target = "host-tuple"
```

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Workspace-only dependency trees
Version boundary: Added in 1.85.0

Run `cargo tree --depth workspace` to show only dependencies that are members of the current workspace.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Edition migration for virtual workspace manifests
Version boundary: Changed in 1.85.0

`cargo fix --edition` also migrates workspace dependencies declared in virtual manifests when migrating to Rust 2024.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Staged changes with `cargo fix --allow-dirty`
Version boundary: Changed in 1.86.0

`cargo fix --allow-dirty` now implies `--allow-staged`, so it also permits staged changes.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>

### Default targets for automatic fixes
Version boundary: Changed in 1.89.0

`cargo fix` and `cargo clippy --fix` now select the same default targets as `cargo check`. Pass `--all-targets` to fix all Cargo targets. Edition flags such as `--edition` and `--edition-idioms` still imply `--all-targets`.

Source: <https://doc.rust-lang.org/cargo/CHANGELOG.html>
