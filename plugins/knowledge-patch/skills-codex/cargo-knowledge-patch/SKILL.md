---
name: cargo-knowledge-patch
description: "Cargo"
---

# Cargo knowledge patch

## Reference index

- [Build Configuration and Artifacts](references/build-configuration-and-artifacts.md)
- [Commands, Workspaces, and Dependencies](references/commands-workspaces-and-dependencies.md)
- [Nightly and Structured Tooling](references/nightly-and-structured-tooling.md)
- [Packaging, Publishing, and Registries](references/packaging-publishing-and-registries.md)
- [Scripts, Build Scripts, and Environment](references/scripts-build-scripts-and-environment.md)

## Breaking changes and deprecations

- [Target-specific edition warnings](references/commands-workspaces-and-dependencies.md#target-specific-edition-warnings), [Hyphenated lint names in manifests](references/build-configuration-and-artifacts.md#hyphenated-lint-names-in-manifests), [Public dependency tree filter](references/commands-workspaces-and-dependencies.md#public-dependency-tree-filter), [Lockfile path CLI removal and command support](references/commands-workspaces-and-dependencies.md#lockfile-path-cli-removal-and-command-support), and [Removal of `cargo update --breaking`](references/commands-workspaces-and-dependencies.md#removal-of-cargo-update---breaking)
- [Removal of `--out-dir`](references/build-configuration-and-artifacts.md#removal-of---out-dir), [Stable intermediate build directory layout](references/build-configuration-and-artifacts.md#stable-intermediate-build-directory-layout), [Embedded metadata on nightly](references/nightly-and-structured-tooling.md#embedded-metadata-on-nightly), and [Changes to unstable Cargo lints and groups](references/build-configuration-and-artifacts.md#changes-to-unstable-cargo-lints-and-groups)
- [Build plan removal](references/nightly-and-structured-tooling.md#build-plan-removal), [Removal of `--timings=<FMT>`](references/nightly-and-structured-tooling.md#removal-of---timingsfmt), and [Canvas renderer removal from timing reports](references/nightly-and-structured-tooling.md#canvas-renderer-removal-from-timing-reports)
- [`cargo publish --token`](references/packaging-publishing-and-registries.md#cargo-publish---token) and [Relative installation roots without a trailing slash](references/commands-workspaces-and-dependencies.md#relative-installation-roots-without-a-trailing-slash)

## Common workflows

- [Configuration files and precedence](references/build-configuration-and-artifacts.md#configuration-files-and-precedence), [Target selection and target settings](references/build-configuration-and-artifacts.md#target-selection-and-target-settings), and [Intermediate build directories and final artifacts](references/build-configuration-and-artifacts.md#intermediate-build-directories-and-final-artifacts)
- [Automatic fixes and edition migration](references/commands-workspaces-and-dependencies.md#automatic-fixes-and-edition-migration), [Workspace features and inheritance](references/commands-workspaces-and-dependencies.md#workspace-features-and-inheritance), and [Dependency trees and public dependencies](references/commands-workspaces-and-dependencies.md#dependency-trees-and-public-dependencies)
- [Dependency resolution and lockfiles](references/commands-workspaces-and-dependencies.md#dependency-resolution-and-lockfiles) and [Publication time and dependency cooldowns](references/commands-workspaces-and-dependencies.md#publication-time-and-dependency-cooldowns)
- [Creating and verifying package archives](references/packaging-publishing-and-registries.md#creating-and-verifying-package-archives) and [Publishing workspaces and dependency manifests](references/packaging-publishing-and-registries.md#publishing-workspaces-and-dependency-manifests)
- [Cargo script manifests and commands](references/scripts-build-scripts-and-environment.md#cargo-script-manifests-and-commands) and [Build script directives and environment](references/scripts-build-scripts-and-environment.md#build-script-directives-and-environment)
- [Cargo metadata, unit graphs, and manifest schemas](references/nightly-and-structured-tooling.md#cargo-metadata-unit-graphs-and-manifest-schemas) and [Timing reports and build analysis](references/nightly-and-structured-tooling.md#timing-reports-and-build-analysis)
