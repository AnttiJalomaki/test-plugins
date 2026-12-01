# CLI, Scripts, and Runtimes

Guidance is grouped by task. Parenthesized labels identify source batches;
explicit release qualifications in the guidance distinguish changed behavior.

## Command dispatch, flags, and output

### Forward arguments with pnpm test (2025-01)

`pnpm test --watch` passes `--watch` directly to the test script, matching `pnpm run test --watch`.

### Run workspace root commands with scripts ignored (2025-05-06)

In pnpm 10.11, `pnpm run` can run commands from the workspace root with `ignoreScripts: true`.

### Option placement for pnpm dlx (2025-07)

In pnpm 10.14, put pnpm options after `dlx` and before the executable name or the `--` separator.

```sh
pnpm dlx --package=typescript -- tsc --version
```

### Check Node.js compatibility on cached creates (2025-08)

`pnpm create` checks whether the current Node.js version is supported even when it reuses a cached package.

### Filter dependencies with finder functions (2025-09)

In pnpm 10.16, define named `finders` in `.pnpmfile.cjs` and select one with `--find-by=<name>` in `pnpm list` or `pnpm why`. A finder can inspect `ctx.readManifest()` and return `true` for a match, `false` to skip it, or a string to match and annotate the output.

```js
module.exports = {
  finders: {
    react17: (ctx) => {
      const manifest = ctx.readManifest();
      return manifest.peerDependencies?.react === "^17.0.0"
        ? `license: ${manifest.license}`
        : false;
    },
  },
};
```

```sh
pnpm why --find-by=react17
```

### List dependencies from the lockfile (2025-11)

In pnpm 10.23, run `pnpm list --lockfile-only` to inspect dependencies recorded in the lockfile without installing `node_modules`.

### Alias notation in dependency reports (2025-11)

In pnpm 10.23, `pnpm list` and `pnpm why` include the `npm:` protocol when displaying aliases, such as `foo npm:is-odd@3.0.1`.

### Run catalog versions with pnpm dlx (2026-01-02)

In pnpm 10.29, `pnpm dlx` and `pnpx` can use versions from workspace catalogs. This command uses the default catalog entry for `shx`.

```sh
pnpm dlx shx@catalog:
```

### Repeated subtrees in dependency reports (2026-01-02)

In pnpm 10.29, `pnpm list` and `pnpm why` deduplicate repeated subtrees in their output.

### Read pnpm why from the queried dependency (2026-01-02)

In pnpm 10.30, `pnpm why` puts the queried package at the root of the tree and follows its dependents back to the workspace roots.

### Script banners move to stderr (11.0.0)

The `$ command` banner now goes to stderr, leaving stdout available for the script's output.

### Short CLI flags (11.0.0)

`-F` is an alias for `--filter`. Inside `pnpm add`, `-d` means `--save-dev`, `-p` means `--save-prod`, `-o` means `--save-optional`, and `-e` means `--save-exact`.

### Package scripts take precedence over built-in commands (migration-10-to-11)

If `package.json` defines a script named `clean`, `setup`, `deploy`, or `rebuild`, `pnpm <name>` runs that script. Use `pnpm pm <name>` to invoke the built-in command.

```sh
pnpm pm clean
```

### Store and config reporter output goes to stderr (11.6-11.9)

Scripts can capture stdout from `pnpm store` and `pnpm config` subcommands without including reporter messages.

### Print the package prefix (11.10-11.17)

`pnpm prefix` prints the current package prefix directory. Use `pnpm prefix --global` (or `-g`) for the global prefix directory.

### Global path commands in scripts (2026-08)

`pnpm root -g` and `pnpm bin -g` send warnings to stderr so scripts can capture the path on stdout. pnpm 12 supports both `pnpm root -g` and `pnpm prefix -g`.

### Suppress install progress (2026-09-pnpm-release-notes-2)

In 12.6, `--no-progress` or `progress: false` hides dependency and download progress lines. Warnings, lifecycle output, and the dependency summary still appear.

### List workspace modules as one JSON array (2026-09-pnpm-release-notes-2)

In 12.6, `pnpm -r list --json` emits a single array even with `sharedWorkspaceLockfile: false`. The `--long` and `--parseable` modes read each selected project's modules directory.

