# Caching, environment, and package managers

## Local cache and task outputs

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

## Remote Cache and credentials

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

## Task environment and cache hashes

### Task environment passthrough
Version boundary: Changed in 2.4.0

`DISPLAY` is passed through to tasks by default. A task's `passThroughEnv` can negate built-in passthrough entries and entries from `globalPassThroughEnv`.

Source: <https://turborepo.dev/blog/turbo-2-4>

### Wildcard exclusions for inferred environment variables
Version boundary: Changed in 2.8.0

Wildcard exclusions can exclude framework-inferred environment variables.

Source: <https://turborepo.dev/blog/2-8>

### Built-in task environment passthrough
Version boundary: Changed in 2.9.0

Strict Mode passes `TURBO_*` environment variables through to child processes. `FORCE_COLOR` and `NO_COLOR` are also built-in passthrough variables.

Source: <https://turborepo.dev/blog/2-9>

### Windows environment passthrough
Version boundary: Changed in 2.10.13

On Windows, Turborepo passes `LOCALAPPDATA` through to tasks by default.

Source: <https://github.com/vercel/turborepo/releases/tag/v2.10.13>

### Framework environment inference
Version boundary: Added in 2.10.13

Framework environment inference now supports Remix and includes `NUXT_ENV_*` for Nuxt and `NEXT_DEPLOYMENT_ID` for Next.js.

Source: <https://github.com/vercel/turborepo/releases/tag/v2.10.13>

### XDG environment passthrough
Version boundary: Changed in 2.11.0

Turborepo passes `XDG_DATA_*` environment variables through to tasks by default.

Source: <https://github.com/vercel/turborepo/releases/tag/v2.11.0>

### SDK selection in tasks
Version boundary: Changed in 2.11.7

Turborepo passes `SDKROOT` through to repository tasks.

Source: <https://github.com/vercel/turborepo/releases/tag/v2.11.7>

### OIDC token rotation in cache inputs
Version boundary: Changed in 2.11.7

Turborepo ignores Vercel OIDC token rotation when hashing `.env.local` as a cache input.

Source: <https://github.com/vercel/turborepo/releases/tag/v2.11.7>

### Environment inference and task hashes
Version boundary: Changed in 2.11.10

Explicit task environment variables stay in the task hash when `globalEnv` excludes inferred variables. `@react-router/dev` no longer serves as a package match for Remix environment inference.

Source: <https://github.com/vercel/turborepo/releases/tag/v2.11.10>

### Temporary directories in Strict Mode
Version boundary: Changed in 2.11.11

Strict Mode preserves `TMPDIR` in the task environment.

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

## Package-manager declarations and resolution

### Custom package-manager version URLs
Version boundary: Changed in 2.4.0

The version portion of `packageManager` can be a custom URL.

Source: <https://turborepo.dev/blog/turbo-2-4>

### Yarn Berry workspace resolution
Version boundary: Changed in 2.4.0

Turborepo honors `handleTransparentWorkspaces` when resolving Yarn Berry workspace dependencies.

Source: <https://turborepo.dev/blog/turbo-2-4>

### pnpm workspace linking
Version boundary: Changed in 2.6.0

Turborepo reads `linkWorkspacePackages` from `pnpm-workspace.yaml` and honors its `deep` value.

Source: <https://turborepo.dev/blog/turbo-2-6>

### pnpm execution on Windows
Version boundary: Changed in 2.10.12

Turborepo invokes `pnpm` directly on Windows.

Source: <https://github.com/vercel/turborepo/releases/tag/v2.10.12>

### Yarn resolution order
Version boundary: Changed in 2.10.13

Turborepo preserves the declaration order of Yarn `resolutions`.

Source: <https://github.com/vercel/turborepo/releases/tag/v2.10.13>

### Package alias resolution
Version boundary: Changed in 2.10.13

Resolving a package alias returns the resolved package's name.

