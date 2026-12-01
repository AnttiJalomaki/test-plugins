# Runtimes, Scripts, Initialization, and CLI Behavior

Guidance is grouped by task. Release-specific behavior is identified in the prose and source-batch attributions.

## Package manager pins, switching, and bypasses

*Source batch: `2025-01`.*

`manage-package-manager-versions` defaults to `true`, so pnpm selects its version from `packageManager` in `package.json`. Use `pnpm self-update` to update pnpm itself, since `pnpm add --global pnpm` and `pnpm add --global @pnpm/exe` now fail.

*Source batch: `2025-02`.*

The version in a pnpm `packageManager` declaration must omit the leading `v`, as in `"packageManager": "pnpm@10.4.0"`.

*Source batch: `2025-10`.*

In pnpm 10.20, when pnpm hands off to a different pnpm CLI version, it sets `managePackageManagerVersions` to `false` for that handoff to prevent another switch.

*Source batch: `11.0.0`.*

Use `pnpm with` to run a specified or current pnpm version for a single invocation, bypassing the project's `packageManager` pin.

*Source batch: `2026-08-2`.*

When the current pnpm version satisfies a manually declared `devEngines.packageManager` range, pnpm records that running version in `pnpm-lock.yaml` under `packageManagerDependencies` and keeps the original range as its specifier.

*Source batch: `2026-09`.*

If the manifest pin is missing from `packageManagerDependencies` or the lockfile pins a different version, `pnpm install --frozen-lockfile` fails with `ERR_PNPM_FROZEN_LOCKFILE_WITH_OUTDATED_LOCKFILE`. Run a plain install to refresh the lockfile. From 11.24, frozen installs can use a matching pin as-is even when installing pnpm requires re-resolution or the entry names a different engine package.

*Source batch: `github-releases`.*

After an automatic version switch in 11.25 or 12.1, a pnpm process launched by a script can switch to the version pinned in its own project. The switch guard applies to the immediate handoff.

*Source batch: `2026-09-pnpm-release-notes-4`.*

In 11.28.3 and 12.8.2, automatic version switching forwards options the invoking pnpm does not recognize to the project's pinned version. For example, `pnpm install --auto-dedupe` works when the pinned version supports the flag.

*Source batch: `2026-10-pnpm-release-notes-1`.*

In 12.12.0, pnpm can switch to the version pinned in `packageManager` or `devEngines.packageManager` even if the invoking version cannot read the configuration. This covers malformed workspace YAML and rejected settings in global config, `.npmrc`, or `_auth`.

*Source batch: `2026-10-pnpm-release-notes-2`.*

In 11.28.7, pnpm resolves a relative `lockfileDir` from the workspace root and records the pinned pnpm version in the lockfile in that directory.

*Source batch: `2026-10-pnpm-release-notes-3`.*

In 11.28.10 and 12.16.1, commands including `--version` and `self-update` apply both manifest pin fields and forward `--config.<key>` and `lockfileDir` during version selection and lockfile sync. In 12.17.0, pnpm installs or repairs the pinned native binary for the current host even if `supportedArchitectures` excludes it.

## Self-update and trusted download configuration

*Source batch: `2025-03`.*

In pnpm 10.6, `pnpm self-update` skips the `pnpm` settings in the current directory's `package.json`.

*Source batch: `2025-11`.*

Starting in pnpm 10.23, `pnpm self-update` installs the regular `pnpm` package when the target version is 11 or later. pnpm 10.23 also used the configured npm registry for self-updates. pnpm 10.24 reverted that registry change.

*Source batch: `11.10-11.17`.*

`pnpm self-update next-12` installs the native pnpm 12 executable, and project `packageManager` version switching can install it too. Self-update now honors `trustPolicy: no-downgrade` and checks that the installed version runs before activating it.

*Source batch: `2026-09-pnpm-release-notes-4`.*

In 10.34.6, `pnpm self-update` uses trusted non-project registry, authentication, proxy, and TLS settings. Configure download mirrors outside the project. Engine identity verification is protected from project settings and the default project pnpmfile.

*Source batch: `2026-10-pnpm-release-notes-1`.*

In 12.11.0, when the `pnpm` npm package downloads its native binary on first run, it uses `.npmrc` registry and authentication settings and honors the `npm_config_registry` and `pnpm_config_registry` overrides. `COREPACK_NPM_REGISTRY` still takes precedence, and disabling signature checks via `COREPACK_INTEGRITY_KEYS` suppresses reading the project `.npmrc` for this download.

*Source batch: `2026-10-pnpm-release-notes-3`.*