### Run dependency binaries in selected workspace projects (2026-09-pnpm-release-notes-3)

In 12.7.0, `pnpm --filter app eslint` and `pnpm -r eslint` can invoke an installed binary when none of the selected projects declares a script of that name. Explicit `pnpm run` still requires a matching script.

### Default reporter from configuration (2026-09-pnpm-release-notes-3)

In 12.7.0, set `reporter: silent` in `pnpm-workspace.yaml` or global configuration, or use `PNPM_CONFIG_REPORTER=silent`. An explicit `--reporter` takes precedence.

### Script failure reports (2026-10-pnpm-release-notes-2)

In 12.14.0, `pnpm run` with `--reporter=ndjson` emits a JSON record when a script fails. The silent reporter, `--silent`, and `--loglevel=silent` suppress the lifecycle failure message on stderr.

### Command status after a pipe closes (2026-10-pnpm-release-notes-2)

In 12.14.0 and 11.28.7, closing a pipe early, as in `pnpm outdated | head`, lets pnpm finish and return the command's own exit status.

### Install checks footer (2026-11-pnpm-release-notes-2)

From 12.24.0, the install footer collects deprecations, peer issues, unsupported engines and platforms, lifecycle scripts and cached builds, and the lockfile's supply-chain verdict. In CI and piped output, successful scripts that emit no output are silent.

### Inspect declared dependency ranges (2026-11-pnpm-release-notes-2)

In 12.22.0, `pnpm why --ranges <pkg>` shows the range declared by each direct dependent. `pnpm why --json` exposes that range in `requires`.

### Recursive listing order (2026-11-pnpm-release-notes-2)

In 12.22.0, `pnpm list --recursive` lists workspace projects in dependency order. Pass `--no-sort` to keep workspace order.

### Missing scripts and exit status (2026-11-pnpm-release-notes-2)

In 12.22.0, `pnpm test` and its aliases fail with `ERR_PNPM_NO_SCRIPT` in a single-package project without a test script unless `--if-present` is set. In 11.28.13 and 12.22.0, `pnpm run --if-present start` and `pnpm restart --if-present` exit successfully when both the start script and `server.js` are absent.

## Script environments and shells

### Manifest environment variables for scripts (2025-01)

Script environments expose `npm_package_*` variables only for the manifest fields `name`, `version`, `bin`, `engines`, and `config`.

### Package manifest path in scripts (2025-04)

In pnpm 10.10, executed scripts receive the path to their package manifest in `npm_package_json`.

### Retain user-defined lifecycle environment variables (11.6-11.9)

User-set `npm_config_*` environment variables such as `npm_config_platform_arch` now pass through to lifecycle scripts.

### Workspace-relative script shells (2026-09-pnpm-release-notes-1)

In 11.26 and 12.4, relative `scriptShell` paths in workspace configuration resolve from the workspace root, including for scripts in nested projects. Bare command names use `PATH`.

### Parameter expansion in the shell emulator (2026-09-pnpm-release-notes-1)

In 12.4.2, scripts using `shellEmulator` can expand `${VAR}`, `${VAR:-default}`, and `${VAR:+alternative}`.

### Run scripts with a custom modules directory (2026-09-pnpm-release-notes-2)

In 11.28 and 12.6, `pnpm run`, `pnpm exec`, version hooks, and lifecycle scripts find executables and CommonJS plugins in a custom `modulesDir`. In 11.28, set `extendNodePath: false` to disable the CommonJS fallback for symlinked executables.

### Child environments for exec and dlx (2026-09-pnpm-release-notes-3)

In 12.7.0, `pnpm exec` and `pnpm dlx` set `npm_execpath`, `INIT_CWD`, `npm_node_execpath`, and `NODE` when Node.js is available. If Node.js is absent from `PATH`, they clear inherited `NODE` and `npm_node_execpath`.

### Script shell precedence (2026-09-pnpm-release-notes-3)

In 11.28.1, `scriptShell` takes precedence over `shellEmulator` for `pnpm run` and lifecycle scripts when both are configured. pnpm quotes forwarded arguments for the selected shell.

### Launchers and bin shims in Nix builds (2026-09-pnpm-release-notes-4)

