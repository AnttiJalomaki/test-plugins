# Execution and Caching

## Task lifecycle

### Sidecar tasks
Version boundary: Added in 2.5.0

Use `with` on a persistent task to start its long-running runtime dependencies alongside it. Set `tasks.dev` in the web package’s `turbo.json` to the following object so starting `web#dev` also starts `api#start`.

```json
{
  "with": ["api#start"],
  "persistent": true,
  "cache": false
}
```

Source: <https://turborepo.dev/blog/turbo-2-5>

### Deprecated parallel flag
Version boundary: Deprecated in 2.9.0

For long-running tasks that need to run together, migrate from `--parallel` to `persistent` and `with` in `turbo.json`.

Source: <https://turborepo.dev/blog/2-9>

### Sidecar shutdown
Version boundary: Changed in 2.11.3

When a parent task exits, Turborepo stops the sidecar tasks started through its `with` field.

Source: <https://github.com/vercel/turborepo/releases/tag/v2.11.3>

### Continue when task dependencies succeed
Version boundary: Added in 2.5.0

Use `turbo run test --continue=dependencies-successful` to continue after failures. All of a task’s dependencies must succeed before that task can run.

Source: <https://turborepo.dev/blog/turbo-2-5>

### Passthrough arguments for package tasks
Version boundary: Changed in 2.5.0

Tasks selected with `package#task` receive passthrough arguments.

Source: <https://turborepo.dev/blog/turbo-2-5>

### Shutdown on SIGHUP
Version boundary: Changed in 2.6.0

Turborepo shuts down gracefully on `SIGHUP`.

Source: <https://turborepo.dev/blog/turbo-2-6>

### Graceful task shutdown
Version boundary: Changed in 2.10.0

Turborepo automatically forwards Ctrl+C, `SIGINT`, or `SIGTERM` to tasks and waits for them to exit so their cleanup can finish. Press Ctrl+C again to force exit.

Source: <https://turborepo.dev/blog/2-10>

### pnpm execution on Windows
Version boundary: Changed in 2.10.12

Turborepo invokes `pnpm` directly on Windows.

Source: <https://github.com/vercel/turborepo/releases/tag/v2.10.12>

### Native task dependencies
Version boundary: Changed in 2.10.13

Native tasks retain their task dependencies across entry points.

Source: <https://github.com/vercel/turborepo/releases/tag/v2.10.13>

### Leading flags with implicit runs
Version boundary: Changed in 2.10.13

When omitting the `run` subcommand, you can put flags before the task name, as in `turbo --filter=web build`.

Source: <https://github.com/vercel/turborepo/releases/tag/v2.10.13>

### Repeatable CLI options
Version boundary: Changed in 2.11.2

CLI options that support repetition can again be passed more than once in an invocation.

Source: <https://github.com/vercel/turborepo/releases/tag/v2.11.2>

### Turbo commands in root tasks
Version boundary: Changed in 2.11.10

Root tasks can invoke non-recursive Turbo commands.

Source: <https://github.com/vercel/turborepo/releases/tag/v2.11.10>

### Task exclusions in dependencies
Version boundary: Changed in 2.11.11

Task exclusions also apply when Turborepo resolves task dependencies.

Source: <https://github.com/vercel/turborepo/releases/tag/v2.11.11>

## Watch Mode

### Experimental Watch Mode cache writes
Version boundary: Added in 2.4.0

Opt in to cache writes in Watch Mode with `turbo watch dev --experimental-write-cache`.

Source: <https://turborepo.dev/blog/turbo-2-4>

### JSONC in Watch Mode
Version boundary: Changed in 2.6.0

`turbo watch` supports repositories configured with `turbo.jsonc`.

Source: <https://turborepo.dev/blog/turbo-2-6>

### Interruptible task restarts in Watch Mode
Version boundary: Changed in 2.7.0

Watch Mode can restart interruptible tasks more selectively after changes.