In 12.16.0, the first-run bootstrap used under Corepack reads pnpm proxy settings from `PNPM_CONFIG_*` variables, global `config.yaml`, and the user `.npmrc`. It also trusts `.npmrc` settings `ca`, `ca[]`, and `cafile`, including registry-scoped settings. Project `.npmrc` applies while the download is signature-checked. Node.js versions that cannot add CAs after startup still need `NODE_EXTRA_CA_CERTS`.

*Source batch: `2026-10-pnpm-release-notes-2`.*

In 12.14.0, `--registry`, `--https-proxy`, `--http-proxy`, and `--no-proxy` apply when resolving or downloading the pnpm version pinned in `packageManager`. In 11.28.9, `self-update` and pinned-version downloads also honor proxy settings, `strictSsl`, and `localAddress` from global config, `PNPM_CONFIG_*` variables, and CLI configuration.

*Source batch: `2026-11-pnpm-release-notes-1`.*

In 12.19.0 and 11.28.12, `pnpm self-update` also moves the project's `engines.pnpm` range to the new version and preserves `^` or `~`.

## Corepack and Homebrew updates

*Source batch: `2026-09-pnpm-release-notes-4`.*

In 10.34.6, the update notification and `pnpm self-update` direct Corepack users to the standalone install script. Outside Corepack, the notification directs users to `pnpm self-update`.

*Source batch: `2026-10-pnpm-release-notes-1`.*

In 11.28.4 and 12.9.1, `pnpm self-update` rejects a Homebrew installation and prints the upgrade command for its formula, such as `brew upgrade pnpm` or `brew upgrade pnpm@11`.

*Source batch: `2026-10-pnpm-release-notes-2`.*

In 11.28.7, `pnpm self-update` through Homebrew or Corepack updates only the project's pnpm pin.

## Global commands and project pin selection

*Source batch: `2025-12`.*

In pnpm 10.27, commands run with `--global` skip the `packageManager` check when a project declares that field. pnpm prints a warning that it skipped the check.

*Source batch: `2026-09-pnpm-release-notes-2`.*

In 11.28, commands such as `pnpm add -g` and `pnpm bin -g` use the invoked pnpm even in a project that pins a different version. Running `pnpm self-update` in a pinned project updates the global pnpm as well.

## Initialization and manifest editing

*Source batch: `2025-05-06`.*

In pnpm 10.11, set `init-type` to `module` to have `pnpm init` write `"type": "module"` in the new `package.json`. For one invocation, run `pnpm init --init-type module`.

*Source batch: `11.0.0`.*

`pnpm init` defaults to `"type": "module"` and writes `devEngines.packageManager` when `init-package-manager` is enabled. A version range in `devEngines.packageManager` resolves to an exact version in `pnpm-lock.yaml` that pnpm reuses while it still satisfies the range.

*Source batch: `2026-08-2`.*

When pinning in 11.25, `pnpm init` uses the package-manager registry's `latest` version. It falls back to the running pnpm version when offline, when lookup fails or times out, or when the tag is older or rejected by `minimumReleaseAge` or `trustPolicy`.

*Source batch: `2026-09`.*

When `pnpm init` pins pnpm, it writes an exact version in both `packageManager` and `devEngines.packageManager` so Corepack can read the pin. During `pnpm self-update`, simple `^` and `~` ranges in `devEngines.packageManager.version` keep their operator and move to the installed version.

*Source batch: `11.1-11.3`.*

pnpm 11.3 restores `pnpm pkg` for getting, setting, and deleting `package.json` fields and `pnpm repo` for opening a package's repository in the browser. `pnpm set-script` (alias `ss`) adds or updates scripts in `package.json`, `package.json5`, or `package.yaml`.

*Source batch: `2026-09-pnpm-release-notes-2`.*

In 12.6, `add`, `update`, `remove`, `pkg`, `link`, and `version` can edit `package.yaml` while preserving comments and key order. Installing a project with a pnpm pin in `package.yaml` records that pin under `packageManagerDependencies` in the lockfile.

*Source batch: `2026-09-pnpm-release-notes-3`.*

In 12.7.0, pnpm reads and edits `package.json5` while preserving comments, and workspace discovery prefers `package.json`, then `package.json5`, then `package.yaml`. When packing a project with an alternative manifest, pnpm includes a generated `package.json` even if `files` or `.npmignore` excludes the source manifest.

## Native binaries, launchers, and supported platforms

*Source batch: `2026-09`.*

In 12.3.3, the npm-distributed pnpm can run through Node.js when its install scripts were skipped. The fallback runs from a shell on macOS and is unavailable on Windows.

*Source batch: `github-releases`.*

On POSIX, pnpm 12.2.1 restores the extensionless executable target that pnpm 12.1 and older need to upgrade to newer 12.x releases. When pnpm 11 installs pnpm 12.3.2 through its version store, allow the wrapper's lifecycle script to install the native binary.

