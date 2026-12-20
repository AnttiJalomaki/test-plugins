---
name: turborepo-knowledge-patch
description: Use when upgrading Turborepo or working with version-specific configuration, task execution, caching, repository analysis, and developer tools.
---

# Turborepo knowledge patch

## References

- [Migration and configuration](references/migration-and-configuration.md)
- [Task execution and inputs](references/task-execution-and-inputs.md)
- [Caching, environment, and package managers](references/caching-environment-and-package-managers.md)
- [Repository analysis and structure](references/repository-analysis-and-structure.md)
- [Developer tools and observability](references/developer-tools-and-observability.md)

## Breaking changes and deprecations

- [Deprecated commands](references/repository-analysis-and-structure.md#deprecated-commands) and [the deprecated prune scope flag](references/repository-analysis-and-structure.md#deprecated-prune-scope-flag)
- [Deprecated cache options](references/caching-environment-and-package-managers.md#deprecated-cache-options), [incremental task caching](references/caching-environment-and-package-managers.md#incremental-task-caching), and [the experimental Cargo compile cache](references/caching-environment-and-package-managers.md#experimental-cargo-compile-cache)
- [Deprecated parallel flag](references/task-execution-and-inputs.md#deprecated-parallel-flag) and [daemon use in runs and Watch Mode](references/task-execution-and-inputs.md#daemon-use-in-runs-and-watch-mode)
- [Deprecated graph export formats](references/developer-tools-and-observability.md#deprecated-graph-export-formats)
- [Removed setup requirements and policy](references/migration-and-configuration.md#removed-setup-requirements-and-policy)

## Common workflows

- [Upgrade Turborepo](references/migration-and-configuration.md#catalog-aware-upgrades), [configure schemas](references/migration-and-configuration.md#configuration-files-and-schemas), or [extend task configurations](references/migration-and-configuration.md#task-configuration-and-inheritance).
- [Provision repository toolchains and dependencies](references/migration-and-configuration.md#toolchain-and-dependency-provisioning) or [manage setup locks](references/migration-and-configuration.md#repository-setup-and-locks).
- [Set up sidecars and review shutdown behavior](references/task-execution-and-inputs.md#task-dependencies-and-shutdown), [set task inputs](references/task-execution-and-inputs.md#task-inputs-and-hashing), or [work in Watch Mode](references/task-execution-and-inputs.md#watch-mode).
- [Configure local caching](references/caching-environment-and-package-managers.md#local-cache-and-task-outputs), [link or authenticate to Remote Cache](references/caching-environment-and-package-managers.md#remote-cache-and-credentials), or [configure task environment variables](references/caching-environment-and-package-managers.md#task-environment-and-cache-hashes).
- [Query the repository](references/repository-analysis-and-structure.md#repository-queries-and-package-listings), [select affected tasks](references/repository-analysis-and-structure.md#affected-detection-and-scope-filters), [check package boundaries](references/repository-analysis-and-structure.md#package-boundaries-and-dependency-graphs), or [prune a workspace](references/repository-analysis-and-structure.md#pruning-workspaces).
- [Inspect run logs](references/developer-tools-and-observability.md#run-logs-and-diagnostics), [explore graphs](references/developer-tools-and-observability.md#devtools-and-graph-exports), or [run a local microfrontend proxy](references/developer-tools-and-observability.md#local-microfrontend-development).
