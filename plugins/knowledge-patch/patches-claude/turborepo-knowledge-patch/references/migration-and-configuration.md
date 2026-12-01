# Migration and configuration

## Migrate deprecated commands and flags

### Daemon-free execution

`turbo run` and `turbo watch` now run without the daemon. Remove the deprecated `--daemon` and `--no-daemon` flags, `TURBO_DAEMON` environment variable, and `daemon` configuration key. (2.9.0)

### Run and cache flags

Migrate `--parallel` workflows to `persistent` tasks and `with` dependencies. Use `--cache=local:r,remote:r` for `--no-cache`, `--cache=remote:rw` for `--remote-only` or `TURBO_REMOTE_ONLY`, and `--cache=local:rw,remote:r` for `--remote-cache-read-only` or `TURBO_REMOTE_CACHE_READ_ONLY`. (2.9.0)

### Prune scope and scan deprecations

Use a positional package name such as `turbo prune web` in places that pass the deprecated `turbo prune --scope=web` flag. (2.9.0)

`turbo scan` now emits a deprecation warning. (2.9.0)

### Removed cache integrations

Turborepo no longer uses incremental task caching. (2.10.12)

Turborepo 2.11.3 removes the experimental embedded `sccache` integration that used Remote Cache as a backend for Cargo compilation. [#13288](https://github.com/vercel/turborepo/pull/13288) · [#13293](https://github.com/vercel/turborepo/pull/13293) · [#14110](https://github.com/vercel/turborepo/pull/14110) (2026-09-turbo-release-notes-2)

## Configure schemas, inheritance, and tasks

### Installed and hosted schemas

Point `$schema` in the root `turbo.json` at the installed `turbo` package to match editor validation and completion to your Turborepo version. Resolve the path from the config file, for example `../../node_modules/turbo/schema.json` in a nested package config. (2.4.0)

```json
{
  "$schema": "./node_modules/turbo/schema.json"
}
```

Starting with 2.7.6, documentation snapshots are hosted on release-specific subdomains, such as `https://v2-7-6.turborepo.dev/docs`. When using a hosted `$schema` in `turbo.json`, use the subdomain for your installed version. (2.8.0)

### Migration codemods

`npx @turbo/codemod migrate` updates an existing versioned `$schema` reference during an upgrade. (2.6.0)

The migration codemod handles package manager catalogs when upgrading Turborepo. Its transforms also accept `turbo.jsonc`. (2.10.0)

### JSONC and trailing commas

`turbo.json` accepts trailing commas. (2.6.0)

```jsonc
{
  "tasks": {
    "build": {
      "outputs": ["dist/**"],
    },
  },
}
```

Turborepo now discovers `turbo.jsonc` in individual workspace packages, so a package can use JSONC for its local task configuration. [#13875](https://github.com/vercel/turborepo/pull/13875) (2026-09-turbo-release-notes-1)

### Package configuration inheritance

List a workspace package by name in a package's `extends` array to inherit tasks from that package's `turbo.json`. This `apps/docs/turbo.json` inherits from the root configuration and the configuration of the `web` package. (2.7.0)

```json
{
  "extends": ["//", "web"]
}
```

Start an array with `$TURBO_EXTENDS$` to keep inherited entries and append local ones. The associated future flag is `turboExtendsKeyword`. This package configuration adds `.next/**` to the root build outputs. (2.7.0)

```json
{
  "extends": ["//"],
  "tasks": {
    "build": {
      "outputs": ["$TURBO_EXTENDS$", ".next/**"]
    }
  }
}
```

### Global configuration and future flags

Enable `futureFlags.globalConfiguration` to move repository-wide settings under a top-level `global` object in `turbo.json`. Future flags can be enabled individually and affect the global hash. (2.9.0)

```json
{ "futureFlags": { "globalConfiguration": true } }
```

### Task descriptions and tags

Set `description` on a task in `turbo.json` to record its purpose alongside its configuration. The field is informational and leaves task execution unchanged. (2.8.0)

```json
{
  "tasks": {
    "build": {
      "description": "Compiles TypeScript and bundles the application"
    }
  }
}
```

Turborepo 2.11.6 adds task tags that participate in configuration inheritance. The CLI can select tasks by tag, and `turbo query` exposes tags and supports filtering both tasks and packages by tag. [#14342](https://github.com/vercel/turborepo/pull/14342) · [#14343](https://github.com/vercel/turborepo/pull/14343) · [#14344](https://github.com/vercel/turborepo/pull/14344) · [#14345](https://github.com/vercel/turborepo/pull/14345) (2026-10-turbo-release-notes)

### Configuration directory resolution

Turborepo resolves a relative `TURBO_CONFIG_DIR_PATH` to an absolute path before validating it. (2.7.0)

## Provision tools with experimental repository setup

### Setup policy and native version declarations

Turborepo 2.11.8 introduces `turbo setup` behind a future flag. In 2.11.9, setup policy belongs in the root `turbo.json` and accepts CLI overrides. [#14361](https://github.com/vercel/turborepo/pull/14361) · [#14385](https://github.com/vercel/turborepo/pull/14385) · [#14541](https://github.com/vercel/turborepo/pull/14541) · [#14663](https://github.com/vercel/turborepo/pull/14663) (2026-10-turbo-release-notes)

Setup resolves Node.js and JavaScript package managers from native version declarations, including independently pinned npm, modern and classic Yarn, and Bun. It also reads Go toolchain declarations, root Rust toolchain files, and root uv and Python version requests. Bun-only repositories can omit the Node.js declaration. [#14378](https://github.com/vercel/turborepo/pull/14378) · [#14382](https://github.com/vercel/turborepo/pull/14382) · [#14437](https://github.com/vercel/turborepo/pull/14437) · [#14560](https://github.com/vercel/turborepo/pull/14560) · [#14553](https://github.com/vercel/turborepo/pull/14553) · [#14550](https://github.com/vercel/turborepo/pull/14550) · [#14547](https://github.com/vercel/turborepo/pull/14547) · [#14552](https://github.com/vercel/turborepo/pull/14552) · [#14658](https://github.com/vercel/turborepo/pull/14658) (2026-10-turbo-release-notes)

### Managed commands and setup requirements

`turbo run` and `turbo watch` activate tools provisioned by setup. Use `turbo exec` to run a standalone command in the managed environment. Before its removal in 2.11.11, the `verify-system` policy let setup lock and verify existing system Node.js and pnpm for repository commands. [#14711](https://github.com/vercel/turborepo/pull/14711) · [#14779](https://github.com/vercel/turborepo/pull/14779) · [#14568](https://github.com/vercel/turborepo/pull/14568) · [#14664](https://github.com/vercel/turborepo/pull/14664) · [#14713](https://github.com/vercel/turborepo/pull/14713) (2026-10-turbo-release-notes)

Turborepo 2.11.11 removes the `verify-system` policy from `turbo setup` and drops the requirement to Git-ignore `.turbo/` before running setup. [#14821](https://github.com/vercel/turborepo/pull/14821) · [#14822](https://github.com/vercel/turborepo/pull/14822) (2026-11-turbo-release-notes)

Starting in 2.11.12, a managed run resolves the package manager separately for each task. [#15009](https://github.com/vercel/turborepo/pull/15009) (2026-11-turbo-release-notes)

### Toolchain locks, readiness checks, and repair

`turbo setup` can create or reconcile `turbo.lock`, explicitly refresh its selections, and reinstall tools from the existing lock. Frozen setup in CI uses the locked selections, while `turbo setup --no-lock` provisions clone-local selections that plain `turbo run` can use and hash. [#14473](https://github.com/vercel/turborepo/pull/14473) · [#14474](https://github.com/vercel/turborepo/pull/14474) · [#14475](https://github.com/vercel/turborepo/pull/14475) · [#14492](https://github.com/vercel/turborepo/pull/14492) · [#14486](https://github.com/vercel/turborepo/pull/14486) · [#14729](https://github.com/vercel/turborepo/pull/14729) (2026-10-turbo-release-notes)

Run `turbo setup --check` to verify installed tool readiness without changing the installation. Setup can also report what a first or refreshed lock would select, and plans and checks can report locked dependency actions. [#14467](https://github.com/vercel/turborepo/pull/14467) · [#14644](https://github.com/vercel/turborepo/pull/14644) · [#14571](https://github.com/vercel/turborepo/pull/14571) · [#14724](https://github.com/vercel/turborepo/pull/14724) (2026-10-turbo-release-notes)

Turborepo 2.11.11 verifies managed tools during setup. A plain `turbo setup` repairs managed installations with a missing executable. [#14911](https://github.com/vercel/turborepo/pull/14911) · [#14954](https://github.com/vercel/turborepo/pull/14954) (2026-11-turbo-release-notes)

### Dependency installation and lifecycle scripts

Plain `turbo setup` provisions tools and reports skipped dependency installs. When dependency setup is requested, it can install locked npm, pnpm, Yarn, and Bun dependencies, sync a uv workspace from `uv.lock`, and prefetch Cargo dependencies or Go modules. Use native package-manager configuration for lifecycle scripts. The setup-specific lifecycle controls were removed in 2.11.9. [#14650](https://github.com/vercel/turborepo/pull/14650) · [#14721](https://github.com/vercel/turborepo/pull/14721) · [#14726](https://github.com/vercel/turborepo/pull/14726) · [#14733](https://github.com/vercel/turborepo/pull/14733) · [#14734](https://github.com/vercel/turborepo/pull/14734) · [#14735](https://github.com/vercel/turborepo/pull/14735) · [#14736](https://github.com/vercel/turborepo/pull/14736) · [#14737](https://github.com/vercel/turborepo/pull/14737) · [#14816](https://github.com/vercel/turborepo/pull/14816) · [#14818](https://github.com/vercel/turborepo/pull/14818) (2026-10-turbo-release-notes)

In 2.11.12, run `turbo setup --verbose` for more setup output. When dependency installation is enabled, setup runs the dependency installs in parallel. [#15015](https://github.com/vercel/turborepo/pull/15015) · [#15017](https://github.com/vercel/turborepo/pull/15017) (2026-11-turbo-release-notes)

### Download sources and shared tool storage

Setup honors proxy and certificate settings and accepts credential-free download mirrors in the root policy. Offline setup can use verified tool artifacts from the shared download cache and install locked dependencies from native package-manager caches. [#14379](https://github.com/vercel/turborepo/pull/14379) · [#14545](https://github.com/vercel/turborepo/pull/14545) · [#14700](https://github.com/vercel/turborepo/pull/14700) · [#14535](https://github.com/vercel/turborepo/pull/14535) · [#14540](https://github.com/vercel/turborepo/pull/14540) · [#14759](https://github.com/vercel/turborepo/pull/14759) (2026-10-turbo-release-notes)

Setup in 2.11.11 keeps per-repository state in the user store and shares installed tools across repositories in a content-addressed store that replaces the setup artifact cache. On macOS, managed tools live under `~/.local/share`. The shared store's automatic cleanup was removed before release. [#14920](https://github.com/vercel/turborepo/pull/14920) · [#14921](https://github.com/vercel/turborepo/pull/14921) · [#14923](https://github.com/vercel/turborepo/pull/14923) · [#14951](https://github.com/vercel/turborepo/pull/14951) · [#14952](https://github.com/vercel/turborepo/pull/14952) (2026-11-turbo-release-notes)

### Additional tools and platform support

Declare additional downloadable tools in the root setup policy to lock their artifacts alongside the native toolchains. Setup installs the binaries and makes them available to `turbo run` and `turbo exec`. [#14574](https://github.com/vercel/turborepo/pull/14574) · [#14575](https://github.com/vercel/turborepo/pull/14575) · [#14581](https://github.com/vercel/turborepo/pull/14581) · [#14706](https://github.com/vercel/turborepo/pull/14706) (2026-10-turbo-release-notes)

Linux setup selects artifacts for the host's libc. Managed provisioning supports native Windows x64, and setup rejects Windows ARM64 hosts even when the x64 CLI runs under emulation. [#14637](https://github.com/vercel/turborepo/pull/14637) · [#14584](https://github.com/vercel/turborepo/pull/14584) · [#14672](https://github.com/vercel/turborepo/pull/14672) (2026-10-turbo-release-notes)

### Shell activation and pruned workspaces

The shell hook activates managed tools in Bash, Zsh, fish, and PowerShell. Starting in 2.11.9, Unix shell-hook installation is opt-in. [#14603](https://github.com/vercel/turborepo/pull/14603) · [#14606](https://github.com/vercel/turborepo/pull/14606) · [#14813](https://github.com/vercel/turborepo/pull/14813) (2026-10-turbo-release-notes)

`turbo prune` carries setup lock declarations into the pruned workspace, where `turbo setup` can run without a Git repository. [#14459](https://github.com/vercel/turborepo/pull/14459) · [#14639](https://github.com/vercel/turborepo/pull/14639) (2026-10-turbo-release-notes)

## Install and update the CLI

### Platform packages and standalone installation

Platform binaries are now published as `@turbo/<platform>` packages. The Node launcher still recognizes legacy unscoped platform packages. (2.9.0)

Download a standalone `turbo` archive from the release for the version you want to install the CLI without npm. [2.11.5 release](https://github.com/vercel/turborepo/releases/tag/v2.11.5) · [#14322](https://github.com/vercel/turborepo/pull/14322) (2026-09-turbo-release-notes-3)

Turborepo publishes installer URLs for standalone installs with `curl | bash`. [#14325](https://github.com/vercel/turborepo/pull/14325) (2026-09-turbo-release-notes-3)

Rerun the standalone installer to upgrade an existing installation. The POSIX installer also has an uninstall mode. [#14330](https://github.com/vercel/turborepo/pull/14330) · [#14636](https://github.com/vercel/turborepo/pull/14636) (2026-10-turbo-release-notes)

Starting in 2.11.11, the standalone installers support installing the canary version of Turborepo. [#14908](https://github.com/vercel/turborepo/pull/14908) (2026-11-turbo-release-notes)

### Automatic CLI downloads

When Turborepo downloads a CLI version automatically, it uses the repository's package manager. Corepack package-manager pins with SHA-224 integrity hashes are accepted. [#14360](https://github.com/vercel/turborepo/pull/14360) · [#14640](https://github.com/vercel/turborepo/pull/14640) (2026-10-turbo-release-notes)

### Android support

Turborepo runs on Android through Termux. (2.10.8)