*Source batch: `2026-09-pnpm-release-notes-1`.*

pnpm 12.4.0 adds Android arm64 and x64, FreeBSD x64, and Linux ppc64le, s390x, and glibc riscv64 builds. FreeBSD startup is fixed in 12.4.2.

*Source batch: `2026-09-pnpm-release-notes-3`.*

In 11.28.1, `@pnpm/exe` drops its ARM64 musl Linux binary. On that platform, install with `npm install -g pnpm` or use pnpm 12.

*Source batch: `2026-09-pnpm-release-notes-4`.*

In 11.28.3 and 12.8.2, POSIX bin shims and the `pnpm`, `pn`, `pnpx`, and `pnx` launchers work inside Nix builds. Rerun the install to replace existing shims in `node_modules`.

*Source batch: `2026-10-pnpm-release-notes-1`.*

From 12.9.1, install `@pnpm/wasm` with npm inside a WebContainer to get the `pnpm` command. The WebAssembly build ships in that package.

## Shell setup and PATH

*Source batch: `2025-05-06`.*

In pnpm 10.11, `pnpm setup` supports Nushell.

*Source batch: `2026-10-pnpm-release-notes-2`.*

In 11.28.7, `pnpm setup` can complete when it cannot identify the shell configuration file, such as in a container without `SHELL`, and prints the `PNPM_HOME` and `PATH` settings to add. On Windows it prints PowerShell commands when it cannot access the registry environment settings.

*Source batch: `2026-10-pnpm-release-notes-3`.*

In 12.16.0, `pnpm setup --no-modify-path` installs pnpm and prints the PATH setup lines for you to apply. It leaves shell profiles, Windows registry settings, and GitHub Actions environment files untouched.

*Source batch: `2026-11-pnpm-release-notes-1`.*

In 11.28.12, `pnpm setup` and the install script support PowerShell as the login shell by adding `PNPM_HOME` to `PATH` in `$XDG_CONFIG_HOME/powershell/profile.ps1` or `~/.config/powershell/profile.ps1`.

## Project-aware global shims

*Source batch: `2026-09`.*

`globalShims` defaults to enabling project-aware commands for `node`, `deno`, and `bun`. Add a key such as `typescript: true` or disable a default with `bun: false`. Use `auto` or `true` to prompt for candidates without verified signatures, `always` to switch automatically, or `prompt` to require confirmation. Set `globalShims: false` to disable the feature or `PNPM_SHIM_BYPASS=1` to bypass it for one call.

Use `pnpm shim add yarn` to put a command for the project's pinned Yarn on your PATH, and `pnpm shim ls` or `pnpm shim rm yarn` to manage it. In 12.3, the shims are native executables on every platform, including `.exe` on Windows.

*Source batch: `github-releases`.*

From 12.3.1, the first launch of a global command after updating from 12.2 can migrate the global bin directory to native shims. A self-update back to 12.2 or earlier preserves those shims so the commands still launch.

*Source batch: `2026-09-pnpm-release-notes-3`.*

The global `node` shim in 12.7.0 looks for the nearest usable Node.js declaration, skipping nvm-specific values such as `system` and custom aliases. Within a directory, `devEngines.runtime` or `engines.runtime` in `package.json` takes precedence over `.node-version`, which takes precedence over `.nvmrc`.

*Source batch: `2026-09-pnpm-release-notes-4`.*

In 12.8.2, `pnpm config get globalShims`, `pnpm shim list`, and global installs read `globalShims` only from the global config file, the `pnpm-workspace.yaml` in the pnpm home directory, or `PNPM_CONFIG_GLOBAL_SHIMS`.

## Managed tools, runtime declarations, and removal

*Source batch: `2025-07`.*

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

*Source batch: `2025-11`.*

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

*Source batch: `11.1-11.3`.*

`pnpm runtime set <name> <version>` accepts the root of a multi-package workspace as an install target.

*Source batch: `11.4-11.5`.*

`pnpm runtime set <name> <version>` now writes to `devEngines.runtime` in `package.json`. Pass `--save-prod` (or `-P`) to write to `engines.runtime`.

```sh
pnpm runtime set node 24 --save-prod
```

*Source batch: `11.4-11.5`.*

pnpm now checks Node.js, Deno, and Bun version ranges declared in `devEngines.runtime` or `engines.runtime` with either setting. In `error` mode a mismatch raises `ERR_PNPM_BAD_RUNTIME_VERSION`.

*Source batch: `11.6-11.9`.*

Removing a runtime dependency also removes the matching `devEngines.runtime` or `engines.runtime` entry created from that dependency. Blank runtime selectors are treated as `latest`.

*Source batch: `2026-09`.*