Source: <https://turborepo.dev/blog/turbo-2-7>

### Watch Mode on macOS volumes
Version boundary: Changed in 2.8.0

Watch Mode supports non-root volumes on macOS.

Source: <https://turborepo.dev/blog/2-8>

### Daemon use in runs and Watch Mode
Version boundary: Removed in 2.9.0

`turbo run` and `turbo watch` no longer use the daemon. The `--daemon` and `--no-daemon` flags, the `TURBO_DAEMON` environment variable, and the `daemon` configuration key are deprecated.

Source: <https://turborepo.dev/blog/2-9>

### Watch Mode in single-package workspaces
Version boundary: Changed in 2.9.0

`turbo watch` runs in single-package workspaces.

Source: <https://turborepo.dev/blog/2-9>

### Root-relative inputs in Watch Mode
Version boundary: Changed in 2.10.13

With task-level Watch Mode filtering enabled, changes to workspace-root inputs can trigger reruns of tasks that declare those inputs.

Source: <https://github.com/vercel/turborepo/releases/tag/v2.10.13>

### Workspace discovery in Watch Mode
Version boundary: Changed in 2.11.11

Watch Mode discovers workspace packages added while it is running. Version 2.11.12 removes the blanket rerun of every watch task after a file watcher rescan.

Source: <https://github.com/vercel/turborepo/releases/tag/v2.11.11>, <https://github.com/vercel/turborepo/releases/tag/v2.11.12>

## Package and Git-range filters

### Tasks omitted by filters
Version boundary: Changed in 2.5.0

When a filter omits a requested task, the run skips that task without raising an error for the omission.

Source: <https://turborepo.dev/blog/turbo-2-5>

### Directory filters
Version boundary: Changed in 2.8.0

Turborepo applies an explicit directory filter without injecting a package name.

Source: <https://turborepo.dev/blog/2-8>

### Combining affected and filtered scopes
Version boundary: Changed in 2.10.0

`--affected` and `--filter` can be used together to intersect the two scopes. For example, `turbo run build --affected --filter=web` selects `web` only if affected, and `turbo query ls --affected --filter=web` applies the same intersection to package listings.

Source: <https://turborepo.dev/blog/2-10>

### Two-dot Git ranges in filters
Version boundary: Added in 2.10.0

Filter selectors accept a two-dot Git range, as in `turbo run build --filter='[main..HEAD]'`.

Source: <https://turborepo.dev/blog/2-10>

### Directory glob validation in filters
Version boundary: Changed in 2.11.5

Turborepo validates the base path of a directory glob in a scope selector passed to `--filter`.

Source: <https://github.com/vercel/turborepo/releases/tag/v2.11.5>

### Exclude-self location filters
Version boundary: Changed in 2.11.12

Location filters preserve exclude-self behavior when the location is unbraced.

Source: <https://github.com/vercel/turborepo/releases/tag/v2.11.12>

### Changed dependencies in Git-range filters
Version boundary: Changed in 2.11.17

Git-range filters that select dependents keep the changed dependency packages that seeded the selection.

Source: <https://github.com/vercel/turborepo/releases>

## Affected detection

### Renamed paths in affected detection
Version boundary: Changed in 2.4.0

Affected detection treats both the old and new paths of a renamed file as changed.

Source: <https://turborepo.dev/blog/turbo-2-4>

### Task-level change detection and filtering
Version boundary: Added in 2.9.0

Enable these flags independently under `futureFlags` in `turbo.json`.

- `affectedUsingTaskInputs` makes `--affected` select at task granularity using `inputs` globs.
- `watchUsingTaskInputs` makes `turbo watch` rerun only tasks whose `inputs` match changed files.
- `filterUsingTasks` makes `--filter` use task `inputs` globs for Git-range filters and traverse the task graph for `...` selectors.

Source: <https://turborepo.dev/blog/2-9>

### Root package changes in affected runs
Version boundary: Changed in 2.9.0

