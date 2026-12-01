# Dependency Build Scripts and Approvals

Guidance is grouped by task. Release-specific behavior is identified in the prose and source-batch attributions.

## Build permissions and skipped-build notices

*Source batch: `2025-01`.*

In pnpm 10.0, dependency install scripts are blocked by default. Use `pnpm.onlyBuiltDependencies` to allow specific packages, or restore the pre-v10 behavior by setting `pnpm.neverBuiltDependencies` to an empty array in `package.json`.

```json
{
  "pnpm": {
    "neverBuiltDependencies": []
  }
}
```

*Source batch: `2025-01`.*

In pnpm 10.1, `pnpm.ignoredBuiltDependencies` in `package.json` skips build scripts for the listed packages and suppresses notices about their skipped builds.

```json
{
  "pnpm": {
    "ignoredBuiltDependencies": ["fsevents"]
  }
}
```

*Source batch: `2025-02`.*

Enable `strict-dep-builds` to make installation exit with a nonzero status when any dependency has an unreviewed build script.

```ini
strict-dep-builds=true
```

*Source batch: `2025-10`.*

In pnpm 10.19, `onlyBuiltDependencies` can allow postinstall scripts for specific versions of a dependency. Put the exact version after `@` and use `||` to list multiple exact versions in one entry.

```yaml
onlyBuiltDependencies:
  - nx@21.6.4 || 21.6.5
  - esbuild@0.25.1
```

*Source batch: `2025-12`.*

In pnpm 10.25, `pnpm install` runs any pending builds for dependencies you've added to `onlyBuiltDependencies`, including dependencies that were already installed.

*Source batch: `2025-12`.*

In pnpm 10.26, `allowBuilds` is the preferred replacement for `onlyBuiltDependencies` and `ignoredBuiltDependencies`. In `pnpm-workspace.yaml`, map package names or version-qualified matchers to `true` to allow build scripts or `false` to deny them.

```yaml
allowBuilds:
  esbuild: true
  core-js: false
  nx@21.6.4 || 21.6.5: true
```

*Source batch: `2026-09-pnpm-release-notes-4`.*

In 11.28.3, `allowBuilds` must be a mapping with boolean or string values. An invalid value or a non-mapping setting fails with `ERR_PNPM_INVALID_ALLOW_BUILDS`.

## Permission capabilities and explicit denials

*Source batch: `2025-04`.*

Set `dangerouslyAllowAllBuilds` to run dependency build scripts without individual approvals. Set it globally with `pnpm config set` or enable it for one install with `--dangerously-allow-all-builds`.

```sh
pnpm config set dangerouslyAllowAllBuilds true
pnpm install --dangerously-allow-all-builds
```

*Source batch: `2026-10-pnpm-release-notes-1`.*

In 12.11.0, the `build` capability in `permissions` takes precedence over `allowBuilds`. `pnpm permissions` lists grants, denials, and pending approvals, `pnpm approve` reviews builds and skills together, and `pnpm approve-builds` writes to `permissions` when it is present in `pnpm-workspace.yaml`, with `allowBuilds` as the fallback.

*Source batch: `2026-10-pnpm-release-notes-1`.*

In 12.12.0, `allowBuilds` entries set to `false` block those packages' build scripts even with `dangerouslyAllowAllBuilds: true`.

*Source batch: `2026-11-pnpm-release-notes-2`.*

In 12.24.0, `pnpm approve <pkg>` asks which permissions to grant when the package has no pending request, so configure `permissions` or use `pnpm approve-builds` for advance build grants in CI. When pending approvals require a prompt, `pnpm approve-builds` in 11.28.13 and 12.22.0 and `pnpm approve` in 12.22.0 fail in CI or without a terminal unless given package arguments or `--all`.

*Source batch: `2026-11-pnpm-release-notes-2`.*

In 12.24.0, a full install resolution warns about locally declared permissions that match no dependency and keeps the entries for later installs. Set `permissions.unused: ignore` alongside `permissions.rules` to silence the warning.

## Approving named builds and recording decisions

*Source batch: `2025-02`.*

With `pnpm add`, `--allow-build` allows the named dependency to build during installation and saves it to `pnpm.onlyBuiltDependencies` in `package.json` for future installs.

```sh
pnpm --allow-build=esbuild add bundle
```

*Source batch: `2026-03`.*

In pnpm 10.31, `pnpm add` saves approvals passed with `--allow-build` as `true` entries under `allowBuilds` in `pnpm-workspace.yaml`.

```sh
pnpm --allow-build=esbuild add esbuild
```

*Source batch: `2026-03`.*

In pnpm 10.32, `--all` approves every pending dependency build in one non-interactive invocation.