`pnx yarn@4 install` and `pnx node@22 --version` provision the tools at those releases. A package specifier such as `yarn@npm:yarn@1.22.22` can still select the registry package. A Git dependency's preparation can also provision its requested package manager from its `packageManager` or `devEngines.packageManager` pin.

*Source batch: `2026-09`.*

`pnpm add yarn@4` sets an exact Yarn pin in `packageManager`, while other package managers use a range in `devEngines.packageManager` and runtime names such as `node@22` go into `engines.runtime`. With `-g`, pnpm installs the selected tool, and a globally installed package manager follows the current project's pin by default.

*Source batch: `2026-10-pnpm-release-notes-1`.*

In 12.12.1, `tool:` selects pnpm-managed Node.js, Bun, Deno, and Yarn releases. Switching a manifest between `tool:` and `runtime:` keeps its lockfile current, and `tool` is unavailable as a named registry.

```sh
pnpm add bun@tool:1.3.0
pnx node@tool:22 --version
pnx yarn@tool:4 --version
```

*Source batch: `2026-11-pnpm-release-notes-2`.*

In 12.25.0, use `pnpm runtime unset` to remove runtimes provisioned with `pnpm runtime set`.

*Source batch: `2026-09-pnpm-release-notes-4`.*

In 12.8.2, Git-hosted dependencies honor `pmOnFail`. The `download` setting allows fetching the dependency's pinned pnpm for preparation. Other values use the running pnpm.

## Standalone application executables

*Source batch: `11.0.0`.*

`pnpm pack-app` packages a CommonJS entry point as a Node.js single executable for one or more target platforms.

## Skipping runtimes and choosing platform builds

*Source batch: `11.1-11.3`.*

Use `pnpm install --no-runtime` or set `runtime=false` when CI provisions the runtime separately. pnpm skips fetching and linking the runtime while retaining its lockfile entry for frozen installs.

*Source batch: `2026-10-pnpm-release-notes-3`.*

In 12.16.0, `runtime: false` in `pnpm-workspace.yaml`, `pnpm_config_runtime=false`, or `--config.runtime=false` skips installation of runtimes declared in `devEngines.runtime` and `engines.runtime` for `install`, `add`, `dedupe`, and other installing commands. `pnpm dedupe --no-runtime` also works.

*Source batch: `2026-09-pnpm-release-notes-2`.*

In 11.28 and 12.6, a `devEngines.runtime` Node.js range without `onFail: download` uses the running Node.js during install. In 11.28, a downloadable range uses the resolved runtime version for optional dependency checks, with an explicit `nodeVersion` taking priority.

*Source batch: `2026-09-pnpm-release-notes-2`.*

In 11.28, runtime resolution on Windows ARM64 selects native `win-arm64` builds for Node.js 20 and newer. Older versions use `win-x64` under emulation.

*Source batch: `2025-09`.*

pnpm 10.16 requires `nodeVersion` to be an exact SemVer version and errors on ranges. Use a value such as `nodeVersion: "22.18.0"` in `pnpm-workspace.yaml`.

## Engine and platform compatibility checks

*Source batch: `2025-08`.*

`pnpm create` checks whether the current Node.js version is supported even when it reuses a cached package.

*Source batch: `2026-09`.*

With `engineStrict` enabled in pnpm 12, an incompatible required dependency of an installable package fails the install even when the parent was reached through `optionalDependencies`. Incompatible packages reached only through optional edges can still be skipped.

*Source batch: `2026-11-pnpm-release-notes-1`.*

In 12.19.0, `install`, `add`, `update`, `remove`, `run -r`, and `exec -r` check every workspace project's `engines`, `os`, `cpu`, and `libc`, including the root. Platform mismatches warn, an incompatible `engines.pnpm` fails, and an incompatible `engines.node` warns or fails with `engineStrict`. Projects that download Node.js through `devEngines.runtime` are checked against their own runtime in 12.19.0 and 11.28.12.

*Source batch: `2026-11-pnpm-release-notes-2`.*

In 11.28.13 and 12.22.0, pnpm checks `engines.node` against the Node.js runtime for the selected dependency groups and uses its resolved version if locked. Production installs skip runtimes declared only in `devEngines.runtime` for this check.

## Runtime mirrors and Node.js release queries

*Source batch: `2026-09`.*

Requests to `nodeDownloadMirrors` can use URL-scoped registry credentials, including bearer tokens, basic authentication, and `tokenHelper`.

*Source batch: `2026-09-pnpm-release-notes-1`.*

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

*Source batch: `2026-11-pnpm-release-notes-2`.*

In 12.25.0, `pnpm view node versions` reads the Node.js release index and `pnpm view node@22 npm` shows the npm version bundled with the latest Node.js 22 release. To query the registry package named `node`, use `pnpm view node@npm:node`.

