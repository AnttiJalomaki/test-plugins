# Migration and Dependency-Build Security

Guidance is grouped by task. Parenthesized labels identify source batches;
explicit release qualifications in the guidance distinguish changed behavior.

## Upgrade prerequisites and migration

### Convert v6 lockfiles with pnpm 9 (2025-01)

Use pnpm 9 to convert a v6 lockfile to v9 before upgrading to pnpm 10, which removed this conversion.

### Standalone executable support for glibc 2.26 (2025-08)

The standalone pnpm executable runs on Linux with glibc 2.26 again.

### Runtime requirements (11.0.0)

pnpm itself is now distributed as pure ESM and requires Node.js 22 or later. The Linux standalone executable requires glibc 2.27 or later.

### Native registry commands (11.0.0)

pnpm implements `publish`, `view`, `login`, `logout`, `deprecate`, `unpublish`, `dist-tag`, `version`, `search`, `star`, `unstar`, `stars`, `whoami`, `ping`, `docs`, and `home` directly. The former npm CLI passthroughs `access`, `bugs`, `edit`, `issues`, `owner`, `prefix`, `profile`, `pkg`, `repo`, `set-script`, `team`, `token`, and `xmas` now error.

### Package server command removed (11.0.0)

`pnpm server` is no longer available.

### Migration codemod and runtime declarations (migration-10-to-11; migration)

**migration-10-to-11:**

Run the codemod from your project directory to migrate pnpm settings and update `packageManager` to the target pnpm 11 version. The codemod carries existing CVE IDs into `auditConfig.ignoreGhsas` for manual conversion.

```sh
pnpx codemod run pnpm-v10-to-v11
```

**migration:**

This codemod also applies when upgrading directly from pnpm 10 to pnpm 12. pnpm 12 retains the configuration changes introduced in pnpm 11.

**migration:**

The codemod moves `useNodeVersion` to `devEngines.runtime` in the root `package.json`. If a workspace member used `executionEnv.nodeVersion`, declare `devEngines.runtime` in that member's `package.json` manually.

### pnpm installation without build scripts (2026-09)

In 12.3.3, the npm-distributed pnpm can run through Node.js when its install scripts were skipped. The fallback runs from a shell on macOS and is unavailable on Windows.

### Upgrading older pnpm installations (github-releases)

On POSIX, pnpm 12.2.1 restores the extensionless executable target that pnpm 12.1 and older need to upgrade to newer 12.x releases. When pnpm 11 installs pnpm 12.3.2 through its version store, allow the wrapper's lifecycle script to install the native binary.

### Native binary platforms (2026-09-pnpm-release-notes-1)

pnpm 12.4.0 adds Android arm64 and x64, FreeBSD x64, and Linux ppc64le, s390x, and glibc riscv64 builds. FreeBSD startup is fixed in 12.4.2.

### Standalone pnpm on ARM64 musl Linux (2026-09-pnpm-release-notes-3)

In 11.28.1, `@pnpm/exe` drops its ARM64 musl Linux binary. On that platform, install with `npm install -g pnpm` or use pnpm 12.

### Install pnpm in a WebContainer (2026-10-pnpm-release-notes-1)

From 12.9.1, install `@pnpm/wasm` with npm inside a WebContainer to get the `pnpm` command. The WebAssembly build ships in that package.

### Standalone Node.js and TLS trust (2026-10-pnpm-release-notes-2)

The 11.28.8 standalone `@pnpm/exe` builds embed Node.js 26.12.1, and the 10.34.8 standalone executables embed Node.js 24.22.1. Both releases inherit the October 2026 Node.js distrust of affected certificate authority intermediates.

## Install defaults and dependency build settings

### Dependency build settings and their replacements (2025-01; 2025-10; 2025-12; 11.0.0)

**2025-01:**

