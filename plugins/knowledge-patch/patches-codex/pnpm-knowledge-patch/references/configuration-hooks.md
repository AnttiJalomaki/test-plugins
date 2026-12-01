# Configuration, Patches, and Hooks

Guidance is grouped by task. Release-specific behavior is identified in the prose and source-batch attributions.

## Workspace YAML settings and per-package configuration

*Source batch: `2025-02`.*

Settings under `pnpm` in `package.json` can go at the top level of `pnpm-workspace.yaml`. The workspace file can omit `packages`, so it can hold settings for a single project.

```yaml
onlyBuiltDependencies:
  - esbuild
  - fuse-native
```

*Source batch: `2025-03`.*

In pnpm 10.6, all settings accepted by `.npmrc` can also go in `pnpm-workspace.yaml` as top-level camelCase keys. Use YAML lists for settings with multiple values.

```yaml
optimisticRepeatInstall: true
publicHoistPattern:
  - "*types*"
  - "!@types/react"
```

*Source batch: `11.0.0`.*

Replace workspace members' individual `.npmrc` settings with `packageConfigs`, keyed by package name in `pnpm-workspace.yaml`.

```yaml
packages:
  - packages/project-1
packageConfigs:
  project-1:
    saveExact: true
```

*Source batch: `2026-09-pnpm-release-notes-1`.*

In 12.4, `packageConfigs` applies per-project `overrides`, `hoist`, `modulesDir`, `saveExact`, and `savePrefix` when `sharedWorkspaceLockfile` is `false`. With a shared lockfile, pnpm reports entries it ignored.

*Source batch: `2026-03`.*

In pnpm 10.31, updates to `pnpm-workspace.yaml` preserve comments, string formatting, and whitespace.

## Inspecting and editing effective configuration

*Source batch: `2025-03`.*

In pnpm 10.7, `pnpm config get` and `pnpm config list` include settings from `pnpm-workspace.yaml`. `pnpm config set --location=project` writes to `pnpm-workspace.yaml` if the directory has no `.npmrc`.

*Source batch: `2025-08`.*

`pnpm config get` accepts property paths with an optional leading dot and supports bracket notation for keys that contain special characters. `pnpm config set` accepts dot-leading or bracketed keys. `get` formats objects as INI by default. With `--json`, `get` serializes the selected value as JSON and `set` parses its input as JSON.

```sh
pnpm config get 'packageExtensions["@babel/parser"].peerDependencies["@babel/types"]'
pnpm config get --json .catalog
pnpm config set --location=project --json .catalog '{"react":"^19.0.0"}'
```

*Source batch: `2025-11`.*

In pnpm 10.21, run `pnpm config get globalconfig` to print the path to the global config file.

*Source batch: `release-blog`.*

In pnpm 11.23, `pnpm config get <key>` reports the effective value pnpm uses for the setting.

*Source batch: `2026-09-pnpm-release-notes-3`.*

In 11.28.1, `pnpm config set --location=project` and `pnpm config delete --location=project` apply workspace YAML settings to the workspace root's `pnpm-workspace.yaml`. Settings stored in `.npmrc` are written in the current directory.

*Source batch: `2026-10-pnpm-release-notes-1`.*

In 11.28.5 and 12.10.0, `pnpm config get` and `pnpm config list` with `--global` or `--location=global` show only global configuration, even from a directory with project configuration.

*Source batch: `2026-09`.*

In 12.3, `pnpm config` accepts `--global`, `--location`, and `--json` before the subcommand. Global config operations skip project package-manager switching, so they can configure registry credentials before the project-pinned pnpm is downloaded.

*Source batch: `2026-11-pnpm-release-notes-2`.*

In 12.25.0, `pnpm config set` accepts dotted keys, so you can change one field and preserve the other keys in its mapping.

```sh
pnpm config set -g globalPackagesConfig.virtualStoreType project
```

## Machine-level settings and unknown workspace keys

*Source batch: `2026-08`.*

pnpm warns and ignores machine-level settings in `pnpm-workspace.yaml`, including `configDir`, `pnpmHomeDir`, `stateDir`, `userconfig`, `npmrcAuthFile`, `bin`, `dir`, `globalBinDir`, `globalDir`, and `workspaceDir`. Project-scoped `pnpm config set` rejects such keys with `ERR_PNPM_CONFIG_SET_NOT_A_PROJECT_SETTING`, and `pnpm config delete` can clear existing entries.

*Source batch: `2026-08`.*

Use dedicated flags such as `--dir` and `--global-dir` to select directories for a command. The project config merge stops honoring `--config.config-dir`, `--config.pnpm-home-dir`, `--config.workspace-dir`, `--config.global-pkg-dir`, and `--config.root-project-manifest-dir`.

