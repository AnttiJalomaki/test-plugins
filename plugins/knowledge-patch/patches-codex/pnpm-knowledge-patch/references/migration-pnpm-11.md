# Migrating from pnpm 10 to pnpm 11

Guidance is grouped by task. Release-specific behavior is identified in the prose and source-batch attributions.

## Migration codemod and runtime declarations

*Source batch: `migration-10-to-11`.*

Run the codemod from your project directory to migrate pnpm settings and update `packageManager` to the target pnpm 11 version. The codemod carries existing CVE IDs into `auditConfig.ignoreGhsas` for manual conversion.

```sh
pnpx codemod run pnpm-v10-to-v11
```

*Source batch: `migration`.*

Use the `pnpm-v10-to-v11` codemod when upgrading directly from pnpm 10 to pnpm 12. pnpm 12 retains the configuration changes introduced in pnpm 11.

*Source batch: `migration`.*

The codemod moves `useNodeVersion` to `devEngines.runtime` in the root `package.json`. If a workspace member used `executionEnv.nodeVersion`, declare `devEngines.runtime` in that member's `package.json` manually.

## Runtime requirements and standalone compatibility

*Source batch: `11.0.0`.*

pnpm itself is now distributed as pure ESM and requires Node.js 22 or later. The Linux standalone executable requires glibc 2.27 or later.

*Source batch: `2025-08`.*

The standalone pnpm executable runs on Linux with glibc 2.26 again.

## Configuration files and environment variables

*Source batch: `11.0.0`.*

Move pnpm settings from the `package.json` `pnpm` field and `.npmrc` to `pnpm-workspace.yaml` or the global `~/.config/pnpm/config.yaml`. Keep registry and authentication settings in `.npmrc`, pnpm's global `rc`, or `~/.config/pnpm/auth.ini`. pnpm still reads legacy network settings such as proxies and `strictSsl` from `.npmrc` during migration and drops support for npm's global `$PREFIX/etc/npmrc`.

*Source batch: `11.0.0`.*

Set overrides with `pnpm_config_*` variables, such as `pnpm_config_registry`, in place of `npm_config_*`. Lifecycle scripts no longer receive `npm_config_*` variables derived from pnpm configuration.

## Package manager mismatch policy

*Source batch: `11.0.0`.*

Use `pmOnFail: download` (the default) or `pmOnFail: ignore` to replace `managePackageManagerVersions: true` or `false`, respectively. Use `pmOnFail: warn` in place of `packageManagerStrict: false` or `COREPACK_ENABLE_STRICT=0`, and `pmOnFail: error` in place of `packageManagerStrictVersion: true`.

## Removed build and patch settings

*Source batch: `11.0.0`.*

Migrate `onlyBuiltDependencies`, `onlyBuiltDependenciesFile`, `neverBuiltDependencies`, `ignoredBuiltDependencies`, and `ignoreDepScripts` to `allowBuilds` in `pnpm-workspace.yaml`.

*Source batch: `11.0.0`.*

Replace `allowNonAppliedPatches` with `allowUnusedPatches`. The `ignorePatchFailures` setting was removed and patch application failures now stop the install.

## Install and build defaults

*Source batch: `11.0.0`.*

`minimumReleaseAge` now defaults to 1440 minutes and `minimumReleaseAgeStrict` defaults to `false`. `blockExoticSubdeps`, `strictDepBuilds`, and `optimisticRepeatInstall` now default to `true`, and `verifyDepsBeforeRun` defaults to `install`.

## Removed commands and native registry commands

*Source batch: `11.0.0`.*

pnpm implements `publish`, `view`, `login`, `logout`, `deprecate`, `unpublish`, `dist-tag`, `version`, `search`, `star`, `unstar`, `stars`, `whoami`, `ping`, `docs`, and `home` directly. The former npm CLI passthroughs `access`, `bugs`, `edit`, `issues`, `owner`, `prefix`, `profile`, `pkg`, `repo`, `set-script`, `team`, `token`, and `xmas` now error.

*Source batch: `11.0.0`.*

`pnpm server` is no longer available.

## Global binaries and path-based linking

*Source batch: `11.0.0`.*

Run `pnpm setup` after upgrading to put the new `bin` directory on your shell's `PATH`.

*Source batch: `11.0.0`.*

`pnpm link` now requires a relative or absolute path. Use `pnpm add -g .` to install the current directory globally in place of the old no-argument and `--global` forms of `pnpm link`.

## Runtime installation and download mirror migration

*Source batch: `11.0.0`.*

`pnpm runtime set node` supersedes `pnpm env use`, and Node.js runtimes installed by pnpm omit the bundled `npm`, `npx`, and `corepack`. Replace `useNodeVersion` and `executionEnv.nodeVersion` with a runtime declaration in `devEngines.runtime` or `engines.runtime`.

*Source batch: `11.0.0`.*

Replace `node-mirror:<channel>` in `.npmrc` with `nodeDownloadMirrors` in `pnpm-workspace.yaml`.

```yaml
nodeDownloadMirrors:
  release: https://my-mirror.example.com/download/release/
```

## ESM pnpmfiles and fetcher migration

*Source batch: `11.0.0`.*

A default `.pnpmfile.mjs` takes precedence over `.pnpmfile.cjs` when both exist. Move `hooks.fetchers` to the pnpmfile's top-level `fetchers` field.

## Update and audit configuration renames

*Source batch: `11.10-11.17`.*

In `pnpm-workspace.yaml`, migrate `updateConfig.ignoreDependencies` to `update.ignoreDeps`, `auditLevel` to `audit.level`, and `auditConfig.ignoreGhsas` to `audit.ignore`. The new keys take precedence when both forms are set, and the old keys work until the next major version.

```yaml
update:
  ignoreDeps: ['@babel/*']
audit:
  level: high
  ignore: [GHSA-xxxx-yyyy-zzzz]
```

## Older lockfile conversion

*Source batch: `2025-01`.*

Use pnpm 9 to convert a v6 lockfile to v9 before upgrading to pnpm 10, which removed this conversion.

*Source batch: `2026-03`.*

When `pnpm-lock.yaml` contains two YAML documents, pnpm 10.33 reads the second and skips the first. pnpm 11 uses the first document for pnpm version integrity hashes and config dependency resolutions.
