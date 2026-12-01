# Configuration and Workspaces

Guidance is grouped by task. Parenthesized labels identify source batches;
explicit release qualifications in the guidance distinguish changed behavior.

## Configuration files, scope, and environment

### Workspace settings without package globs (2025-02)

Settings under `pnpm` in `package.json` can go at the top level of `pnpm-workspace.yaml`. The workspace file can omit `packages`, so it can hold settings for a single project.

```yaml
onlyBuiltDependencies:
  - esbuild
  - fuse-native
```

### Workspace YAML accepts .npmrc settings (2025-03)

In pnpm 10.6, all settings accepted by `.npmrc` can also go in `pnpm-workspace.yaml` as top-level camelCase keys. Use YAML lists for settings with multiple values.

```yaml
optimisticRepeatInstall: true
publicHoistPattern:
  - "*types*"
  - "!@types/react"
```

### Environment variables in workspace settings (2025-03)

In pnpm 10.7, `pnpm-workspace.yaml` can expand environment variables in both setting names and values.

### Explicit CI mode (2025-05-06)

In pnpm 10.12.1, set `ci` in `pnpm-workspace.yaml` to explicitly mark an environment as CI (`ci: true`) or local (`ci: false`).

### Configuration files (11.0.0)

Move pnpm settings from the `package.json` `pnpm` field and `.npmrc` to `pnpm-workspace.yaml` or the global `~/.config/pnpm/config.yaml`. Keep registry and authentication settings in `.npmrc`, pnpm's global `rc`, or `~/.config/pnpm/auth.ini`. pnpm still reads legacy network settings such as proxies and `strictSsl` from `.npmrc` during migration and drops support for npm's global `$PREFIX/etc/npmrc`.

### Per-package workspace settings (11.0.0)

Replace workspace members' individual `.npmrc` settings with `packageConfigs`, keyed by package name in `pnpm-workspace.yaml`.

```yaml
packages:
  - packages/project-1
packageConfigs:
  project-1:
    saveExact: true
```

### Configuration environment variables (11.0.0)

Set overrides with `pnpm_config_*` variables, such as `pnpm_config_registry`, in place of `npm_config_*`. Lifecycle scripts no longer receive `npm_config_*` variables derived from pnpm configuration.

### Machine-level settings in workspace files (2026-08)

pnpm warns and ignores machine-level settings in `pnpm-workspace.yaml`, including `configDir`, `pnpmHomeDir`, `stateDir`, `userconfig`, `npmrcAuthFile`, `bin`, `dir`, `globalBinDir`, `globalDir`, and `workspaceDir`. Project-scoped `pnpm config set` rejects such keys with `ERR_PNPM_CONFIG_SET_NOT_A_PROJECT_SETTING`, and `pnpm config delete` can clear existing entries.

### Directory selection flags (2026-08)

Use dedicated flags such as `--dir` and `--global-dir` to select directories for a command. The project config merge stops honoring `--config.config-dir`, `--config.pnpm-home-dir`, `--config.workspace-dir`, `--config.global-pkg-dir`, and `--config.root-project-manifest-dir`.

### Unsupported workspace settings (2026-09)

In pnpm 12, an unknown `pnpm-workspace.yaml` key raises `ERR_PNPM_UNRECOGNIZED_WORKSPACE_SETTINGS` when the running pnpm satisfies the project's version pin. Other projects get a warning, and `pnpm config` subcommands can still inspect or repair the settings.

### Global directories in the native CLI (2026-09)

In 12.2, set `globalDir` and `globalBinDir` in global `config.yaml` or use `PNPM_CONFIG_GLOBAL_DIR` and `PNPM_CONFIG_GLOBAL_BIN_DIR`. A leading `~/` is expanded.

### Native CLI configuration compatibility (2026-09)

Set `legacyDirFiltering: true` to make an explicit `{<dir>}` filter match a subtree, while pnpm-generated workspace-root selectors match the root alone. The native CLI also honors `updateNotifier: false` for disabling update checks and `initAuthorName`, `initAuthorEmail`, `initAuthorUrl`, `initLicense`, and `initVersion` for scaffolding.

### Settings for separate workspace lockfiles (2026-09-pnpm-release-notes-1)