```sh
pnpm approve-builds --all
```

*Source batch: `11.0.0`.*

Pass package names to `pnpm approve-builds` for non-interactive approval. Prefix a name with `!` to deny its build.

```sh
pnpm approve-builds esbuild '!core-js'
```

*Source batch: `2026-09-pnpm-release-notes-1`.*

In 11.26 and 12.4, `pnpm add --allow-build='!native-addon' native-addon` records a denial, including with a global install. Named `pnpm approve-builds` decisions are saved even when the package has no pending build, with a warning in that case.

*Source batch: `2026-09-pnpm-release-notes-3`.*

In 12.7.0, `pnpm install --allow-build` allows or denies dependency lifecycle scripts and saves the decisions in `allowBuilds` in `pnpm-workspace.yaml`.

```sh
pnpm install --allow-build=esbuild
pnpm install --allow-build='!native-addon'
```

*Source batch: `2026-09-pnpm-release-notes-2`.*

In 11.28, installs in CI or without a terminal leave `pnpm-workspace.yaml` free of new undecided `allowBuilds` placeholders. Interactive installs still write them.

*Source batch: `2026-08-2`.*

In 12.1, `pnpm add`, `pnpm update`, and `pnpm remove` save the requested manifest changes before exiting with `ERR_PNPM_IGNORED_BUILDS`.

*Source batch: `2026-01-02`.*

From pnpm 10.29, `allowBuilds` takes effect when set by `hooks.updateConfig` in `.pnpmfile.cjs`.

## Approving Git repositories and rebuilding cached sources

*Source batch: `2025-12`.*

In pnpm 10.26, a Git dependency's `prepare` script runs during installation only if the package is approved through `onlyBuiltDependencies` or `allowBuilds`. Git dependency builds also honor `dangerouslyAllowAllBuilds` in pnpm 10.27.

*Source batch: `11.10-11.17`.*

Set the repository URL to `true` under `allowBuilds` in `pnpm-workspace.yaml`, leaving off the resolved commit to approve builds across branch updates. Git-hosted artifacts require a repository match even when their package name already has an approval.

*Source batch: `2026-11-pnpm-release-notes-2`.*

In 12.24.0, press `R` on a Git dependency in the `pnpm approve` prompt to approve its repository across commits. You can also pass the package name and repository URL without a commit, and an invalid selector for a pending Git dependency fails and lists valid selectors.

*Source batch: `2026-10-pnpm-release-notes-3`.*

In 12.16.0, pnpm builds an approved Git dependency in each new install location, such as a new global virtual store slot or fresh `node_modules`, even when its source is already cached. It restores build output from the side-effects cache when available.

## Global dependency build approvals

*Source batch: `2025-02`.*

Run `pnpm approve-builds --global` to allow dependencies of globally installed packages to run their postinstall scripts.

*Source batch: `release-blog`.*

pnpm 11.24 restores this command for isolated global installs.

## Temporary command builds and policies

*Source batch: `2025-02`.*

`pnpm dlx` and `pnpm create` allow the package they execute to run its postinstall scripts by default. To allow one of its dependencies to build for that invocation, pass `--allow-build`.

```sh
pnpm --allow-build=esbuild dlx bundle
```

*Source batch: `2026-09-pnpm-release-notes-1`.*

In 12.5, `pnpm dlx` and `pnx` prompt in interactive terminals to approve dependency build scripts, including pending builds on cached packages. For non-interactive use, pass `--allow-build`.

*Source batch: `2026-11-pnpm-release-notes-2`.*

In 11.28.13 and 12.22.0, `pnpm dlx --allow-build='!native-addon' <command>` denies that package's build even when it is the executed package and excludes it from approval prompts. The dlx cache respects active `overrides`, `packageExtensions`, `minimumReleaseAge`, `trustPolicy`, `trustLockfile`, and `blockExoticSubdeps`, and 12.22.0 stops applying `overrides`, `packageExtensions`, and `blockExoticSubdeps` from local workspace YAML.

## Patched builds, implicit node-gyp, and isolated build files

*Source batch: `2026-09-pnpm-release-notes-1`.*

From 12.4, a patch that adds build scripts or `binding.gyp` makes the dependency eligible to build. The usual build approval applies.

*Source batch: `2026-09-pnpm-release-notes-3`.*

In 12.7.0, a dependency with a `binding.gyp` file can set `"gypfile": false` in its manifest to suppress the generated `node-gyp rebuild` install script and its `allowBuilds` approval requirement.

*Source batch: `2026-09-pnpm-release-notes-3`.*

