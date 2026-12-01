# Workspaces, Catalogs, Linking, and Deploy

Guidance is grouped by task. Release-specific behavior is identified in the prose and source-batch attributions.

## Workspace discovery, initialization, and standalone projects

*Source batch: `10.34.0`.*

`pnpm --prefix=<dir>` now uses the specified directory to discover the workspace root, so it loads the target workspace's `pnpm-workspace.yaml` when invoked from outside that workspace.

```sh
pnpm --prefix=/path/to/workspace install
```

*Source batch: `github-releases`.*

In 12.2, wildcard patterns such as `packages/*` and `**` skip dot-prefixed directories. Include them by explicitly matching the dot, as in `packages/.cache` or `packages/.*`.

*Source batch: `2026-09-pnpm-release-notes-1`.*

In 12.4.2, `pnpm install --ignore-workspace` and `pnpm update --ignore-workspace` work for nested projects excluded from the surrounding workspace. The flag also skips the surrounding workspace settings during the `packageManager` check.

*Source batch: `2026-09-pnpm-release-notes-2`.*

In 12.6, commands run in a project excluded from the surrounding workspace act on that project alone.

*Source batch: `2026-09-pnpm-release-notes-3`.*

In 12.7.0, `pnpm install` creates a missing `pnpm-workspace.yaml` from the root manifest's `workspaces` field and links those projects on the same install, with `--ignore-workspace` skipping generation. An existing `pnpm-workspace.yaml` takes precedence and pnpm warns when the project lists differ.

*Source batch: `2026-09-pnpm-release-notes-3`.*

In 12.7.0, workspace discovery skips manifests inside pnpm's store, cache, state, and modules directories, including when those directories sit inside the workspace.

*Source batch: `2026-09-pnpm-release-notes-3`.*

In 12.7.0, `pnpm install` discovers and installs projects under symlinked workspace paths, including a `packages` directory that points outside the workspace.

## Workspace filters, ordering, and empty selections

*Source batch: `2026-09-pnpm-release-notes-1`.*

Directory filters in 12.4.1 support `?` and character classes such as `[ab]`. In 12.4.2, use `pnpm --filter './packages/{app,lib}'` for alternatives, which can nest or span directory separators.

*Source batch: `2026-09-pnpm-release-notes-2`.*

In 11.28, `pnpm --filter '[origin/main]' test` compares from the branch's merge base with `origin/main` and includes uncommitted changes. In a shallow clone without the merge base it compares directly with the named ref, and catalog version changes and Git-detected renames also affect project selection.

*Source batch: `2026-09-pnpm-release-notes-2`.*

In 11.28, a later inclusion filter can re-include projects removed by an earlier exclusion filter. For example, `pnpm --filter '!@acme/*' --filter @acme/app test` includes `@acme/app`.

*Source batch: `2026-09-pnpm-release-notes-4`.*

In 11.28.3, dependency expansion from a `...pkg...` selector stays within that selector's results. With `--filter ...a --filter ...b...`, dependencies of projects selected only as dependents of `a` stay outside that expansion.

*Source batch: `2026-10-pnpm-release-notes-1`.*

In 12.10.0, set `failIfNoMatch: true` in `pnpm-workspace.yaml` to exit with code 1 when a workspace filter matches nothing. Pass `--no-fail-if-no-match` to turn it off for one command.

*Source batch: `2026-10-pnpm-release-notes-1`.*

In 11.28.4, `?` matches one character in a package-name selector, as in `pnpm --filter 'app-?' run build`.

*Source batch: `2026-11-pnpm-release-notes-2`.*

In 11.28.13 and 12.22.0, inclusions and exclusions across `--filter` and `--filter-prod` are evaluated together in command-line order.

## Catalog selection, saving, and pruning

*Source batch: `2025-01`.*

`pnpm add` writes `catalog:` when the dependency and version requirement match the default workspace catalog. An add without a version uses the catalog version when an entry exists, and a request that does not match follows normal resolution.

*Source batch: `2025-05-06`.*

In pnpm 10.12.1, `pnpm update` can update `catalog:` dependencies and writes their new version specifiers to `pnpm-workspace.yaml`.

*Source batch: `2025-05-06`.*

Set `catalogMode` in `pnpm-workspace.yaml` to control how `pnpm add` uses the default catalog. `strict` rejects versions outside the catalog range, `prefer` falls back to a direct dependency when no compatible catalog version exists, and `manual` (the default) leaves additions to the catalog opt-in.