In 12.4, `packageConfigs` applies per-project `overrides`, `hoist`, `modulesDir`, `saveExact`, and `savePrefix` when `sharedWorkspaceLockfile` is `false`. With a shared lockfile, pnpm reports entries it ignored.

### Optional environment values in workspace YAML (2026-09-pnpm-release-notes-3)

In 12.7.0, `${VAR?}` in `pnpm-workspace.yaml` expands to the value of `VAR` or silently to an empty string when it is unset.

### Override the workspace directory from the environment (2026-09-pnpm-release-notes-3)

In 11.28.1, use `PNPM_CONFIG_WORKSPACE_DIR` to select the workspace directory, with `NPM_CONFIG_WORKSPACE_DIR` as a fallback.

### Configure install settings from the environment (2026-11-pnpm-release-notes-1)

In 12.18.0, `PNPM_CONFIG_*` variables can set `linkWorkspacePackages`, `injectWorkspacePackages`, `extendNodePath`, `frozenStore`, and `optimisticRepeatInstall`, for example `PNPM_CONFIG_LINK_WORKSPACE_PACKAGES=true`. `--config.extend-node-path` also applies, and a repeat install updates generated shims after the setting changes.

### Settings for global packages (2026-11-pnpm-release-notes-2)

In 12.22.0, put global-package-only settings under `globalPackagesConfig` in global `config.yaml`, for example `globalPackagesConfig.trustPolicyExclude`. `pnpm approve-builds -g` and `pnpm add -g --allow-build` save decisions under `globalPackagesConfig.permissions`, and the next approval migrates build settings from the global packages directory's `pnpm-workspace.yaml`, which still works with a deprecation warning.

### Set global tool and install policies (2026-11-pnpm-release-notes-2)

In 12.22.0, `pnpm config set --global --json tools` validates and saves the tool mapping, and global config commands accept `pm-on-fail` and `runtime-on-fail`. Global `blockExoticSubdeps` and `excludeLinksFromLockfile` now apply to installs, while workspace-only settings in global config are skipped with a warning.

## Read and edit configuration and manifests

### Read and write workspace settings from the CLI (2025-03)

In pnpm 10.7, `pnpm config get` and `pnpm config list` include settings from `pnpm-workspace.yaml`. `pnpm config set --location=project` writes to `pnpm-workspace.yaml` if the directory has no `.npmrc`.

### Read and write structured configuration (2025-08)

`pnpm config get` accepts property paths with an optional leading dot and supports bracket notation for keys that contain special characters. `pnpm config set` accepts dot-leading or bracketed keys. `get` formats objects as INI by default. With `--json`, `get` serializes the selected value as JSON and `set` parses its input as JSON.

```sh
pnpm config get 'packageExtensions["@babel/parser"].peerDependencies["@babel/types"]'
pnpm config get --json .catalog
pnpm config set --location=project --json .catalog '{"react":"^19.0.0"}'
```

### Locate the global config file (2025-11)

In pnpm 10.21, run `pnpm config get globalconfig` to print the path to the global config file.

### Preserve workspace YAML formatting (2026-03)

In pnpm 10.31, updates to `pnpm-workspace.yaml` preserve comments, string formatting, and whitespace.

### Global config commands before version switching (2026-09)

In 12.3, `pnpm config` accepts `--global`, `--location`, and `--json` before the subcommand. Global config operations skip project package-manager switching, so they can configure registry credentials before the project-pinned pnpm is downloaded.

### Inspect effective configuration (release-blog)

In pnpm 11.23, `pnpm config get <key>` reports the effective value pnpm uses for the setting.

### Edit package.yaml manifests (2026-09-pnpm-release-notes-2)

In 12.6, `add`, `update`, `remove`, `pkg`, `link`, and `version` can edit `package.yaml` while preserving comments and key order. Installing a project with a pnpm pin in `package.yaml` records that pin under `packageManagerDependencies` in the lockfile.

### JSON5 project manifests (2026-09-pnpm-release-notes-3)

In 12.7.0, pnpm reads and edits `package.json5` while preserving comments, and workspace discovery prefers `package.json`, then `package.json5`, then `package.yaml`. When packing a project with an alternative manifest, pnpm includes a generated `package.json` even if `files` or `.npmignore` excludes the source manifest.

### Edit workspace settings from a member directory (2026-09-pnpm-release-notes-3)