A change to the root `package.json` no longer automatically marks the entire repository affected under `--affected`.

Source: <https://turborepo.dev/blog/2-9>

### Just-in-time inputs in affected detection
Version boundary: Changed in 2.10.6

Task-level affected detection checks changed files against the globs in just-in-time input objects.

Source: <https://github.com/vercel/turborepo/releases/tag/v2.10.6>

### Remote base refs in GitHub Actions
Version boundary: Added in 2.10.8

In GitHub Actions, Turborepo can resolve remote base refs when the corresponding future flag is enabled.

Source: <https://github.com/vercel/turborepo/releases/tag/v2.10.8>

### Affected detection across toolchains
Version boundary: Added in 2.10.10

Repository-level affected detection can account for changes across toolchains in the same repository.

Source: <https://github.com/vercel/turborepo/releases/tag/v2.10.10>

### Invalid globs in affected task detection
Version boundary: Changed in 2.10.12

Affected task detection identifies the invalid glob in its diagnostic.

Source: <https://github.com/vercel/turborepo/releases/tag/v2.10.12>

### Static affected-package discovery
Version boundary: Added in 2.11.0

Static repository discovery can produce affected-package candidates. Turborepo can infer which Cargo and uv packages are affected from their static package inputs.

Source: <https://github.com/vercel/turborepo/releases/tag/v2.11.0>

### Root dependency changes in affected detection
Version boundary: Changed in 2.11.3

Affected detection treats changes to the root package's internal dependencies as global changes.

Source: <https://github.com/vercel/turborepo/releases/tag/v2.11.3>

### Negated global dependencies in affected detection
Version boundary: Changed in 2.11.4

Affected detection honors negated globs in `globalDependencies` when deciding whether a changed file affects the entire repository.

Source: <https://github.com/vercel/turborepo/releases/tag/v2.11.4>

### Task-level affected inputs
Version boundary: Changed in 2.11.10

Task-level affected detection matches changes to package configuration files and directory inputs.

Source: <https://github.com/vercel/turborepo/releases/tag/v2.11.10>

### Global inputs in affected runs
Version boundary: Changed in 2.11.12

Affected detection checks `globalDependencies` before mapping changes to packages or lockfiles. A change to the root `.gitattributes` selects all tasks in affected runs.

Source: <https://github.com/vercel/turborepo/releases/tag/v2.11.12>

### Affected selection before package inference
Version boundary: Changed in 2.11.17

`--affected` resolves changes across the full graph before inferring the package scope.

Source: <https://github.com/vercel/turborepo/releases>

### Preloaded package manifests in affected selection
Version boundary: Changed in 2.11.17

A package manifest change selects tasks that preload that manifest.

Source: <https://github.com/vercel/turborepo/releases>

### Bun package copies in affected detection
Version boundary: Changed in 2.11.17

Affected detection accounts for every Bun copy of a package.

Source: <https://github.com/vercel/turborepo/releases>

### Root manifest changes in repositories without lockfiles
Version boundary: Changed in 2.11.17-canary.1

A change to the root manifest selects every task when there is no lockfile.

Source: <https://github.com/vercel/turborepo/releases>

## Affected detection and lockfiles

### Affected detection for uv lockfile changes
Version boundary: Changed in 2.10.13

Affected detection can mark individual workspace members when `uv.lock` changes.

Source: <https://github.com/vercel/turborepo/releases/tag/v2.10.13>

### Cargo lockfile changes in affected detection
Version boundary: Changed in 2.11.9

Affected detection attributes `Cargo.lock` changes to the crates whose dependencies changed.

Source: <https://github.com/vercel/turborepo/releases/tag/v2.11.9>

### Lockfile changes in affected detection
Version boundary: Changed in 2.11.11

Lockfile comparisons honor the selected head ref, and Turborepo scopes `patchedDependencies` changes in pnpm v9 lockfiles to consuming packages and pnpm `overrides` changes to affected packages. In 2.11.12, task-level affected detection narrows task selection for lockfile changes.

