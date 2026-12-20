---
name: cargo-knowledge-patch
description: Use when checking Cargo version boundaries, compatibility changes, or stable and nightly workflows for builds, workspaces, configuration, and publishing.
---

# Cargo knowledge patch

## References

- [Builds, targets, and artifacts](references/builds-targets-and-artifacts.md)
- [Configuration, networking, and cache](references/configuration-networking-and-cache.md)
- [Packaging, publishing, and registries](references/packaging-publishing-and-registries.md)
- [Scripts, build scripts, and subcommands](references/scripts-build-scripts-and-subcommands.md)
- [Unstable analysis, lints, and build controls](references/unstable-analysis-and-lints.md)
- [Upgrades and compatibility](references/upgrades-and-compatibility.md)
- [Workspaces, dependencies, and metadata](references/workspaces-dependencies-and-metadata.md)

## Breaking changes and deprecations

### Removed flags and features

- [Removal of `cargo update --breaking`](references/workspaces-dependencies-and-metadata.md#removal-of-cargo-update---breaking)
- [Removal of `--out-dir`](references/builds-targets-and-artifacts.md#removal-of---out-dir)
- [Lockfile path CLI removal and command support](references/workspaces-dependencies-and-metadata.md#lockfile-path-cli-removal-and-command-support)
- [Removal of `--timings=<FMT>`](references/unstable-analysis-and-lints.md#removal-of---timingsfmt)
- [Build plan removal](references/unstable-analysis-and-lints.md#build-plan-removal)
- [Canvas renderer removal from timing reports](references/unstable-analysis-and-lints.md#canvas-renderer-removal-from-timing-reports)

### Warnings and deprecations

- [Target-specific edition warnings](references/upgrades-and-compatibility.md#target-specific-edition-warnings)
- [Keyword identifiers in Cargo cfg expressions](references/upgrades-and-compatibility.md#keyword-identifiers-in-cargo-cfg-expressions)
- [Hyphenated lint names in manifests](references/unstable-analysis-and-lints.md#hyphenated-lint-names-in-manifests)
- [Relative installation roots without a trailing slash](references/packaging-publishing-and-registries.md#relative-installation-roots-without-a-trailing-slash)
- [`cargo publish --token`](references/packaging-publishing-and-registries.md#cargo-publish---token)

### Build and platform compatibility

- [Published crate archives with `build.build-dir`](references/packaging-publishing-and-registries.md#published-crate-archives-with-buildbuild-dir)
- [Published crate archives with the default build directory](references/packaging-publishing-and-registries.md#published-crate-archives-with-the-default-build-directory)
- [Stable intermediate build directory layout](references/builds-targets-and-artifacts.md#stable-intermediate-build-directory-layout)
- [OpenSSL 3 and 32-bit installations](references/upgrades-and-compatibility.md#openssl-3-and-32-bit-installations)

## Common workflows

- [Migrate editions and run automatic fixes](references/upgrades-and-compatibility.md#edition-migration-and-automatic-fixes).
- [Load configuration includes](references/configuration-networking-and-cache.md#stable-configuration-includes) and check [include precedence](references/configuration-networking-and-cache.md#include-path-resolution-and-precedence) or [command-line path resolution](references/configuration-networking-and-cache.md#relative-paths-in-command-line-configuration).
- [Set an intermediate build directory](references/builds-targets-and-artifacts.md#stable-intermediate-build-directory), [select the host target](references/builds-targets-and-artifacts.md#host-target-triple-in-target-selection), or [clean workspace members](references/builds-targets-and-artifacts.md#cleaning-workspace-members).
- [Inspect workspace dependency trees](references/workspaces-dependencies-and-metadata.md#workspace-only-dependency-trees), [resolve dependencies with incompatible Rust versions](references/workspaces-dependencies-and-metadata.md#dependency-resolution-with-incompatible-rust-versions), [set a lockfile path](references/workspaces-dependencies-and-metadata.md#stable-lockfile-path-configuration), or [configure dependency cooldowns](references/workspaces-dependencies-and-metadata.md#dependency-cooldowns).
- [Select packages](references/packaging-publishing-and-registries.md#explicit-package-selection-during-packaging), [list package files](references/packaging-publishing-and-registries.md#registry-verification-when-listing-package-files), or [publish multiple workspace crates](references/packaging-publishing-and-registries.md#stable-multi-package-publishing).
- [Set a build warning policy](references/unstable-analysis-and-lints.md#stable-build-warning-policy) or [configure unused dependency warnings](references/unstable-analysis-and-lints.md#stable-unused-dependency-warnings).