```yaml
catalogMode: prefer
```

*Source batch: `2025-05-06`.*

Use `pnpm add --save-catalog` for the default catalog or `--save-catalog-name=<name>` for a named catalog. pnpm writes the version specifier to `pnpm-workspace.yaml` and the `catalog:` or `catalog:<name>` reference to `package.json`.

```sh
pnpm add zod --save-catalog
pnpm add react --save-catalog-name=frontend
```

*Source batch: `2025-08`.*

Set `cleanupUnusedCatalogs` in `pnpm-workspace.yaml` to have `pnpm install` remove unused catalog entries.

```yaml
cleanupUnusedCatalogs: true
```

*Source batch: `2026-08`.*

Set `catalogPrune` in `pnpm-workspace.yaml` to remove unused catalog entries. When both spellings are present, `catalogPrune` takes precedence over `cleanupUnusedCatalogs`.

```yaml
catalogPrune: true
```

*Source batch: `2026-08`.*

In non-manual catalog modes, `pnpm add <pkg>@<version>` or `pnpm update <pkg>@<version>` moves the catalog resolution to the requested version when it satisfies the catalog range, including in `strict` mode. Other projects using the entry pick up the new resolution on their next install.

*Source batch: `2026-09-pnpm-release-notes-3`.*

In 11.28.1, `pnpm update package@beta` updates the catalog entry for a dependency declared with `catalog:` and keeps that reference in `package.json`.

*Source batch: `2026-10-pnpm-release-notes-3`.*

In 12.17.0, `pnpm add foo@beta` uses an existing `beta` catalog entry and saves the dependency as `catalog:`. The entry stays `beta`, an update also made in 11.28.10. In 12.17.0, adding a new dist-tag to a catalog records the exact resolved version, including for a versionless add when `tag` names a tag other than `latest`.

*Source batch: `2026-11-pnpm-release-notes-2`.*

In 12.24.0, workspace YAML accepts `overrides.rules` with `overrides.unused` (`warn` or `ignore`) and `catalog.entries` with `catalog.unused` (`ignore` or `prune`). Alongside existing flat settings, use `catalog.mode` and `catalog.defaultSaveTarget` to configure catalog selection and saving on add.

```yaml
overrides:
  rules:
    lodash: ^4.17.21
  unused: warn
catalog:
  entries:
    react: ^19.0.0
  unused: prune
  mode: prefer
```

## Local catalog dependencies and workspace edges

*Source batch: `2026-09`.*

In 12.2, a workspace package can use `"@acme/ui": "catalog:"` in its manifest with this default catalog entry in `pnpm-workspace.yaml`. In 12.3, `catalogMode` and `--save-catalog` leave local paths, tarballs, and `workspace:<path>` specifiers in the declaring package's manifest.

```yaml
catalog:
  '@acme/ui': 'workspace:^'
```

*Source batch: `2026-09-pnpm-release-notes-2`.*

In 12.6, catalog entries accept `file:` and `link:`, and relative paths, including bare paths, are resolved from the directory containing `pnpm-workspace.yaml`. Dependents use the ordinary `catalog:` reference.

```yaml
catalog:
  local-widget: link:./tools/widget
  local-asset: file:./tarballs/local-asset.tgz
```

*Source batch: `2026-09-pnpm-release-notes-2`.*

In 11.28, a catalog entry pointing to a `workspace:` dependency creates a workspace edge for recursive script ordering and dependency filters such as `--filter 'app...'`. With `linkWorkspacePackages: true`, a matching `npm:` alias of a workspace project creates that edge too.

*Source batch: `2026-11-pnpm-release-notes-1`.*

In 12.19.0 and 11.28.12, `workspace:` entries in catalogs stay in the lockfile with `excludeLinksFromLockfile: true`, so a frozen install can restore the links after `node_modules` is removed. Frozen installs also accept an empty directory for a locked workspace project, such as a submodule that has yet to be checked out.

*Source batch: `2026-11-pnpm-release-notes-2`.*

In 12.22.0, a `file:` directory resolves its manifest's `catalog:` references against workspace catalogs, and a `file:` dependency on a project's `publishConfig.directory` resolves using the project's own manifest. In 12.25.0, local directories using `package.yaml` or `package.json5` also get dependency resolution, file selection, install scripts, and bin links, and those manifests work with the loaded linker and legacy deploy.

## Sparse checkouts and per-project lockfiles

*Source batch: `2026-10-pnpm-release-notes-2`.*

