---
name: turborepo-knowledge-patch
description: "Turborepo"
---

# Turborepo knowledge patch

## Reference index

- [Package Boundaries and Environment Linting](references/boundaries-and-linting.md)
- [Configuration and Task Inputs](references/configuration-and-inputs.md)
- [Ecosystem, Documentation, and Migrations](references/ecosystem-and-migrations.md)
- [Execution and Caching](references/execution-and-caching.md)
- [Queries, Observability, and Terminal UI](references/queries-observability-and-ui.md)

## Breaking changes and deprecations

- **2.9.0** · [Deprecated commands](references/queries-observability-and-ui.md#deprecated-commands), [cache options](references/execution-and-caching.md#deprecated-cache-options), [parallel flag](references/execution-and-caching.md#deprecated-parallel-flag), [graph export formats](references/queries-observability-and-ui.md#deprecated-graph-export-formats), [prune scope flag](references/ecosystem-and-migrations.md#deprecated-prune-scope-flag), and [daemon removal from runs and Watch Mode](references/execution-and-caching.md#daemon-use-in-runs-and-watch-mode)
- **2.10.12** · [Removal of incremental task caching](references/execution-and-caching.md#incremental-task-caching)
- **2.11.3** · [Removal of the experimental Cargo compile cache](references/execution-and-caching.md#experimental-cargo-compile-cache)
- **2.11.11** · [Removed setup requirements and policy](references/ecosystem-and-migrations.md#removed-setup-requirements-and-policy)

## Common workflows

- Set up [managed toolchains](references/ecosystem-and-migrations.md#managed-toolchain-setup) or [prune a workspace](references/ecosystem-and-migrations.md#pruning-workspaces).
- Define [tasks and inherited configuration](references/configuration-and-inputs.md#task-definitions-and-configuration-inheritance), configure [task inputs](references/configuration-and-inputs.md#task-inputs-and-hashing), and run [tasks with sidecars](references/execution-and-caching.md#sidecar-tasks).
- Select work with [affected detection](references/execution-and-caching.md#affected-detection) and [filters](references/execution-and-caching.md#package-and-git-range-filters), or inspect it with [repository queries](references/queries-observability-and-ui.md#repository-queries-and-package-listings).
- Configure the [task cache](references/execution-and-caching.md#task-cache-settings-and-artifact-reuse) and [Remote Cache](references/execution-and-caching.md#remote-cache), and inspect [task logs](references/queries-observability-and-ui.md#observability-and-task-logs).
- Check [package boundaries](references/boundaries-and-linting.md#package-boundaries) and [environment declarations](references/boundaries-and-linting.md#environment-linting).
