---
name: turborepo-knowledge-patch
description: "Turborepo"
---

# Turborepo knowledge patch

## References

- [Package Boundaries and Environment Linting](references/boundaries-and-linting.md)
- [Configuration and Task Inputs](references/configuration-and-inputs.md)
- [Ecosystem, Documentation, and Migrations](references/ecosystem-and-migrations.md)
- [Execution and Caching](references/execution-and-caching.md)
- [Queries, Observability, and Terminal UI](references/queries-observability-and-ui.md)

## Breaking changes and deprecations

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

### Removed setup requirements and policy
Version boundary: Removed in 2.11.11

`turbo setup` drops the `verify-system` policy and the requirement to Git-ignore `.turbo/`.

Source: <https://github.com/vercel/turborepo/releases/tag/v2.11.11>

## Common workflows

- Configure [task inheritance](references/configuration-and-inputs.md#configuration-files-and-inheritance), [task inputs](references/configuration-and-inputs.md#task-inputs-and-hashing), and [task environments](references/configuration-and-inputs.md#task-environment).
- Run [tasks and sidecars](references/execution-and-caching.md#task-execution-and-sidecars) and configure [Watch Mode](references/execution-and-caching.md#watch-mode).
- Scope runs with [affected detection and filters](references/queries-observability-and-ui.md#affected-detection-and-filters) and inspect [repository queries and listings](references/queries-observability-and-ui.md#repository-queries-and-listings).
- Configure [local caching](references/execution-and-caching.md#local-caching) and [Remote Cache](references/execution-and-caching.md#remote-cache).
- Apply [package boundary checks](references/boundaries-and-linting.md#boundary-checks-and-imports) and [environment linting](references/boundaries-and-linting.md#environment-linting).
- [Prune workspaces](references/ecosystem-and-migrations.md#pruning-workspaces) and provision tools with [managed toolchain setup](references/ecosystem-and-migrations.md#managed-toolchain-setup).