In 11.28.1, `pnpm config set --location=project` and `pnpm config delete --location=project` apply workspace YAML settings to the workspace root's `pnpm-workspace.yaml`. Settings stored in `.npmrc` are written in the current directory.

### Inspect global configuration from a project (2026-10-pnpm-release-notes-1)

In 11.28.5 and 12.10.0, `pnpm config get` and `pnpm config list` with `--global` or `--location=global` show only global configuration, even from a directory with project configuration.

### Set a nested YAML field (2026-11-pnpm-release-notes-2)

In 12.25.0, `pnpm config set` accepts dotted keys, so you can change one field and preserve the other keys in its mapping.

```sh
pnpm config set -g globalPackagesConfig.virtualStoreType project
```

## Config dependencies and plugins

### Install config dependencies first (2025-01)

Packages in `pnpm.configDependencies` are installed before regular, development, and optional dependencies, and must have no dependencies or lifecycle scripts. In `package.json`, specify each exact version followed by `+` and its integrity checksum.

```json
{
  "pnpm": {
    "configDependencies": {
      "my-configs": "1.0.0+sha512-30iZtAPgz+LTIYoeivqYo853f02jBYSd5uGnGpkFV0M3xOt9aN73erkgYAmZU43x4VfqcnLxW9Kpg3R5LC4YYw=="
    }
  }
}
```

### Add a config dependency from the CLI (2025-04)

Use `pnpm add --config` to install a package as a config dependency.

```sh
pnpm add --config my-configs@1.0.0
```

### Auto-loaded pnpm plugins (2025-07)

pnpm 10.13 automatically loads `pnpmfile.cjs` from config dependencies named `@pnpm/plugin-*` or `pnpm-plugin-*`. It initializes config dependencies alphabetically by default. To specify a different order, list the plugin files explicitly under `pnpmfile` in `pnpm-workspace.yaml`.

### Load config plugins from any scope (2025-08)

pnpm 10.15 extends automatic pnpmfile loading to config dependencies named `@*/pnpm-plugin-*`, so packages such as `@example/pnpm-plugin-policy` are picked up automatically.

### Shared config dependencies (11.0.0)

Config dependencies are installed under `{storeDir}/links/` and symlinked into `node_modules/.pnpm-config/`, so projects using the same store can share them. pnpm automatically migrates existing inline version and integrity entries in `pnpm-workspace.yaml`.

### Install optional dependencies of config packages (11.1-11.3)

A config dependency can declare one level of `optionalDependencies`, each with an exact version. pnpm records all platform variants in the env lockfile and filters installs by `os`, `cpu`, and `libc`.

### Update config dependencies (2026-10-pnpm-release-notes-1)

In 12.12.0, `pnpm add --config my-config@latest` saves a range in `pnpm-workspace.yaml` using the regular `pnpm add` rules and resolves again if the lockfile holds an older version. `pnpm update` moves config dependencies within their ranges, `--latest` moves them to the latest version, and a package selector limits the update.

### Apply registry and release-age policy to config dependencies (2026-10-pnpm-release-notes-1)

In 11.28.5 and 12.10.0, locked config dependencies must come from an npm registry and are verified against it, preserving integrity explicitly declared as `version+integrity`. From 12.11.0, resolving a config dependency range selects the newest eligible version under `minimumReleaseAge`.

## Pnpmfile configuration and resolution hooks

### Update settings from `.pnpmfile.cjs` (2025-04)

In pnpm 10.8, the experimental `hooks.updateConfig` hook receives pnpm's configuration and returns the settings to use. This example keeps the existing settings and selects the hoisted linker.

```js
module.exports = {
  hooks: {
    updateConfig: (config) => ({
      ...config,
      nodeLinker: "hoisted",
    }),
  },
};
```

### Additional local pnpmfile hooks (2025-04)

In pnpm 10.10, pnpm loads `preResolution`, `importPackage`, and `fetchers` hooks from a local `.pnpmfile.cjs`.

### Multiple pnpmfiles (2025-07)

In pnpm 10.13, `pnpmfile` accepts a list of file paths in `pnpm-workspace.yaml`.

```yaml
pnpmfile:
  - ./.pnpmfile.cjs
  - ./config/extra.pnpmfile.cjs
```