Dependency install scripts are blocked by default. Use `pnpm.onlyBuiltDependencies` to allow specific packages, or restore the pre-v10 behavior by setting `pnpm.neverBuiltDependencies` to an empty array in `package.json`.

```json
{
  "pnpm": {
    "neverBuiltDependencies": []
  }
}
```

**2025-01:**

In pnpm 10.1, `pnpm.ignoredBuiltDependencies` in `package.json` skips build scripts for the listed packages and suppresses notices about their skipped builds.

```json
{
  "pnpm": {
    "ignoredBuiltDependencies": ["fsevents"]
  }
}
```

**2025-10:**

In pnpm 10.19, `onlyBuiltDependencies` can allow postinstall scripts for specific versions of a dependency. Put the exact version after `@` and use `||` to list multiple exact versions in one entry.

```yaml
onlyBuiltDependencies:
  - nx@21.6.4 || 21.6.5
  - esbuild@0.25.1
```

**2025-12:**

In pnpm 10.26, `allowBuilds` is the preferred replacement for `onlyBuiltDependencies` and `ignoredBuiltDependencies`. In `pnpm-workspace.yaml`, map package names or version-qualified matchers to `true` to allow build scripts or `false` to deny them.

```yaml
allowBuilds:
  esbuild: true
  core-js: false
  nx@21.6.4 || 21.6.5: true
```

**11.0.0:**

Migrate `onlyBuiltDependencies`, `onlyBuiltDependenciesFile`, `neverBuiltDependencies`, `ignoredBuiltDependencies`, and `ignoreDepScripts` to `allowBuilds` in `pnpm-workspace.yaml`.

### Fail installs with unreviewed dependency builds (2025-02)

Enable `strict-dep-builds` to make installation exit with a nonzero status when any dependency has an unreviewed build script.

```ini
strict-dep-builds=true
```

### Allow all dependency build scripts (2025-04)

Set `dangerouslyAllowAllBuilds` to run dependency build scripts without individual approvals. Set it globally with `pnpm config set` or enable it for one install with `--dangerously-allow-all-builds`.

```sh
pnpm config set dangerouslyAllowAllBuilds true
pnpm install --dangerously-allow-all-builds
```

### Build previously skipped dependencies after approval (2025-12)

In pnpm 10.25, `pnpm install` runs any pending builds for dependencies you've added to `onlyBuiltDependencies`, including dependencies that were already installed.

### Install and build defaults (11.0.0)

`minimumReleaseAge` now defaults to 1440 minutes and `minimumReleaseAgeStrict` defaults to `false`. `blockExoticSubdeps`, `strictDepBuilds`, and `optimisticRepeatInstall` now default to `true`, and `verifyDepsBeforeRun` defaults to `install`.

### Set build approvals in a pnpmfile (2026-01-02)

From pnpm 10.29, `allowBuilds` takes effect when set by `hooks.updateConfig` in `.pnpmfile.cjs`.

### Invalid build permission settings fail (2026-09-pnpm-release-notes-4)

In 11.28.3, `allowBuilds` must be a mapping with boolean or string values. An invalid value or a non-mapping setting fails with `ERR_PNPM_INVALID_ALLOW_BUILDS`.

### Keep explicit build denials (2026-10-pnpm-release-notes-1)

In 12.12.0, `allowBuilds` entries set to `false` block those packages' build scripts even with `dangerouslyAllowAllBuilds: true`.

## Approve or deny builds during installation

### Save build decisions with add and install (2025-02; 2026-03; 2026-09-pnpm-release-notes-3)

**2025-02:**

With `pnpm add`, `--allow-build` allows the named dependency to build during installation and saves it to `pnpm.onlyBuiltDependencies` in `package.json` for future installs.

```sh
pnpm --allow-build=esbuild add bundle
```

**2026-03:**

In pnpm 10.31, `pnpm add` saves approvals passed with `--allow-build` as `true` entries under `allowBuilds` in `pnpm-workspace.yaml`.