In 11.28.3 and 12.8.2, POSIX bin shims and the `pnpm`, `pn`, `pnpx`, and `pnx` launchers work inside Nix builds. Rerun the install to replace existing shims in `node_modules`.

### Load dotenv files before commands (2026-10-pnpm-release-notes-3)

From 12.16.0, repeat the global `--env-file` flag to load multiple files. Later files override earlier files and the existing process environment takes precedence. Loaded values are available to user-level `.npmrc` interpolation and lifecycle scripts. In 12.17.0, parsing follows Node.js and leaves `$VAR` references and Windows path backslashes literal.

```sh
pnpm --env-file .env --env-file .env.local run build
```

### Select the working directory for temporary commands (2026-10-pnpm-release-notes-3)

In 11.28.10 and 12.17.0, `pnx` and `pnpm create` run the child from the directory selected by `--dir` or `--workspace-root`. Without either flag they run it from the invocation directory.

### Run Windows batch shims under Git Bash (2026-10-pnpm-release-notes-3)

In 11.28.10 and 12.17.0, shell shims for `.cmd` and `.bat` binaries run under Git Bash when MSYS argument conversion is disabled, for example with `MSYS_NO_PATHCONV=1` or `MSYS2_ARG_CONV_EXCL='*'`.

## Verify dependencies before commands

### Verify dependencies before running scripts (2025-01)

`verify-deps-before-run` controls what pnpm does when `node_modules` is stale before a script runs. Use `install` to run `pnpm install`, `prompt` to ask before installing, `warn` to print a warning, `error` to fail, or `false` to skip the check.

```ini
verify-deps-before-run=install
```

### Dependency verification with Plug’n’Play (2025-04)

In pnpm 10.9, combining `verifyDepsBeforeRun` with `nodeLinker: pnp` prints a warning because pnpm no longer supports verification with Plug’n’Play.

### Dependency verification after filtered installs (2026-09-pnpm-release-notes-3)

In 11.28.1, any install that `verifyDepsBeforeRun` triggers for a filtered `pnpm run` or `pnpm exec` is limited to the selection and its dependencies. In 11.28.2 and 12.8.1, the check uses the installed dependencies of the selected projects to validate the lockfile, so a newer lockfile timestamp alone does not trigger a reinstall.

### Run commands in projects with nothing to install (2026-09-pnpm-release-notes-3)

In 11.28.2 and 12.8.1, `pnpm run` and `pnpm exec` can run in a never-installed project without creating `node_modules` or `pnpm-lock.yaml` if it has no dependencies, no peers that `autoInstallPeers` would install, and no install lifecycle scripts.

### Verify dependencies before running commands (2026-10-pnpm-release-notes-1)

In 11.28.4, `pnpm run` and `pnpm exec` warn and continue if the install started by `verifyDepsBeforeRun` fails. In 11.28.5 and 12.10.0, they forward `--config.*` flags to that install.

### Dependency checks before running commands (2026-10-pnpm-release-notes-2)

In 11.28.7, `verifyDepsBeforeRun` detects edits that preserve timestamps and validates the selected project's linked workspace dependencies, including ones an earlier filtered install skipped. With `verifyDepsBeforeRun: install`, `run`, `exec`, and `restart` forward install flags such as `--offline`, `--ignore-scripts`, and `--lockfile-dir` to the triggered install.

### Check for a missing lockfile before running (2026-11-pnpm-release-notes-2)

In 12.25.0, with `verifyDepsBeforeRun` enabled, a missing lockfile counts as stale dependencies for `pnpm run` and `pnpm exec`. The `install` action restores it before running the command, and the `error` action refuses to run.

## Lifecycle scripts and required scripts

### Required scripts in workspace configuration (2026-01-02)

From pnpm 10.28, declare `requiredScripts` at the top level of `pnpm-workspace.yaml`.

```yaml
requiredScripts:
  - build
```

### Hidden package scripts (11.0.0)

Scripts whose names start with `.` can only be called from other scripts and are omitted from the `pnpm run` listing.

### Workspace lifecycle ordering (github-releases)

From 11.25 and 12.1, workspace install, rebuild, pack, publish, stage, and lifecycle work can start as soon as its own prerequisites finish, even if unrelated projects in the previous topological group are still running.