## Python interpreter selection and downloads

*Source batch: `2026-09-pnpm-release-notes-1`.*

In 12.5, pnpm selects the first interpreter compatible with each project's `requires-python`, preferring the version in `.python-version`. Set `python.executable` in `pnpm-workspace.yaml` to select one interpreter for all projects.

*Source batch: `2026-09-pnpm-release-notes-1`.*

In 12.5, if no compatible Python interpreter is installed, pnpm downloads a compatible build for reuse across projects. With `runtimeOnFail: error` the install fails, while `warn` and `ignore` allow it to use an installed interpreter outside the requested range.

## Rust toolchains, hosts, shims, and Cargo executables

*Source batch: `2026-10-pnpm-release-notes-1`.*

In 12.11.0, with `cargo.enabled`, `pnpm install` installs the toolchain pinned in `rust-toolchain.toml`, links it into `.pnpm/rust`, and makes its `cargo` and `rustc` available to `pnpm run` and `pnpm exec`. Use `pnpm add rust@stable` to pin it in the project, `pnpm add -g rust@stable` for a global toolchain, or `pnpm shim add rust` for shims that provision a project's pin on first use and otherwise use the next executable on `PATH`.

From 12.11.1, run a tool from a specific release with `pnx --package=rust@nightly-2026-01-01 cargo build`. pnpm installs the components and targets from `rust-toolchain.toml` and the targets passed with `--target`.

*Source batch: `2026-10-pnpm-release-notes-2`.*

In 12.14.0, `pnpm install` honors rustup's default host, such as one selected by `rustup set default-host x86_64-pc-windows-gnu`. With no default host, it uses the MSVC toolchain for the machine's architecture, including ARM64 when pnpm itself runs as x64.

*Source batch: `2026-11-pnpm-release-notes-2`.*

In 12.25.0, `pnpm add -g crate:ripgrep@14` builds and links the crate's executables, and global list, update, and remove recognize the `crate:<name>` selector. `pnx crate:ripgrep@14 --version` builds offline with a store-managed Rust toolchain after fetching dependencies and runs the executable. Use `pnx --package=crate:<name> <bin>` for another executable in the crate, or use a Cargo Package URL to select the crate.

*Source batch: `2026-11-pnpm-release-notes-2`.*

In 12.25.0, `pnpm add -g crate:cargo-dylint,rustup` gives the crate its own pnpm-managed rustup with toolchains in the store, and `rustup@<version>` can pin rustup itself. In 12.25.1 this rustup defaults to `stable` so the crate can invoke Cargo and rustc outside a Rust project, and adding an existing global crate again applies the fix.

*Source batch: `2026-11-pnpm-release-notes-2`.*

In 12.25.0, on machines without rustup, pnpm's Rust shims provision the toolchain named by a `+<toolchain>` argument such as `cargo +nightly build` or by `RUSTUP_TOOLCHAIN`. If that environment value is a toolchain directory, pnpm runs the executable from there.

## Dependency verification before scripts and commands

*Source batch: `2025-01`.*

`verify-deps-before-run` controls what pnpm does when `node_modules` is stale before a script runs. Use `install` to run `pnpm install`, `prompt` to ask before installing, `warn` to print a warning, `error` to fail, or `false` to skip the check.

```ini
verify-deps-before-run=install
```

*Source batch: `2025-04`.*

In pnpm 10.9, combining `verifyDepsBeforeRun` with `nodeLinker: pnp` prints a warning because pnpm no longer supports verification with Plug’n’Play.

*Source batch: `2026-09-pnpm-release-notes-3`.*

In 11.28.1, any install that `verifyDepsBeforeRun` triggers for a filtered `pnpm run` or `pnpm exec` is limited to the selection and its dependencies. In 11.28.2 and 12.8.1, the check uses the installed dependencies of the selected projects to validate the lockfile, so a newer lockfile timestamp alone does not trigger a reinstall.

*Source batch: `2026-09-pnpm-release-notes-3`.*

In 11.28.2 and 12.8.1, `pnpm run` and `pnpm exec` can run in a never-installed project without creating `node_modules` or `pnpm-lock.yaml` if it has no dependencies, no peers that `autoInstallPeers` would install, and no install lifecycle scripts.

*Source batch: `2026-10-pnpm-release-notes-1`.*

In 11.28.4, `pnpm run` and `pnpm exec` warn and continue if the install started by `verifyDepsBeforeRun` fails. In 11.28.5 and 12.10.0, they forward `--config.*` flags to that install.

*Source batch: `2026-10-pnpm-release-notes-2`.*