In 12.7.0, pnpm imports packages that run lifecycle scripts into the virtual store without hard links to the source files. Edits to those installed files are isolated from the injected workspace source or package store.

## Agent skill discovery, approval, and link names

*Source batch: `2026-10-pnpm-release-notes-1`.*

In 12.11.0, `pnpm install` links agent skills shipped by direct dependencies under `skills/<name>/SKILL.md` once you approve them with `pnpm approve`. Set `skills.dirs` to choose their destination directories.

*Source batch: `2026-11-pnpm-release-notes-1`.*

In 12.18.0, `pnpm approve` prompts for individual skills when a dependency ships several, records the selection as a list under `permissions.<pkg>.skills`, and excludes the unselected skills from later approval prompts. The first approval also prompts for `skills.dirs`, and install discovers skills up to three directory levels below `skills/`.

*Source batch: `2026-11-pnpm-release-notes-1`.*

In 12.18.0, the next install replaces package-prefixed skill links with the skill name alone, for example `.claude/skills/auth`. Conflicts use `pnpm-<package>-<skill>`, and each skill directory's `.gitignore` records the generated links under `# pnpm`.

*Source batch: `2026-11-pnpm-release-notes-2`.*

From 12.24.0, global installs can link approved skills into skill directories under your home directory and `pnpm approve -g` reviews global builds and skills. Interactive `pnpm add -g` and `pnpm update -g` also prompt for pending skills from 12.25.0. In 12.22.0, install and approval gained skill discovery for direct `workspace:*`, `link:`, and local directory `file:` dependencies.

## Local and remote dependency build caches

*Source batch: `2025-05-06`.*

pnpm 10.12.1 creates a new side-effects cache because it uses different keys from earlier versions.

*Source batch: `2026-08-2`.*

Set `sideEffectsCache.read` and `sideEffectsCache.write` independently to control restoring and saving dependency build output. The opt-in `remote` tier shares signed pnpr artifacts across machines and revalidates stored artifacts against current trust, policy, platform, and source before reuse.

```yaml
sideEffectsCache:
  read: true
  write: true
  remote:
    org: acme
    packages: ['native-addon']
```

The object form takes precedence field by field over legacy settings, including `remoteSideEffectsCache.organization`. With the legacy settings, `sideEffectsCacheReadonly: true` blocks writes and selects read-only mode even alongside `sideEffectsCache: false`.

Set publishing, signing keys, builder identity, and provenance in the global config or environment. The workspace may specify the organization and eligible packages. The `PNPM_SIDE_EFFECTS_CACHE_REMOTE_` prefix takes precedence over `PNPM_REMOTE_SIDE_EFFECTS_CACHE_` for `KEY_ID`, `BUILDER_ID`, `IMAGE_DIGEST`, `ARCHITECTURE_BASELINE`, `PRIVATE_KEY`, `BUILD_ENV`, `TRUSTED_KEYS`, and `PUBLISH`. Run matching pnpr server and client versions for the updated artifact protocol.

*Source batch: `github-releases`.*

In 12.2, the `--side-effects-cache` command-line setting also overrides the object form of `sideEffectsCache` in `pnpm-workspace.yaml`.

*Source batch: `2026-09-pnpm-release-notes-1`.*

In 11.26, `--side-effects-cache`, `--no-side-effects-cache`, and `PNPM_CONFIG_SIDE_EFFECTS_CACHE` control the local cache independently of the remote tier configured under `sideEffectsCache`.

*Source batch: `github-releases`.*

Remote build artifacts support x64 and arm64 on macOS and Windows in pnpm 11.25 and 12.1. The 12.1 client can connect to a pnpr tier dedicated to serving build artifacts.

*Source batch: `release-blog`.*

With pnpr 0.1.0-alpha.9, the build-artifact tier can use S3-compatible object storage so multiple replicas can serve the same artifacts.

*Source batch: `github-releases`.*

In pnpr 0.1.0-alpha.10, a publication registration expires after one hour without a check-in. This releases its in-flight slot and compatibility scopes and lets the registry reclaim unreferenced blobs.

*Source batch: `2026-10-pnpm-release-notes-2`.*

In 12.14.0, `sideEffectsCache.exclude` skips local and remote cache reads and writes for matched packages, such as native addons that link to machine-specific system libraries. Each project builds the matched packages, and with the global virtual store also gets its own copies of those packages and their dependents.

```yaml
sideEffectsCache:
  exclude: ['native-addon', '@acme/*', 'system-addon@2.0.0']
```

## Workspace task graphs, failure handling, and resume

*Source batch: `2026-08-2`.*

`pnpm -r run` and `pnpm -r exec` schedule each task as soon as its prerequisites finish. In `pnpm-workspace.yaml`, `^build` targets the build task in workspace dependencies, bare `build` targets the current project, and `concurrency` caps simultaneous instances of a task across projects.