### ESM pnpmfiles and fetchers (11.0.0)

A default `.pnpmfile.mjs` takes precedence over `.pnpmfile.cjs` when both exist. Move `hooks.fetchers` to the pnpmfile's top-level `fetchers` field.

### Delegate from a pnpmfile fetcher (11.10-11.17)

Return `{ delegate: resolution }` from a custom fetcher to replace the package's resolution and let pnpm's built-in fetcher handle it. This return form also works with pacquet.

### pnpmfile hook compatibility (2026-09)

`importPackage` is deprecated as of 11.23. The pnpm 12 Rust CLI ignores `filterLog` and warns when it is defined.

### Custom fetchers keep locked integrity (2026-09)

The Rust CLI provides native `localTarball` and `remoteTarball` callbacks to custom fetchers and validates returned file maps against the extracted files. Hooks can rewrite a resolution, but pnpm retains the existing archive integrity and rejects delegating a locked archive to a directory or Git source.

### Configuration hooks in more commands (2026-09)

`pnpm pack`, `pnpm publish`, and `pnpm stage publish` now load `updateConfig` before resolving catalog entries for packing. In 12.3, the hook also applies before `link`, `outdated`, and `import` resolve dependencies and supplies settings such as `extraEnv` and `extraBinPaths` to `run`, `exec`, `rebuild`, and script shortcuts.

### Resolved configuration in pnpmfile hooks (2026-09-pnpm-release-notes-1)

In 12.4.1, `updateConfig` receives resolved settings from defaults, `.npmrc`, and the CLI. The hook can rewrite `registriesByScope` to change registry routing, reads registry credentials through `configByUri`, and receives no property for an unset setting.

### JavaScript pnpmfile module type (2026-09-pnpm-release-notes-2)

In 12.6, a `.js` file selected by the `pnpmfile` setting is loaded as CommonJS or ESM according to the nearest `package.json`.

### Hook precedence for config plugins (2026-09-pnpm-release-notes-2)

In 11.28, pnpm runs the project's `.pnpmfile.mjs` or `.pnpmfile.cjs` after the pnpmfiles supplied by config dependency plugins.

### Refresh locked dependencies after a readPackage change (2026-09-pnpm-release-notes-2)

In 12.6, a regular install updates previously locked dependencies when a `readPackage` hook changes or is removed, including dropping dependencies the hook used to add. In 11.28 this also applies to a global hook.

### Ignore a pnpmfile during a frozen install (2026-09-pnpm-release-notes-3)

In 12.7.0, `pnpm install --frozen-lockfile --ignore-pnpmfile` accepts a lockfile that records a `pnpmfileChecksum`. A regular install with `--ignore-pnpmfile` preserves the checksum when the lockfile is up to date and omits it if it resolves dependencies again.

### pnpmfile hooks with a pnpr resolver (2026-09-pnpm-release-notes-3)

In 11.28.1, installs configured with `pnprServer` record the pnpmfile checksum, and a frozen install fails if the pnpmfile changed. A pnpmfile with `readPackage`, `afterAllResolved`, `preResolution`, or custom resolvers makes pnpm resolve locally and report the fallback.

### Command-line values override updateConfig (2026-09-pnpm-release-notes-3)

In 11.28.1, CLI settings such as `--registry` and `--store-dir` take precedence over values set by a pnpmfile's `updateConfig` hook.

### Registry lookups in updateConfig (2026-09-pnpm-release-notes-3)

The `updateConfig` hook uses `config.registriesByScope`, `config.registriesByPrefix`, and `config.registryOptionsByUrl`, which were renamed in 11.23.0. In 11.28.1 a missing scope-map `default` retains the configured registry, a missing `@jsr` uses the built-in JSR registry, and `registry` wins if the hook changes both `registry` and the map's `default`.

### Concurrent pnpmfile hook calls (2026-09-pnpm-release-notes-4)

In 12.8.2, when multiple packages request the same dependency concurrently, pnpm runs hooks such as `readPackage` just once for that dependency.

### Root pnpmfile hooks with separate lockfiles (2026-10-pnpm-release-notes-2)

In 11.28.7, with `sharedWorkspaceLockfile: false`, the workspace root's `preResolution` hooks and custom resolvers and fetchers run alongside each project's own hooks. The global pnpmfile runs once per project, and a project without its own pnpmfile records the root pnpmfile's checksum.