Source: <https://github.com/vercel/turborepo/releases/tag/v2.10.13>

### Package-manager declarations
Version boundary: Added in 2.11.0

Use `devEngines.packageManager` in `package.json`, including in workspace packages. Its `version` field accepts semver ranges, and the top-level `packageManager` field accepts Corepack integrity hashes.

```json
{
  "devEngines": {
    "packageManager": { "name": "pnpm", "version": "^10.0.0" }
  }
}
```

Source: <https://github.com/vercel/turborepo/releases/tag/v2.11.0>

### nub and aube support
Version boundary: Added in 2.11.0

Turborepo recognizes nub and aube as JavaScript package managers. `create-turbo` offers nub as a scaffolding option.

Source: <https://github.com/vercel/turborepo/releases/tag/v2.11.0>

### Package-manager error paths
Version boundary: Changed in 2.11.5

Package-manager errors report the source path so you can locate the file associated with the error.

Source: <https://github.com/vercel/turborepo/releases/tag/v2.11.5>

## Lockfiles, catalogs, and patches

### Stable Bun package manager support
Version boundary: Changed in 2.6.0

Turborepo understands Bun's text `bun.lock` format at `v1`. It can invalidate cached tasks by package when dependencies change, so tasks in packages with unchanged dependencies can still hit the cache.

Source: <https://turborepo.dev/blog/turbo-2-6>

### Cache invalidation for Yarn catalogs
Version boundary: Changed in 2.7.0

Turborepo understands catalogs from Yarn 4.10.0. A catalog change invalidates the cache only for affected packages and tasks.

Source: <https://turborepo.dev/blog/turbo-2-7>

### Git dependencies with Bun
Version boundary: Changed in 2.8.0

Turborepo supports GitHub and Git dependencies when using Bun.

Source: <https://turborepo.dev/blog/2-8>

### pnpm 11 lockfiles
Version boundary: Added in 2.10.0

Turborepo supports pnpm 11 multi-document lockfiles and flat patch lockfiles.

Source: <https://turborepo.dev/blog/2-10>

### `nub.lock` support
Version boundary: Added in 2.10.10

Turborepo supports repositories that use a `nub.lock` lockfile.

Source: <https://github.com/vercel/turborepo/releases/tag/v2.10.10>

### pnpm 6 single-package lockfiles
Version boundary: Changed in 2.10.13

Turborepo accepts pnpm 6 lockfiles from single-package projects.

Source: <https://github.com/vercel/turborepo/releases/tag/v2.10.13>

### Nested Bun package keys
Version boundary: Changed in 2.10.13

Turborepo preserves nested package keys when processing Bun lockfiles.

Source: <https://github.com/vercel/turborepo/releases/tag/v2.10.13>

### Bun lockfile version 2
Version boundary: Added in 2.11.0

Turborepo accepts Bun lockfiles with `lockfileVersion: 2`.

Source: <https://github.com/vercel/turborepo/releases/tag/v2.11.0>

### Stable per-workspace pnpm lockfile hashes
Version boundary: Changed in 2.11.5

Per-workspace pnpm lockfiles are hashed consistently, so unchanged lockfile inputs can reuse cached task results.

Source: <https://github.com/vercel/turborepo/releases/tag/v2.11.5>

### pnpm 8 single-project lockfiles
Version boundary: Changed in 2.11.10

Turborepo accepts pnpm 8 lockfiles from single-project repositories.

Source: <https://github.com/vercel/turborepo/releases/tag/v2.11.10>

### Bun patch cache invalidation
Version boundary: Changed in 2.11.11

Turborepo hashes the contents of Bun patches for cache invalidation.

Source: <https://github.com/vercel/turborepo/releases/tag/v2.11.11>

### pnpm v13 lockfiles
Version boundary: Added in 2.11.12

Turborepo accepts pnpm v13 lockfiles.

Source: <https://github.com/vercel/turborepo/releases/tag/v2.11.12>
