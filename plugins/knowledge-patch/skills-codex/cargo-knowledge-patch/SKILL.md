---
name: cargo-knowledge-patch
description: "Cargo"
---

# Cargo knowledge patch

## References

- [Build Configuration and Artifacts](references/build-configuration-and-artifacts.md)
- [Commands, Workspaces, and Dependencies](references/commands-workspaces-and-dependencies.md)
- [Nightly and Structured Tooling](references/nightly-and-structured-tooling.md)
- [Packaging, Publishing, and Registries](references/packaging-publishing-and-registries.md)
- [Scripts, Build Scripts, and Environment](references/scripts-build-scripts-and-environment.md)

## Breaking changes and removals

| Rule | Version boundary |
| --- | --- |
| [Stable intermediate build directory layout](references/build-configuration-and-artifacts.md#stable-intermediate-build-directory-layout) | Changed in 1.100.0 |
| [Build plan removal](references/nightly-and-structured-tooling.md#build-plan-removal) | Removed in 1.93.0 |
| [Removal of `--timings=<FMT>`](references/nightly-and-structured-tooling.md#removal-of---timingsfmt) | Removed in 1.94.0 |
| [Canvas renderer removal from timing reports](references/nightly-and-structured-tooling.md#canvas-renderer-removal-from-timing-reports) | Removed in 1.95.0 |
| [Removal of `--out-dir`](references/build-configuration-and-artifacts.md#removal-of---out-dir) | Removed in 1.95.0 |
| [Lockfile path CLI removal and command support](references/commands-workspaces-and-dependencies.md#lockfile-path-cli-removal-and-command-support) | Removed in 1.95.0 |
| [Public dependency tree filter](references/commands-workspaces-and-dependencies.md#public-dependency-tree-filter) | Changed in 1.92.0 |
| [OpenSSL 3 and 32-bit installations](references/commands-workspaces-and-dependencies.md#openssl-3-and-32-bit-installations) | Changed in 1.87.0 |

## Deprecations

| Rule | Version boundary |
| --- | --- |
| [Target-specific edition warnings](references/commands-workspaces-and-dependencies.md#target-specific-edition-warnings) | Changed in 1.87.0 |
| [`cargo publish --token`](references/packaging-publishing-and-registries.md#cargo-publish---token) | Deprecated in 1.92.0 |
| [Relative installation roots without a trailing slash](references/commands-workspaces-and-dependencies.md#relative-installation-roots-without-a-trailing-slash) | Deprecated in 1.93.0 |

## Common workflows

- Manage workspaces and dependencies with [manifest and workspace commands](references/commands-workspaces-and-dependencies.md#manifest-and-workspace-commands), [dependency trees](references/commands-workspaces-and-dependencies.md#dependency-trees), and [dependency resolution and lockfiles](references/commands-workspaces-and-dependencies.md#dependency-resolution-and-lockfiles).
- Configure builds with [configuration files and precedence](references/build-configuration-and-artifacts.md#configuration-files-and-precedence), [build directories and artifacts](references/build-configuration-and-artifacts.md#build-directories-and-artifacts), and [target selection and the standard library](references/build-configuration-and-artifacts.md#target-selection-and-the-standard-library).
- Check [Cargo lints and build warnings](references/commands-workspaces-and-dependencies.md#cargo-lints-and-build-warnings) and inspect [build timings and reports](references/nightly-and-structured-tooling.md#build-timings-and-reports).
- Package and publish using [workspace packaging and publishing](references/packaging-publishing-and-registries.md#workspace-packaging-and-publishing), [package file selection and verification](references/packaging-publishing-and-registries.md#package-file-selection-and-verification), and [registry authentication](references/packaging-publishing-and-registries.md#registry-authentication).
- Work with [Cargo script manifests and commands](references/scripts-build-scripts-and-environment.md#cargo-script-manifests-and-commands) and [build script inputs and metadata](references/scripts-build-scripts-and-environment.md#build-script-inputs-and-metadata).