*Source batch: `2026-09`.*

In pnpm 12, an unknown `pnpm-workspace.yaml` key raises `ERR_PNPM_UNRECOGNIZED_WORKSPACE_SETTINGS` when the running pnpm satisfies the project's version pin. Other projects get a warning, and `pnpm config` subcommands can still inspect or repair the settings.

*Source batch: `2026-11-pnpm-release-notes-2`.*

In 12.22.0, `pnpm config set --global --json tools` validates and saves the tool mapping, and global config commands accept `pm-on-fail` and `runtime-on-fail`. Global `blockExoticSubdeps` and `excludeLinksFromLockfile` now apply to installs, while workspace-only settings in global config are skipped with a warning.

## Environment expansion and literal settings

*Source batch: `2025-03`.*

In pnpm 10.7, `pnpm-workspace.yaml` can expand environment variables in both setting names and values.

*Source batch: `2026-09-pnpm-release-notes-2`.*

In 11.28, `${VAR?}` in `.npmrc` expands to the environment value or silently to an empty string when the variable is unset.

*Source batch: `2026-09-pnpm-release-notes-3`.*

In 12.7.0, `${VAR?}` in `pnpm-workspace.yaml` expands to the value of `VAR` or silently to an empty string when it is unset.

*Source batch: `2026-09-pnpm-release-notes-3`.*

In 12.7.0, set `userAgent` in `pnpm-workspace.yaml` to a literal value. pnpm ignores a workspace `userAgent` containing an environment-variable placeholder.

*Source batch: `11.10-11.17`.*

pnpm leaves `${...}` placeholders literal in project `pnpm-workspace.yaml` settings `httpProxy`, `httpsProxy`, `noProxy`, `proxy`, and `noproxy`.

*Source batch: `2026-11-pnpm-release-notes-1`.*

In 12.19.0 and 11.28.12, a registry URL containing `${VAR}` in `pnpm-workspace.yaml` or the project `.npmrc` fails the command. In workspace YAML, placeholders in proxy, `pnprServer`, or `userAgent` settings are skipped with a warning.

*Source batch: `2026-11-pnpm-release-notes-1`.*

In 12.18.0, `PNPM_CONFIG_*` variables can set `linkWorkspacePackages`, `injectWorkspacePackages`, `extendNodePath`, `frozenStore`, and `optimisticRepeatInstall`, for example `PNPM_CONFIG_LINK_WORKSPACE_PACKAGES=true`. `--config.extend-node-path` also applies, and a repeat install updates generated shims after the setting changes.

*Source batch: `2026-09-pnpm-release-notes-3`.*

In 11.28.1, use `PNPM_CONFIG_WORKSPACE_DIR` to select the workspace directory, with `NPM_CONFIG_WORKSPACE_DIR` as a fallback.

## Patch selection, failures, and binary edits

*Source batch: `2025-03`.*

In `patchedDependencies`, exact versions take precedence over matching ranges, and ranges take precedence over package-name-only entries. Keep ranges for the same package disjoint. An exact-version entry can override a version within a range.

```yaml
patchedDependencies:
  foo: patches/foo.patch
  foo@^2.0.0: patches/foo-2.patch
  foo@2.1.0: patches/foo-2.1.0.patch
```

*Source batch: `2025-03`.*

Use `pnpm.allowUnusedPatches` in place of `pnpm.allowNonAppliedPatches`. The old name still works and emits a deprecation warning.

*Source batch: `2025-03`.*

With `pnpm.ignorePatchFailures` omitted, pnpm errors when an exact-version or range patch fails and ignores failures for package-name-only patches. A `foo@*` entry matches the same versions as `foo` and uses the range failure policy. Set `ignorePatchFailures` to `false` to make every patch failure an error or `true` to make every failure a warning.

*Source batch: `10.34.0`.*

pnpm rejects patch files whose `diff --git` headers refer to paths outside the patched package directory.

*Source batch: `2026-09-pnpm-release-notes-3`.*

In 11.28.1, a regular install repairs dependency paths whose patch hashes disagree with `patchedDependencies`, including missing hashes. A frozen install reports `ERR_PNPM_INCONSISTENT_PATCH_HASH` for a mismatch and `ERR_PNPM_UNCHECKABLE_PATCH_HASH` if a malformed hash or missing package version or patch entry prevents the check.

*Source batch: `2026-10-pnpm-release-notes-2`.*

In 11.28.7, with `sharedWorkspaceLockfile: false`, `pnpm patch`, `pnpm patch-commit`, and `pnpm patch-remove` resolve patch files and `patchedDependencies` at the workspace root. Install checks patch usage across the workspace before reporting unused patches.