In 11.28.7, `verifyDepsBeforeRun` detects edits that preserve timestamps and validates the selected project's linked workspace dependencies, including ones an earlier filtered install skipped. With `verifyDepsBeforeRun: install`, `run`, `exec`, and `restart` forward install flags such as `--offline`, `--ignore-scripts`, and `--lockfile-dir` to the triggered install.

*Source batch: `2026-11-pnpm-release-notes-2`.*

In 12.25.0, with `verifyDepsBeforeRun` enabled, a missing lockfile counts as stale dependencies for `pnpm run` and `pnpm exec`. The `install` action restores it before running the command, and the `error` action refuses to run.

## Script dispatch, missing scripts, and built-in commands

*Source batch: `2025-01`.*

`pnpm test --watch` passes `--watch` directly to the test script, matching `pnpm run test --watch`.

*Source batch: `2025-05-06`.*

In pnpm 10.11, `pnpm run` can run commands from the workspace root with `ignoreScripts: true`.

*Source batch: `11.0.0`.*

Scripts whose names start with `.` can only be called from other scripts and are omitted from the `pnpm run` listing.

*Source batch: `migration-10-to-11`.*

If `package.json` defines a script named `clean`, `setup`, `deploy`, or `rebuild`, `pnpm <name>` runs that script. Use `pnpm pm <name>` to invoke the built-in command.

```sh
pnpm pm clean
```

*Source batch: `2026-09-pnpm-release-notes-3`.*

In 12.7.0, `pnpm --filter app eslint` and `pnpm -r eslint` can invoke an installed binary when none of the selected projects declares a script of that name. Explicit `pnpm run` still requires a matching script.

*Source batch: `2026-11-pnpm-release-notes-2`.*

In 12.22.0, `pnpm test` and its aliases fail with `ERR_PNPM_NO_SCRIPT` in a single-package project without a test script unless `--if-present` is set. In 11.28.13 and 12.22.0, `pnpm run --if-present start` and `pnpm restart --if-present` exit successfully when both the start script and `server.js` are absent.

*Source batch: `2026-01-02`.*

From pnpm 10.28, declare `requiredScripts` at the top level of `pnpm-workspace.yaml`.

```yaml
requiredScripts:
  - build
```

*Source batch: `2026-10-pnpm-release-notes-3`.*

In 12.16.0, when `pnpm -r run <script>` requests a script listed in `requiredScripts`, pnpm fails with `ERR_PNPM_RECURSIVE_RUN_NO_SCRIPT` and names selected projects that lack the script.

## Shell selection, emulation, and Windows shims

*Source batch: `2026-09-pnpm-release-notes-1`.*

In 11.26 and 12.4, relative `scriptShell` paths in workspace configuration resolve from the workspace root, including for scripts in nested projects. Bare command names use `PATH`.

*Source batch: `2026-09-pnpm-release-notes-1`.*

In 12.4.2, scripts using `shellEmulator` can expand `${VAR}`, `${VAR:-default}`, and `${VAR:+alternative}`.

*Source batch: `2026-09-pnpm-release-notes-3`.*

In 11.28.1, `scriptShell` takes precedence over `shellEmulator` for `pnpm run` and lifecycle scripts when both are configured. pnpm quotes forwarded arguments for the selected shell.

*Source batch: `2026-10-pnpm-release-notes-3`.*

In 11.28.10 and 12.17.0, shell shims for `.cmd` and `.bat` binaries run under Git Bash when MSYS argument conversion is disabled, for example with `MSYS_NO_PATHCONV=1` or `MSYS2_ARG_CONV_EXCL='*'`.

## Script environments and executable lookup

*Source batch: `2025-01`.*

Script environments expose `npm_package_*` variables only for the manifest fields `name`, `version`, `bin`, `engines`, and `config`.

*Source batch: `2025-04`.*

In pnpm 10.10, executed scripts receive the path to their package manifest in `npm_package_json`.

*Source batch: `11.6-11.9`.*

User-set `npm_config_*` environment variables such as `npm_config_platform_arch` now pass through to lifecycle scripts.

*Source batch: `2026-09-pnpm-release-notes-3`.*

In 12.7.0, `pnpm exec` and `pnpm dlx` set `npm_execpath`, `INIT_CWD`, `npm_node_execpath`, and `NODE` when Node.js is available. If Node.js is absent from `PATH`, they clear inherited `NODE` and `npm_node_execpath`.

*Source batch: `2026-09-pnpm-release-notes-2`.*

In 11.28 and 12.6, `pnpm run`, `pnpm exec`, version hooks, and lifecycle scripts find executables and CommonJS plugins in a custom `modulesDir`. In 11.28, set `extendNodePath: false` to disable the CommonJS fallback for symlinked executables.

*Source batch: `2026-10-pnpm-release-notes-3`.*