### Root preinstall runs before dependency resolution (2026-09-pnpm-release-notes-2)

In 11.28 and 12.6, the root project's `preinstall` runs before pnpm resolves or links dependencies. A guard in this script can abort before modules are populated.

### Lifecycle hooks on production and named installs (2026-09-pnpm-release-notes-2)

In 11.28, an install that excludes development dependencies skips `pnpm:devPreinstall` and `prepare`. Installs with package arguments also skip `prepare`, and `pnpm deploy` skips the deployed project's `prepare`.

### Project scripts on dependency removal (2026-09-pnpm-release-notes-2)

In 11.28 and 12.6, `pnpm remove` runs the project's `preuninstall`, `uninstall`, and `postuninstall` scripts. In 11.28, failures in the first two abort before unlinking, `postuninstall` runs afterward, and `ignoreScripts` or `--lockfile-only` skips all three.

### Require scripts in recursive runs (2026-10-pnpm-release-notes-3)

In 12.16.0, when `pnpm -r run <script>` requests a script listed in `requiredScripts`, pnpm fails with `ERR_PNPM_RECURSIVE_RUN_NO_SCRIPT` and names selected projects that lack the script.

## Task scheduling, filters, and failure handling

### Workspace concurrency default (2025-05-06)

In pnpm 10.11, `workspaceConcurrency` defaults to `Math.min(os.availableParallelism(), 4)`.

### Aggregate non-recursive script failures (11.6-11.9)

A non-recursive `pnpm run --no-bail` runs every matched script and exits nonzero if any of them fail.

### Run matching scripts sequentially (11.10-11.17)

`pnpm run -s '/^build:.*/'` runs matching scripts one at a time across and within workspace packages, using `-s` as the short form of `--sequential`. Version 11.17 reverts the 11.14 ordering change for sequential regex runs.

### Workspace task dependencies and concurrency (2026-08-2)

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

### Resume recursive tasks after a failure (2026-08-2)

With `--resume-from`, a matching interrupted or failed `pnpm -r run` or `pnpm -r exec` invocation skips tasks recorded as successful. Without compatible saved state, it skips the anchor package's transitive prerequisites and still runs unrelated work.

### Parallel regex script runs (2026-09)

In 12.2, `pnpm run '/^build:/'` runs matching scripts in a single project concurrently up to `workspaceConcurrency`, with prefixed output.

### Interactive prompts in filtered and recursive commands (github-releases)

In 12.3, filtered or recursive `pnpm run` and `pnpm exec` can read from the terminal when the scheduler can run only one script at a time. Select a single project or use `--workspace-concurrency=1` for commands that prompt.

### Regex script selection (github-releases)

In 11.25 and 12.1, task orchestration treats empty scripts matched by a regex as missing. A recursive regex run skips hidden scripts when a visible script also matches.

### Machine-wide task concurrency (2026-09-pnpm-release-notes-1)

In 12.5, `concurrencyGroups` limits tasks across pnpm processes on one machine, including pipelines. A nested `pnpm run` in the same group shares its parent's slot.

```yaml
tasks:
  test:rust:
    concurrencyGroup: cargo
concurrencyGroups:
  cargo: 2
```

### Inspect task concurrency groups (2026-09-pnpm-release-notes-2)

In 12.6, `pnpm tasks status` shows running and waiting tasks by group. Higher `priority` goes first, with ties served in arrival order, and a later task can use a slot that earlier tasks are ineligible for under their workspace limits. Use `pnpm pm tasks status` if a package script named `tasks` takes precedence.

### Recursive regex scripts run in parallel (2026-09-pnpm-release-notes-2)

In 12.6, recursive invocations such as `pnpm -r run '/^build:/'` start matched scripts in parallel within `workspaceConcurrency`.

### Task dependencies in recursive regex runs (2026-09-pnpm-release-notes-3)

In 11.28.1, `pnpm -r run '/^build:/'` honors the `tasks` `dependsOn` settings for matching scripts. Each matching script runs once, after its prerequisites.

### Child-process concurrency default (2026-09-pnpm-release-notes-4)

