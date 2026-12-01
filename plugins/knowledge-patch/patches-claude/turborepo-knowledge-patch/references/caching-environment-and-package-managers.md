# Caching, environment, and package managers

## Control local and remote caches

### Cache precedence, worktrees, and eviction

`--force` takes precedence over cache settings, including the setting that enables Remote Cache. (2.4.0)

Turborepo automatically shares the local task cache across Git worktrees of the same repository. Tasks in a newly added worktree can reuse existing entries when their task hashes match. (2.8.0)

Set either or both limits in the root `turbo.json` to opt in. `cacheMaxAge` removes artifacts older than the limit, and `cacheMaxSize` removes the oldest artifacts when the cache exceeds the cap. Eviction starts in the background on `turbo run`. (2.10.0)

```json
{ "cacheMaxAge": "7d", "cacheMaxSize": "10GB" }
```

### Restoring symlink outputs

Cache restoration restores cached symlinks even when task outputs are already on disk. [#14807](https://github.com/vercel/turborepo/pull/14807) (2026-10-turbo-release-notes)

### Remote Cache linking and API

Use `--scope` to select the Remote Cache scope and `--yes` to accept the confirmation when linking a repository. (2.4.0)

```bash
turbo link --scope=my-team --yes
```

For self-hosted Remote Cache implementations, browse the endpoints and schemas in the [Remote Cache OpenAPI reference](https://turborepo.dev/docs/openapi). (2.5.0)

### Signing keys and OIDC authentication

Set `futureFlags.longerSignatureKey` to `true` to require at least 32 bytes in `TURBO_REMOTE_CACHE_SIGNATURE_KEY`. (2.9.0)

The hosted Remote Cache supports authentication through OpenID Connect (OIDC) policies. (2.10.8)

### Authorization failures and outage backoff

In 2.11.4, an unrecoverable HTTP 403 response disables Remote Cache access for the run. [#14218](https://github.com/vercel/turborepo/pull/14218) (2026-09-turbo-release-notes-2)

Starting in 2.11.11, Remote Cache reads remain available when an upload is forbidden or the token is read-only. [#14797](https://github.com/vercel/turborepo/pull/14797) (2026-11-turbo-release-notes)

Turborepo backs off requests for remote cache artifacts during outages. [#14222](https://github.com/vercel/turborepo/pull/14222) (2026-09-turbo-release-notes-3)

### Credential files and hosted endpoints

Turborepo now rejects empty tokens when reading credentials from token files. [#14293](https://github.com/vercel/turborepo/pull/14293) (2026-09-turbo-release-notes-3)

In 2.11.11, credentials saved for the hosted service are sent only to that service's endpoints. [#14878](https://github.com/vercel/turborepo/pull/14878) (2026-11-turbo-release-notes)

### OIDC token rotation in file inputs

The deployment platform's OIDC token can rotate in `.env.local` without invalidating the cache through that file input. [#14356](https://github.com/vercel/turborepo/pull/14356) (2026-10-turbo-release-notes)

## Configure task environments

### Passthrough variables and exclusions

`DISPLAY` is passed through by default. A task's `passThroughEnv` can use `!` patterns to exclude built-in variables or variables inherited from `globalPassThroughEnv`. (2.4.0)

```json
{
  "globalPassThroughEnv": ["CI_TOKEN"],
  "tasks": {
    "build": {
      "passThroughEnv": ["!DISPLAY", "!CI_TOKEN"]
    }
  }
}
```

Child processes receive `TURBO_*` variables in Strict Mode. `FORCE_COLOR` and `NO_COLOR` are also built-in passthrough variables. (2.9.0)

On Windows, tasks receive `LOCALAPPDATA` by default, including in Strict Mode. [#14056](https://github.com/vercel/turborepo/pull/14056) (2026-09-turbo-release-notes-1)

Variables matching `XDG_DATA_*` pass through to tasks by default, including in Strict Mode. [#13145](https://github.com/vercel/turborepo/pull/13145) (2026-09-turbo-release-notes-2)

In 2.11.11, `TMPDIR` passes through to tasks in Strict Mode. [#14970](https://github.com/vercel/turborepo/pull/14970) (2026-11-turbo-release-notes)

### Framework inference and explicit task variables

Turborepo now recognizes Remix for framework inference. Nuxt tasks infer `NUXT_ENV_*`, and Next.js tasks infer `NEXT_DEPLOYMENT_ID`. [#14060](https://github.com/vercel/turborepo/pull/14060) · [#14065](https://github.com/vercel/turborepo/pull/14065) (2026-09-turbo-release-notes-1)

Repository tasks receive `SDKROOT` automatically. An environment variable declared for a task still contributes to its cache hash when a `globalEnv` exclusion removes the inferred variable, and `@react-router/dev` alone no longer triggers Remix environment inference. [#14353](https://github.com/vercel/turborepo/pull/14353) · [#14805](https://github.com/vercel/turborepo/pull/14805) · [#14800](https://github.com/vercel/turborepo/pull/14800) (2026-10-turbo-release-notes)

## Resolve package managers and lockfiles

### Package manager declarations and aliases

Turborepo accepts a custom URL as the version in the `packageManager` field of `package.json`, in the form `<manager>@<url>`. (2.4.0)

Turborepo reads `devEngines.packageManager` in root and workspace `package.json` files and honors semver ranges in its `version` field. The top-level `packageManager` field also accepts Corepack integrity hashes. [#12388](https://github.com/vercel/turborepo/pull/12388) · [#13150](https://github.com/vercel/turborepo/pull/13150) · [#13623](https://github.com/vercel/turborepo/pull/13623) · [#13123](https://github.com/vercel/turborepo/pull/13123) (2026-09-turbo-release-notes-2)

```json
{
  "devEngines": {
    "packageManager": { "name": "pnpm", "version": "^10.0.0" }
  }
}
```

Resolving a package alias now returns the underlying package name. [#14061](https://github.com/vercel/turborepo/pull/14061) (2026-09-turbo-release-notes-1)

### nub and aube

Turborepo now recognizes `nub.lock` files. (2.10.10)

Turborepo supports nub and aube as JavaScript package managers. You can also select nub when scaffolding a repository with `create-turbo`. [#13169](https://github.com/vercel/turborepo/pull/13169) · [#13183](https://github.com/vercel/turborepo/pull/13183) · [#13173](https://github.com/vercel/turborepo/pull/13173) (2026-09-turbo-release-notes-2)

### Bun support, lockfiles, and patch hashes

Bun package-manager support graduated from experimental to stable in Turborepo 2.6. (blog)

Turborepo reads Bun's text-based `bun.lock` version 1 and invalidates task caches based on each package's dependency changes. Updating a dependency of one app can leave another app's cached tasks valid. (2.6.0)

Turborepo accepts Bun lockfiles with `lockfileVersion` set to `2`. [#13119](https://github.com/vercel/turborepo/pull/13119) (2026-09-turbo-release-notes-2)

Turborepo accepts Bun lockfiles with `lockfileVersion` set to `3`. `turbo prune` preserves `overrides` objects, `trustedDependencies`, workspace binary entries, and integrity metadata for Git dependencies. (2.10.10)

Turborepo recognizes Git and GitHub dependencies in Bun workspaces. (2.8.0)

Turborepo preserves nested package keys in Bun lockfiles. [#14050](https://github.com/vercel/turborepo/pull/14050) (2026-09-turbo-release-notes-1)

In 2.11.11, editing the contents of a Bun patch can invalidate the task cache. [#14853](https://github.com/vercel/turborepo/pull/14853) (2026-11-turbo-release-notes)

### pnpm workspace settings and lockfiles

Turborepo reads `linkWorkspacePackages` from `pnpm-workspace.yaml` and honors the `deep` setting. (2.6.0)

Turborepo supports pnpm 11's multi-document lockfiles and flat patch format. (2.10.0)

Turborepo supports pnpm 6 lockfiles in single-package repositories. [#13928](https://github.com/vercel/turborepo/pull/13928) (2026-09-turbo-release-notes-1)

Turborepo 2.11.10 reads pnpm 8 lockfiles for single-project repositories. [#14806](https://github.com/vercel/turborepo/pull/14806) (2026-10-turbo-release-notes)

Turborepo hashes pnpm per-workspace lockfiles consistently, preventing cache misses caused by unstable lockfile hashes. [#14253](https://github.com/vercel/turborepo/pull/14253) (2026-09-turbo-release-notes-3)

Turborepo 2.11.12 supports pnpm v13 lockfiles. Starting in 2.11.11, changes to pnpm overrides and to `patchedDependencies` in pnpm v9 lockfiles are scoped to affected packages. [#15042](https://github.com/vercel/turborepo/pull/15042) · [#14959](https://github.com/vercel/turborepo/pull/14959) · [#14899](https://github.com/vercel/turborepo/pull/14899) (2026-11-turbo-release-notes)

### Yarn workspaces, catalogs, and resolutions

Turborepo honors Yarn Berry's `handleTransparentWorkspaces` setting when resolving workspace dependencies. (2.4.0)

Turborepo supports catalogs introduced in Yarn 4.10.0. Changing a version in the `catalog` mapping in `.yarnrc.yml` invalidates cache entries only for affected packages and tasks. (2.7.0)

Turborepo preserves the declaration order of Yarn `resolutions`. [#14045](https://github.com/vercel/turborepo/pull/14045) (2026-09-turbo-release-notes-1)
