---
name: turborepo-knowledge-patch
description: Use for version-specific Turborepo guidance when upgrading, configuring a workspace, running tasks, or diagnosing caching and tooling behavior.
---

# Turborepo knowledge patch

## References

- [Caching, environment, and package managers](references/caching-environment-and-package-managers.md)
- [Developer tools and observability](references/developer-tools-and-observability.md)
- [Migration and configuration](references/migration-and-configuration.md)
- [Repository analysis and structure](references/repository-analysis-and-structure.md)
- [Task execution and inputs](references/task-execution-and-inputs.md)

## Removals, deprecations, and migration changes

### Deprecated commands
Version boundary: Deprecated in 2.9.0

Use `turbo query affected` in place of `turbo-ignore`. The functionality of `turbo scan` is obsolete. Both deprecated commands warn when used.

Source: <https://turborepo.dev/blog/2-9>

### Deprecated cache options
Version boundary: Deprecated in 2.9.0

Use these `--cache` options when migrating existing invocations or environment settings.

- `--no-cache` → `--cache=local:r,remote:r`
- `--remote-only` or `TURBO_REMOTE_ONLY` → `--cache=remote:rw`
- `--remote-cache-read-only` or `TURBO_REMOTE_CACHE_READ_ONLY` → `--cache=local:rw,remote:r`

Source: <https://turborepo.dev/blog/2-9>

### Deprecated parallel flag
Version boundary: Deprecated in 2.9.0

For long-running tasks that need to run together, migrate from `--parallel` to `persistent` and `with` in `turbo.json`.

Source: <https://turborepo.dev/blog/2-9>

### Daemon use in runs and Watch Mode
Version boundary: Removed in 2.9.0

`turbo run` and `turbo watch` no longer use the daemon. The `--daemon` and `--no-daemon` flags, the `TURBO_DAEMON` environment variable, and the `daemon` configuration key are deprecated.

Source: <https://turborepo.dev/blog/2-9>

### Deprecated graph export formats
Version boundary: Deprecated in 2.9.0

For `.png`, `.jpg`, or `.pdf` graph exports, switch to `.svg`, `.html`, `.mermaid`, or `.dot`. SVG rendering is native, as in `turbo run build --graph=tasks.svg`. Use `turbo query` in place of `--graph` with a `.json` filename.

Source: <https://turborepo.dev/blog/2-9>

### Deprecated prune scope flag
Version boundary: Deprecated in 2.9.0

Pass the package as a positional argument, as in `turbo prune web`, to replace `turbo prune --scope=web`.

Source: <https://turborepo.dev/blog/2-9>

### Incremental task caching
Version boundary: Removed in 2.10.12

Turborepo no longer uses incremental task caching.

Source: <https://github.com/vercel/turborepo/releases/tag/v2.10.12>

### Experimental Cargo compile cache
Version boundary: Removed in 2.11.3

Turborepo removed the experimental sccache-backed compile cache for Cargo.

Source: <https://github.com/vercel/turborepo/releases/tag/v2.11.3>

### Version in query JSON
Version boundary: Changed in 2.11.4

If a script consumes `turbo query` JSON, read the version from the JSON payload. Turborepo no longer prints the separate version banner with JSON output.

Source: <https://github.com/vercel/turborepo/releases/tag/v2.11.4>

### Removed setup requirements and policy
Version boundary: Removed in 2.11.11

`turbo setup` drops the `verify-system` policy and the requirement to Git-ignore `.turbo/`.

Source: <https://github.com/vercel/turborepo/releases/tag/v2.11.11>

## Common workflows

- [Set up repository tools](references/migration-and-configuration.md#experimental-repository-setup) and [configure package inheritance](references/migration-and-configuration.md#extending-configurations-from-workspace-packages).
- [Run sidecar tasks](references/task-execution-and-inputs.md#sidecar-tasks), [use Watch Mode](references/task-execution-and-inputs.md#watch-mode), and [hash generated inputs](references/task-execution-and-inputs.md#just-in-time-input-hashing).
- [Query affected tasks and packages](references/repository-analysis-and-structure.md#querying-affected-tasks-and-packages), [check package boundaries](references/repository-analysis-and-structure.md#package-boundaries-and-import-resolution), and [prune for production](references/repository-analysis-and-structure.md#production-pruning).
- [Configure local cache eviction](references/caching-environment-and-package-managers.md#automatic-local-cache-eviction) and [use Remote Cache](references/caching-environment-and-package-managers.md#remote-cache-and-credentials).
- [Explore package and task graphs](references/developer-tools-and-observability.md#devtools) and [read structured logs](references/developer-tools-and-observability.md#experimental-structured-logs).