In 12.8.2, `childConcurrency` defaults to 5 regardless of the host's CPU count.

### Nested pnpm scripts stop on SIGTERM (2026-09-pnpm-release-notes-4)

In 12.8.2, when `pnpm run` is PID 1 in a container and its script launches pnpm again, the outer process exits after the script shuts down on `SIGTERM`.

### Workspace concurrency in containers (2026-10-pnpm-release-notes-2)

In 11.28.9, the default `workspaceConcurrency` accounts for the container's CPU quota when it is lower than the number of CPUs the container can run on.

### Stop remaining scripts when a parallel run bails (2026-10-pnpm-release-notes-3)

In 12.17.0, bailed recursive or parallel runs send `SIGTERM` to remaining scripts on Unix, then kill any still running after two seconds. On Windows they terminate the scripts' entire process trees, including detached descendants.

## Pipelines and task caching

### Workspace pipelines (2026-09-pnpm-release-notes-1)

In 12.4, `pnpm pipeline [name]` reads `pipelines` from `pnpm-workspace.yaml`, installs with a frozen lockfile, and runs the task graph for affected projects, continuing after task failures. Use `pnpm pipeline --dry-run` to preview the graph without installing configuration dependencies or running workspace hooks.

### Pipeline task caching (2026-09-pnpm-release-notes-1)

Pipeline tasks can declare `inputs`, `outputs`, `env`, and `cache` to restore outputs and replay logs on a cache hit. From 12.4.1, changes to a symlinked input's target invalidate the cache, and `pnpm pipeline --no-cache` skips hashing inputs.

### Pipeline task scope and Cargo build directories (2026-09-pnpm-release-notes-1)

Set `includeWorkspaceRoot: true` to include root tasks in a pipeline. Use `tasks.<name>.cargoTargetDir` to reuse local Cargo build state between worktrees.

### Share pipeline results across machines (2026-10-pnpm-release-notes-1)

In 12.12.0, `remoteCache` configures the server and signing keys for signed `pnpm pipeline` results on pnpr or a server implementing the Turborepo Remote Cache API. The remote side-effects cache also uses `remoteCache` for Turborepo-compatible dependency build caching, and `pnpm pipeline --report` records the run under `remoteCache.org`.

### Set inputs for cached pipeline tasks (2026-11-pnpm-release-notes-2)

In 12.22.0, `inputs: []` hashes no files, `+`-prefixed globs can include ignored files and workspace files outside the project, and `!`-prefixed globs exclude matches. Tasks with an uncacheable prerequisite rerun after it executes.

## Manage project and dependency runtimes

### Project runtimes pinned in the lockfile (2025-07)

Set `devEngines.runtime` in a project's `package.json` to select `node`, `deno`, or `bun` by version range. In pnpm 10.14, `download` is the only supported `onFail` value. `pnpm install` resolves the latest matching version, downloads it locally, and records the exact version and checksum in the lockfile. Scripts use the local runtime, so each workspace project can select its own runtime.

```json
{
  "devEngines": {
    "runtime": {
      "name": "node",
      "version": "^24.4.0",
      "onFail": "download"
    }
  }
}
```

### Exact version required for `nodeVersion` (2025-09)

pnpm 10.16 requires `nodeVersion` to be an exact SemVer version and errors on ranges. Use a value such as `nodeVersion: "22.18.0"` in `pnpm-workspace.yaml`.

### Node.js runtimes for installed dependencies (2025-11)

In pnpm 10.21, a dependency can declare `engines.runtime` in its `package.json` to have pnpm download a matching Node.js version. pnpm binds the dependency's CLI to that runtime and uses it to run the dependency's `postinstall` script.

```json
{
  "engines": {
    "runtime": {
      "name": "node",
      "version": "^24.11.0",
      "onFail": "download"
    }
  }
}
```

From pnpm 10.23, `pnpm add` leaves the runtime out of `dependencies` when the manifest already declares `engines.runtime`.

### Runtime installation and configuration (11.0.0)

`pnpm runtime set node` supersedes `pnpm env use`, and Node.js runtimes installed by pnpm omit the bundled `npm`, `npx`, and `corepack`. Replace `useNodeVersion` and `executionEnv.nodeVersion` with a runtime declaration in `devEngines.runtime` or `engines.runtime`.

