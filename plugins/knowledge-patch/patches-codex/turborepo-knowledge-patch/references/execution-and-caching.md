# Execution and Caching

## Execution and cache migrations

### Daemon-free execution

(2.9.0) `turbo run` and `turbo watch` now run without the daemon. Remove the deprecated `--daemon` and `--no-daemon` flags, `TURBO_DAEMON` environment variable, and `daemon` configuration key.

### Deprecated run flags

(2.9.0) Migrate `--parallel` workflows to `persistent` tasks and `with` dependencies. Use `--cache=local:r,remote:r` for `--no-cache`, `--cache=remote:rw` for `--remote-only` or `TURBO_REMOTE_ONLY`, and `--cache=local:rw,remote:r` for `--remote-cache-read-only` or `TURBO_REMOTE_CACHE_READ_ONLY`.

### Incremental task caching removed

(2.10.12) Turborepo no longer uses incremental task caching.

## Task lifecycle and sidecars

### Sidecar tasks

(2.5.0) Use `with` to launch a long-running task alongside another task. Set `tasks.dev` in `apps/web/turbo.json` to this value to start `api#start` whenever `web` runs `dev`.

```json
{
  "with": ["api#start"],
  "persistent": true,
  "cache": false
}
```

### Sidecar shutdown

(2026-09-turbo-release-notes-2) Starting in 2.11.3, Turborepo stops tasks started via `with` when their parent task exits. [#14163](https://github.com/vercel/turborepo/pull/14163)

### Graceful task shutdown

(2.10.0) Turborepo forwards `SIGINT` and `SIGTERM` to running tasks and waits for their cleanup. Press Ctrl+C again to force exit.

### Turbo commands in root tasks

(2026-10-turbo-release-notes) Root task scripts can invoke non-recursive `turbo` commands starting in 2.11.10. [#14814](https://github.com/vercel/turborepo/pull/14814)

## Windows task execution

### Windows task defaults

(2.10.0) Interactive Windows tasks run in a pseudoterminal. Turborepo passes `ComSpec` and `PATHEXT` to Windows tasks by default.

### pnpm task execution on Windows

(2.10.12) Turborepo now invokes `pnpm` directly when running tasks on Windows.

## Implicit runs and repeatable options

### Leading flags with implicit runs

(2026-09-turbo-release-notes-1) Run `turbo --filter=web build` to place a flag before the task name while using the implicit `run` command. [#14037](https://github.com/vercel/turborepo/pull/14037)

### Repeatable CLI options

(2026-09-turbo-release-notes-2) Turborepo 2.11.2 restores support for passing a repeatable option more than once in a command. [#14106](https://github.com/vercel/turborepo/pull/14106)

## Combining affected detection and filters

### Combining affected and filtered scopes

(2.10.0) `--affected` and `--filter` can be used together. Turborepo selects the intersection for both `turbo run` and `turbo query ls`.

```bash
turbo run build --affected --filter=web
turbo query ls --affected --filter=web
```

### Two-dot Git ranges in filters

(2.10.0) Git selectors accept two-dot ranges, as in `turbo run build --filter='[main..HEAD]'`.

### Directory filters

(2.8.0) An explicit directory filter takes precedence over the package inferred from the current directory.

### Tasks excluded by filters

(2.5.0) If a filter excludes a requested task, Turborepo skips it without raising an error for its omission.

### Task-level filters

(2.9.0) Set `futureFlags.filterUsingTasks` to `true` to resolve `--filter` at task level. Git-range selectors use task `inputs`, and `...` selectors traverse the task graph. An explicit `package#task` argument includes its package in the filtered scope.

### Exclusions in dependency selection

(2026-11-turbo-release-notes) In 2.11.11, task exclusions apply when resolving task dependencies. In 2.11.12, unbraced location filters preserve exclude-self behavior. [#14860](https://github.com/vercel/turborepo/pull/14860) · [#14976](https://github.com/vercel/turborepo/pull/14976)

### Directory glob validation in filters

(2026-09-turbo-release-notes-3) Scope selectors such as `--filter` validate the base path of directory globs and reject invalid bases. [#14300](https://github.com/vercel/turborepo/pull/14300)

## Task inputs and dependency scope in affected detection

### Task-level affected detection

(2.9.0) Set `futureFlags.affectedUsingTaskInputs` to `true` to make `--affected` select tasks using their `inputs` globs. A change to the root `package.json` also stops acting as an automatic repository-wide trigger for `--affected`.

### Affected tasks and Cargo lockfile changes

(2026-10-turbo-release-notes) Task-level affected detection matches package configuration files and directory inputs. For `Cargo.lock` changes, Turborepo attributes the changes to the crates whose dependencies changed. [#14804](https://github.com/vercel/turborepo/pull/14804) · [#14656](https://github.com/vercel/turborepo/pull/14656)

### Dependency scope for tasks

(2026-11-turbo-release-notes) Turborepo 2.11.12 narrows task selection for lockfile changes in task-level affected detection. In 2.11.13, root JavaScript dependencies are scoped to JavaScript tasks and root tasks. [#14963](https://github.com/vercel/turborepo/pull/14963) · [#15053](https://github.com/vercel/turborepo/pull/15053)

### Affected detection across toolchains

(2.10.10) Repository affected detection now works across toolchain boundaries in mixed-toolchain repositories.

### Packages sharing a directory

(2026-09-turbo-release-notes-2) Turborepo infers all packages that share the current directory and considers all co-located owners of a changed file during affected detection. Each package gets separate task logs. [#14074](https://github.com/vercel/turborepo/pull/14074) · [#14075](https://github.com/vercel/turborepo/pull/14075) · [#14077](https://github.com/vercel/turborepo/pull/14077)

### Invalid globs in affected-task detection

(2.10.12) When affected-task detection encounters an invalid glob, the error now shows the offending pattern.

## Global changes and Git comparisons

### Renamed files in affected detection

(2.4.0) Affected detection treats both the old path and the new path of a renamed file as changed.

### Global changes in affected detection

(2026-09-turbo-release-notes-2) Starting in 2.11.3, changes in an internal dependency of the root package count as global changes. In 2.11.4, affected detection honors `!` exclusions in `globalDependencies`, so files under `config/local/` are excluded from the global match in this example. [#14156](https://github.com/vercel/turborepo/pull/14156) · [#14164](https://github.com/vercel/turborepo/pull/14164)

```json
{
  "globalDependencies": ["config/**", "!config/local/**"]
}
```

### Global inputs in affected runs

(2026-11-turbo-release-notes) In 2.11.12, affected detection gives `globalDependencies` matches precedence over package and lockfile mapping. Changes to the root `.gitattributes` select all tasks in affected runs. [#15007](https://github.com/vercel/turborepo/pull/15007) · [#15010](https://github.com/vercel/turborepo/pull/15010)

### Remote base refs in GitHub Actions

(2.10.8) An opt-in future flag lets Turborepo resolve remote base refs for Git comparisons in GitHub Actions.

## Watch Mode inputs and restarts

### Task-level Watch Mode

(2.9.0) Set `futureFlags.watchUsingTaskInputs` to `true` to rerun only tasks whose `inputs` match the changed files.

### Root-relative inputs in Watch Mode

(2026-09-turbo-release-notes-1) With `futureFlags.watchUsingTaskInputs` enabled, a file matching a task's `$TURBO_ROOT$/` input glob can trigger that task in Watch Mode. [#13926](https://github.com/vercel/turborepo/pull/13926)

### Watch Mode restarts

(2.7.0) Watch Mode scopes interruptible task restarts to affected tasks.

### Workspace discovery in Watch Mode

(2026-11-turbo-release-notes) Starting in 2.11.11, Watch Mode discovers new workspace packages during a run. From 2.11.12, a file watcher rescan alone no longer reruns every watched task. [#14858](https://github.com/vercel/turborepo/pull/14858) · [#15040](https://github.com/vercel/turborepo/pull/15040)

### JSONC in Watch Mode

(2.6.0) `turbo watch` loads task configuration from `turbo.jsonc`.

### Watch Mode in single-package repositories

(2.9.0) `turbo watch` now supports single-package repositories.

### Watch Mode on macOS volumes

(2.8.0) File watching also works for repositories on non-root volumes on macOS.

### Experimental Watch Mode cache writes

(2.4.0) Pass `--experimental-write-cache` to let Watch Mode write task results to the cache. `turbo watch` requires a task name.

```bash
turbo watch dev --experimental-write-cache
```

## Local cache reuse, limits, and restored outputs

### Shared local cache for Git worktrees

(2.8.0) Turborepo automatically shares the local task cache across Git worktrees of the same repository. Tasks in a newly added worktree can reuse existing entries when their task hashes match.

### Automatic local cache eviction

(2.10.0) Set either or both limits in the root `turbo.json` to opt in. `cacheMaxAge` removes artifacts older than the limit, and `cacheMaxSize` removes the oldest artifacts when the cache exceeds the cap. Eviction starts in the background on `turbo run`.

```json
{ "cacheMaxAge": "7d", "cacheMaxSize": "10GB" }
```

### Cache setting precedence

(2.4.0) `--force` takes precedence over cache settings, including the setting that enables Remote Cache.

### Cached symlink outputs

(2026-10-turbo-release-notes) Cache restoration restores cached symlinks even when task outputs are already on disk. [#14807](https://github.com/vercel/turborepo/pull/14807)

## Remote Cache linking, APIs, and signing

### Remote Cache link flags

(2.4.0) Use `--scope` to select the Remote Cache scope and `--yes` to accept the confirmation when linking a repository.

```bash
turbo link --scope=my-team --yes
```

### Remote Cache API reference

(2.5.0) For self-hosted Remote Cache implementations, browse the endpoints and schemas in the [Remote Cache OpenAPI reference](https://turborepo.dev/docs/openapi).

### Remote Cache signing key length

(2.9.0) Set `futureFlags.longerSignatureKey` to `true` to require at least 32 bytes in `TURBO_REMOTE_CACHE_SIGNATURE_KEY`.

### OpenID Connect for Remote Cache

(2.10.8) The hosted Remote Cache supports authentication through OpenID Connect (OIDC) policies.

## Remote Cache credentials, authorization, and outages

### Remote Cache authorization failures

(2026-09-turbo-release-notes-2) In 2.11.4, an unrecoverable HTTP 403 response disables Remote Cache access for the run. [#14218](https://github.com/vercel/turborepo/pull/14218)

### Remote Cache reads with restricted tokens

(2026-11-turbo-release-notes) Starting in 2.11.11, Remote Cache reads remain available when an upload is forbidden or the token is read-only. [#14797](https://github.com/vercel/turborepo/pull/14797)

### Non-empty token files

(2026-09-turbo-release-notes-3) Turborepo now rejects empty tokens when reading credentials from token files. [#14293](https://github.com/vercel/turborepo/pull/14293)

### Saved credentials for hosted endpoints

(2026-11-turbo-release-notes) In 2.11.11, credentials saved for the hosted service are sent only to that service's endpoints. [#14878](https://github.com/vercel/turborepo/pull/14878)

### Remote Cache outage backoff

(2026-09-turbo-release-notes-3) Turborepo backs off requests for remote cache artifacts during outages. [#14222](https://github.com/vercel/turborepo/pull/14222)

### OIDC token rotation and cache inputs

(2026-10-turbo-release-notes) The deployment platform's OIDC token can rotate in `.env.local` without invalidating the cache through that file input. [#14356](https://github.com/vercel/turborepo/pull/14356)