In 11.28.6 and 12.14.0, `pnpm install --filter <pkg>` preserves the lockfile importers, packages, and catalog entries of workspace projects absent from disk, even when the filter selects every project on disk. In 11.28.6, `catalogPrune` also preserves catalog entries the lockfile still references for those projects.

## Workspace linking and injected dependency synchronization

*Source batch: `2025-01`.*

`pnpm link <path>` writes an override to the root `package.json` that applies to all projects in a workspace. Run `pnpm link` without arguments from a package's directory to link it globally.

*Source batch: `2025-04`.*

In pnpm 10.8, `pnpm link <path>` writes its workspace override to `pnpm-workspace.yaml`. `pnpm audit --fix` also updates overrides in that file.

*Source batch: `2025-02`.*

Set `sync-injected-deps-after-scripts` in the workspace root's `.npmrc` to list the scripts after which `pnpm run` syncs files from injected workspace packages.

```ini
sync-injected-deps-after-scripts[]=compile
```

*Source batch: `2026-09`.*

In 12.3.2, changing `publishConfig.linkDirectory` relinks the workspace packages on install. A frozen install reports an outdated lockfile until you regenerate it.

*Source batch: `2026-09-pnpm-release-notes-3`.*

In 11.28.1, scripts listed in `syncInjectedDepsAfterScripts` synchronize changes into injected dependencies while the scripts run, so a watcher can see changes before the script exits.

*Source batch: `2026-10-pnpm-release-notes-2`.*

In 11.28.7, refreshes after lifecycle scripts or `syncInjectedDepsAfterScripts` honor `files` and ignore rules unless `deployAllFiles: true` is set. `syncInjectedDepsAfterScripts` also refreshes copies with separate workspace lockfiles or `publishConfig.directory` and preserves links to the package's own files.

*Source batch: `2026-09-pnpm-release-notes-4`.*

In 12.8.2, a fresh install with `injectWorkspacePackages: true` records a workspace dependency as `link:` if its injected copy differs only by an optional peer that peer-dependent deduplication merges.

*Source batch: `2026-10-pnpm-release-notes-3`.*

In 12.16.0, with `injectWorkspacePackages: true`, a relative specifier such as `workspace:../lib` resolves from the declaring package's directory, and catalog references inside the injected package work.

*Source batch: `2026-10-pnpm-release-notes-3`.*

In 12.16.0, install relinks workspace dependency bins after changes to `bin` and removes shims for renamed or deleted entries, even with an unchanged frozen lockfile. With filtered installs, each project's shims are refreshed when that project is selected. Renames also propagate with separate workspace lockfiles in 12.16.1.

*Source batch: `2026-11-pnpm-release-notes-1`.*

In 11.28.11, `pnpm link <dir>` writes the `link:` dependency to the current project's manifest and records the override in the root `pnpm-workspace.yaml`, including one override per package when given several paths. In 12.18.0, a relative `<dir>` is resolved from the invocation directory.

## Peer protocols, root providers, and deduplication

*Source batch: `2025-01`.*

In pnpm 10.1, a `peerDependencies` range can use a `workspace:` or `catalog:` reference as one alternative in a wider version range.

```json
{
  "peerDependencies": {
    "example-package": "workspace:* || ^1.0.0"
  }
}
```

*Source batch: `2026-01-02`.*

In pnpm 10.29, a bare `workspace:` specifier is equivalent to `workspace:*`. Publishing replaces it with the local package's exact version.

```json
{
  "dependencies": {
    "foo": "workspace:"
  }
}
```

*Source batch: `2025-05-06`.*

With `strictPeerDependencies` enabled, pnpm 10.11 allows installation to proceed when `peerDependencyRules` ignores every peer dependency issue.

*Source batch: `2025-08`.*

When pnpm automatically installs a missing peer dependency, it now prefers a version already used by a direct dependency of the root workspace package. This can change the selected peer version after upgrading.

*Source batch: `2026-03`.*

In pnpm 10.33, set `dedupePeers: true` in `pnpm-workspace.yaml` to use `name@version` in peer dependency suffixes. Dropping nested suffixes such as `(foo@1.0.0(bar@2.0.0))` reduces duplicate package instances when peers have peers of their own.

```yaml
dedupePeers: true
```

*Source batch: `11.0.0`.*

Run `pnpm peers check` to report missing or unmet peers from the lockfile. Installation output no longer renders the tree of peer dependency issues.