*Source batch: `2026-11-pnpm-release-notes-2`.*

In 12.25.0, `pnpm patch-commit` captures binary file edits and patches under `patchedDependencies` restore those edits byte for byte.

## Overrides, peer groups, and range precedence

*Source batch: `2025-02`.*

If an override would give a peer dependency an invalid range, pnpm keeps the original `peerDependencies` entry and applies the override through a production dependency.

*Source batch: `11.10-11.17`.*

An override key ending in `@` selects an exact replacement version only for dependencies whose declared ranges already accept it. A full resolution warns when all those ranges also admit a newer version.

```yaml
overrides:
  'form-data@': '4.0.6'
```

*Source batch: `2026-10-pnpm-release-notes-3`.*

In 12.17.0, suffix an override selector with `:prod`, `:optional`, or `:peer` to restrict it to that group. Use `*` in either a parent or target package name. Non-range peer overrides such as `npm:` or `file:` no longer create entries in `dependencies`, and removing an optional dependency with `"-"` also removes its duplicate production entry.

```yaml
overrides:
  'react:peer': '^19.0.0'
  '@acme/*>lodash': '^4.17.21'
```

*Source batch: `2026-11-pnpm-release-notes-1`.*

In 12.20.0 and 11.28.12, a selector such as `ms@^2.0.0` under `overrides` matches `catalog:` dependencies when the catalog range matches, and a root override to `workspace:./packages/foo` also applies to registry packages' dependencies. In 12.18.0 and 11.28.11, relative local paths in root `overrides` resolve from the workspace root even with per-project lockfiles.

*Source batch: `2026-11-pnpm-release-notes-2`.*

In 11.28.13 and 12.22.0, when multiple `overrides` selectors match, the narrower version range wins regardless of their declaration order.

## Config dependency installation and shared storage

*Source batch: `2025-01`.*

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

*Source batch: `2025-04`.*

Use `pnpm add --config` to install a package as a config dependency.

```sh
pnpm add --config my-configs@1.0.0
```

*Source batch: `11.0.0`.*

Config dependencies are installed under `{storeDir}/links/` and symlinked into `node_modules/.pnpm-config/`, so projects using the same store can share them. pnpm automatically migrates existing inline version and integrity entries in `pnpm-workspace.yaml`.

*Source batch: `11.1-11.3`.*

A config dependency can declare one level of `optionalDependencies`, each with an exact version. pnpm records all platform variants in the env lockfile and filters installs by `os`, `cpu`, and `libc`.

*Source batch: `2026-10-pnpm-release-notes-1`.*

In 12.12.0, `pnpm add --config my-config@latest` saves a range in `pnpm-workspace.yaml` using the regular `pnpm add` rules and resolves again if the lockfile holds an older version. `pnpm update` moves config dependencies within their ranges, `--latest` moves them to the latest version, and a package selector limits the update.

*Source batch: `2026-10-pnpm-release-notes-1`.*

In 11.28.5 and 12.10.0, locked config dependencies must come from an npm registry and are verified against it, preserving integrity explicitly declared as `version+integrity`. From 12.11.0, resolving a config dependency range selects the newest eligible version under `minimumReleaseAge`.

## Plugin discovery, order, and pnpmfile modules

*Source batch: `2025-07`.*

In pnpm 10.13, `pnpmfile` accepts a list of file paths in `pnpm-workspace.yaml`.

```yaml
pnpmfile:
  - ./.pnpmfile.cjs
  - ./config/extra.pnpmfile.cjs
```

*Source batch: `2025-07`.*

pnpm 10.13 automatically loads `pnpmfile.cjs` from config dependencies named `@pnpm/plugin-*` or `pnpm-plugin-*`. It initializes config dependencies alphabetically by default. To specify a different order, list the plugin files explicitly under `pnpmfile` in `pnpm-workspace.yaml`.

*Source batch: `2025-08`.*

pnpm 10.15 extends automatic pnpmfile loading to config dependencies named `@*/pnpm-plugin-*`, so packages such as `@example/pnpm-plugin-policy` are picked up automatically.

*Source batch: `2026-09-pnpm-release-notes-2`.*

In 11.28, pnpm runs the project's `.pnpmfile.mjs` or `.pnpmfile.cjs` after the pnpmfiles supplied by config dependency plugins.

*Source batch: `2026-09-pnpm-release-notes-2`.*

In 12.6, a `.js` file selected by the `pnpmfile` setting is loaded as CommonJS or ESM according to the nearest `package.json`.

## Configuration hooks and precedence

*Source batch: `2025-04`.*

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

*Source batch: `2026-09-pnpm-release-notes-1`.*