### Run preResolution hooks on repeat install (2026-10-pnpm-release-notes-3)

In 12.16.0, `preResolution` runs even when the lockfile is up to date. Its edits to lockfiles take effect, and a thrown error fails the install.

### Delegate to the directory fetcher (2026-10-pnpm-release-notes-3)

In 12.16.0, a custom pnpmfile fetcher can call `fetchers.directory` for a local package directory. The call fails with `ERR_PNPM_TARBALL_INTEGRITY` if the lockfile pins an archive integrity for that package.

### Delegate to Git and binary fetchers (2026-11-pnpm-release-notes-1)

In 12.18.0, custom pnpmfile fetchers can call `fetchers.gitHostedTarball`, `fetchers.git`, and `fetchers.binary`.

## Workspace discovery and project selection

### `--prefix` selects the workspace for discovery (10.34.0)

`pnpm --prefix=<dir>` now uses the specified directory to discover the workspace root, so it loads the target workspace's `pnpm-workspace.yaml` when invoked from outside that workspace.

```sh
pnpm --prefix=/path/to/workspace install
```

### Workspace globs and dot directories (github-releases)

In 12.2, wildcard patterns such as `packages/*` and `**` skip dot-prefixed directories. Include them by explicitly matching the dot, as in `packages/.cache` or `packages/.*`.

### Python project discovery and filters (2026-09-pnpm-release-notes-1)

Since 12.4.2, `!` exclusions in workspace `packages` also exclude Python and Cargo projects. In 12.5, pnpm discovers uv workspace members and lets `--filter` select Python projects by distribution name, directory, a colocated npm project, or workspace dependency relationships from `[tool.uv.sources]`, with filtered adds updating every selected Python project.

### Unknown task settings and version pins (2026-09-pnpm-release-notes-1)

In 12.5.1, an unknown task setting in `pnpm-workspace.yaml` warns when pnpm is running a different version from the project's pin. It remains an error in the pinned version.

### Isolate a nested project from its workspace (2026-09-pnpm-release-notes-1)

In 12.4.2, `pnpm install --ignore-workspace` and `pnpm update --ignore-workspace` work for nested projects excluded from the surrounding workspace. The flag also skips the surrounding workspace settings during the `packageManager` check.

### Workspace directory filter patterns (2026-09-pnpm-release-notes-1)

Directory filters in 12.4.1 support `?` and character classes such as `[ab]`. In 12.4.2, use `pnpm --filter './packages/{app,lib}'` for alternatives, which can nest or span directory separators.

### Run excluded projects as standalone projects (2026-09-pnpm-release-notes-2)

In 12.6, commands run in a project excluded from the surrounding workspace act on that project alone.

### Select changed workspace projects from a merge base (2026-09-pnpm-release-notes-2)

In 11.28, `pnpm --filter '[origin/main]' test` compares from the branch's merge base with `origin/main` and includes uncommitted changes. In a shallow clone without the merge base it compares directly with the named ref, and catalog version changes and Git-detected renames also affect project selection.

### Apply workspace filters in order (2026-09-pnpm-release-notes-2)

In 11.28, a later inclusion filter can re-include projects removed by an earlier exclusion filter. For example, `pnpm --filter '!@acme/*' --filter @acme/app test` includes `@acme/app`.

### Workspace edges through catalogs and aliases (2026-09-pnpm-release-notes-2)

In 11.28, a catalog entry pointing to a `workspace:` dependency creates a workspace edge for recursive script ordering and dependency filters such as `--filter 'app...'`. With `linkWorkspacePackages: true`, a matching `npm:` alias of a workspace project creates that edge too.

### Initialize a workspace from package.json (2026-09-pnpm-release-notes-3)

In 12.7.0, `pnpm install` creates a missing `pnpm-workspace.yaml` from the root manifest's `workspaces` field and links those projects on the same install, with `--ignore-workspace` skipping generation. An existing `pnpm-workspace.yaml` takes precedence and pnpm warns when the project lists differ.

### Workspace discovery excludes pnpm data directories (2026-09-pnpm-release-notes-3)

In 12.7.0, workspace discovery skips manifests inside pnpm's store, cache, state, and modules directories, including when those directories sit inside the workspace.

