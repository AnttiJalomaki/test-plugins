# Execution and Caching

## Task execution and sidecars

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

### Windows task execution
Version boundary: Changed in 2.10.0

Windows tasks receive `ComSpec` and `PATHEXT` by default. Interactive tasks on Windows use a pseudoterminal (PTY).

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

### Per-toolchain task commands
Version boundary: Added in 2.11.0

The task `command` field can override the command Turborepo runs for a toolchain. A Rust workspace can use a command override to run its tests through nextest.

Source: <https://github.com/vercel/turborepo/releases/tag/v2.11.0>

### Repeatable CLI options
Version boundary: Changed in 2.11.2

CLI options that support repetition can again be passed more than once in an invocation.

Source: <https://github.com/vercel/turborepo/releases/tag/v2.11.2>

### Sidecar shutdown
Version boundary: Changed in 2.11.3

When a parent task exits, Turborepo stops the sidecar tasks started through its `with` field.

Source: <https://github.com/vercel/turborepo/releases/tag/v2.11.3>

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

## Local caching

### Cache setting precedence
Version boundary: Changed in 2.4.0

Force mode takes precedence over cache settings, including the Remote Cache enablement setting.

Source: <https://turborepo.dev/blog/turbo-2-4>

### Cache invalidation for Yarn catalogs
Version boundary: Changed in 2.7.0

Turborepo understands catalogs from Yarn 4.10.0. A catalog change invalidates the cache only for affected packages and tasks.

Source: <https://turborepo.dev/blog/turbo-2-7>

### Shared local cache for Git worktrees
Version boundary: Changed in 2.8.0

Turborepo automatically shares the local task cache across Git worktrees of the same repository. A matching build in a new worktree can reuse an existing local cache entry without configuration.

Source: <https://turborepo.dev/blog/2-8>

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

### Stable per-workspace pnpm lockfile hashes
Version boundary: Changed in 2.11.5

Per-workspace pnpm lockfiles are hashed consistently, so unchanged lockfile inputs can reuse cached task results.

Source: <https://github.com/vercel/turborepo/releases/tag/v2.11.5>

### Cached symlink outputs
Version boundary: Changed in 2.11.10

Cache hits restore cached symlinks even when outputs are already on disk.

Source: <https://github.com/vercel/turborepo/releases/tag/v2.11.10>

### Bun patch cache invalidation
Version boundary: Changed in 2.11.11

Turborepo hashes the contents of Bun patches for cache invalidation.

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

### Remote Cache reads with restricted tokens
Version boundary: Changed in 2.11.11

Remote Cache reads continue when uploads are forbidden or the token is read-only.

Source: <https://github.com/vercel/turborepo/releases/tag/v2.11.11>

### Endpoint scope for saved credentials
Version boundary: Changed in 2.11.11

Turborepo sends saved credentials from its first-party provider only to that provider's endpoints.

Source: <https://github.com/vercel/turborepo/releases/tag/v2.11.11>