*Source batch: `11.10-11.17`.*

`peerDependencies` accepts named registries, `npm:` aliases, and `file:`, Git, or URL specifiers. pnpm uses the original specifier for auto-installation and checks compatibility against its version range, such as `^5` in `npm:bar@^5`, or against `*` if it has no version.

*Source batch: `github-releases`.*

In 12.2, an automatically installed optional peer resolves within its declared peer range even if the workspace root uses an incompatible version of the same package.

*Source batch: `2026-09-pnpm-release-notes-3`.*

In 12.7.0, `--prod` and `--dev` installs and dependency reports leave out a dependency from the excluded group when its only role is to satisfy an optional peer of an included dependency. Required peers still count.

*Source batch: `2026-10-pnpm-release-notes-1`.*

In 12.12.0, set `addMissingPeerTypes: true` to make the project's peer type packages visible to its dependencies with the global virtual store. For example, a dependency with a `react` peer gets the project's `@types/react` linked next to it.

*Source batch: `2026-10-pnpm-release-notes-2`.*

In 12.14.0, when a package declares the same name as a dependency and an optional peer, the shallowest path to that package determines whether pnpm links a dependency or binds a peer. In 11.28.7, an existing install can bind that peer when a later install adds a provider, and the lockfile records the peer even when the package's own dependency supplies it.

*Source batch: `2026-10-pnpm-release-notes-3`.*

In 12.17.0, run `pnpm peers check --global` (or `pnpm peers check -g`) to diagnose peer issues after a global install or update.

*Source batch: `2026-11-pnpm-release-notes-1`.*

In 12.19.0, set `projectScopedOptionalPeers: true` to fill missing optional peers only from the project's own dependency tree while retaining other peer deduplication. In 12.19.0 and 11.28.12, `dedupePeerDependents: false` also blocks providers from other workspace projects, with the root still eligible under `resolvePeersFromWorkspaceRoot: true`.

*Source batch: `2026-11-pnpm-release-notes-2`.*

In 12.21.0, an unchanged install keeps a valid locked peer provider even when a direct dependency offers another compatible version, while explicit `add` or `update` requests take precedence. From 12.25.0, removing the last provider drops the optional peer binding, and `pnpm dedupe` or `pnpm install --fix-lockfile` can clear stale bindings from an existing lockfile.

## Python workspace sources, environments, extras, and discovery

*Source batch: `2026-09-pnpm-release-notes-1`.*

For a local Python dependency, declare its source in `[tool.uv.sources]` and allow its build backend under `allowBuilds` in `pnpm-workspace.yaml`, for example with `'pkg:pypi/hatchling': true`. In 12.5, pnpm installs local sources in editable mode and rejects a requirement that names a workspace project without declaring its source.

```toml
[tool.uv.sources]
shared = { workspace = true }
```

*Source batch: `2026-09-pnpm-release-notes-1`.*

In 12.5, uv workspace members can resolve together into one root `pylock.toml` and `.venv`. Add this to the `pyproject.toml` that declares `[tool.uv.workspace]`.

```toml
[tool.pnpm.python]
shared-environment = true
```

*Source batch: `2026-09-pnpm-release-notes-1`.*

In 12.5, select extras and groups for an individual project under `[tool.pnpm.python]` in `pyproject.toml`. Workspace defaults in `python.extras` and `python.groups` apply only where the project defines the named extra or group.

*Source batch: `2026-09-pnpm-release-notes-1`.*

Since 12.4.2, `!` exclusions in workspace `packages` also exclude Python and Cargo projects. In 12.5, pnpm discovers uv workspace members and lets `--filter` select Python projects by distribution name, directory, a colocated npm project, or workspace dependency relationships from `[tool.uv.sources]`, with filtered adds updating every selected Python project.

## Deploy lockfiles, catalogs, and local stores

*Source batch: `2025-01`.*

The default `pnpm deploy` path requires `inject-workspace-packages=true`, which hard-links local workspace dependencies, and tries to derive a dedicated lockfile from the shared workspace lockfile. Deploy falls back to running without a lockfile if there is no shared lockfile or `force-legacy-deploy=true`.

*Source batch: `2026-01-02`.*

In pnpm 10.29, `pnpm deploy` creates a virtual store inside the deployment directory even when `enableGlobalVirtualStore` is enabled. This keeps the deployment self-contained.

*Source batch: `11.10-11.17`.*

`pnpm deploy` now supports workspaces that use `catalog:` dependencies.