### Configure Node.js download mirrors (11.0.0)

Replace `node-mirror:<channel>` in `.npmrc` with `nodeDownloadMirrors` in `pnpm-workspace.yaml`.

```yaml
nodeDownloadMirrors:
  release: https://my-mirror.example.com/download/release/
```

### Skip runtime installation (11.1-11.3)

Use `pnpm install --no-runtime` or set `runtime=false` when CI provisions the runtime separately. pnpm skips fetching and linking the runtime while retaining its lockfile entry for frozen installs.

### Set a runtime at the workspace root (11.1-11.3)

`pnpm runtime set <name> <version>` accepts the root of a multi-package workspace as an install target.

### `pnpm runtime set` saves a development runtime by default (11.4-11.5)

`pnpm runtime set <name> <version>` now writes to `devEngines.runtime` in `package.json`. Pass `--save-prod` (or `-P`) to write to `engines.runtime`.

```sh
pnpm runtime set node 24 --save-prod
```

### Runtime version checks honor `onFail: warn` and `onFail: error` (11.4-11.5)

pnpm now checks Node.js, Deno, and Bun version ranges declared in `devEngines.runtime` or `engines.runtime` with either setting. In `error` mode a mismatch raises `ERR_PNPM_BAD_RUNTIME_VERSION`.

### Runtime dependency removal (11.6-11.9)

Removing a runtime dependency also removes the matching `devEngines.runtime` or `engines.runtime` entry created from that dependency. Blank runtime selectors are treated as `latest`.

### Run managed package managers and runtimes (2026-09)

`pnx yarn@4 install` and `pnx node@22 --version` provision the tools at those releases. A package specifier such as `yarn@npm:yarn@1.22.22` can still select the registry package. A Git dependency's preparation can also provision its requested package manager from its `packageManager` or `devEngines.packageManager` pin.

### Declare tools with pnpm add (2026-09)

`pnpm add yarn@4` sets an exact Yarn pin in `packageManager`, while other package managers use a range in `devEngines.packageManager` and runtime names such as `node@22` go into `engines.runtime`. With `-g`, pnpm installs the selected tool, and a globally installed package manager follows the current project's pin by default.

### Runtime download mirrors (2026-09-pnpm-release-notes-1)

In 12.5, set `tools` in global `config.yaml` or through `PNPM_CONFIG_TOOLS` to configure download mirrors for Node.js, Bun, or Python. Only Node.js accepts `channels` overrides, and `pnpm pack-app` also uses `tools.node` to download its embedded runtime.

```yaml
tools:
  node:
    mirror: https://mirror.example.com/node/download
    channels:
      nightly: https://nightly.example.com/
  python:
    mirror: https://mirror.example.com/python-build-standalone/releases
```

### Node.js selection for runtime ranges (2026-09-pnpm-release-notes-2)

In 11.28 and 12.6, a `devEngines.runtime` Node.js range without `onFail: download` uses the running Node.js during install. In 11.28, a downloadable range uses the resolved runtime version for optional dependency checks, with an explicit `nodeVersion` taking priority.

### Platform-specific Node.js downloads on Windows (2026-09-pnpm-release-notes-2)

In 11.28, runtime resolution on Windows ARM64 selects native `win-arm64` builds for Node.js 20 and newer. Older versions use `win-x64` under emulation.

### Select pnpm-managed tools with `tool:` (2026-10-pnpm-release-notes-1)

In 12.12.1, `tool:` selects pnpm-managed Node.js, Bun, Deno, and Yarn releases. Switching a manifest between `tool:` and `runtime:` keeps its lockfile current, and `tool` is unavailable as a named registry.

```sh
pnpm add bun@tool:1.3.0
pnx node@tool:22 --version
pnx yarn@tool:4 --version
```

### Skip manifest runtimes across install commands (2026-10-pnpm-release-notes-3)

In 12.16.0, `runtime: false` in `pnpm-workspace.yaml`, `pnpm_config_runtime=false`, or `--config.runtime=false` skips installation of runtimes declared in `devEngines.runtime` and `engines.runtime` for `install`, `add`, `dedupe`, and other installing commands. `pnpm dedupe --no-runtime` also works.