### Discover workspace projects through symlinks (2026-09-pnpm-release-notes-3)

In 12.7.0, `pnpm install` discovers and installs projects under symlinked workspace paths, including a `packages` directory that points outside the workspace.

### Combined workspace dependency filters (2026-09-pnpm-release-notes-4)

In 11.28.3, dependency expansion from a `...pkg...` selector stays within that selector's results. With `--filter ...a --filter ...b...`, dependencies of projects selected only as dependents of `a` stay outside that expansion.

### Fail on an empty workspace selection (2026-10-pnpm-release-notes-1)

In 12.10.0, set `failIfNoMatch: true` in `pnpm-workspace.yaml` to exit with code 1 when a workspace filter matches nothing. Pass `--no-fail-if-no-match` to turn it off for one command.

### Match a single character in package-name filters (2026-10-pnpm-release-notes-1)

In 11.28.4, `?` matches one character in a package-name selector, as in `pnpm --filter 'app-?' run build`.

### Combine production and regular filters (2026-11-pnpm-release-notes-2)

In 11.28.13 and 12.22.0, inclusions and exclusions across `--filter` and `--filter-prod` are evaluated together in command-line order.

## Catalogs and dependency save settings

### Use default catalog entries with pnpm add (2025-01)

`pnpm add` writes `catalog:` when the dependency and version requirement match the default workspace catalog. An add without a version uses the catalog version when an entry exists, and a request that does not match follows normal resolution.

### Update catalog dependencies (2025-05-06)

In pnpm 10.12.1, `pnpm update` can update `catalog:` dependencies and writes their new version specifiers to `pnpm-workspace.yaml`.

### Default catalog mode (2025-05-06)

Set `catalogMode` in `pnpm-workspace.yaml` to control how `pnpm add` uses the default catalog. `strict` rejects versions outside the catalog range, `prefer` falls back to a direct dependency when no compatible catalog version exists, and `manual` (the default) leaves additions to the catalog opt-in.

```yaml
catalogMode: prefer
```

### Save dependencies to catalogs from the CLI (2025-05-06)

Use `pnpm add --save-catalog` for the default catalog or `--save-catalog-name=<name>` for a named catalog. pnpm writes the version specifier to `pnpm-workspace.yaml` and the `catalog:` or `catalog:<name>` reference to `package.json`.

```sh
pnpm add zod --save-catalog
pnpm add react --save-catalog-name=frontend
```

### Prune unused catalog entries (2025-08; 2026-08)

**2025-08:**

Set `cleanupUnusedCatalogs` in `pnpm-workspace.yaml` to have `pnpm install` remove unused catalog entries.

```yaml
cleanupUnusedCatalogs: true
```

**2026-08:**

Set `catalogPrune` in `pnpm-workspace.yaml` to remove unused catalog entries. When both spellings are present, `catalogPrune` takes precedence over `cleanupUnusedCatalogs`.

```yaml
catalogPrune: true
```

### Explicit versions move catalog resolutions (2026-08)

In non-manual catalog modes, `pnpm add <pkg>@<version>` or `pnpm update <pkg>@<version>` moves the catalog resolution to the requested version when it satisfies the catalog range, including in `strict` mode. Other projects using the entry pick up the new resolution on their next install.

### Workspace references in catalogs (2026-09)

In 12.2, a workspace package can use `"@acme/ui": "catalog:"` in its manifest with this default catalog entry in `pnpm-workspace.yaml`. In 12.3, `catalogMode` and `--save-catalog` leave local paths, tarballs, and `workspace:<path>` specifiers in the declaring package's manifest.

```yaml
catalog:
  '@acme/ui': 'workspace:^'
```

### Save exact versions with an equals sign (release-blog)

By pnpm 11.19, set `savePrefix` in `pnpm-workspace.yaml` to `=` to save exact dependency specs such as `=1.2.3`.

```yaml
savePrefix: '='
```

### Catalog local dependencies (2026-09-pnpm-release-notes-2)

In 12.6, catalog entries accept `file:` and `link:`, and relative paths, including bare paths, are resolved from the directory containing `pnpm-workspace.yaml`. Dependents use the ordinary `catalog:` reference.

```yaml
catalog:
  local-widget: link:./tools/widget
  local-asset: file:./tarballs/local-asset.tgz
```