From 12.16.0, repeat the global `--env-file` flag to load multiple files. Later files override earlier files and the existing process environment takes precedence. Loaded values are available to user-level `.npmrc` interpolation and lifecycle scripts. In 12.17.0, parsing follows Node.js and leaves `$VAR` references and Windows path backslashes literal.

```sh
pnpm --env-file .env --env-file .env.local run build
```

## Sequential and parallel regex scripts

*Source batch: `11.10-11.17`.*

`pnpm run -s '/^build:.*/'` runs matching scripts one at a time across and within workspace packages, using `-s` as the short form of `--sequential`. Version 11.17 reverts the 11.14 ordering change for sequential regex runs.

*Source batch: `2026-09`.*

In 12.2, `pnpm run '/^build:/'` runs matching scripts in a single project concurrently up to `workspaceConcurrency`, with prefixed output.

*Source batch: `github-releases`.*

In 11.25 and 12.1, task orchestration treats empty scripts matched by a regex as missing. A recursive regex run skips hidden scripts when a visible script also matches.

*Source batch: `2026-09-pnpm-release-notes-2`.*

In 12.6, recursive invocations such as `pnpm -r run '/^build:/'` start matched scripts in parallel within `workspaceConcurrency`.

*Source batch: `github-releases`.*

In 12.3, filtered or recursive `pnpm run` and `pnpm exec` can read from the terminal when the scheduler can run only one script at a time. Select a single project or use `--workspace-concurrency=1` for commands that prompt.

## Concurrency, failures, and process termination

*Source batch: `2025-05-06`.*

In pnpm 10.11, `workspaceConcurrency` defaults to `Math.min(os.availableParallelism(), 4)`.

*Source batch: `2026-09-pnpm-release-notes-4`.*

In 12.8.2, `childConcurrency` defaults to 5 regardless of the host's CPU count.

*Source batch: `2026-10-pnpm-release-notes-2`.*

In 11.28.9, the default `workspaceConcurrency` accounts for the container's CPU quota when it is lower than the number of CPUs the container can run on.

*Source batch: `11.6-11.9`.*

A non-recursive `pnpm run --no-bail` runs every matched script and exits nonzero if any of them fail.

*Source batch: `2026-09-pnpm-release-notes-4`.*

In 12.8.2, when `pnpm run` is PID 1 in a container and its script launches pnpm again, the outer process exits after the script shuts down on `SIGTERM`.

*Source batch: `2026-10-pnpm-release-notes-3`.*

In 12.17.0, bailed recursive or parallel runs send `SIGTERM` to remaining scripts on Unix, then kill any still running after two seconds. On Windows they terminate the scripts' entire process trees, including detached descendants.

## Lifecycle ordering, removal hooks, and repeat installs

*Source batch: `2026-09-pnpm-release-notes-2`.*

In 11.28 and 12.6, the root project's `preinstall` runs before pnpm resolves or links dependencies. A guard in this script can abort before modules are populated.

*Source batch: `2026-09-pnpm-release-notes-2`.*

In 11.28, an install that excludes development dependencies skips `pnpm:devPreinstall` and `prepare`. Installs with package arguments also skip `prepare`, and `pnpm deploy` skips the deployed project's `prepare`.

*Source batch: `2026-09-pnpm-release-notes-2`.*

In 11.28 and 12.6, `pnpm remove` runs the project's `preuninstall`, `uninstall`, and `postuninstall` scripts. In 11.28, failures in the first two abort before unlinking, `postuninstall` runs afterward, and `ignoreScripts` or `--lockfile-only` skips all three.

*Source batch: `2026-10-pnpm-release-notes-1`.*

In 12.9.1, set `optimisticRepeatInstall: false` to run projects' own lifecycle scripts, such as `prepare`, when `pnpm install` finds `node_modules` up to date.

## Temporary command options, catalogs, and directories

*Source batch: `2025-07`.*

In pnpm 10.14, put pnpm options after `dlx` and before the executable name or the `--` separator.

```sh
pnpm dlx --package=typescript -- tsc --version
```

*Source batch: `2026-01-02`.*

In pnpm 10.29, `pnpm dlx` and `pnpx` can use versions from workspace catalogs. This command uses the default catalog entry for `shx`.

```sh
pnpm dlx shx@catalog:
```

*Source batch: `2026-10-pnpm-release-notes-3`.*

In 11.28.10 and 12.17.0, `pnx` and `pnpm create` run the child from the directory selected by `--dir` or `--workspace-root`. Without either flag they run it from the invocation directory.

## CLI flags, reporters, stdout, and file modes

*Source batch: `11.0.0`.*

`-F` is an alias for `--filter`. Inside `pnpm add`, `-d` means `--save-dev`, `-p` means `--save-prod`, `-o` means `--save-optional`, and `-e` means `--save-exact`.