In 12.4.1, `updateConfig` receives resolved settings from defaults, `.npmrc`, and the CLI. The hook can rewrite `registriesByScope` to change registry routing, reads registry credentials through `configByUri`, and receives no property for an unset setting.

*Source batch: `2026-09-pnpm-release-notes-3`.*

In 11.28.1, CLI settings such as `--registry` and `--store-dir` take precedence over values set by a pnpmfile's `updateConfig` hook.

*Source batch: `2026-09-pnpm-release-notes-3`.*

The `updateConfig` hook uses `config.registriesByScope`, `config.registriesByPrefix`, and `config.registryOptionsByUrl`, which were renamed in 11.23.0. In 11.28.1 a missing scope-map `default` retains the configured registry, a missing `@jsr` uses the built-in JSR registry, and `registry` wins if the hook changes both `registry` and the map's `default`.

*Source batch: `2026-09`.*

`pnpm pack`, `pnpm publish`, and `pnpm stage publish` now load `updateConfig` before resolving catalog entries for packing. In 12.3, the hook also applies before `link`, `outdated`, and `import` resolve dependencies and supplies settings such as `extraEnv` and `extraBinPaths` to `run`, `exec`, `rebuild`, and script shortcuts.

## Manifest hooks, repeated resolution, and concurrency

*Source batch: `2025-04`.*

In pnpm 10.10, pnpm loads `preResolution`, `importPackage`, and `fetchers` hooks from a local `.pnpmfile.cjs`.

*Source batch: `2026-01-02`.*

In pnpm 10.28, define `hooks.beforePacking` in `.pnpmfile.cjs` to transform the package manifest just before `pnpm pack` or `pnpm publish` creates the tarball. The returned manifest goes into the tarball.

```js
module.exports = {
  hooks: {
    beforePacking(pkg) {
      delete pkg.devDependencies
      return pkg
    },
  },
}
```

*Source batch: `2026-09`.*

`importPackage` is deprecated as of 11.23. The pnpm 12 Rust CLI ignores `filterLog` and warns when it is defined.

*Source batch: `2026-09-pnpm-release-notes-2`.*

In 12.6, a regular install updates previously locked dependencies when a `readPackage` hook changes or is removed, including dropping dependencies the hook used to add. In 11.28 this also applies to a global hook.

*Source batch: `2026-09-pnpm-release-notes-4`.*

In 12.8.2, when multiple packages request the same dependency concurrently, pnpm runs hooks such as `readPackage` just once for that dependency.

*Source batch: `2026-10-pnpm-release-notes-3`.*

In 12.16.0, `preResolution` runs even when the lockfile is up to date. Its edits to lockfiles take effect, and a thrown error fails the install.

*Source batch: `2026-10-pnpm-release-notes-2`.*

In 11.28.7, with `sharedWorkspaceLockfile: false`, the workspace root's `preResolution` hooks and custom resolvers and fetchers run alongside each project's own hooks. The global pnpmfile runs once per project, and a project without its own pnpmfile records the root pnpmfile's checksum.

*Source batch: `2026-09-pnpm-release-notes-3`.*

In 12.7.0, `pnpm install --frozen-lockfile --ignore-pnpmfile` accepts a lockfile that records a `pnpmfileChecksum`. A regular install with `--ignore-pnpmfile` preserves the checksum when the lockfile is up to date and omits it if it resolves dependencies again.

## Custom fetchers and locked integrity

*Source batch: `11.10-11.17`.*

Return `{ delegate: resolution }` from a custom fetcher to replace the package's resolution and let pnpm's built-in fetcher handle it. This return form also works with pacquet.

*Source batch: `2026-09`.*

The Rust CLI provides native `localTarball` and `remoteTarball` callbacks to custom fetchers and validates returned file maps against the extracted files. Hooks can rewrite a resolution, but pnpm retains the existing archive integrity and rejects delegating a locked archive to a directory or Git source.

*Source batch: `2026-10-pnpm-release-notes-3`.*

In 12.16.0, a custom pnpmfile fetcher can call `fetchers.directory` for a local package directory. The call fails with `ERR_PNPM_TARBALL_INTEGRITY` if the lockfile pins an archive integrity for that package.

*Source batch: `2026-11-pnpm-release-notes-1`.*

In 12.18.0, custom pnpmfile fetchers can call `fetchers.gitHostedTarball`, `fetchers.git`, and `fetchers.binary`.

## Hooks with remote resolution

*Source batch: `2026-09-pnpm-release-notes-3`.*

In 11.28.1, installs configured with `pnprServer` record the pnpmfile checksum, and a frozen install fails if the pnpmfile changed. A pnpmfile with `readPackage`, `afterAllResolved`, `preResolution`, or custom resolvers makes pnpm resolve locally and report the fallback.