### Dist-tag updates to catalog dependencies (2026-09-pnpm-release-notes-3)

In 11.28.1, `pnpm update package@beta` updates the catalog entry for a dependency declared with `catalog:` and keeps that reference in `package.json`.

### Reuse catalog entries that match a dist-tag (2026-10-pnpm-release-notes-3)

In 12.17.0, `pnpm add foo@beta` uses an existing `beta` catalog entry and saves the dependency as `catalog:`. The entry stays `beta`, an update also made in 11.28.10. In 12.17.0, adding a new dist-tag to a catalog records the exact resolved version, including for a versionless add when `tag` names a tag other than `latest`.

### Reuse dependency ranges when adding packages (2026-11-pnpm-release-notes-1)

In 12.18.0, `pnpm add <pkg>` without a version prefers a catalog reference, then an applicable range from the workspace or a matching override, and finally the configured `tag`.

### Group overrides and default catalog entries (2026-11-pnpm-release-notes-2)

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

## Overrides, links, and injected workspace packages

### Link packages through root overrides (2025-01)

`pnpm link <path>` writes an override to the root `package.json` that applies to all projects in a workspace. Run `pnpm link` without arguments from a package's directory to link it globally.

### Resync injected workspace dependencies after scripts (2025-02)

Set `sync-injected-deps-after-scripts` in the workspace root's `.npmrc` to list the scripts after which `pnpm run` syncs files from injected workspace packages.

```ini
sync-injected-deps-after-scripts[]=compile
```

### Peer overrides that would produce invalid ranges (2025-02)

If an override would give a peer dependency an invalid range, pnpm keeps the original `peerDependencies` entry and applies the override through a production dependency.

### Workspace override updates (2025-04)

In pnpm 10.8, `pnpm link <path>` writes its workspace override to `pnpm-workspace.yaml`. `pnpm audit --fix` also updates overrides in that file.

### Use a bare workspace dependency specifier (2026-01-02)

In pnpm 10.29, a bare `workspace:` specifier is equivalent to `workspace:*`. Publishing replaces it with the local package's exact version.

```json
{
  "dependencies": {
    "foo": "workspace:"
  }
}
```

### Linking requires a filesystem path (11.0.0)

`pnpm link` now requires a relative or absolute path. Use `pnpm add -g .` to install the current directory globally in place of the old no-argument and `--global` forms of `pnpm link`.

### Convergence overrides (11.10-11.17)

An override key ending in `@` selects an exact replacement version only for dependencies whose declared ranges already accept it. A full resolution warns when all those ranges also admit a newer version.

```yaml
overrides:
  'form-data@': '4.0.6'
```

### Changes to workspace link targets (2026-09)

In 12.3.2, changing `publishConfig.linkDirectory` relinks the workspace packages on install. A frozen install reports an outdated lockfile until you regenerate it.

### Sync injected dependencies during watch scripts (2026-09-pnpm-release-notes-3)

In 11.28.1, scripts listed in `syncInjectedDepsAfterScripts` synchronize changes into injected dependencies while the scripts run, so a watcher can see changes before the script exits.

### Injected workspace dependencies can resolve to links (2026-09-pnpm-release-notes-4)

In 12.8.2, a fresh install with `injectWorkspacePackages: true` records a workspace dependency as `link:` if its injected copy differs only by an optional peer that peer-dependent deduplication merges.

### Refreshing injected copies after scripts (2026-10-pnpm-release-notes-2)

In 11.28.7, refreshes after lifecycle scripts or `syncInjectedDepsAfterScripts` honor `files` and ignore rules unless `deployAllFiles: true` is set. `syncInjectedDepsAfterScripts` also refreshes copies with separate workspace lockfiles or `publishConfig.directory` and preserves links to the package's own files.

### Scope overrides to dependency groups (2026-10-pnpm-release-notes-3)

In 12.17.0, suffix an override selector with `:prod`, `:optional`, or `:peer` to restrict it to that group. Use `*` in either a parent or target package name. Non-range peer overrides such as `npm:` or `file:` no longer create entries in `dependencies`, and removing an optional dependency with `"-"` also removes its duplicate production entry.

```yaml
overrides:
  'react:peer': '^19.0.0'
  '@acme/*>lodash': '^4.17.21'
```