*Source batch: `2026-08-2`.*

In 11.25, `--production` is again accepted as an alias of `--prod` on `install`, `fetch`, `prune`, `update`, `list`, `why`, and `sbom`.

*Source batch: `2026-09`.*

Set `legacyDirFiltering: true` to make an explicit `{<dir>}` filter match a subtree, while pnpm-generated workspace-root selectors match the root alone. The native CLI also honors `updateNotifier: false` for disabling update checks and `initAuthorName`, `initAuthorEmail`, `initAuthorUrl`, `initLicense`, and `initVersion` for scaffolding.

*Source batch: `2026-09`.*

In 12.3.2, `pnpm update --ignore-scripts` skips lifecycle scripts. In 12.3.4, pnpm 12 restores boolean flags on the commands that accepted them in pnpm 11, including `pnpm install --unsafe-perm` and `pnpm add foo --offline`, and adds `--unsafe-perm` to `pnpm remove`.

*Source batch: `11.0.0`.*

The `$ command` banner now goes to stderr, leaving stdout available for the script's output.

*Source batch: `11.6-11.9`.*

Scripts can capture stdout from `pnpm store` and `pnpm config` subcommands without including reporter messages.

*Source batch: `2026-09-pnpm-release-notes-2`.*

In 12.6, `--no-progress` or `progress: false` hides dependency and download progress lines. Warnings, lifecycle output, and the dependency summary still appear.

*Source batch: `2026-09-pnpm-release-notes-3`.*

In 12.7.0, set `reporter: silent` in `pnpm-workspace.yaml` or global configuration, or use `PNPM_CONFIG_REPORTER=silent`. An explicit `--reporter` takes precedence.

*Source batch: `2026-10-pnpm-release-notes-2`.*

In 12.14.0, `pnpm run` with `--reporter=ndjson` emits a JSON record when a script fails. The silent reporter, `--silent`, and `--loglevel=silent` suppress the lifecycle failure message on stderr.

*Source batch: `2026-10-pnpm-release-notes-2`.*

In 12.14.0 and 11.28.7, closing a pipe early, as in `pnpm outdated | head`, lets pnpm finish and return the command's own exit status.

*Source batch: `2026-11-pnpm-release-notes-2`.*

From 12.24.0, the install footer collects deprecations, peer issues, unsupported engines and platforms, lifecycle scripts and cached builds, and the lockfile's supply-chain verdict. In CI and piped output, successful scripts that emit no output are silent.

*Source batch: `2026-10-pnpm-release-notes-3`.*

In 12.17.0, pnpm applies the process umask to new project files, including workspace state, deployed files, and patches. This lets a different user in a container read those files when the umask permits it. Edits to existing files preserve their modes.

## Environment diagnostics and prefix queries

*Source batch: `11.10-11.17`.*

`pnpm doctor` checks the installation, `PATH`, store and cache permissions, filesystem link support, registry access, and a local test install, exiting nonzero when a check fails. Use `--offline` to skip network checks, `--json` for machine-readable results, or `--benchmark` to time the filesystem and install checks.

*Source batch: `11.10-11.17`.*

`pnpm prefix` prints the current package prefix directory. Use `pnpm prefix --global` (or `-g`) for the global prefix directory.

## Dependency listing, finders, and declared ranges

*Source batch: `2025-09`.*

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

*Source batch: `2025-11`.*

In pnpm 10.23, run `pnpm list --lockfile-only` to inspect dependencies recorded in the lockfile without installing `node_modules`.

*Source batch: `2025-11`.*

In pnpm 10.23, `pnpm list` and `pnpm why` include the `npm:` protocol when displaying aliases, such as `foo npm:is-odd@3.0.1`.

*Source batch: `2026-01-02`.*

In pnpm 10.29, `pnpm list` and `pnpm why` deduplicate repeated subtrees in their output.

*Source batch: `2026-01-02`.*

In pnpm 10.30, `pnpm why` puts the queried package at the root of the tree and follows its dependents back to the workspace roots.

*Source batch: `2026-09-pnpm-release-notes-2`.*

In 12.6, `pnpm -r list --json` emits a single array even with `sharedWorkspaceLockfile: false`. The `--long` and `--parseable` modes read each selected project's modules directory.

*Source batch: `2026-11-pnpm-release-notes-2`.*

In 12.22.0, `pnpm why --ranges <pkg>` shows the range declared by each direct dependent. `pnpm why --json` exposes that range in `requires`.

*Source batch: `2026-11-pnpm-release-notes-2`.*

In 12.22.0, `pnpm list --recursive` lists workspace projects in dependency order. Pass `--no-sort` to keep workspace order.