```sh
pnpm --allow-build=esbuild add esbuild
```

**2026-09-pnpm-release-notes-3:**

In 12.7.0, `pnpm install --allow-build` allows or denies dependency lifecycle scripts and saves the decisions in `allowBuilds` in `pnpm-workspace.yaml`.

```sh
pnpm install --allow-build=esbuild
pnpm install --allow-build='!native-addon'
```

### Approve all pending builds without prompts (2026-03)

In pnpm 10.32, `--all` approves every pending dependency build in one non-interactive invocation.

```sh
pnpm approve-builds --all
```

### Approve or deny named builds (11.0.0)

Pass package names to `pnpm approve-builds` for non-interactive approval. Prefix a name with `!` to deny its build.

```sh
pnpm approve-builds esbuild '!core-js'
```

### Manifest writes on unapproved builds (2026-08-2)

In 12.1, `pnpm add`, `pnpm update`, and `pnpm remove` save the requested manifest changes before exiting with `ERR_PNPM_IGNORED_BUILDS`.

### Set build decisions before approval is pending (2026-09-pnpm-release-notes-1)

In 11.26 and 12.4, `pnpm add --allow-build='!native-addon' native-addon` records a denial, including with a global install. Named `pnpm approve-builds` decisions are saved even when the package has no pending build, with a warning in that case.

### Non-interactive build approval entries (2026-09-pnpm-release-notes-2)

In 11.28, installs in CI or without a terminal leave `pnpm-workspace.yaml` free of new undecided `allowBuilds` placeholders. Interactive installs still write them.

### Review explicit permission grants (2026-11-pnpm-release-notes-2)

In 12.24.0, `pnpm approve <pkg>` asks which permissions to grant when the package has no pending request, so configure `permissions` or use `pnpm approve-builds` for advance build grants in CI. When pending approvals require a prompt, `pnpm approve-builds` in 11.28.13 and 12.22.0 and `pnpm approve` in 12.22.0 fail in CI or without a terminal unless given package arguments or `--all`.

## Git builds, patched scripts, and implicit native builds

### Build approval for Git dependencies (2025-12)

In pnpm 10.26, a Git dependency's `prepare` script runs during installation only if the package is approved through `onlyBuiltDependencies` or `allowBuilds`. Git dependency builds also honor `dangerouslyAllowAllBuilds` in pnpm 10.27.

### Approve Git builds by repository URL (11.10-11.17)

Set the repository URL to `true` under `allowBuilds` in `pnpm-workspace.yaml`, leaving off the resolved commit to approve builds across branch updates. Git-hosted artifacts require a repository match even when their package name already has an approval.

### Build scripts added by patches (2026-09-pnpm-release-notes-1)

From 12.4, a patch that adds build scripts or `binding.gyp` makes the dependency eligible to build. The usual build approval applies.

### Isolate packages that run lifecycle scripts (2026-09-pnpm-release-notes-3)

In 12.7.0, pnpm imports packages that run lifecycle scripts into the virtual store without hard links to the source files. Edits to those installed files are isolated from the injected workspace source or package store.

### Disable the implicit node-gyp build (2026-09-pnpm-release-notes-3)

In 12.7.0, a dependency with a `binding.gyp` file can set `"gypfile": false` in its manifest to suppress the generated `node-gyp rebuild` install script and its `allowBuilds` approval requirement.

### Package-manager pins in Git dependencies (2026-09-pnpm-release-notes-4)

In 12.8.2, Git-hosted dependencies honor `pmOnFail`. The `download` setting allows fetching the dependency's pinned pnpm for preparation. Other values use the running pnpm.

### Build Git dependencies in each install location (2026-10-pnpm-release-notes-3)

In 12.16.0, pnpm builds an approved Git dependency in each new install location, such as a new global virtual store slot or fresh `node_modules`, even when its source is already cached. It restores build output from the side-effects cache when available.