*Source batch: `2026-09-pnpm-release-notes-2`.*

In 11.28, `pnpm deploy` resolves a relative `virtualStoreDir` from the destination and records it in the deployed `pnpm-workspace.yaml` for a shared-lockfile deployment. An absolute `virtualStoreDir` or an enabled global virtual store uses `node_modules/.pnpm` in the deployed project.

*Source batch: `2026-10-pnpm-release-notes-2`.*

In 11.28.7, `pnpm deploy` creates self-contained workspace and lockfile settings so that `pnpm install --frozen-lockfile` and `verifyDepsBeforeRun` can run inside the deployed directory. Deploy records workspace peer dependencies and drops unused patch settings.

*Source batch: `2026-11-pnpm-release-notes-1`.*

In 12.19.0 and 11.28.12, `pnpm deploy --offline --trust-lockfile` uses the versions pinned in the source lockfile with a populated store when registry metadata is unavailable. This covers per-project lockfiles, `--legacy`, and npm aliases.

## Deploy linked packages and peer bindings

*Source batch: `2026-09`.*

`pnpm deploy` in 12.2 can deploy with `injectWorkspacePackages` disabled, rewriting linked packages to `file:` dependencies in the dedicated lockfile. If a linked package's peer has multiple candidates in the deployed graph, deploy raises `ERR_PNPM_DEPLOY_AMBIGUOUS_PEER`. Use an override to bind the peer to one version.

*Source batch: `2026-09-pnpm-release-notes-1`.*

From 12.4.2, `pnpm deploy` puts plain registry versions in the deployed manifest and keeps the peer bindings in its lockfile. From 12.5, commands exposed by workspace dependencies are linked into the deployed project's `node_modules/.bin`.

*Source batch: `2026-09-pnpm-release-notes-4`.*

In 11.28.3 and 12.8.2, with `injectWorkspacePackages: true`, `pnpm deploy` accepts a workspace package that declares the same dependency in `peerDependencies` and `devDependencies`. That combination previously triggered `ERR_PNPM_DEPLOY_AMBIGUOUS_PEER`.

*Source batch: `2026-10-pnpm-release-notes-1`.*

In 12.12.0, with `injectWorkspacePackages` disabled, `pnpm deploy` binds a linked workspace package's peer to the version provided by its parent when the deployed graph has multiple versions. `pnpm deploy --legacy` can also bring along a `workspace:` peer that the deployed project does not declare directly.

*Source batch: `2026-11-pnpm-release-notes-2`.*

In 12.21.0, `pnpm deploy` binds optional peers of linked workspace packages that are declared only in `peerDependenciesMeta`, including when filtering dependency groups. In 12.22.0, v13 deployments with `--prod` can leave out optional peer providers supplied only by development dependencies.

## Legacy deploy policies and locked versions

*Source batch: `2026-09-pnpm-release-notes-1`.*

In 12.4.1, `pnpm deploy --legacy` prefers versions in the source workspace lockfile when they satisfy the deployed manifest's ranges.

*Source batch: `2026-10-pnpm-release-notes-3`.*

In 12.16.0, `pnpm deploy --legacy` validates the workspace lockfile against resolution policies. It fails with `ERR_PNPM_MINIMUM_RELEASE_AGE_VIOLATION` if a locked version is too new.

## Deploy manifest pins, internal symlinks, and workspace builds

*Source batch: `2026-09-pnpm-release-notes-3`.*

In 12.7.0, `pnpm deploy` copies the root manifest's `packageManager` and `devEngines.packageManager` fields into the deployed manifest when the deployed project has no pin of its own.

*Source batch: `2026-09-pnpm-release-notes-4`.*

In 11.28.3 and 12.8.2, `pnpm deploy` stops inheriting `packageManager` and `devEngines.packageManager` from the workspace root. Declare the pin in the deployed project's own manifest if its output needs one.

*Source batch: `2026-10-pnpm-release-notes-3`.*

In 12.16.0, `pnpm deploy` keeps a symlink to a directory inside the project even if that directory is excluded from the deployed files, for example a link into `node_modules`.

*Source batch: `2026-11-pnpm-release-notes-1`.*

In 12.19.0 and 11.28.12, `pnpm deploy` runs the build scripts of workspace projects installed as `file:` dependencies without a machine-specific `allowBuilds` key, while explicit denials still apply. Workspace dependencies with `publishConfig.directory` are installed from the publish directory with their build scripts enabled.