### Query the Node.js release index (2026-11-pnpm-release-notes-2)

In 12.25.0, `pnpm view node versions` reads the Node.js release index and `pnpm view node@22 npm` shows the npm version bundled with the latest Node.js 22 release. To query the registry package named `node`, use `pnpm view node@npm:node`.

### Remove a runtime set by pnpm (2026-11-pnpm-release-notes-2)

In 12.25.0, use `pnpm runtime unset` to remove runtimes provisioned with `pnpm runtime set`.

## Global packages, setup, and project-aware shims

### Nushell setup (2025-05-06)

In pnpm 10.11, `pnpm setup` supports Nushell.

### Isolated global installations (11.0.0)

`pnpm add -g` and `pnx` now use the global virtual store, with a separate manifest, modules directory, and lockfile for each install under `{pnpmHomeDir}/global/v11/{hash}/`. `pnpm remove -g <pkg>` removes the entire group containing that package, `pnpm update -g [pkg]` reinstalls into a new directory, and bare `pnpm install -g` has been removed.

### Global binaries move to `PNPM_HOME/bin` (11.0.0)

Run `pnpm setup` after upgrading to put the new `bin` directory on your shell's `PATH`.

### Choose groups for global installs (11.1-11.3)

`pnpm add -g foo bar` now installs two independent globals. Use `pnpm add -g foo,bar` to share dependencies and remove both packages as one group.

### Diagnose the pnpm environment (11.10-11.17)

`pnpm doctor` checks the installation, `PATH`, store and cache permissions, filesystem link support, registry access, and a local test install, exiting nonzero when a check fails. Use `--offline` to skip network checks, `--json` for machine-readable results, or `--benchmark` to time the filesystem and install checks.

### Select global update groups interactively (2026-08)

Run `pnpm update --global --interactive` to choose which installed global groups to update.

### Global changes under sudo (2026-08)

Running `pnpm setup`, `pnpm self-update`, or a command that modifies global packages through `sudo` warns that it uses root's pnpm state. pnpm 12 rejects these invocations with `ERR_PNPM_SUDO_NOT_SUPPORTED`.

### Atomic global updates (2026-08)

`pnpm add -g` and `pnpm update -g` keep the existing command available on `PATH` until the replacement is ready. A failed install leaves the previous version active.

### Preserve versions during global updates (2026-08-2)

`pnpm update -g --latest` keeps an installed version if the `latest` tag points to an older release. Update pnpm itself with `pnpm self-update`.

### Project-aware global shims (2026-09)

`globalShims` defaults to enabling project-aware commands for `node`, `deno`, and `bun`. Add a key such as `typescript: true` or disable a default with `bun: false`. Use `auto` or `true` to prompt for candidates without verified signatures, `always` to switch automatically, or `prompt` to require confirmation. Set `globalShims: false` to disable the feature or `PNPM_SHIM_BYPASS=1` to bypass it for one call.

Use `pnpm shim add yarn` to put a command for the project's pinned Yarn on your PATH, and `pnpm shim ls` or `pnpm shim rm yarn` to manage it. In 12.3, the shims are native executables on every platform, including `.exe` on Windows.

### Global shim migration (github-releases)

From 12.3.1, the first launch of a global command after updating from 12.2 can migrate the global bin directory to native shims. A self-update back to 12.2 or earlier preserves those shims so the commands still launch.

### Node.js version files for the global shim (2026-09-pnpm-release-notes-3)

The global `node` shim in 12.7.0 looks for the nearest usable Node.js declaration, skipping nvm-specific values such as `system` and custom aliases. Within a directory, `devEngines.runtime` or `engines.runtime` in `package.json` takes precedence over `.node-version`, which takes precedence over `.nvmrc`.

### Recover global packages after upgrading from pnpm 10 (2026-09-pnpm-release-notes-3)

In 11.28.1, run `pnpm update --global` to reinstall packages from pnpm 10's `<global-dir>/5` layout and relink their commands in the pnpm home `bin` directory. Once all packages are migrated, pnpm removes the old directory and old command links.

### Trusted locations for global shim settings (2026-09-pnpm-release-notes-4)