### Approve a Git repository across updates (2026-11-pnpm-release-notes-2)

In 12.24.0, press `R` on a Git dependency in the `pnpm approve` prompt to approve its repository across commits. You can also pass the package name and repository URL without a commit, and an invalid selector for a pending Git dependency fails and lists valid selectors.

## Build permissions for temporary and global commands

### Build permissions and policies for temporary commands (2025-02; 2026-09-pnpm-release-notes-1; 2026-11-pnpm-release-notes-2)

**2025-02:**

`pnpm dlx` and `pnpm create` allow the package they execute to run its postinstall scripts by default. To allow one of its dependencies to build for that invocation, pass `--allow-build`.

```sh
pnpm --allow-build=esbuild dlx bundle
```

**2026-09-pnpm-release-notes-1:**

In 12.5, `pnpm dlx` and `pnx` prompt in interactive terminals to approve dependency build scripts, including pending builds on cached packages. For non-interactive use, pass `--allow-build`.

**2026-11-pnpm-release-notes-2:**

In 11.28.13 and 12.22.0, `pnpm dlx --allow-build='!native-addon' <command>` denies that package's build even when it is the executed package and excludes it from approval prompts. The dlx cache respects active `overrides`, `packageExtensions`, `minimumReleaseAge`, `trustPolicy`, `trustLockfile`, and `blockExoticSubdeps`, and 12.22.0 stops applying `overrides`, `packageExtensions`, and `blockExoticSubdeps` from local workspace YAML.

### Approve builds for global dependencies (2025-02; release-blog)

**2025-02:**

Run `pnpm approve-builds --global` to allow dependencies of globally installed packages to run their postinstall scripts.

**release-blog:**

pnpm 11.24 restores this command for approving dependency build scripts in isolated global installs.

## Dependency permissions and agent skills

### Install agent skills from dependencies (2026-10-pnpm-release-notes-1)

In 12.11.0, `pnpm install` links agent skills shipped by direct dependencies under `skills/<name>/SKILL.md` once you approve them with `pnpm approve`. Set `skills.dirs` to choose their destination directories.

### Manage dependency permissions (2026-10-pnpm-release-notes-1)

In 12.11.0, the `build` capability in `permissions` takes precedence over `allowBuilds`. `pnpm permissions` lists grants, denials, and pending approvals, `pnpm approve` reviews builds and skills together, and `pnpm approve-builds` writes to `permissions` when it is present in `pnpm-workspace.yaml`, with `allowBuilds` as the fallback.

### Approve individual agent skills (2026-11-pnpm-release-notes-1)

In 12.18.0, `pnpm approve` prompts for individual skills when a dependency ships several, records the selection as a list under `permissions.<pkg>.skills`, and excludes the unselected skills from later approval prompts. The first approval also prompts for `skills.dirs`, and install discovers skills up to three directory levels below `skills/`.

### Agent skill link names (2026-11-pnpm-release-notes-1)

In 12.18.0, the next install replaces package-prefixed skill links with the skill name alone, for example `.claude/skills/auth`. Conflicts use `pnpm-<package>-<skill>`, and each skill directory's `.gitignore` records the generated links under `# pnpm`.

### Agent skills from global and local packages (2026-11-pnpm-release-notes-2)

From 12.24.0, global installs can link approved skills into skill directories under your home directory and `pnpm approve -g` reviews global builds and skills. Interactive `pnpm add -g` and `pnpm update -g` also prompt for pending skills from 12.25.0. In 12.22.0, install and approval gained skill discovery for direct `workspace:*`, `link:`, and local directory `file:` dependencies.

### Warn about unused permissions (2026-11-pnpm-release-notes-2)

In 12.24.0, a full install resolution warns about locally declared permissions that match no dependency and keeps the entries for later installs. Set `permissions.unused: ignore` alongside `permissions.rules` to silence the warning.
