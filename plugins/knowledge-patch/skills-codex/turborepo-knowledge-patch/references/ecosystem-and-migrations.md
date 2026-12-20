# Ecosystem, Documentation, and Migrations

## CLI installation, upgrades, and platform support

### Versioned standalone archives

(2026-09-turbo-release-notes-3) Download a standalone `turbo` archive from the release for the version you want to install the CLI without npm. [2.11.5 release](https://github.com/vercel/turborepo/releases/tag/v2.11.5) · [#14322](https://github.com/vercel/turborepo/pull/14322)

### Standalone shell installers

(2026-09-turbo-release-notes-3) Turborepo publishes installer URLs for standalone installs with `curl | bash`. [#14325](https://github.com/vercel/turborepo/pull/14325)

### Updating and removing a standalone install

(2026-10-turbo-release-notes) Rerun the standalone installer to upgrade an existing installation. The POSIX installer also has an uninstall mode. [#14330](https://github.com/vercel/turborepo/pull/14330) · [#14636](https://github.com/vercel/turborepo/pull/14636)

### Canary standalone installs

(2026-11-turbo-release-notes) Starting in 2.11.11, the standalone installers support installing the canary version of Turborepo. [#14908](https://github.com/vercel/turborepo/pull/14908)

### Automatic CLI downloads

(2026-10-turbo-release-notes) When Turborepo downloads a CLI version automatically, it uses the repository's package manager. Corepack package-manager pins with SHA-224 integrity hashes are accepted. [#14360](https://github.com/vercel/turborepo/pull/14360) · [#14640](https://github.com/vercel/turborepo/pull/14640)

### Platform binary packages

(2.9.0) Platform binaries are now published as `@turbo/<platform>` packages. The Node launcher still recognizes legacy unscoped platform packages.

### Android support in Termux

(2.10.8) Turborepo runs on Android through Termux.

## Scaffolding, migrations, and generators

### Scaffolding without Git initialization

(2.6.0) Use `npx create-turbo@latest --no-git` to scaffold a repository without initializing Git.

### Versioned schema migration

(2.6.0) `npx @turbo/codemod migrate` updates an existing versioned `$schema` reference during an upgrade.

### Catalog-aware upgrades

(2.10.0) The migration codemod handles package manager catalogs when upgrading Turborepo. Its transforms also accept `turbo.jsonc`.

### pnpm generators

(2026-09-turbo-release-notes-2) Turborepo 2.11.1 allows esbuild to build when running generators with pnpm. [#14103](https://github.com/vercel/turborepo/pull/14103)

### Concurrent generator runs

(2.10.11) Concurrent `turbo gen` invocations use separate configuration bundles, so overlapping runs can load their generator configurations independently.

### Generator exit status

(2026-11-turbo-release-notes) In 2.11.11, `turbo gen` propagates its child process's exit status, so scripts can use it to detect generator failures. [#14985](https://github.com/vercel/turborepo/pull/14985)

### Proxy bypass for downloads

(2026-11-turbo-release-notes) In 2.11.11, downloads of examples and repositories honor `NO_PROXY`. [#14990](https://github.com/vercel/turborepo/pull/14990)

## Documentation and agent guidance

### Documentation bundled with the npm package

(2026-09-turbo-release-notes-3) The `turbo` npm package ships documentation for its version, so the docs are available locally after installation. [#14108](https://github.com/vercel/turborepo/pull/14108)

### Versioned documentation and hosted schema

(2.8.0) Starting with 2.7.6, documentation snapshots are hosted on release-specific subdomains, such as `https://v2-7-6.turborepo.dev/docs`. When using a hosted `$schema` in `turbo.json`, use the subdomain for your installed version.

### Markdown documentation

(2.8.0) Request `Accept: text/markdown` or append `.md` to a page path, such as `/docs.md`, to retrieve Markdown. The documentation index is at `https://turborepo.dev/sitemap.md`.

```bash
curl -sL -H 'Accept: text/markdown' https://turborepo.dev/repo/docs
```

### Documentation search

(2.8.0) Pass a search query to `turbo docs` to print matching documentation pages in the terminal.

```bash
turbo docs "package configurations"
```

### WebMCP documentation tools

(2026-10-turbo-release-notes) The Turborepo docs expose WebMCP tools to compatible clients. [#14828](https://github.com/vercel/turborepo/pull/14828)

### Agent Skill

(2.8.0) Install the Turborepo skill to give a coding agent guidance on configuring and working in a Turborepo repository.

```bash
npx skills add vercel/turborepo
```

### Version-matched agent guidance

(2026-09-turbo-release-notes-3) Turborepo provides agent guidance matched to the Turborepo release in use. [#14250](https://github.com/vercel/turborepo/pull/14250)

### Agent guidance default

(2026-10-turbo-release-notes) Built-in agent guidance is disabled by default starting in 2.11.8. [#14490](https://github.com/vercel/turborepo/pull/14490)

### Turborepo add skill

(2026-11-turbo-release-notes) Turborepo 2.11.12 adds the `turborepo@add` skill. [#15014](https://github.com/vercel/turborepo/pull/15014)

## Experimental repository setup and tool declarations

### Experimental repository setup

(2026-10-turbo-release-notes) Turborepo 2.11.8 introduces `turbo setup` behind a future flag. In 2.11.9, setup policy belongs in the root `turbo.json` and accepts CLI overrides. [#14361](https://github.com/vercel/turborepo/pull/14361) · [#14385](https://github.com/vercel/turborepo/pull/14385) · [#14541](https://github.com/vercel/turborepo/pull/14541) · [#14663](https://github.com/vercel/turborepo/pull/14663)

### Managed toolchain declarations

(2026-10-turbo-release-notes) Setup resolves Node.js and JavaScript package managers from native version declarations, including independently pinned npm, modern and classic Yarn, and Bun. It also reads Go toolchain declarations, root Rust toolchain files, and root uv and Python version requests. Bun-only repositories can omit the Node.js declaration. [#14378](https://github.com/vercel/turborepo/pull/14378) · [#14382](https://github.com/vercel/turborepo/pull/14382) · [#14437](https://github.com/vercel/turborepo/pull/14437) · [#14560](https://github.com/vercel/turborepo/pull/14560) · [#14553](https://github.com/vercel/turborepo/pull/14553) · [#14550](https://github.com/vercel/turborepo/pull/14550) · [#14547](https://github.com/vercel/turborepo/pull/14547) · [#14552](https://github.com/vercel/turborepo/pull/14552) · [#14658](https://github.com/vercel/turborepo/pull/14658)

### Additional repository tools

(2026-10-turbo-release-notes) Declare additional downloadable tools in the root setup policy to lock their artifacts alongside the native toolchains. Setup installs the binaries and makes them available to `turbo run` and `turbo exec`. [#14574](https://github.com/vercel/turborepo/pull/14574) · [#14575](https://github.com/vercel/turborepo/pull/14575) · [#14581](https://github.com/vercel/turborepo/pull/14581) · [#14706](https://github.com/vercel/turborepo/pull/14706)

## Setup locks, checks, verification, and repair

### Toolchain locks and repair

(2026-10-turbo-release-notes) `turbo setup` can create or reconcile `turbo.lock`, explicitly refresh its selections, and reinstall tools from the existing lock. Frozen setup in CI uses the locked selections, while `turbo setup --no-lock` provisions clone-local selections that plain `turbo run` can use and hash. [#14473](https://github.com/vercel/turborepo/pull/14473) · [#14474](https://github.com/vercel/turborepo/pull/14474) · [#14475](https://github.com/vercel/turborepo/pull/14475) · [#14492](https://github.com/vercel/turborepo/pull/14492) · [#14486](https://github.com/vercel/turborepo/pull/14486) · [#14729](https://github.com/vercel/turborepo/pull/14729)

### Setup plans and readiness checks

(2026-10-turbo-release-notes) Run `turbo setup --check` to verify installed tool readiness without changing the installation. Setup can also report what a first or refreshed lock would select, and plans and checks can report locked dependency actions. [#14467](https://github.com/vercel/turborepo/pull/14467) · [#14644](https://github.com/vercel/turborepo/pull/14644) · [#14571](https://github.com/vercel/turborepo/pull/14571) · [#14724](https://github.com/vercel/turborepo/pull/14724)

### Managed tool verification and repair

(2026-11-turbo-release-notes) Turborepo 2.11.11 verifies managed tools during setup. A plain `turbo setup` repairs managed installations with a missing executable. [#14911](https://github.com/vercel/turborepo/pull/14911) · [#14954](https://github.com/vercel/turborepo/pull/14954)

## Setup dependency installs and download sources

### Installing dependencies with setup

(2026-10-turbo-release-notes) Plain `turbo setup` provisions tools and reports skipped dependency installs. When dependency setup is requested, it can install locked npm, pnpm, Yarn, and Bun dependencies, sync a uv workspace from `uv.lock`, and prefetch Cargo dependencies or Go modules. Use native package-manager configuration for lifecycle scripts. The setup-specific lifecycle controls were removed in 2.11.9. [#14650](https://github.com/vercel/turborepo/pull/14650) · [#14721](https://github.com/vercel/turborepo/pull/14721) · [#14726](https://github.com/vercel/turborepo/pull/14726) · [#14733](https://github.com/vercel/turborepo/pull/14733) · [#14734](https://github.com/vercel/turborepo/pull/14734) · [#14735](https://github.com/vercel/turborepo/pull/14735) · [#14736](https://github.com/vercel/turborepo/pull/14736) · [#14737](https://github.com/vercel/turborepo/pull/14737) · [#14816](https://github.com/vercel/turborepo/pull/14816) · [#14818](https://github.com/vercel/turborepo/pull/14818)

### Setup output and install order

(2026-11-turbo-release-notes) In 2.11.12, run `turbo setup --verbose` for more setup output. When dependency installation is enabled, setup runs the dependency installs in parallel. [#15015](https://github.com/vercel/turborepo/pull/15015) · [#15017](https://github.com/vercel/turborepo/pull/15017)

### Setup download sources

(2026-10-turbo-release-notes) Setup honors proxy and certificate settings and accepts credential-free download mirrors in the root policy. Offline setup can use verified tool artifacts from the shared download cache and install locked dependencies from native package-manager caches. [#14379](https://github.com/vercel/turborepo/pull/14379) · [#14545](https://github.com/vercel/turborepo/pull/14545) · [#14700](https://github.com/vercel/turborepo/pull/14700) · [#14535](https://github.com/vercel/turborepo/pull/14535) · [#14540](https://github.com/vercel/turborepo/pull/14540) · [#14759](https://github.com/vercel/turborepo/pull/14759)

## Managed execution and removed system verification policy

### Setup requirements

(2026-11-turbo-release-notes) Turborepo 2.11.11 removes the `verify-system` policy from `turbo setup` and drops the requirement to Git-ignore `.turbo/` before running setup. [#14821](https://github.com/vercel/turborepo/pull/14821) · [#14822](https://github.com/vercel/turborepo/pull/14822)

### Running with managed or verified system tools

(2026-10-turbo-release-notes) `turbo run` and `turbo watch` activate tools provisioned by setup. Use `turbo exec` to run a standalone command in the managed environment. Before its removal in 2.11.11, the `verify-system` policy let setup lock and verify existing system Node.js and pnpm for repository commands. [#14711](https://github.com/vercel/turborepo/pull/14711) · [#14779](https://github.com/vercel/turborepo/pull/14779) · [#14568](https://github.com/vercel/turborepo/pull/14568) · [#14664](https://github.com/vercel/turborepo/pull/14664) · [#14713](https://github.com/vercel/turborepo/pull/14713)

### Package managers in managed runs

(2026-11-turbo-release-notes) Starting in 2.11.12, a managed run resolves the package manager separately for each task. [#15009](https://github.com/vercel/turborepo/pull/15009)

### Managed shell activation

(2026-10-turbo-release-notes) The shell hook activates managed tools in Bash, Zsh, fish, and PowerShell. Starting in 2.11.9, Unix shell-hook installation is opt-in. [#14603](https://github.com/vercel/turborepo/pull/14603) · [#14606](https://github.com/vercel/turborepo/pull/14606) · [#14813](https://github.com/vercel/turborepo/pull/14813)

## Shared managed tool storage and supported setup platforms

### Shared managed tool store

(2026-11-turbo-release-notes) Setup in 2.11.11 keeps per-repository state in the user store and shares installed tools across repositories in a content-addressed store that replaces the setup artifact cache. On macOS, managed tools live under `~/.local/share`. The shared store's automatic cleanup was removed before release. [#14920](https://github.com/vercel/turborepo/pull/14920) · [#14921](https://github.com/vercel/turborepo/pull/14921) · [#14923](https://github.com/vercel/turborepo/pull/14923) · [#14951](https://github.com/vercel/turborepo/pull/14951) · [#14952](https://github.com/vercel/turborepo/pull/14952)

### Setup platforms

(2026-10-turbo-release-notes) Linux setup selects artifacts for the host's libc. Managed provisioning supports native Windows x64, and setup rejects Windows ARM64 hosts even when the x64 CLI runs under emulation. [#14637](https://github.com/vercel/turborepo/pull/14637) · [#14584](https://github.com/vercel/turborepo/pull/14584) · [#14672](https://github.com/vercel/turborepo/pull/14672)

### Setup after pruning

(2026-10-turbo-release-notes) `turbo prune` carries setup lock declarations into the pruned workspace, where `turbo setup` can run without a Git repository. [#14459](https://github.com/vercel/turborepo/pull/14459) · [#14639](https://github.com/vercel/turborepo/pull/14639)

## Package manager declarations and workspace discovery

### Package manager declarations

(2026-09-turbo-release-notes-2) Turborepo reads `devEngines.packageManager` in root and workspace `package.json` files and honors semver ranges in its `version` field. The top-level `packageManager` field also accepts Corepack integrity hashes. [#12388](https://github.com/vercel/turborepo/pull/12388) · [#13150](https://github.com/vercel/turborepo/pull/13150) · [#13623](https://github.com/vercel/turborepo/pull/13623) · [#13123](https://github.com/vercel/turborepo/pull/13123)

```json
{
  "devEngines": {
    "packageManager": { "name": "pnpm", "version": "^10.0.0" }
  }
}
```

### Custom package-manager version URLs

(2.4.0) Turborepo accepts a custom URL as the version in the `packageManager` field of `package.json`, in the form `<manager>@<url>`.

### Package alias resolution

(2026-09-turbo-release-notes-1) Resolving a package alias now returns the underlying package name. [#14061](https://github.com/vercel/turborepo/pull/14061)

### Workspace discovery without a package graph

(2026-09-turbo-release-notes-1) Set `skipPackageGraph: true` in the options to `Workspace.find` from `@turbo/repository` when you only need workspace discovery. [#13929](https://github.com/vercel/turborepo/pull/13929)

### Repository lockfile metadata

(2026-09-turbo-release-notes-2) `@turbo/repository` exposes a flat list of lockfile packages with package metadata. When a package manager declaration is absent, the library falls back to lockfile detection. [#13859](https://github.com/vercel/turborepo/pull/13859) · [#13862](https://github.com/vercel/turborepo/pull/13862) · [#13275](https://github.com/vercel/turborepo/pull/13275)

### Static affected-package discovery

(2026-09-turbo-release-notes-2) Static repository discovery can return candidate affected packages. For Cargo and uv, Turborepo can infer candidates from static package inputs. [#14085](https://github.com/vercel/turborepo/pull/14085) · [#14090](https://github.com/vercel/turborepo/pull/14090)

### Package-manager error paths

(2026-09-turbo-release-notes-3) Package-manager errors now report their source paths, so you can locate the file that triggered an error. [#14296](https://github.com/vercel/turborepo/pull/14296)

## Bun workspaces, lockfiles, and dependency hashing

### Stable Bun package-manager support

(blog) Bun package-manager support graduated from experimental to stable in Turborepo 2.6.

### Granular Bun dependency invalidation

(2.6.0) Turborepo reads Bun's text-based `bun.lock` version 1 and invalidates task caches based on each package's dependency changes. Updating a dependency of one app can leave another app's cached tasks valid.

### Bun lockfile version 2

(2026-09-turbo-release-notes-2) Turborepo accepts Bun lockfiles with `lockfileVersion` set to `2`. [#13119](https://github.com/vercel/turborepo/pull/13119)

### Bun lockfiles and pruning

(2.10.10) Turborepo accepts Bun lockfiles with `lockfileVersion` set to `3`. `turbo prune` preserves `overrides` objects, `trustedDependencies`, workspace binary entries, and integrity metadata for Git dependencies.

### Git dependencies in Bun workspaces

(2.8.0) Turborepo recognizes Git and GitHub dependencies in Bun workspaces.

### Nested Bun package keys

(2026-09-turbo-release-notes-1) Turborepo preserves nested package keys in Bun lockfiles. [#14050](https://github.com/vercel/turborepo/pull/14050)

### Bun patch cache invalidation

(2026-11-turbo-release-notes) In 2.11.11, editing the contents of a Bun patch can invalidate the task cache. [#14853](https://github.com/vercel/turborepo/pull/14853)

## pnpm workspace linking and lockfile compatibility

### pnpm workspace linking

(2.6.0) Turborepo reads `linkWorkspacePackages` from `pnpm-workspace.yaml` and honors the `deep` setting.

### pnpm 11 lockfiles

(2.10.0) Turborepo supports pnpm 11's multi-document lockfiles and flat patch format.

### pnpm 6 lockfiles

(2026-09-turbo-release-notes-1) Turborepo supports pnpm 6 lockfiles in single-package repositories. [#13928](https://github.com/vercel/turborepo/pull/13928)

### pnpm 8 single-project lockfiles

(2026-10-turbo-release-notes) Turborepo 2.11.10 reads pnpm 8 lockfiles for single-project repositories. [#14806](https://github.com/vercel/turborepo/pull/14806)

### pnpm lockfile compatibility and change scope

(2026-11-turbo-release-notes) Turborepo 2.11.12 supports pnpm v13 lockfiles. Starting in 2.11.11, changes to pnpm overrides and to `patchedDependencies` in pnpm v9 lockfiles are scoped to affected packages. [#15042](https://github.com/vercel/turborepo/pull/15042) · [#14959](https://github.com/vercel/turborepo/pull/14959) · [#14899](https://github.com/vercel/turborepo/pull/14899)

### Stable per-workspace pnpm lockfile hashes

(2026-09-turbo-release-notes-3) Turborepo hashes pnpm per-workspace lockfiles consistently, preventing cache misses caused by unstable lockfile hashes. [#14253](https://github.com/vercel/turborepo/pull/14253)

## Yarn workspace resolution, catalogs, and resolution order

### Yarn Berry workspace resolution

(2.4.0) Turborepo honors Yarn Berry's `handleTransparentWorkspaces` setting when resolving workspace dependencies.

### Yarn 4 catalog cache invalidation

(2.7.0) Turborepo supports catalogs introduced in Yarn 4.10.0. Changing a version in the `catalog` mapping in `.yarnrc.yml` invalidates cache entries only for affected packages and tasks.

### Yarn resolution order

(2026-09-turbo-release-notes-1) Turborepo preserves the declaration order of Yarn `resolutions`. [#14045](https://github.com/vercel/turborepo/pull/14045)

## nub and aube package managers

### nub and aube package managers

(2026-09-turbo-release-notes-2) Turborepo supports nub and aube as JavaScript package managers. You can also select nub when scaffolding a repository with `create-turbo`. [#13169](https://github.com/vercel/turborepo/pull/13169) · [#13183](https://github.com/vercel/turborepo/pull/13183) · [#13173](https://github.com/vercel/turborepo/pull/13173)

### `nub.lock` support

(2.10.10) Turborepo now recognizes `nub.lock` files.

## Pruned workspace selection and configuration

### Deprecated prune scope flag

(2.9.0) Use a positional package name such as `turbo prune web` in places that pass the deprecated `turbo prune --scope=web` flag.

### Git-aware pruning

(2.4.0) Use `--use-gitignore` to respect `.gitignore` when copying files into the pruned workspace.

```bash
turbo prune web --use-gitignore
```

### Production pruning

(2026-09-turbo-release-notes-2) Pass `--production` to `turbo prune` to omit development dependencies when preparing a deployment workspace. This also prunes Bun workspace development dependencies declared with `workspace:*`. [#13190](https://github.com/vercel/turborepo/pull/13190) · [#13369](https://github.com/vercel/turborepo/pull/13369) · [#13694](https://github.com/vercel/turborepo/pull/13694)

```bash
turbo prune web --production
```

### Task-aware package selection

(2026-09-turbo-release-notes-2) Package queries and `turbo prune` can account for task dependencies when selecting packages. [#14081](https://github.com/vercel/turborepo/pull/14081)

### Task environment in pruned workspaces

(2026-09-turbo-release-notes-2) `turbo prune` preserves each task's environment mode in the pruned configuration. [#14087](https://github.com/vercel/turborepo/pull/14087)

### JSONC in affected detection and pruning

(2.5.0) The root `turbo.jsonc` is a default global dependency for `--affected`, and `turbo prune` copies it into the pruned workspace.

### Global files in pruned workspaces

(2.9.0) Set `futureFlags.pruneIncludesGlobalFiles` to `true` to copy files matching `globalDependencies` into the `turbo prune` output.

## Package manager files and dependencies in pruned workspaces

### Pruning Bun workspaces

(2.5.0) Run `turbo prune web` to create a partial Bun workspace for `web`. Pruning requires Bun 1.2 or later and its text-based lockfile.

### Pruning Bun configuration and patches

(2.7.0) `turbo prune` copies `bunfig.toml` into the pruned workspace and handles Bun's `patchedDependencies`.

### Yarn Berry pruning with build metadata

(2.4.0) `turbo prune` supports Yarn Berry dependencies with build metadata.

### pnpm workspace injection during pruning

(2.6.0) `turbo prune` handles pnpm's `injectWorkspacePackages` setting when generating a partial workspace.

### Per-workspace pnpm lockfiles

(2.9.0) `turbo prune` now supports pnpm repositories with per-workspace lockfiles.

### Pruning pnpm workspace dependencies

(2.10.0) From 2.10.7, `turbo prune` preserves pnpm workspace-root dependencies and aliased dependencies.

### Lockfiles in pruned workspaces

(2026-10-turbo-release-notes) `turbo prune` preserves Yarn patch resolutions with `npm:` selectors and supports npm patches. For pnpm it preserves unrecognized lockfile settings and drops unused catalog snapshots from the pruned lockfile. [#14337](https://github.com/vercel/turborepo/pull/14337) · [#14434](https://github.com/vercel/turborepo/pull/14434) · [#14423](https://github.com/vercel/turborepo/pull/14423) · [#14376](https://github.com/vercel/turborepo/pull/14376)

## Native task commands, dependencies, and inputs

### Per-toolchain task commands

(2026-09-turbo-release-notes-2) A task's `command` field can override the native command for a toolchain, such as using nextest for Rust tests. The override preserves the task's metadata and bypasses the toolchain's inferred cache inputs and outputs. [#13313](https://github.com/vercel/turborepo/pull/13313) · [#13316](https://github.com/vercel/turborepo/pull/13316) · [#14073](https://github.com/vercel/turborepo/pull/14073) · [#13915](https://github.com/vercel/turborepo/pull/13915) · [#13354](https://github.com/vercel/turborepo/pull/13354)

### Native task dependencies

(2026-09-turbo-release-notes-1) Turborepo preserves native task dependencies across entry points. [#14047](https://github.com/vercel/turborepo/pull/14047)

### Native workspace task inputs

(2026-09-turbo-release-notes-1) Changes to inputs of native workspace tasks now affect their cache keys. [#13947](https://github.com/vercel/turborepo/pull/13947)

### Native tool configuration inputs

(2026-10-turbo-release-notes) Native Ruff and pytest task hashes include configuration between the workspace root and uv members, and native Cargo lint task hashes include Clippy configuration. `turbo prune` carries uv tool configuration into the pruned workspace. [#14447](https://github.com/vercel/turborepo/pull/14447) · [#14448](https://github.com/vercel/turborepo/pull/14448) · [#14449](https://github.com/vercel/turborepo/pull/14449)

## Native Cargo workspaces and tasks

### Cargo-only repositories

(2.10.0) Turborepo 2.10.6 supports Cargo-only repositories and infers Cargo workspace tasks. It skips caching Cargo artifacts whose output paths it cannot resolve.

### Cargo root packages

(2026-09-turbo-release-notes-1) A Cargo package defined in the workspace root's `Cargo.toml` can participate in the native task graph. [#13856](https://github.com/vercel/turborepo/pull/13856)

### Cargo workspace package name

(2026-09-turbo-release-notes-2) Supply a name explicitly when configuring the Cargo workspace as a package. [#13312](https://github.com/vercel/turborepo/pull/13312)

### Cargo workspace commands

(2026-09-turbo-release-notes-2) `turbo watch` and `turbo prune` support Cargo workspaces. Cargo verification tasks can run for individual crates. [#13280](https://github.com/vercel/turborepo/pull/13280) · [#13281](https://github.com/vercel/turborepo/pull/13281) · [#13398](https://github.com/vercel/turborepo/pull/13398)

### Native Cargo formatting

(2.10.8) Turborepo can run formatting as a native task for Cargo packages.

### Cargo tasks without compiler identity

(2026-09-turbo-release-notes-1) Native Cargo tasks can still run when Turborepo fails to determine the compiler identity. [#13857](https://github.com/vercel/turborepo/pull/13857)

### Native Cargo task caching

(2026-09-turbo-release-notes-2) Native Cargo `run` tasks are uncached. Cacheable native Cargo tasks require a current `Cargo.lock`, and their cache entries are scoped to the host platform. [#13335](https://github.com/vercel/turborepo/pull/13335) · [#13339](https://github.com/vercel/turborepo/pull/13339) · [#13337](https://github.com/vercel/turborepo/pull/13337)

### Cargo task cache diagnostics

(github-releases) Turborepo `2.10.13-canary.1` explains why caching is disabled for Cargo tasks, including library builds that run without caching. [#13854](https://github.com/vercel/turborepo/pull/13854) · [#13855](https://github.com/vercel/turborepo/pull/13855)

### Cargo compile cache removal

(2026-09-turbo-release-notes-2) Turborepo 2.11.3 removes the experimental embedded `sccache` integration that used Remote Cache as a backend for Cargo compilation. [#13288](https://github.com/vercel/turborepo/pull/13288) · [#13293](https://github.com/vercel/turborepo/pull/13293) · [#14110](https://github.com/vercel/turborepo/pull/14110)

## Native uv and Python workspaces and tasks

### uv workspace support

(2.10.8) Turborepo discovers uv workspaces and runs native uv tasks. It hashes the relevant dependency closure from the uv lockfile, detects uv workspace changes in Watch Mode, and supports pruning uv workspaces with `turbo prune`.

### uv workspace metadata

(github-releases) Turborepo `2.10.13-canary.1` uses uv's workspace metadata when resolving Python workspaces. [#13848](https://github.com/vercel/turborepo/pull/13848)

### Python virtual environments

(github-releases) Turborepo `2.10.13-canary.1` supports Python virtual environments for Python task execution. [#13849](https://github.com/vercel/turborepo/pull/13849)

### uv workspace exclusions

(2026-11-turbo-release-notes) In 2.11.11, uv workspace discovery keeps workspace members nested under excluded directories. [#14894](https://github.com/vercel/turborepo/pull/14894)

### Affected detection for uv lockfile changes

(github-releases) Turborepo `2.10.13-canary.1` scopes the effect of `uv.lock` changes to the workspace packages affected by the lockfile diff. [#13850](https://github.com/vercel/turborepo/pull/13850)

### pytest task discovery

(2.10.10) Turborepo can now discover pytest tasks in Python projects.

### Dependency-driven Python quality tasks

(2026-09-turbo-release-notes-2) Turborepo derives native Python quality tasks from the project's declared tooling dependencies. The inferred tasks participate in the task graph and their inputs contribute to the cache key. [#13669](https://github.com/vercel/turborepo/pull/13669) · [#13672](https://github.com/vercel/turborepo/pull/13672) · [#13674](https://github.com/vercel/turborepo/pull/13674) · [#13676](https://github.com/vercel/turborepo/pull/13676)

### Native uv tool task caching

(2.10.11) Turborepo now caches native uv tool tasks, so a later run can reuse a cached result when the task hash matches.

### uv task diagnostics

(github-releases) Turborepo `2.10.13-canary.1` explains why uv task caching is disabled and reports failures when probing uv's identity. [#13852](https://github.com/vercel/turborepo/pull/13852) · [#13853](https://github.com/vercel/turborepo/pull/13853)

## Experimental native Go workspaces and tasks

### Experimental native Go workspaces

(2026-09-turbo-release-notes-1) Go workspace packages and native Go tasks can participate in Turborepo's graphs, change detection, run summaries, and pruning. Go task caching tracks task inputs and outputs, external dependency resolution, and the Go toolchain environment. [#13955](https://github.com/vercel/turborepo/pull/13955) · [#13957](https://github.com/vercel/turborepo/pull/13957) · [#13958](https://github.com/vercel/turborepo/pull/13958) · [#13963](https://github.com/vercel/turborepo/pull/13963)

### Native Go task behavior

(2026-09-turbo-release-notes-2) Turborepo derives short names for Go workspace packages and runs formatting and verification per module. Go binary outputs follow Go's default output paths. [#14086](https://github.com/vercel/turborepo/pull/14086) · [#14070](https://github.com/vercel/turborepo/pull/14070) · [#14072](https://github.com/vercel/turborepo/pull/14072) · [#14079](https://github.com/vercel/turborepo/pull/14079)

### Secondary Go workspace files

(2026-09-turbo-release-notes-2) Starting in 2.11.4, Turborepo rejects a secondary `go.work` only if Go reads it for a workspace member. [#14183](https://github.com/vercel/turborepo/pull/14183)

## Local microfrontend development

### Local microfrontend proxy

(2.6.0) Put `microfrontends.json` in the parent app and run `turbo dev`. In this example, the proxy at `http://localhost:3024` sends `/docs` and its subpaths to port 3001 and all other requests to port 3000.

```json
{
  "$schema": "https://turborepo.dev/microfrontends/schema.json",
  "applications": {
    "web": {
      "development": { "local": 3000 }
    },
    "docs": {
      "development": { "local": 3001 },
      "routing": [{ "paths": ["/docs", "/docs/:path*"] }]
    }
  }
}
```

### Microfrontend proxy selection

(2.6.0) If `@vercel/microfrontends` is installed in the repository, Turborepo automatically uses the proxy provided by that package for local development.

### Root microfrontend configuration

(2.7.0) The installed microfrontend proxy package supports placing `microfrontends.json` at the workspace root.

### Local microfrontend routing

(2026-10-turbo-release-notes) Negative lookaheads in microfrontend routes now match the same paths in the local proxy as in production. [#13496](https://github.com/vercel/turborepo/pull/13496)