In 12.8.2, `pnpm config get globalShims`, `pnpm shim list`, and global installs read `globalShims` only from the global config file, the `pnpm-workspace.yaml` in the pnpm home directory, or `PNPM_CONFIG_GLOBAL_SHIMS`.

### Setup when shell detection fails (2026-10-pnpm-release-notes-2)

In 11.28.7, `pnpm setup` can complete when it cannot identify the shell configuration file, such as in a container without `SHELL`, and prints the `PNPM_HOME` and `PATH` settings to add. On Windows it prints PowerShell commands when it cannot access the registry environment settings.

### Set up pnpm without changing PATH (2026-10-pnpm-release-notes-3)

In 12.16.0, `pnpm setup --no-modify-path` installs pnpm and prints the PATH setup lines for you to apply. It leaves shell profiles, Windows registry settings, and GitHub Actions environment files untouched.

### Choose the virtual store for global installs (2026-10-pnpm-release-notes-3)

In 12.16.0, `pnpm add -g` shares dependency copies through the global virtual store by default. Set `virtualStoreType: project` for a separate virtual store per global install. Global commands reject explicit `--virtual-store-dir`, `--hoist-pattern`, `--link-workspace-packages`, `--shared-workspace-lockfile`, and `--config.lockfile-dir` options.

### Relink global commands that need hoisted dependencies (2026-10-pnpm-release-notes-3)

In 11.28.10 and 12.17.0, rerun `pnpm add --global <pkg>` to repair an existing global command that fails to load a dependency hoisted for its package.

### Set up PowerShell on Linux and macOS (2026-11-pnpm-release-notes-1)

In 11.28.12, `pnpm setup` and the install script support PowerShell as the login shell by adding `PNPM_HOME` to `PATH` in `$XDG_CONFIG_HOME/powershell/profile.ps1` or `~/.config/powershell/profile.ps1`.

## Rust toolchains and executables

### Install and run Rust toolchains (2026-10-pnpm-release-notes-1)

In 12.11.0, with `cargo.enabled`, `pnpm install` installs the toolchain pinned in `rust-toolchain.toml`, links it into `.pnpm/rust`, and makes its `cargo` and `rustc` available to `pnpm run` and `pnpm exec`. Use `pnpm add rust@stable` to pin it in the project, `pnpm add -g rust@stable` for a global toolchain, or `pnpm shim add rust` for shims that provision a project's pin on first use and otherwise use the next executable on `PATH`.

From 12.11.1, run a tool from a specific release with `pnx --package=rust@nightly-2026-01-01 cargo build`. pnpm installs the components and targets from `rust-toolchain.toml` and the targets passed with `--target`.

### Rust host selection on Windows (2026-10-pnpm-release-notes-2)

In 12.14.0, `pnpm install` honors rustup's default host, such as one selected by `rustup set default-host x86_64-pc-windows-gnu`. With no default host, it uses the MSVC toolchain for the machine's architecture, including ARM64 when pnpm itself runs as x64.

### Global and one-off Cargo executables (2026-11-pnpm-release-notes-2)

In 12.25.0, `pnpm add -g crate:ripgrep@14` builds and links the crate's executables, and global list, update, and remove recognize the `crate:<name>` selector. `pnx crate:ripgrep@14 --version` builds offline with a store-managed Rust toolchain after fetching dependencies and runs the executable. Use `pnx --package=crate:<name> <bin>` for another executable in the crate, or use a Cargo Package URL to select the crate.

### Use pnpm-managed rustup with a global crate (2026-11-pnpm-release-notes-2)

In 12.25.0, `pnpm add -g crate:cargo-dylint,rustup` gives the crate its own pnpm-managed rustup with toolchains in the store, and `rustup@<version>` can pin rustup itself. In 12.25.1 this rustup defaults to `stable` so the crate can invoke Cargo and rustc outside a Rust project, and adding an existing global crate again applies the fix.

### Select a toolchain through Rust shims (2026-11-pnpm-release-notes-2)

In 12.25.0, on machines without rustup, pnpm's Rust shims provision the toolchain named by a `+<toolchain>` argument such as `cargo +nightly build` or by `RUSTUP_TOOLCHAIN`. If that environment value is a toolchain directory, pnpm runs the executable from there.