### Resolve relative injected workspace dependencies (2026-10-pnpm-release-notes-3)

In 12.16.0, with `injectWorkspacePackages: true`, a relative specifier such as `workspace:../lib` resolves from the declaring package's directory, and catalog references inside the injected package work.

### Refresh workspace binaries without changing the lockfile (2026-10-pnpm-release-notes-3)

In 12.16.0, install relinks workspace dependency bins after changes to `bin` and removes shims for renamed or deleted entries, even with an unchanged frozen lockfile. With filtered installs, each project's shims are refreshed when that project is selected. Renames also propagate with separate workspace lockfiles in 12.16.1.

### Link local packages from a workspace member (2026-11-pnpm-release-notes-1)

In 11.28.11, `pnpm link <dir>` writes the `link:` dependency to the current project's manifest and records the override in the root `pnpm-workspace.yaml`, including one override per package when given several paths. In 12.18.0, a relative `<dir>` is resolved from the invocation directory.

### Resolve overrides for catalogs and workspace paths (2026-11-pnpm-release-notes-1)

In 12.20.0 and 11.28.12, a selector such as `ms@^2.0.0` under `overrides` matches `catalog:` dependencies when the catalog range matches, and a root override to `workspace:./packages/foo` also applies to registry packages' dependencies. In 12.18.0 and 11.28.11, relative local paths in root `overrides` resolve from the workspace root even with per-project lockfiles.

### Prefer narrower override ranges (2026-11-pnpm-release-notes-2)

In 11.28.13 and 12.22.0, when multiple `overrides` selectors match, the narrower version range wins regardless of their declaration order.

## Patch selection and application

### Select patches by version range (2025-03)

In `patchedDependencies`, exact versions take precedence over matching ranges, and ranges take precedence over package-name-only entries. Keep ranges for the same package disjoint. An exact-version entry can override a version within a range.

```yaml
patchedDependencies:
  foo: patches/foo.patch
  foo@^2.0.0: patches/foo-2.patch
  foo@2.1.0: patches/foo-2.1.0.patch
```

### Unused patches and patch failure policy (2025-03; 11.0.0)

**2025-03:**

Use `pnpm.allowUnusedPatches` in place of `pnpm.allowNonAppliedPatches`. The old name still works and emits a deprecation warning.

**2025-03:**

With `pnpm.ignorePatchFailures` omitted, pnpm errors when an exact-version or range patch fails and ignores failures for package-name-only patches. A `foo@*` entry matches the same versions as `foo` and uses the range failure policy. Set `ignorePatchFailures` to `false` to make every patch failure an error or `true` to make every failure a warning.

**11.0.0:**

In pnpm 11, replace `allowNonAppliedPatches` with `allowUnusedPatches`; `ignorePatchFailures` was removed and patch application failures now stop the install.

### Patch paths must stay inside the package (10.34.0)

pnpm rejects patch files whose `diff --git` headers refer to paths outside the patched package directory.

### Import Yarn patches (2026-09-pnpm-release-notes-2)

In 11.28, `pnpm import` converts Yarn `patch:` dependencies to the patched package version and adds the patch file to `patchedDependencies` in `pnpm-workspace.yaml`. A missing patch file produces a warning and the dependency is imported without the patch.

### Validate patch hashes in the lockfile (2026-09-pnpm-release-notes-3)

In 11.28.1, a regular install repairs dependency paths whose patch hashes disagree with `patchedDependencies`, including missing hashes. A frozen install reports `ERR_PNPM_INCONSISTENT_PATCH_HASH` for a mismatch and `ERR_PNPM_UNCHECKABLE_PATCH_HASH` if a malformed hash or missing package version or patch entry prevents the check.

### Workspace patch paths with separate lockfiles (2026-10-pnpm-release-notes-2)

In 11.28.7, with `sharedWorkspaceLockfile: false`, `pnpm patch`, `pnpm patch-commit`, and `pnpm patch-remove` resolve patch files and `patchedDependencies` at the workspace root. Install checks patch usage across the workspace before reporting unused patches.

### Patch binary dependency files (2026-11-pnpm-release-notes-2)

In 12.25.0, `pnpm patch-commit` captures binary file edits and patches under `patchedDependencies` restore those edits byte for byte.