Source: <https://github.com/vercel/turborepo/releases/tag/v2.11.11>, <https://github.com/vercel/turborepo/releases/tag/v2.11.12>

### Lockfiles in affected package selection
Version boundary: Changed in 2.11.17

Affected package selection accounts for every changed lockfile. In 2.11.17-canary.1, lockfile changes can invalidate a package even when files in that package also changed.

Source: <https://github.com/vercel/turborepo/releases>

## Affected native tests

### Affected Cargo test execution
Version boundary: Added in 2.11.15-canary.4

Affected test selection supports Cargo workspace tests on Windows. In 2.11.15-canary.5, Turborepo can run affected Cargo integration test binaries.

Source: <https://github.com/vercel/turborepo/releases>

### Native shared libraries in affected test selection
Version boundary: Changed in 2.11.16

Affected tests stay selected when a native package adds a shared library.

Source: <https://github.com/vercel/turborepo/releases>

### Cargo test targets outside their packages
Version boundary: Changed in 2.11.17

Affected Cargo test selection runs every test when a target is outside its package.

Source: <https://github.com/vercel/turborepo/releases>

## Task cache settings and artifact reuse

### Cache setting precedence
Version boundary: Changed in 2.4.0

Force mode takes precedence over cache settings, including the Remote Cache enablement setting.

Source: <https://turborepo.dev/blog/turbo-2-4>

### Shared local cache for Git worktrees
Version boundary: Changed in 2.8.0

Turborepo automatically shares the local task cache across Git worktrees of the same repository. A matching build in a new worktree can reuse an existing local cache entry without configuration.

Source: <https://turborepo.dev/blog/2-8>

### Deprecated cache options
Version boundary: Deprecated in 2.9.0

Use these `--cache` options when migrating existing invocations or environment settings.

- `--no-cache` → `--cache=local:r,remote:r`
- `--remote-only` or `TURBO_REMOTE_ONLY` → `--cache=remote:rw`
- `--remote-cache-read-only` or `TURBO_REMOTE_CACHE_READ_ONLY` → `--cache=local:rw,remote:r`

Source: <https://turborepo.dev/blog/2-9>

### Automatic local cache eviction
Version boundary: Added in 2.10.0

Set either top-level option in `turbo.json` to opt in to eviction, which starts in the background on each `turbo run`. `cacheMaxAge` removes artifacts older than the limit, and `cacheMaxSize` removes the oldest artifacts first when the cache exceeds the size limit.

```json
{
  "cacheMaxAge": "7d",
  "cacheMaxSize": "10GB"
}
```

Source: <https://turborepo.dev/blog/2-10>

### Incremental task caching
Version boundary: Removed in 2.10.12

Turborepo no longer uses incremental task caching.

Source: <https://github.com/vercel/turborepo/releases/tag/v2.10.12>

### Cached symlink outputs
Version boundary: Changed in 2.11.10

Cache hits restore cached symlinks even when outputs are already on disk.

Source: <https://github.com/vercel/turborepo/releases/tag/v2.11.10>

## Package-manager cache invalidation

### Cache invalidation for Yarn catalogs
Version boundary: Changed in 2.7.0

Turborepo understands catalogs from Yarn 4.10.0. A catalog change invalidates the cache only for affected packages and tasks.

Source: <https://turborepo.dev/blog/turbo-2-7>

### Stable per-workspace pnpm lockfile hashes
Version boundary: Changed in 2.11.5

Per-workspace pnpm lockfiles are hashed consistently, so unchanged lockfile inputs can reuse cached task results.

Source: <https://github.com/vercel/turborepo/releases/tag/v2.11.5>

### Bun patch cache invalidation
Version boundary: Changed in 2.11.11

Turborepo hashes the contents of Bun patches for cache invalidation.

Source: <https://github.com/vercel/turborepo/releases/tag/v2.11.11>

## Native task caching