```yaml
tasks:
  build:
    dependsOn: ['^build']
    concurrency: 2
  test:
    dependsOn: ['build']
  lint: {}
```

A missing task entry implies `dependsOn: ['^<task>']`, while an entry with no `dependsOn` declares zero prerequisites. A project without the script is skipped and passes dependency edges through. Task cycles raise `ERR_PNPM_TASK_CYCLE`. Set `ignoreWorkspaceCycles: true` to warn and let tasks in the cycle run in arbitrary order.

Run `pnpm -r run --dry-run --json test` to print the task graph and its dependency edges without running scripts or `verifyDepsBeforeRun`. With `--no-bail`, tasks blocked by a failed prerequisite are skipped and only actual failures count toward the exit status. In 12.1, the default bail behavior also stops tasks already running.

*Source batch: `2026-08-2`.*

With `--resume-from`, a matching interrupted or failed `pnpm -r run` or `pnpm -r exec` invocation skips tasks recorded as successful. Without compatible saved state, it skips the anchor package's transitive prerequisites and still runs unrelated work.

*Source batch: `github-releases`.*

From 11.25 and 12.1, workspace install, rebuild, pack, publish, stage, and lifecycle work can start as soon as its own prerequisites finish, even if unrelated projects in the previous topological group are still running.

*Source batch: `2026-09-pnpm-release-notes-3`.*

In 11.28.1, `pnpm -r run '/^build:/'` honors the `tasks` `dependsOn` settings for matching scripts. Each matching script runs once, after its prerequisites.

## Pipeline graphs and task scope

*Source batch: `2026-09-pnpm-release-notes-1`.*

In 12.4, `pnpm pipeline [name]` reads `pipelines` from `pnpm-workspace.yaml`, installs with a frozen lockfile, and runs the task graph for affected projects, continuing after task failures. Use `pnpm pipeline --dry-run` to preview the graph without installing configuration dependencies or running workspace hooks.

*Source batch: `2026-09-pnpm-release-notes-1`.*

Set `includeWorkspaceRoot: true` to include root tasks in a pipeline. Use `tasks.<name>.cargoTargetDir` to reuse local Cargo build state between worktrees.

*Source batch: `2026-09-pnpm-release-notes-1`.*

In 12.5.1, an unknown task setting in `pnpm-workspace.yaml` warns when pnpm is running a different version from the project's pin. It remains an error in the pinned version.

## Pipeline cache inputs and shared results

*Source batch: `2026-09-pnpm-release-notes-1`.*

Pipeline tasks can declare `inputs`, `outputs`, `env`, and `cache` to restore outputs and replay logs on a cache hit. From 12.4.1, changes to a symlinked input's target invalidate the cache, and `pnpm pipeline --no-cache` skips hashing inputs.

*Source batch: `2026-10-pnpm-release-notes-1`.*

In 12.12.0, `remoteCache` configures the server and signing keys for signed `pnpm pipeline` results on pnpr or a server implementing the Turborepo Remote Cache API. The remote side-effects cache also uses `remoteCache` for Turborepo-compatible dependency build caching, and `pnpm pipeline --report` records the run under `remoteCache.org`.

*Source batch: `2026-11-pnpm-release-notes-2`.*

In 12.22.0, `inputs: []` hashes no files, `+`-prefixed globs can include ignored files and workspace files outside the project, and `!`-prefixed globs exclude matches. Tasks with an uncacheable prerequisite rerun after it executes.

## Task concurrency groups and inspection

*Source batch: `2026-09-pnpm-release-notes-1`.*

In 12.5, `concurrencyGroups` limits tasks across pnpm processes on one machine, including pipelines. A nested `pnpm run` in the same group shares its parent's slot.

```yaml
tasks:
  test:rust:
    concurrencyGroup: cargo
concurrencyGroups:
  cargo: 2
```

*Source batch: `2026-09-pnpm-release-notes-2`.*

In 12.6, `pnpm tasks status` shows running and waiting tasks by group. Higher `priority` goes first, with ties served in arrival order, and a later task can use a slot that earlier tasks are ineligible for under their workspace limits. Use `pnpm pm tasks status` if a package script named `tasks` takes precedence.

## Python source distribution builds

*Source batch: `2026-09-pnpm-release-notes-1`.*

In 12.5, pnpm can build a source distribution if the index offers no compatible wheel and the distribution has `'pkg:pypi/<distribution>': true` under `allowBuilds`. The archive and its SHA-256 are pinned in `pylock.toml` for later installs, including offline installs from the store.
