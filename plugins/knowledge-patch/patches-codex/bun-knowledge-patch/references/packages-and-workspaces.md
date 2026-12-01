# Packages and workspaces

Read version-attributed behavior in its stated release context.

## Topics

- [Lockfiles and migrations](#lockfiles-and-migrations)
- [Linkers, stores, and dependency resolution](#linkers-stores-and-dependency-resolution)
- [Workspaces, catalogs, and overrides](#workspaces-catalogs-and-overrides)
- [Registry configuration and authentication](#registry-configuration-and-authentication)
- [Install policies and lifecycle scripts](#install-policies-and-lifecycle-scripts)
- [Updates, audits, and dependency inspection](#updates-audits-and-dependency-inspection)
- [Package scripts and execution](#package-scripts-and-execution)
- [Packing and publishing](#packing-and-publishing)
- [Package manager configuration and commands](#package-manager-configuration-and-commands)

## Lockfiles and migrations

### Frozen lockfiles, overrides, and catalogs

**1.4-update-2 — Frozen lockfiles with overrides and catalogs.**

`bun install --frozen-lockfile --lockfile-only` checks the existing lockfile without writing it. A frozen install fails if a changed override or catalog entry requires a lockfile update.

**1.4-4 — Scoped registries in frozen installs.**

`bun install --frozen-lockfile` uses the scope-specific registry from `bunfig.toml` when the lockfile entry has an empty registry URL.

**1.2.8 — Frozen installs with overrides.**

`bun install --frozen-lockfile` compares overrides independently of their order in `package.json`. The text lockfile `bun.lock` also records overrides that match no dependencies.

### Lockfile configuration and linker defaults

**1.3.2 — Lockfile version and default linker.**

`bun install` writes `configVersion` to `bun.lock` or `bun.lockb`. New projects and pnpm migrations get version `1`, which defaults to isolated installs for workspaces and hoisted installs elsewhere. Existing unversioned Bun lockfiles and migrations from npm or Yarn get version `0`, which defaults to hoisted installs even in workspaces.

To keep an existing workspace on the isolated linker, use `bun install --linker=isolated` or set the linker in `bunfig.toml`.

```toml
[install]
linker = "isolated"
```

**1.3-guide — Default workspace linker.**

Workspace installs default to the isolated linker. Select the hoisted linker for a single install with `bun install --linker=hoisted`, or set it in `bunfig.toml`.

```toml
[install]
linker = "hoisted"
```

**1.2.19 — Isolated dependency installs.**

Use `bun install --linker=isolated` to install dependencies into an isolated, symlinked `node_modules` layout in a workspace.

### Lockfile migration from npm, pnpm, and Yarn

**2026-10-bun-release-notes-2 — npm shrinkwrap migration.**

Bun can migrate `npm-shrinkwrap.json` to its lockfile. If a candidate lockfile cannot be migrated and another candidate exists, Bun warns and tries the next one.

**2026-10-bun-release-notes-2 — Yarn Berry lockfile migration.**

`bun install` converts Yarn 2+ `yarn.lock` to `bun.lock`, preserving pins, workspaces, aliases, resolutions, and Git, tarball, and file dependencies, translating `patch:` entries to `patchedDependencies` and copying catalogs from `.yarnrc.yml` to `package.json`. If it cannot preserve all pins, it reports why and resolves from `package.json`.

**1.4-3 — Import npm and pnpm lockfiles.**

`bun install` can migrate npm `package-lock.json` versions 1 through 4, including bundled and nested dependencies, optional peers, and overrides. The pnpm v9 importer now handles patched dependencies, snapshot aliases, Git `path:` entries, multi-document lockfiles, `runtime:` entries, and named registries.

**1.2.23 — Import pnpm lockfiles and workspaces.**

Run `bun install` in a pnpm project to migrate `pnpm-lock.yaml` to `bun.lock` with the resolved dependency versions preserved. Bun reads `pnpm-workspace.yaml` to populate `package.json`'s `workspaces` field and supports `catalog:` dependencies during migration.

**1.2.20 — Yarn v1 lockfile migration.**

`bun install` automatically converts a Yarn v1 `yarn.lock` to `bun.lock` while preserving resolved dependency versions.

### Registry downloads for lockfile-only installs (1.2.21)

`bun install --lockfile-only` now needs only manifests for npm registry dependencies. It still downloads archives for dependencies specified by direct tarball URLs or Git repositories.

### Text lockfiles and format versions

**release-index — Import the text lockfile.**

Import `bun.lock` directly to access its parsed contents from a Bun script.

```js
import lockfile from "./bun.lock";
console.log(lockfile);
```

**1.4-2 — Lockfile versions 2 and 3.**

New `bun.lock` files default to `lockfileVersion: 2`, which requires integrity hashes for npm dependencies resolved to tarballs outside the configured registry and validates Git entries more strictly. Versions 0 and 1 still load and `bun install` can migrate them. Nested or version-scoped overrides produce version 3, which requires a reader that supports that format.

**1.2-guide — Text lockfile migration.**

New projects get the JSONC lockfile `bun.lock` by default. Existing projects continue to use `bun.lockb` until you opt in to migration with `bun install --save-text-lockfile`.

## Linkers, stores, and dependency resolution

### Dependency group precedence (1.2.19)

If a package appears in multiple dependency groups, Bun chooses the first group in this order. The priority runs from `devDependencies` to `optionalDependencies` to `dependencies` to `peerDependencies`.

### Directory links in dependencies (2026-10-bun-release-notes-2)

A dependency value such as `"my-library": "link:../my-library"` symlinks the directory into `node_modules` without a separate `bun link` step. The path is relative to the declaring `package.json`.

### Hoisting and undeclared dependencies

**2026-10-bun-release-notes-2 — Package extensions for undeclared dependencies.**

Add `packageExtensions` to the root `package.json` to supply a dependency a third-party package forgot to declare. This lets that package resolve the dependency under the isolated linker.

**1.4-3 — Disable hidden hoisting.**

Set `install.hoist = false` in `bunfig.toml` or `hoist=false` in `.npmrc` to disable the isolated linker's hidden `node_modules/.bun/node_modules` fallback. Dependencies that relied on that fallback for an undeclared package can fail with `MODULE_NOT_FOUND`.

**1.3.1 — Selective hoisting with the isolated linker.**

`publicHoistPattern` exposes matching transitive dependencies in the root `node_modules` and accepts a string or an array of patterns. `hoistPattern` controls hoisting into `node_modules/.bun/node_modules`.

```toml
# bunfig.toml
[install]
publicHoistPattern = ["@types/*", "*eslint*"]
hoistPattern = ["@types/*", "*eslint*"]
```

The public patterns can also be set in `.npmrc`.

```ini
public-hoist-pattern[]=@types/*
public-hoist-pattern[]=*eslint*
```

### Hosted Git dependencies (1.3.2)

`bun install` resolves and records different protocol specifiers such as `git+ssh` and `git+https` independently, even when they point to the same repository. It recognizes GitHub shorthand such as `owner/repo#branch` and fetches tagged GitHub dependencies such as `git+https://github.com/owner/repo#v1.2.3` as HTTP tarballs.

### Linux libc selection (2026-10-bun-release-notes-2)

On Linux, Bun installs native packages whose `libc` field matches the current system, such as `["glibc"]` or `["musl"]`. Bun stores that field in `bun.lock`, and older entries pick it up when updated or when the lockfile is regenerated.

### Local Git dependencies (1.4-4)

Use `git+file:///absolute/path/to/repo` as a dependency specifier to install from a local Git repository.

### Minimum Git version for dependency installs (2026-10-bun-release-notes-2)

Git dependencies now require Git 2.24 or newer.

### Offline installs and cached metadata

**1.4.1 — Prefer cached package metadata.**

Run `bun install --prefer-offline` to reuse cached metadata even after it expires and download anything missing from the cache. Set `prefer = "offline"` under `[install]` in `bunfig.toml` to make this the default.

**1.4.1 — Offline installs.**

Run `bun install --offline` to skip all network requests and fail on cache misses. Set `offline = true` under `[install]` in `bunfig.toml` to make this the default.

### Optional and automatic peer resolution

**2026-10-bun-release-notes-2 — Automatic peer dependency resolution.**

A peer supplied by the project, a workspace, or an ancestor takes precedence even when it falls outside the declared peer range. Otherwise Bun tries to share a version satisfying all dependents, preferring an installed version, then the newest compatible registry version, and falls back to installed compatible versions or a shared version when there is no common match.

**1.4-update-2 — Optional peers in the lockfile.**

`bun install` and `bun remove` drop a package from `bun.lock` when only an optional peer still references it. The first install after upgrading can also rewrite nested optional-peer placements.

**1.3.14 — Implicit optional peer dependencies.**

A package named only in `peerDependenciesMeta` is resolved as an optional peer with a `*` range.

**1.3.2 — Optional peers in isolated installs.**

The isolated linker resolves optional peer dependencies to an installed package when one is available.

### Package patches

**1.4-4 — Patching Git and tarball dependencies.**

`bun patch` supports dependencies installed from Git repositories and tarballs. `bun patch --commit` resolves patch paths when invoked from within a workspace package.

**1.4-3 — Cached package patches.**

Changing any part of a `patchedDependencies` patch now distinguishes it from earlier cached results, even if the first 16 KiB are identical. The next install reapplies existing patches once.

### Runtime auto-install configuration

**2026-10-bun-release-notes-2 — Runtime auto-install resolution.**

Auto-install now honors registry credentials from `.npmrc` and pins from `bun.lock` or `bun.lockb`. It applies `devDependencies`, `peerDependencies`, overrides, resolutions, and catalogs, and loads `workspace:`, `file:`, and `link:` dependencies from disk.

**1.2.14 — Forced auto-install when running a script.**

Bun now honors the forced auto-install mode when invoked as `bun --install=force script.ts`.

### Shared global store for isolated installs

**1.4 — Shared store with the isolated linker.**

Selecting the isolated linker now enables its shared global store. `bun install --linker=isolated` enables it for a single install.

**1.3.14 — Shared store for isolated installs.**

Opt in to the isolated linker’s shared store with `globalStore = true` under `[install]` in `bunfig.toml` or `BUN_INSTALL_GLOBAL_STORE=1 bun install --linker=isolated`. Projects share entries when their resolved dependency trees match and every package in the tree comes from an immutable source, has no patches, and has no trusted lifecycle scripts. Use `bun install --force` to replace corrupt store entries.

### Target optional dependencies by platform (1.2.23)

Use `bun install --os linux --cpu arm64` to select platform-specific optional dependencies for a Linux ARM64 target. Repeat a flag to select several values, as in `bun install --os darwin --os linux --cpu x64`, or use `bun install --os '*' --cpu '*'` to include all platforms.

### Workspace linking and self-references

**2026-10-bun-release-notes-2 — Root package as a workspace dependency.**

`workspace:*` can refer to the root package during install, pack, and publish.

**1.3.1 — Self-referencing workspace dependencies.**

The isolated linker links workspace dependencies that point back to the same package, such as `workspace:*` and `workspace:.`, so the package can resolve its own exports through `node_modules`.

**1.2.19 — Workspace linking and exact versions in .npmrc.**

`bun install` and `bun add` honor these project-level `.npmrc` settings. `link-workspace-packages=false` selects registry packages for ordinary version ranges, and `save-exact=true` records versions added by `bun add` without a caret.

```ini
link-workspace-packages=false
save-exact=true
```

**1.2.16 — Registry installs for workspace dependencies.**

Set `install.linkWorkspacePackages` to `false` in `bunfig.toml` to install matching workspace dependencies from the registry. The option defaults to `true`, and explicit `workspace:*` dependencies still link locally when it is disabled.

```toml
[install]
linkWorkspacePackages = false
```

## Workspaces, catalogs, and overrides

### Self-contained workspace dependencies (1.4.1)

List the workspace paths in the root manifest's `workspaces.selfContained` array to give those workspaces their own self-contained `node_modules`. A workspace can also opt in through `"installConfig": { "hoistingLimits": "workspaces" }` in its own manifest.

```json
{
  "workspaces": {
    "packages": ["apps/*"],
    "selfContained": ["apps/desktop"]
  }
}
```

### Workspace catalogs and catalog additions

**1.4 — Add dependencies through a catalog.**

`bun add react --catalog` adds React to the root catalog and writes `"react": "catalog:"` to the workspace manifest. Plain `bun add react` also uses the default catalog when it already contains React.

**1.2.19 — Root-level dependency catalogs.**

The root `package.json` accepts top-level `catalog` for the default catalog and `catalogs` for named catalogs, including when `workspaces` is an array.

```json
{
  "workspaces": ["packages/*"],
  "catalog": { "react": "18.2.0" },
  "catalogs": { "testing": { "@testing-library/react": "16.0.0" } }
}
```

**1.2.14 — Workspace dependency catalogs.**

Declare shared dependency ranges under `workspaces.catalog` in the root `package.json` and reference them from workspace dependencies with entries such as `"react": "catalog:"`. Bun replaces catalog references with their configured ranges when packing or publishing.

```json
{
  "workspaces": {
    "packages": ["packages/*"],
    "catalog": {
      "react": "^19.0.0"
    }
  }
}
```

### Workspace overrides and dependency ranges

**1.4-2 — Workspace ranges in downloaded packages.**

`workspace:` ranges are resolved only in the root and workspace manifests. A published dependency must use a resolvable range in its distributed manifest.

**1.4 — Nested dependency overrides.**

Scope an override to a parent dependency or a version range. Bun accepts npm's nested object form, Yarn's `a/b` form, and pnpm's `a>b` form.

```json
{
  "overrides": {
    "express": { "qs": "6.13.0" },
    "lodash@<4.17.21": "4.17.21"
  }
}
```

**1.2.5 — Workspace overrides with different package names.**

`bun install` can reload a `bun.lock` with an override that points to a differently named workspace package. In the root `package.json`, `"overrides": { "no-deps": "workspace:packages/pkg1" }` resolves `no-deps` to the workspace at `packages/pkg1`, even when that package is named `pkg1`.

### Workspace selection for dependency commands

**release-index — Filter a workspace install.**

Run `bun install --filter my-app` from the workspace root to select the `my-app` workspace for installation.

**1.4-3 — Combine workspace filters.**

`bun update` and `bun outdated` accept repeated filters, including exclusions such as `--filter 'pkg-*' --filter '!pkg-c'`. An update writes manifest changes to each selected workspace.

**1.4-2 — Workspace and catalog updates.**

`bun install <pkg> --filter x` changes workspace `x`, and `bun add` or `bun remove` with `--filter '*'` excludes the root. `bun update` with no package names updates root catalog versions and preserves workspace `catalog:` references. With `--recursive` or `--filter`, the root catalog is updated only if the root is selected.

**1.4 — Workspace filters for dependency commands.**

`bun add`, `bun remove`, and `bun update` accept workspace filters, as in `bun add zod --filter api`. A filter such as `'web...'` includes `web` and its dependencies, while `'...web'` selects its dependents.

## Registry configuration and authentication

### Byte order marks in `.npmrc` (1.2.13)

Bun recognizes byte order marks when reading `.npmrc`, including configuration files encoded as UTF-16 with a BOM.

### Optional environment variables in `.npmrc` (1.3.5)

Variable references expand in unquoted, single-quoted, and double-quoted `.npmrc` values. If a variable is undefined, `${VAR}` stays literal and `${VAR?}` expands to an empty string.

```ini
//registry.npmjs.org/:_authToken="${NPM_TOKEN?}"
```

### Registry authentication and configuration

**2026-10-bun-release-notes-2 — User registry configuration.**

Set `NPM_CONFIG_USERCONFIG` to the path of a user `.npmrc`. Bun now reads that file, including the temporary registry configuration created by `actions/setup-node`.

**release-index — Basic registry authentication.**

Bun's package manager recognizes the `_auth` key in `.npmrc` for HTTP Basic registry authentication. Set it to the base64 encoding of `username:password`.

```ini
//registry.example.com/:_auth=${REGISTRY_AUTH}
```

**1.4-4 — User `.npmrc` lookup.**

When `XDG_CONFIG_HOME` is set and `$XDG_CONFIG_HOME/.npmrc` is absent, Bun falls back to `$HOME/.npmrc` for settings such as the publish registry and its credentials.

**1.4-4 — Credentials in registry URLs.**

Bun sends credentials embedded in a registry URL in the `Authorization` header. This works with `--registry`, `BUN_CONFIG_REGISTRY`, `npm_config_registry`, and the URL in a `registry = { url = "…" }` object in `bunfig.toml`.

**1.4-3 — Registry tokens scoped by path.**

Set a separate `.npmrc` token for each registry path on a shared host, for example `//packages.example.com/team-a/:_authToken=${TEAM_A_TOKEN}`. Bun matches both the host and the path.

**1.4-2 — Install configuration precedence.**

A project's `bunfig.toml` wins over `.npmrc` for keys present in both. When overriding the registry, configure credentials for the destination host. Bun withholds the original registry's credentials across hosts and on HTTPS-to-HTTP downgrades.

**1.3.1 — Registry authentication email.**

`bun install` reads and forwards a registry's `:email` from `.npmrc` alongside username/password credentials or an auth token. This works for default and scoped registries.

```ini
//registry.example.com/:email=user@example.com
```

### Registry CAs and HTTPS proxies

**2026-10-bun-release-notes-1 — Registry CAs through HTTPS proxies.**

`bun install` now applies the configured registry CA, including `--cafile` and `--ca`, when it reaches an HTTPS registry through `HTTPS_PROXY`.

**1.2-guide — Registry CA configuration.**

Set `cafile = "/path/to/ca.pem"` under `[install]` in `bunfig.toml`, or use `ca` for inline PEM. Both settings also work in `.npmrc` and have corresponding `bun install --cafile` and `--ca` flags.

## Install policies and lifecycle scripts

### Install security scanners

**1.3.4 — Workspace dependencies in install scans.**

The install-time security scanner now includes dependencies from workspace packages.

**1.3-guide — Install scanner warnings in CI.**

A security scanner finding at `warn` severity prompts for confirmation in an interactive terminal and stops installation immediately in CI.

**1.2.21 — Install-time security scanner.**

Install a scanner package and configure it in `bunfig.toml`. `bun install` invokes the scanner before installing packages and aborts when it reports a finding with `fatal` severity.

```toml
[install.security]
scanner = "@my-company/bun-security-scanner"
```

### Installing the `bun` npm package without scripts (1.4-update-2)

The placeholder `bun` executable exits nonzero and prints installation guidance when the package's postinstall script was skipped. Enable the package's postinstall script to install the executable.

### Integrity checks for tarball dependencies (1.3.10)

`bun install` generates and verifies integrity hashes for GitHub and HTTPS tarball dependencies.

### Lifecycle script trust and exclusions

**2026-10-bun-release-notes-2 — Install script reporting from the lockfile.**

`bun.lock` records `"hasInstallScript": true` so installs from a committed lockfile report blocked lifecycle scripts. Older Bun versions drop the field when they save the lockfile.

**1.4-3 — List trusted packages.**

Run `bun pm ls --trusted` to list dependencies allowed to run lifecycle scripts through Bun's defaults or `trustedDependencies`. The filter also works with `--all`.

**1.4-2 — Exact trust entries for lifecycle scripts.**

`trustedDependencies` and `--trust` now match exact package names. Entries loaded from a legacy `bun.lockb` still use their stored name hashes.

**1.4 — Native package linking and script exclusions.**

Use `nativeDependencies` in `package.json` to link a package's platform-specific optional binary directly. `ignoreScripts` skips a package's lifecycle scripts even if it is trusted. Use `BUN_FEATURE_FLAG_DISABLE_NATIVE_DEPENDENCY_LINKER=1` or `BUN_FEATURE_FLAG_DISABLE_IGNORE_SCRIPTS=1` to disable the corresponding behavior.

```json
{
  "nativeDependencies": ["esbuild"],
  "ignoreScripts": ["sharp"]
}
```

**1.3.5 — Lifecycle scripts for non-registry dependencies.**

Dependencies installed via `file:`, `link:`, `git:`, or `github:` now require an explicit entry in `package.json`'s `trustedDependencies` to run lifecycle scripts.

```json
{
  "trustedDependencies": ["local-tool"]
}
```

**1.2.12 — Trusted postinstall scripts for global installs.**

Global installs now run postinstall scripts for packages allowed by `trustedDependencies`.

### Minimum package release age

**2026-10-bun-release-notes-2 — Minimum release age units and exclusions.**

`install.minimumReleaseAge` now accepts durations with units, and a bare number still means seconds. An exclusion of the form `name@version` exempts just that release.

**1.3-guide — Minimum package release age.**

Set `install.minimumReleaseAge` in `bunfig.toml` to require a package version to have been published for at least that many seconds before resolving to it.

```toml
[install]
minimumReleaseAge = 604800
```

### Postinstall after an implicit native build (1.4-4)

When Bun supplies `node-gyp rebuild` for a package with `binding.gyp` and neither an `install` nor a `preinstall` script, the package's `postinstall` now runs after the build.

### Streaming package extraction (1.3.13)

`bun install` extracts tarballs as they download by default. Set `BUN_FEATURE_FLAG_DISABLE_STREAMING_INSTALL=1` to disable streaming extraction.

### Symlinks in package tarballs (1.3.6)

During package extraction, `bun install` rejects symlinks with absolute targets and relative targets that resolve outside the extraction directory.

### Tarball downloads on fresh installs (2026-10-bun-release-notes-1)

When there is no lockfile, `bun install` and `bun add` skip downloads for bundled dependencies, packages for other platforms, and dependency groups excluded by `--production` or `--omit`.

## Updates, audits, and dependency inspection

### Bump a package version (1.2.18)

`bun pm version` shows the current package version. Pass `patch`, `minor`, `major`, `prerelease`, an explicit version, or `from-git` to update `package.json`, with `from-git` taking the version from the latest Git tag.
Use `--no-git-tag-version` to skip Git operations, `--message` or `-m` to set the commit message, and `--allow-same-version` to accept the current version.

```sh
bun pm version prerelease --preid beta --no-git-tag-version
```

### Compare package versions (1.4)

`bun pm diff react` compares the locked version with the latest release. Pass two versions and an optional file glob, as in `bun pm diff react-dom@18.2.0 18.3.1 '*.min.js'`, or compare a local directory with a release using `bun pm diff ./vendored-pkg pkg@2.1.0`.

### Deduplicate locked versions (1.4)

`bun dedupe` consolidates versions when one version satisfies all relevant dependency ranges and updates `bun.lock`. Run `bun dedupe --check` to fail a CI job when deduplication is needed.

### Dependency audits and fixes

**1.4 — Apply audit fixes.**

`bun audit fix` updates vulnerable dependencies and installs the resolved versions. Preview changes with `bun audit fix --dry-run` and allow major upgrades with `bun audit fix --latest`.

**1.2.21 — Audit filters.**

`bun audit --audit-level=high` reports high and critical findings. The severity levels are `low`, `moderate`, `high`, and `critical`. Use `--prod` to audit production dependencies and repeat `--ignore` to suppress multiple CVE IDs.

```sh
bun audit --prod --audit-level=high --ignore CVE-2023-12345 --ignore CVE-2023-67890
```

**1.2.17 — Proxy settings for dependency audits.**

`bun audit` now honors the `HTTP_PROXY` and `HTTPS_PROXY` environment variables.

**1.2.15 — Dependency audits.**

Run `bun audit` to check dependencies recorded in `bun.lock` against the same registry endpoint used by `npm audit`.

### Dependency license reports (1.4)

Run `bun pm licenses --prod --json > licenses.json` for a machine-readable list of production dependency licenses. Omit `--prod` to include development dependencies.

### Dependency updates and command status

**2026-10-bun-release-notes-2 — Update only direct dependencies.**

Use `bun update --depth 0` to update dependencies in `package.json` and keep transitive versions pinned in `bun.lock`.

**1.4-4 — Package manifest fetch failures.**

`bun outdated` and `bun update -i` now report the fetch error and exit with status 1 when a package manifest cannot be fetched.

**1.4-2 — Update command scripting.**

`bun update <name>` exits with status 1 when the package is absent from the dependency graph. `--prod` restricts updates to `dependencies` and `optionalDependencies`. With non-interactive stdin, `bun update -i` exits with status 1.

**1.4 — Transitive dependency updates.**

`bun update` now updates transitive dependencies as well as direct ones. `bun update zod` updates every occurrence, and `bun update '@types/*' --latest` selects packages by name pattern.

**1.3.2 — Interactive dependency updates.**

`bun update --interactive` installs the selected versions into `node_modules`, including when used with `--latest`. Version bumps preserve `npm:` aliases and range operators in `package.json`.

**1.2.20 — Check and update dependencies across workspaces.**

Pass `-r` or `--recursive` to `bun outdated` or `bun update -i` to work across all workspaces. Interactive updates also support `--filter` to select workspaces, and the workspace column identifies where dependencies are used, including catalog consumers.

```sh
bun outdated --recursive
bun update -i -r
bun update -i --filter="my-app"
```

**1.2.16 — Outdated catalog dependencies.**

`bun outdated` now reports updates for dependencies declared through a workspace catalog. Use `bun outdated -F app` to check the dependencies of the `app` workspace.

### Deprecated package versions (2026-10-bun-release-notes-2)

`bun install` warns about deprecated packages and prefers non-deprecated versions that satisfy a range. `bun add pkg` skips a deprecated `latest`, while existing lockfile pins stay in effect until an update.

### Installed dependency listings (2026-10-bun-release-notes-2)

`bun pm ls` reports the actual installed packages when `node_modules` exists. Filter by package name, `--production`, `--omit`, or `--depth=0`.

### Prune installed dependencies

**2026-10-bun-release-notes-2 — Check for packages to prune.**

`bun prune --check` prints what would be removed and exits with status 1 when there is anything to prune.

**1.4 — Prune installed dependencies.**

`bun prune` removes packages from `node_modules` that are absent from `bun.lock`. Run `bun prune --production` after building to remove development dependencies as well.

### Registry metadata queries

**2026-10-bun-release-notes-2 — Registry metadata queries.**

`bun info` and `bun pm view` now work outside a project and take multiple fields per request, including indexed paths such as `bun info react version 'maintainers[0].name'`.

**1.2.17 — Registry metadata with `bun info`.**

`bun info` replaces `bun pm view` as the primary command, with the old spelling available as an alias. For example, `bun info react repository.url` queries a nested field using the new command.

**1.2.15 — Package metadata from the registry.**

Use `bun pm view` with a package name or an explicit version. Pass a dotted property path to select a field or use `--json` for JSON output.

```sh
bun pm view express@4.18.2
bun pm view next property.path
bun pm view bun --json
```

### Scripted package.json edits (1.2.19)

Use `bun pm pkg get`, `set`, or `delete` with dot paths for nested fields and brackets for array indices or keys with special characters. Each command accepts multiple fields.

```sh
bun pm pkg set scripts.test="bun test" version=2.0.0
bun pm pkg get name scripts.test
bun pm pkg delete 'contributors[0]'
```

### Trace dependency chains (1.2.19)

Run `bun why "@types/*"` to show the chains that brought matching dependencies into the project. Quote glob patterns so Bun receives them intact, and use `--depth` or `--top` to limit the output.

## Package scripts and execution

### Native package binary launchers on Windows ARM64 (1.3.11)

On Windows ARM64, native Bun installs ARM64 executables for the package launchers under `node_modules/.bin`.

### Package execution options

**2026-10-bun-release-notes-2 — Package execution flags.**

`bunx --cwd <dir>` sets the tool's working directory, and `bunx --minimum-release-age <seconds>` applies the age policy to packages it downloads. `bunx --trust` permits lifecycle scripts for the package and all of its dependencies.

**1.3.14 — Scoped package executables.**

`bunx @scope/name` uses the package’s executable when the unscoped name collides with a system executable on `PATH`.

**1.3-guide — Selecting a package for `bunx`.**

Use `--package` or `-p` before the executable name when the package and its binary have different names.

```sh
bunx --package=typescript@5.0.0 tsc --version
```

### Run scripts across workspaces

**1.3.11 — Node executable lookup for workspace scripts.**

`bun run --filter` and `bun run --workspaces` use `NODE` when it points to an executable. Otherwise Bun searches `PATH` or creates its own `node` symlink.

**1.3.9 — Run multiple package scripts.**

`bun run --parallel` starts all selected scripts together, and `bun run --sequential` runs them one at a time in order. Both accept script-name globs and work with `--filter` and `--workspaces`. Output labels include the script name and, for workspace runs, the package name.

```sh
bun run --sequential build test
bun run --parallel "build:*"
bun run --parallel --filter '*' --no-exit-on-error build lint test
bun run --parallel --workspaces --if-present build
```

Both modes skip workspace dependency ordering while preserving each script's `pre` and `post` lifecycle order. A script failure stops the run by default. Use `--no-exit-on-error` to let the other scripts finish and `--if-present` to skip packages that lack a requested script.

**1.2.22 — Run a script across workspaces.**

`bun run --workspaces test` runs the `test` script from each workspace package's `package.json`.

**1.2.15 — Color output from filtered scripts on Windows.**

Set `NO_COLOR` to disable colored output from `bun run --filter` on Windows.

**1.2-guide — Concurrent workspace scripts.**

`bun run --filter='*' dev` runs `dev` concurrently in matching workspaces and interleaves their output. Repeat the flag to select multiple groups, as in `bun run --filter 'api/*' --filter 'frontend/*' dev`.

## Packing and publishing

### Capture the packed tarball name (1.2.19)

`bun pm pack --quiet` prints only the tarball filename to stdout, so scripts can use `tarball=$(bun pm pack --quiet)`.

### Custom package tarball paths (1.2.4)

`bun pm pack --filename build/my-package.tgz` writes the tarball to `build/my-package.tgz` relative to the project root. The flag accepts a filename or a relative path with subdirectories.

### Executable files in package tarballs (1.3.1)

`bun pm pack` includes the paths declared by `bin` and `directories.bin` even if the package's `files` allowlist omits them.

### Nested exclusions in `bun pack` (1.2.8)

Exclusion patterns can omit files and subdirectories inside an included directory.

```sh
bun pack --exclude "src/**/test/**" --include "src/**"
```

### Packing and lifecycle manifest changes

**1.3.11 — Manifest changes during pack and publish.**

When lifecycle scripts change the package name or version, `bun pack` uses the updated values for the tarball filename and `bun publish` uses them for registry metadata.

**1.3.7 — Manifest changes during packing.**

`bun pm pack` rereads `package.json` after lifecycle scripts such as `prepack` and `prepare`. A script that edits the manifest can now control the version of it included in the tarball.

### Publishing registries, credentials, and tags

**2026-10-bun-release-notes-2 — Publish registry and prerelease tags.**

Set `publishConfig.registry` or `publishConfig["@scope:registry"]` to choose a publish registry. Publishing a prerelease now requires an explicit tag, such as `bun publish --tag beta`, or a `publishConfig.tag` value.

**1.2.5 — Publish tokens from the environment.**

Set `NPM_CONFIG_TOKEN` in the environment to authenticate `bun publish` in CI.

### README metadata on publish (1.3.14)

For both workspace and tarball publishing, `bun publish` populates registry README metadata from the first case-insensitive match for `README` or `README.*`. A `readme` field in `package.json` takes precedence.

### Recursive workspace publishing (2026-10-bun-release-notes-2)

Use `bun publish --recursive` to publish workspaces, with `--filter '@acme/*'` to select them. Bun packs every selected package before publishing the first and skips private packages and versions already in the registry.

## Package manager configuration and commands

### Dependency installation from imports (1.2.3)

Run `bun install --analyze src/**/*.ts` to scan source imports and add missing packages to `package.json`.

### JSONC package manifests (1.2-guide)

Bun 1.2 accepts comments and trailing commas in `package.json` in the package manager and when the manifest is loaded through `require()` or `import()`.

### npm, Yarn, and pnpm flag compatibility (2026-10-bun-release-notes-2)

`bun install`, `bun ci`, `bun add`, `bun remove`, and `bun update` now translate known aliases such as `--immutable` to `--frozen-lockfile`, `--package-lock-only` to `--lockfile-only`, and `--save-dev` to `--dev`. Unrecognized flags are errors, while recognized compatibility flags with no equivalent, such as `--network-timeout 100000`, are skipped with their values.

### Package manager dry runs (2026-10-bun-release-notes-2)

`--dry-run` now prevents writes for `bun link`, `bun unlink`, `bun pm version`, `bun pm cache rm`, `bun pm trust`, `bun pm pkg`, and `bun pm migrate`. For `bun install`, dry runs skip project lifecycle scripts and report each package that would be added once.

### Package manager environment files (2026-10-bun-release-notes-2)

All package manager commands accept `--env-file <file>` and `--no-env-file` and honor `env = false` in `bunfig.toml`.