### Native uv tool task caching
Version boundary: Added in 2.10.11

Turborepo can cache native uv tool tasks.

Source: <https://github.com/vercel/turborepo/releases/tag/v2.10.11>

### Cargo tasks without compiler identity
Version boundary: Changed in 2.10.13

Cargo tasks can still run when Turborepo cannot identify the compiler. Turborepo explains why Cargo task caching is disabled or why a Cargo library build is uncached.

Source: <https://github.com/vercel/turborepo/releases/tag/v2.10.13>

### Native uv task diagnostics
Version boundary: Changed in 2.10.13

Turborepo reports why uv task caching is disabled or why its uv identity probe failed.

Source: <https://github.com/vercel/turborepo/releases/tag/v2.10.13>

### Native Cargo task caching
Version boundary: Changed in 2.11.0

Cargo `run` tasks are excluded from caching. Cacheable Cargo tasks require a current Cargo lockfile, and their cache entries are isolated by host platform.

Source: <https://github.com/vercel/turborepo/releases/tag/v2.11.0>

### Experimental Cargo compile cache
Version boundary: Removed in 2.11.3

Turborepo removed the experimental sccache-backed compile cache for Cargo.

Source: <https://github.com/vercel/turborepo/releases/tag/v2.11.3>

### Linux host versions in Python caching
Version boundary: Changed in 2.11.11

Python cache fingerprints omit the Linux host version.

Source: <https://github.com/vercel/turborepo/releases/tag/v2.11.11>

## Remote Cache

### Remote Cache link flags
Version boundary: Added in 2.4.0

`turbo link` accepts `--yes` and `--scope`.

Source: <https://turborepo.dev/blog/turbo-2-4>

### Remote Cache API reference
Version boundary: Added in 2.5.0

A human-readable OpenAPI reference is available for self-hosted Remote Cache implementations at <https://turborepo.dev/docs/openapi>.

Source: <https://turborepo.dev/blog/turbo-2-5>

### Remote Cache signing key length
Version boundary: Added in 2.9.0

Set `futureFlags.longerSignatureKey` to `true` to enforce a minimum length of 32 bytes for `TURBO_REMOTE_CACHE_SIGNATURE_KEY`.

Source: <https://turborepo.dev/blog/2-9>

### OIDC policies for Vercel Remote Cache
Version boundary: unversioned, documented as of 2026-08-19

Vercel Remote Cache supports authentication with OpenID Connect (OIDC) policies.

Source: <https://github.com/vercel/turborepo/releases/tag/v2.10.8>

### Remote Cache authorization failures
Version boundary: Changed in 2.11.4

Turborepo disables Remote Cache after an unrecoverable forbidden response.

Source: <https://github.com/vercel/turborepo/releases/tag/v2.11.4>

### Remote Cache outage backoff
Version boundary: Changed in 2.11.5

Turborepo backs off requests for Remote Cache artifacts during an outage.

Source: <https://github.com/vercel/turborepo/releases/tag/v2.11.5>

### Non-empty token files
Version boundary: Changed in 2.11.5

When Turborepo reads a token from a file, it rejects an empty token.

Source: <https://github.com/vercel/turborepo/releases/tag/v2.11.5>

### OIDC token rotation in cache inputs
Version boundary: Changed in 2.11.7

Turborepo ignores Vercel OIDC token rotation when hashing `.env.local` as a cache input.

Source: <https://github.com/vercel/turborepo/releases/tag/v2.11.7>

### Remote Cache reads with restricted tokens
Version boundary: Changed in 2.11.11

Remote Cache reads continue when uploads are forbidden or the token is read-only.

Source: <https://github.com/vercel/turborepo/releases/tag/v2.11.11>

### Endpoint scope for saved credentials
Version boundary: Changed in 2.11.11

Turborepo sends saved credentials from its first-party provider only to that provider's endpoints.

Source: <https://github.com/vercel/turborepo/releases/tag/v2.11.11>
