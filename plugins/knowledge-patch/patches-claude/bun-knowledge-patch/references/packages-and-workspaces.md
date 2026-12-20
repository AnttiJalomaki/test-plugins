# Packages and workspaces

- [Manifests, scripts, and templates](#manifests-scripts-and-templates)
- [Installing dependencies and migrating lockfiles](#installing-dependencies-and-migrating-lockfiles)
- [Workspaces, catalogs, and dependency overrides](#workspaces-catalogs-and-dependency-overrides)
- [Registries and lifecycle script security](#registries-and-lifecycle-script-security)
- [Packing, publishing, and running packages](#packing-publishing-and-running-packages)
- [Updates, inspection, and dependency maintenance](#updates-inspection-and-dependency-maintenance)

Related topics

- [TypeScript, JSX, and project tooling](build-and-frontend.md#typescript-jsx-and-project-tooling)
- [CLI, environment, and process controls](runtime-and-platform.md#cli-environment-and-process-controls)

## Manifests, scripts, and templates

### JSONC in package manifests
Version boundary: Added in Bun 1.2

Bun accepts comments and trailing commas in `package.json`, including when the file is loaded through `require()` or `import()`. Other tooling may reject this syntax.

Source: <https://bun.sh/blog/bun-v1.2#jsonc-support-in-package-json>

### Working directory for package scripts
Version boundary: Changed in Bun 1.2

`bun run` starts a `package.json` script in the directory containing its manifest, including when you invoke the script from a subdirectory.

Source: <https://bun.sh/blog/bun-v1.2#bun-run-uses-the-correct-directory>

### JSON directory entry points
Version boundary: Changed in Bun 1.2.1

`bun .` no longer tries to execute `index.json` in the current directory.

Source: <https://bun.sh/blog/bun-v1.2.1#bun-run-no-longer-tries-to-execute-json-files>

### Dependency discovery from source files
Version boundary: Added in Bun 1.2.3

Run `bun install --analyze src/**/*.ts` to scan JavaScript or TypeScript imports and add missing packages to `package.json`.

Source: <https://bun.sh/blog/bun-v1.2.3#new-bun-install-analyze>

### Argument positions in eval and print modes
Version boundary: Changed in Bun 1.2.4

`bun --eval` (`-e`) and `bun --print` (`-p`) omit the `[eval]` placeholder from `process.argv`. User arguments start at index 1, immediately after the Bun executable path.

Source: <https://bun.sh/blog/bun-v1.2.4#fixed-process-argv-in-print-and-eval-modes>

### Cursor rules in `bun init`
Version boundary: Added in Bun 1.2.15

`bun init` detects when you're using Cursor and adds a rule that guides its agent to use Bun's CLI and APIs.

Source: <https://bun.sh/blog/bun-v1.2.15>

### Claude Code instructions in `bun init`
Version boundary: Added in Bun 1.2.17

`bun init` generates `CLAUDE.md` when it detects the `claude` CLI on `PATH` and, when Cursor is also in use, symlinks the Cursor rule under `.cursor/rules/` to that file. Set `BUN_AGENT_RULE_DISABLED` or `CLAUDE_CODE_AGENT_RULE_DISABLED` to disable this behavior.

Source: <https://bun.sh/blog/bun-v1.2.17>

### Scripted package.json edits
Version boundary: Added in Bun 1.2.19

Use `bun pm pkg get`, `set`, or `delete` for one or more fields, or `bun pm pkg fix` to correct common manifest errors. Nested fields accept dot notation, and bracket notation can address keys with special characters and array entries.

```sh
bun pm pkg get name version
bun pm pkg set scripts.test=jest version=2.0.0
bun pm pkg delete 'contributors[0]'
```

Source: <https://bun.sh/blog/bun-v1.2.19>

### Run scripts across all workspaces
Version boundary: Added in Bun 1.2.22

Run `bun run --workspaces build` to run the `build` script from each workspace package's `package.json`.

Source: <https://bun.sh/blog/bun-v1.2.22>

### Run multiple package scripts
Version boundary: Added in Bun 1.3.9

`bun run --parallel` starts the selected scripts immediately, and `bun run --sequential` runs them one at a time in order. Both accept script-name globs and work with `--filter` and `--workspaces`, prefix output with the script name and applicable package name, and schedule scripts independently of workspace dependency order while preserving each script's `pre` and `post` hook order.

```sh
bun run --parallel build test
bun run --parallel 'build:*'
# Keep going after a failure, which stops the remaining scripts by default.
bun run --parallel --no-exit-on-error --filter '*' test
# Skip packages that lack the build script.
bun run --sequential --workspaces --if-present build
```

Source: <https://bun.sh/blog/bun-v1.3.9>

### Package names and versions changed by lifecycle hooks
Version boundary: Changed in Bun 1.3.11

When `prepublishOnly`, `prepack`, or `prepare` changes the `name` or `version` in `package.json`, `bun pack` uses the updated values in the tarball filename and `bun publish` uses them in the registry metadata.

Source: <https://bun.sh/blog/bun-v1.3.11>

### Fallback for an invalid NODE executable
Version boundary: Changed in Bun 1.3.11

`bun run --filter` and `bun run --workspaces` use `NODE` only if it points to an executable. Otherwise Bun searches `PATH` or creates its own `node` symlink.

Source: <https://bun.sh/blog/bun-v1.3.11>

### Defaults for `bun init` in new projects and CI
Version boundary: Changed in Bun 1.4.0

`bun init` generates projects with a TypeScript `^7` dependency. When stdin is not a TTY, it behaves like `bun init -y`.

Source: <https://bun.sh/blog/bun-v1.4>

### Package manifest extensions
Version boundary: Added in Bun 1.4.4

Set `packageExtensions` in the root `package.json` to supply a dependency that a third-party package uses but fails to declare. This lets that package resolve the dependency with the isolated linker.

Source: <https://bun.com/blog/bun-v1.4.4>

### Environment files for package commands
Version boundary: Added in Bun 1.4.4

Every package manager command honors `--env-file <file>`, `--no-env-file` and `env = false` in `bunfig.toml`.

Source: <https://bun.com/blog/bun-v1.4.4>

### Array and bracket paths in package manifest edits
Version boundary: Added in Bun 1.4.4

`bun pm pkg set` and `delete` accept array paths such as `contributors[0].name` and bracketed keys such as `exports[./package.json]`.

```sh
bun pm pkg set 'keywords[]=cli'
```

Source: <https://bun.com/blog/bun-v1.4.4>

### Project configuration for runtime auto-install
Version boundary: Changed in Bun 1.4.4

Runtime auto-install honors versions pinned in `bun.lock` or `bun.lockb` and reads registry settings and credentials from `.npmrc`. It applies the project's dev and peer dependencies, overrides, resolutions and catalogs, and loads `workspace:`, `file:` and `link:` dependencies from disk.

Source: <https://bun.com/blog/bun-v1.4.4>

### Local template creation
Version boundary: Changed in Bun 1.4.4

`bun create <local-template> <dir>` merges into an existing directory, lists conflicts and requires `--force` to overwrite files. `--ignore-scripts` skips template scripts, and `ignoreScripts = true` in `bunfig.toml` or `ignore-scripts=true` in `.npmrc` skips the template's preinstall and postinstall tasks.

Source: <https://bun.com/blog/bun-v1.4.4>

## Installing dependencies and migrating lockfiles

### Frozen lockfiles with dependency overrides
Version boundary: Changed in Bun 1.2.8

Bun records even unused `package.json` overrides in the text lockfile and compares overrides in a consistent order. This prevents `bun install --frozen-lockfile` from rejecting a lockfile because of an omitted unused override or a difference in override ordering.

Source: <https://bun.sh/blog/bun-v1.2.8>

### Isolated dependency installs
Version boundary: Added in Bun 1.2.19

Run `bun install --linker=isolated` to opt into a pnpm-style, symlinked `node_modules` layout.

Source: <https://bun.sh/blog/bun-v1.2.19>

### Dependency group precedence
Version boundary: Changed in Bun 1.2.19

When a package appears in multiple groups, Bun resolves it in descending priority from `devDependencies` to `optionalDependencies` to `dependencies` to `peerDependencies`.

Source: <https://bun.sh/blog/bun-v1.2.19>

### Automatic Yarn v1 lockfile migration
Version boundary: Changed in Bun 1.2.20

`bun install` automatically migrates a Yarn v1 `yarn.lock` to `bun.lock`, preserving resolved dependency versions.

Source: <https://bun.sh/blog/bun-v1.2.20>

### Automatic pnpm lockfile migration
Version boundary: Added in Bun 1.2.23

Run `bun install` in a pnpm project to migrate `pnpm-lock.yaml` to `bun.lock`, preserving resolved dependency versions, including workspace and `catalog:` dependencies. If the project has `pnpm-workspace.yaml`, Bun also writes a `workspaces` array to `package.json`.

Source: <https://bun.sh/blog/bun-v1.2.23>

### Target-specific optional dependencies
Version boundary: Added in Bun 1.2.23

Use `bun install --os linux --cpu arm64` to select platform-specific optional dependencies for another target. Repeat a flag to select multiple values, as in `bun install --os darwin --os linux --cpu x64`, or use `bun install --os '*' --cpu '*'` to include all supported targets.

Source: <https://bun.sh/blog/bun-v1.2.23>

### Lockfile-only downloads
Version boundary: Changed in Bun 1.3

`bun install --lockfile-only` fetches only package manifests when generating the lockfile.

Source: <https://bun.sh/blog/bun-v1.3>

### Default linker selection
Version boundary: Changed in Bun 1.3.2

`bun install` records `configVersion` in `bun.lock` or `bun.lockb`, using `1` for new projects and pnpm migrations and `0` for existing Bun lockfiles with no version and for npm or Yarn migrations. Only workspaces with version `1` default to isolated installs, and all other combinations default to hoisted installs unless overridden in `bunfig.toml` or with `--linker=isolated`.

```toml
# bunfig.toml
[install]
linker = "isolated"
```

Source: <https://bun.sh/blog/bun-v1.3.2>

### Git dependency resolution
Version boundary: Changed in Bun 1.3.2

Bun can install GitHub shorthand such as `github:owner/repo#v1.2.3` and tagged URLs such as `git+https://github.com/owner/repo#v1.2.3` through HTTP tarballs. It also recognizes bare `owner/repo` and `owner/repo#branch` shorthands and resolves and records protocol variants such as `git+ssh` and `git+https` separately for the same repository.

Source: <https://bun.sh/blog/bun-v1.3.2>

### Integrity checks for tarball dependencies
Version boundary: Changed in Bun 1.3.10

`bun install` now generates and verifies integrity hashes for GitHub and HTTPS tarball dependencies.

Source: <https://bun.sh/blog/bun-v1.3.10>

### Streaming tarball extraction during installs
Version boundary: Changed in Bun 1.3.13

`bun install` extracts package tarballs while downloading them by default. If streaming causes issues, it can be disabled with `BUN_FEATURE_FLAG_DISABLE_STREAMING_INSTALL=1 bun install`.

Source: <https://bun.sh/blog/bun-v1.3.13>

### Lockfile versions 2 and 3
Version boundary: Changed in Bun 1.4.0

New `bun.lock` files use `lockfileVersion: 2`, which requires an integrity hash for npm tarballs outside the configured registry and rejects `/`, `\`, and `..` in git dependency entries. Bun still loads v0/v1 without those checks and `bun install` migrates them, while lockfiles using nested or version-scoped overrides use version 3 and require a Bun version that can read it.

Source: <https://bun.sh/blog/bun-v1.4>

### Catalog and frozen-lockfile updates
Version boundary: Changed in Bun 1.4.0

Without package names, `bun update` rewrites the root `catalog` and `catalogs` while preserving workspace `catalog:` references, and a `--recursive` or `--filter` update touches the root catalog only if the root is selected. `--frozen-lockfile --lockfile-only` writes nothing, and overrides or catalog changes fail frozen installs.

Source: <https://bun.sh/blog/bun-v1.4>

### npm and pnpm lockfile migration
Version boundary: Changed in Bun 1.4.0

`bun install` can migrate npm `package-lock.json` versions 1 through 4, including bundled and nested dependencies, optional peers, and overrides. pnpm v9 lockfile migration handles patches, snapshot aliases, catalogs, Git `path:` entries, multi-document lockfiles, `runtime:` entries, and named registries.

Source: <https://bun.sh/blog/bun-v1.4>

### musl selection in npm installs
Version boundary: Changed in Bun 1.4.0

On musl-based Linux, the `bun` npm package tries the musl binary first, including on distributions other than Alpine. Its Linux optional dependencies declare `libc` so npm can select the right ABI.

Source: <https://bun.sh/blog/bun-v1.4>

### Exit status when dependency manifests are unavailable
Version boundary: Changed in Bun 1.4

`bun outdated` and `bun update -i` report the fetch error and exit with status 1 when a dependency manifest cannot be fetched.

Source: <https://bun.sh/blog/bun-v1.4>

### Suppressing the slow filesystem warning
Version boundary: Added in Bun 1.4

`BUN_DISABLE_SLOW_FILESYSTEM_WARNING=1 bun install` suppresses the slow filesystem notice.

Source: <https://bun.sh/blog/bun-v1.4>

### Dependencies from local Git repositories
Version boundary: Changed in Bun 1.4

`bun install` resolves `git+file://` dependencies, such as a package declared with the specifier `git+file:///path/to/repository`.

Source: <https://bun.sh/blog/bun-v1.4>

### Local paths in dependency overrides
Version boundary: Changed in Bun 1.4

The root `package.json` can use `file:../` paths in `overrides` and `resolutions`. Bun treats those paths like local paths declared as direct dependencies.

Source: <https://bun.sh/blog/bun-v1.4>

### Native binary linking for nested packages and on Windows
Version boundary: Changed in Bun 1.4

The `nativeDependencies` postinstall shortcut also applies to nested copies of a package. On Windows, the package's `.bin` entry now redirects to the platform binary as it does on POSIX.

Source: <https://bun.sh/blog/bun-v1.4>

### Self-contained workspace dependencies
Version boundary: Added in Bun 1.4.1

List workspace directories under `workspaces.selfContained` in the root `package.json` to give them self-contained `node_modules` directories. Bun also accepts `"installConfig": { "hoistingLimits": "workspaces" }` in the workspace's own manifest.

```json
{
  "workspaces": {
    "packages": ["apps/*"],
    "selfContained": ["apps/desktop"]
  }
}
```

Source: <https://bun.sh/blog/bun-v1.4.1#self-contained-node-modules-for-workspace-packages>

### Offline installs
Version boundary: Added in Bun 1.4.1

`bun install --offline` makes no network requests and fails with an error naming any package missing from the cache. To make this the default, set `offline = true` under `[install]` in `bunfig.toml`.

Source: <https://bun.sh/blog/bun-v1.4.1#bun-install-offline>

### Prefer cached packages during installs
Version boundary: Added in Bun 1.4.1

`bun install --prefer-offline` uses cached package metadata regardless of age and still downloads missing packages. To make this the default, set `prefer = "offline"` under `[install]` in `bunfig.toml`.

Source: <https://bun.sh/blog/bun-v1.4.1#bun-install-prefer-offline>

### Tarball downloads without a lockfile
Version boundary: Changed in Bun 1.4.3

When there is no lockfile, `bun install` and `bun add` skip tarballs for bundled dependencies, packages for other platforms, and dependency groups excluded by `--production` or `--omit`.

Source: <https://bun.com/blog/bun-v1.4.3>

### Yarn Berry and npm shrinkwrap migration
Version boundary: Added in Bun 1.4.4

`bun install` can convert a Yarn 2+ `yarn.lock` to `bun.lock` while preserving pinned versions. It converts `patch:` entries to `patchedDependencies` and copies catalogs from `.yarnrc.yml` into `package.json`. If a pin cannot be preserved, Bun reports the reason and resolves from `package.json` instead. Bun also accepts `npm-shrinkwrap.json` for lockfile migration.

Source: <https://bun.com/blog/bun-v1.4.4>

### Linux optional dependencies by libc
Version boundary: Changed in Bun 1.4.4

On Linux, `bun install` uses `"libc": ["glibc"]` or `"libc": ["musl"]` to select the matching optional native package. Existing lockfiles pick up the `libc` field when those packages are updated or the lockfile is regenerated.

Source: <https://bun.com/blog/bun-v1.4.4>

### Peer dependency version selection
Version boundary: Changed in Bun 1.4.4

A peer supplied by the project, workspace or an ancestor takes precedence even if it is outside the peer's range. Otherwise Bun tries to share a version that satisfies every dependent, preferring an installed version and then the newest registry version. If there is no version that satisfies all ranges, each dependent uses an installed version in its range when available and otherwise uses the shared version.

Source: <https://bun.com/blog/bun-v1.4.4>

### Local paths in `link:` dependencies
Version boundary: Added in Bun 1.4.4

A dependency value such as `"link:./dir"` symlinks the directory into `node_modules`. The path is relative to the declaring `package.json` and requires no prior `bun link` registration.

Source: <https://bun.com/blog/bun-v1.4.4>

### Flags from npm, Yarn and pnpm
Version boundary: Changed in Bun 1.4.4

`bun install`, `bun ci`, `bun add`, `bun remove` and `bun update` reject unknown flags and translate recognized equivalents. For example, `--immutable` maps to `--frozen-lockfile`, `--package-lock-only` to `--lockfile-only`, `--save-dev` to `--dev`, `--no-optional` and `--ignore-optional` to `--omit=optional`, and `--node-linker=isolated` to `--linker=isolated`. Recognized flags with no equivalent, such as `--network-timeout 100000`, are ignored along with their values.

Source: <https://bun.com/blog/bun-v1.4.4>

### Native package binary shims on Windows ARM64
Version boundary: Added in Bun 1.3.11

Bun provides native Windows ARM64 `.bin` shims to launch executables exposed by installed packages.

Source: <https://bun.sh/blog>

### Importing the text lockfile
Version boundary: Added in Bun 1.1.44

Bun can read `bun.lock` through a JavaScript import, so scripts can inspect the lockfile directly.

```js
import lockfile from "./bun.lock";
```

Source: <https://bun.sh/blog>

### Text lockfile opt-in in `bunfig.toml`
Version boundary: Added in Bun 1.1.40

In Bun 1.1.40, set `install.saveTextLockfile` to make `bun install` write the text `bun.lock` format by default.

```toml
[install]
saveTextLockfile = true
```

Source: <https://bun.sh/blog>

### Package fetching from the CLI
Version boundary: Added in Bun 1.4.4

Fetch packages with `bun pm fetch`.

Source: <https://bun.sh/blog>

## Workspaces, catalogs, and dependency overrides

### Overrides to differently named workspace packages
Version boundary: Changed in Bun 1.2.5

`bun install` can read a `bun.lock` that overrides an npm dependency with a differently named workspace package. In `package.json`, `{ "overrides": { "no-deps": "workspace:packages/pkg1" } }` resolves `no-deps` to the workspace at `packages/pkg1` even when its manifest names it `pkg1`.

Source: <https://bun.sh/blog/bun-v1.2.5#fixed-bun-lock-with-workspace-overrides>

### Workspace dependency catalogs
Version boundary: Added in Bun 1.2.14

Define shared versions in `workspaces.catalog` in the root `package.json` and use `"catalog:"` as the dependency version in workspace packages. Bun replaces catalog references with their configured versions when packing or publishing.

```json
{"workspaces": {"packages": ["packages/*"], "catalog": {"react": "^19.0.0"}}}
```

```json
{"name": "my-package", "dependencies": {"react": "catalog:"}}
```

Source: <https://bun.sh/blog/bun-v1.2.14>

### Workspace package linking in `bunfig.toml`
Version boundary: Added in Bun 1.2.16

Set `install.linkWorkspacePackages` to `false` to install workspace dependencies from the registry. It defaults to `true` for local linking, and explicit `workspace:*` dependencies still use the workspace package when the setting is disabled.

```toml
[install]
linkWorkspacePackages = false
```

Source: <https://bun.sh/blog/bun-v1.2.16>

### Workspace linking and exact versions in .npmrc
Version boundary: Added in Bun 1.2.19

`bun install` and `bun add` honor `link-workspace-packages` and `save-exact` in the project's `.npmrc`. Setting `save-exact=true` makes `bun add` save the exact version without a caret prefix.

Source: <https://bun.sh/blog/bun-v1.2.19>

### Catalogs at the top level of package.json
Version boundary: Added in Bun 1.2.19

The root manifest can declare both the default `catalog` and named `catalogs` as top-level fields, including when `workspaces` is an array.

```json
{
  "workspaces": ["packages/*"],
  "catalog": { "react": "18.2.0" },
  "catalogs": { "testing": { "@testing-library/react": "16.0.0" } }
}
```

Source: <https://bun.sh/blog/bun-v1.2.19>

### Dependency commands across workspaces
Version boundary: Added in Bun 1.2.20

Run `bun outdated --recursive` or `bun update -i -r` across all workspaces, or use `bun update -i --filter="my-app"` to scope an interactive update to one workspace. Interactive updates show a `Workspace` column in monorepos. Both commands identify packages using catalogs in that column, and `bun update` handles catalog dependencies.

Source: <https://bun.sh/blog/bun-v1.2.20>

### Workspace installs default to the isolated linker
Version boundary: Changed in Bun 1.3

When `package.json` defines `workspaces`, Bun defaults to isolated installs. Each package can access only its declared dependencies. To opt out, run `bun install --linker=hoisted` or set the linker in `bunfig.toml`.

```toml
[install]
linker = "hoisted"
```

Source: <https://bun.sh/blog/bun-v1.3>

### Selective hoisting with the isolated linker
Version boundary: Added in Bun 1.3.1

In `bunfig.toml`, `install.publicHoistPattern` hoists matching transitive dependencies to the root `node_modules`, while `install.hoistPattern` controls hoisting into `node_modules/.bun/node_modules`. The public setting accepts a string or an array.

```toml
[install]
publicHoistPattern = ["@types/*", "*eslint*"]
hoistPattern = ["*eslint*"]
```

The public setting can also go in `.npmrc` as `public-hoist-pattern[]=@types/*`, with one line per pattern.

Source: <https://bun.sh/blog/bun-v1.3.1>

### Workspace self-dependencies with the isolated linker
Version boundary: Changed in Bun 1.3.1

Isolated installs symlink self-referencing workspace dependencies declared with specifiers such as `workspace:*` or `workspace:.`, so a workspace package can resolve its own exports through `node_modules`.

Source: <https://bun.sh/blog/bun-v1.3.1>

### Optional peers in isolated installs
Version boundary: Changed in Bun 1.3.2

With the isolated linker, an optional peer dependency resolves to an installed package when one is available.

Source: <https://bun.sh/blog/bun-v1.3.2>

### Shared global virtual store for isolated installs
Version boundary: Added in Bun 1.3.14

The experimental global virtual store is off by default. With the isolated linker, enable it with `BUN_INSTALL_GLOBAL_STORE=1` or the following `bunfig.toml` setting.

```toml
[install]
globalStore = true
```

Eligible packages are symlinked into the shared cache's `links/` directory. A package and all of its transitive dependencies must come from immutable cache sources such as npm, Git, or tarballs, without patches or trusted lifecycle scripts. Ineligible packages fall back to per-project copies.

Source: <https://bun.sh/blog/bun-v1.3.14>

### Implicit optional peer dependencies
Version boundary: Changed in Bun 1.3.14

A package name listed only in `peerDependenciesMeta` now creates an implicit optional peer dependency with the range `"*"`.

Source: <https://bun.sh/blog/bun-v1.3.14>

### Workspace filtering for dependency commands
Version boundary: Added in Bun 1.4.0

Target a workspace from the repository root with `bun add zod --filter api`, or use `--filter` with `bun remove` or `bun update`. In workspace filters, `web...` selects `web` and its dependencies, while `...web` selects workspaces that depend on `web`.

Source: <https://bun.sh/blog/bun-v1.4>

### Adding a dependency through the default catalog
Version boundary: Added in Bun 1.4.0

`bun add react --catalog` records the package in the root catalog and writes `"catalog:"` as the dependency version in the workspace manifest. Plain `bun add` automatically uses an existing entry in the default catalog.

Source: <https://bun.sh/blog/bun-v1.4>

### Nested and version-scoped overrides
Version boundary: Added in Bun 1.4.0

Scope an override to a dependency's child with npm's nested form, Yarn's `a/b`, or pnpm's `a>b`. A key can also include a version range.

```json
{
  "overrides": {
    "express": { "qs": "6.13.0" },
    "lodash@<4.17.21": "4.17.21"
  }
}
```

Source: <https://bun.sh/blog/bun-v1.4>

### Per-package lifecycle script controls
Version boundary: Added in Bun 1.3.2

In `package.json`, `nativeDependencies` tells Bun to link a package's platform-specific optional binary in place of running its postinstall script, while `ignoreScripts` skips the listed packages' lifecycle scripts even if they are trusted. Disable the respective behaviors with `BUN_FEATURE_FLAG_DISABLE_NATIVE_DEPENDENCY_LINKER=1` or `BUN_FEATURE_FLAG_DISABLE_IGNORE_SCRIPTS=1`.

```json
{
  "nativeDependencies": ["esbuild"],
  "ignoreScripts": ["sharp"]
}
```

Source: <https://bun.sh/blog/bun-v1.4>

### Shared store when opting into the isolated linker
Version boundary: Changed in Bun 1.4.0

Selecting `bun install --linker=isolated` opts into the shared global virtual store. The isolated linker remains opt-in for existing projects.

Source: <https://bun.sh/blog/bun-v1.4>

### Package configuration precedence
Version boundary: Changed in Bun 1.4.0

For the same key, the project's `bunfig.toml` takes precedence over any `.npmrc`.

Source: <https://bun.sh/blog/bun-v1.4>

### Workspace ranges in downloaded packages
Version boundary: Changed in Bun 1.4.0

`workspace:` ranges resolve only in the root or workspace manifests and fail as unknown ranges in downloaded packages.

Source: <https://bun.sh/blog/bun-v1.4>

### Disable fallback hoisting for isolated installs
Version boundary: Added in Bun 1.4.0

Set `hoist = false` in the `[install]` section of `bunfig.toml` or `hoist=false` in `.npmrc` to disable the isolated linker's fallback in `node_modules/.bun/node_modules`. Packages that relied on this fallback for undeclared dependencies get `MODULE_NOT_FOUND`.

```toml
[install]
hoist = false
```

Source: <https://bun.sh/blog/bun-v1.4>

### Extension fallback for wildcard package targets
Version boundary: Changed in Bun 1.4.0

When a wildcard target in `package.json` `exports` or `imports` points to a missing file, Bun retries with known extensions or substitutes `.ts` for `.js`.

Source: <https://bun.sh/blog/bun-v1.4>

### Wildcard dependencies on versionless or prerelease workspaces
Version boundary: Changed in Bun 1.4.1

A dependency such as `"pkg": "*"` can point to a local workspace with no `version` or a prerelease version without forcing resolution on every `bun install`. `bun prune` and `bun dedupe` now accept the resulting lockfile.

Source: <https://bun.com/blog/bun-v1.4.1#bun-install>

## Registries and lifecycle script security

### Postinstall scripts for trusted global packages
Version boundary: Changed in Bun 1.2.12

Globally installed packages can now run their `postinstall` scripts when explicitly allowed through `trustedDependencies`.

Source: <https://bun.sh/blog/bun-v1.2.12>

### Byte order marks in `.npmrc`
Version boundary: Changed in Bun 1.2.13

Bun handles byte order marks when reading `.npmrc`, including UTF-16 files with a BOM.

Source: <https://bun.sh/blog/bun-v1.2.13>

### Security scanner for package installs
Version boundary: Added in Bun 1.2.21

Install a scanner package and set `scanner` under `[install.security]` in `bunfig.toml`. Once configured, `bun install` invokes the scanner before installing packages and cancels the installation if it reports a vulnerability with `fatal` severity.

```toml
[install.security]
scanner = "@my-company/bun-security-scanner"
```

Source: <https://bun.sh/blog/bun-v1.2.21>

### Package security scanner warnings
Version boundary: Added in Bun 1.3

When a configured package security scanner reports a `warn` finding, Bun prompts to continue in an interactive terminal and exits immediately in CI.

Source: <https://bun.sh/blog/bun-v1.3>

### Registry email in .npmrc
Version boundary: Added in Bun 1.3.1

`bun install` reads and forwards a registry's `:email` from `.npmrc` for both default and scoped registries. Set it alongside the username and password or token when the registry requires an email.

```ini
//registry.example.com/:email=user@example.com
//registry.example.com/:_authToken=YOUR_TOKEN
```

Source: <https://bun.sh/blog/bun-v1.3.1>

### Workspace dependencies in install security scans
Version boundary: Changed in Bun 1.3.4

The configured install security scanner now receives dependencies from workspace packages as part of the full dependency tree.

Source: <https://bun.sh/blog/bun-v1.3.4>

### Environment variable expansion in .npmrc
Version boundary: Changed in Bun 1.3.5

Bun expands `${VAR}` in unquoted, single-quoted, and double-quoted `.npmrc` values. For an undefined variable, `${VAR}` stays literal and `${VAR?}` expands to an empty string, as in `//registry.npmjs.org/:_authToken="${NPM_TOKEN?}"`.

Source: <https://bun.sh/blog/bun-v1.3.5>

### Lifecycle scripts for non-registry dependencies
Version boundary: Changed in Bun 1.3.5

Dependencies installed via `file:`, `link:`, `git:`, or `github:` now require an explicit `trustedDependencies` entry to run lifecycle scripts.

Source: <https://bun.sh/blog/bun-v1.3.5>

### Tarball symlinks during package installation
Version boundary: Changed in Bun 1.3.6

Tarball extraction during `bun install` rejects absolute symlink targets and relative symlink targets that would escape the extraction directory.

Source: <https://bun.sh/blog/bun-v1.3.6>

### Registry paths in npm auth token matching
Version boundary: Changed in Bun 1.3.11

Bun now considers the registry path as well as the hostname when matching auth tokens from `.npmrc`.

Source: <https://bun.sh/blog/bun-v1.3.11>

### Exact package names for lifecycle script trust
Version boundary: Changed in Bun 1.4.0

`trustedDependencies` and `--trust` match exact package names. Entries loaded from legacy `bun.lockb` still match by hash.

Source: <https://bun.sh/blog/bun-v1.4>

### `.npmrc` credentials for registries configured in `bunfig.toml`
Version boundary: Changed in Bun 1.4.0

Registry settings present only in `.npmrc`, such as `//host/:_authToken`, also apply to registries declared in `bunfig.toml`.

Source: <https://bun.sh/blog/bun-v1.4>

### List dependencies allowed to run lifecycle scripts
Version boundary: Added in Bun 1.4.0

`bun pm ls --trusted` filters the tree to dependencies permitted to run lifecycle scripts by `trustedDependencies` or Bun's default trusted list. It can be combined with `--all`.

Source: <https://bun.sh/blog/bun-v1.4>

### Credentials embedded in registry URLs
Version boundary: Changed in Bun 1.4

Bun sends credentials embedded in a registry URL in the `Authorization` header. This applies to `--registry`, `BUN_CONFIG_REGISTRY`, `npm_config_registry`, and the `url` in a `bunfig.toml` registry object.

Source: <https://bun.sh/blog/bun-v1.4>

### Home directory fallback for `.npmrc`
Version boundary: Changed in Bun 1.4

When `XDG_CONFIG_HOME` is set and `$XDG_CONFIG_HOME/.npmrc` is absent, `bun install` and `bun publish` read registry settings and credentials from `$HOME/.npmrc`.

Source: <https://bun.sh/blog/bun-v1.4>

### Release-age units and per-version exclusions
Version boundary: Changed in Bun 1.4.4

`minimumReleaseAge` accepts durations with units and still interprets plain numbers as seconds. Use a `name@version` exclusion to exempt one release while keeping the age requirement for other versions of the package.

Source: <https://bun.com/blog/bun-v1.4.4>

### Package selection and lifecycle scripts in `bunx`
Version boundary: Added in Bun 1.4.4

`bunx --minimum-release-age <seconds>` applies the age requirement to packages it downloads. `bunx --trust` runs lifecycle scripts for the package and all its dependencies. Use `bunx --cwd <dir>` to run the tool from another directory or `bunx -p pkg cmd` to run `cmd` with `pkg`'s binaries first in `PATH`.

Source: <https://bun.com/blog/bun-v1.4.4>

### Registry config and system CAs for installs
Version boundary: Added in Bun 1.4.4

`bun install` reads the `.npmrc` pointed to by `NPM_CONFIG_USERCONFIG`, including the temporary file created by `actions/setup-node` for private registries. `--use-system-ca` works with install and other package manager commands.

Source: <https://bun.com/blog/bun-v1.4.4>

## Packing, publishing, and running packages

### Custom output paths for package tarballs
Version boundary: Added in Bun 1.2.4

Use `bun pm pack --filename build/my-package.tgz` to set the output tarball path. The path is relative to the project root and can include subdirectories.

Source: <https://bun.sh/blog/bun-v1.2.4#bun-pm-pack-filename>

### Publish tokens from the environment
Version boundary: Added in Bun 1.2.5

Set the `NPM_CONFIG_TOKEN` environment variable to authenticate `bun publish`, including when invoking it from CI.

Source: <https://bun.sh/blog/bun-v1.2.5#npm-config-token-support-in-bun-publish>

### Nested exclusions in `bun pack`
Version boundary: Changed in Bun 1.2.8

An exclusion pattern can filter files or subdirectories inside an included directory.

```sh
bun pack --exclude "src/**/test/**" --include "src/**"
```

Source: <https://bun.sh/blog/bun-v1.2.8>

### Tarball filename on stdout
Version boundary: Added in Bun 1.2.19

`bun pm pack --quiet` prints only the resulting tarball's filename to stdout so scripts can capture it directly.

Source: <https://bun.sh/blog/bun-v1.2.19>

### Executables in package tarballs
Version boundary: Changed in Bun 1.3.1

`bun pm pack` always includes files and directories declared in `bin` and `directories.bin`, even when omitted from `files`. Paths listed in both places appear only once.

Source: <https://bun.sh/blog/bun-v1.3.1>

### Manifest changes from pack hooks
Version boundary: Changed in Bun 1.3.7

`bun pm pack` re-reads `package.json` after running `prepack`, `prepare`, and `prepublishOnly`, so changes those scripts make to the manifest are reflected in the tarball.

Source: <https://bun.sh/blog/bun-v1.3.7>

### Global npm installation on Windows
Version boundary: Changed in Bun 1.3.8

`npm i -g bun` works on Windows.

Source: <https://bun.sh/blog/bun-v1.3.8>

### README metadata from `bun publish`
Version boundary: Changed in Bun 1.3.14

Workspace and tarball publishes now populate the registry's `readme` and `readmeFilename` metadata from the first `README` or `README.*` file, matched case-insensitively. A `readme` field in `package.json` takes precedence.

Source: <https://bun.sh/blog/bun-v1.3.14>

### Scoped packages in `bunx`
Version boundary: Changed in Bun 1.3.14

`bunx @scope/name` no longer runs an unrelated executable from `PATH` when it matches the unscoped name inferred from the package.

Source: <https://bun.sh/blog/bun-v1.3.14>

### Publishing multiple workspaces
Version boundary: Added in Bun 1.4.4

Use `bun publish --recursive` for workspace publishing, or `bun publish --filter "@acme/*"` to select matching workspaces. Bun packs all selected packages before publishing any and skips private packages and versions already on the registry, so a failed run can be retried.

Source: <https://bun.com/blog/bun-v1.4.4>

### Publishing tags, registries and provenance
Version boundary: Changed in Bun 1.4.4

A prerelease package version requires `--tag` or `publishConfig.tag`. Set `publishConfig.registry` or `publishConfig["@scope:registry"]` to choose the publication registry. Requests for provenance through `--provenance`, `publishConfig.provenance` or `NPM_CONFIG_PROVENANCE` now raise an error.

Source: <https://bun.com/blog/bun-v1.4.4>

### Workspace dependencies in packed packages
Version boundary: Changed in Bun 1.4.4

`workspace:*` can refer to the root package during install, pack and publish. When packing or publishing, Bun resolves `workspace:` and `catalog:` versions from the `package.json` files, including catalog entries that point to another workspace.

Source: <https://bun.com/blog/bun-v1.4.4>

### Dry runs for package operations
Version boundary: Changed in Bun 1.4.4

`--dry-run` prevents writes in `bun link`, `bun unlink`, `bun pm version`, `bun pm cache rm`, `bun pm trust`, `bun pm pkg` and `bun pm migrate`. A dry run of `bun install` also skips the project's lifecycle scripts.

Source: <https://bun.com/blog/bun-v1.4.4>

## Updates, inspection, and dependency maintenance

### Package metadata with `bun pm view`
Version boundary: Added in Bun 1.2.15

Use `bun pm view express@4.18.2` to inspect a specific version, `bun pm view next property.path` to select a nested metadata field, or `bun pm view bun --json` for JSON output.

Source: <https://bun.sh/blog/bun-v1.2.15>

### Catalog dependencies in `bun outdated`
Version boundary: Added in Bun 1.2.16

`bun outdated` reports available updates for dependencies declared with `catalog:`. To check a single workspace package named `app`, run `bun outdated -F app`.

Source: <https://bun.sh/blog/bun-v1.2.16>

### Package metadata command rename
Version boundary: Changed in Bun 1.2.17

Use `bun info` to query registry package metadata. `bun pm view` still works as an alias.

Source: <https://bun.sh/blog/bun-v1.2.17>

### Proxy settings for `bun audit`
Version boundary: Changed in Bun 1.2.17

`bun audit` respects the `HTTP_PROXY` and `HTTPS_PROXY` environment variables.

Source: <https://bun.sh/blog/bun-v1.2.17>

### Set the package version with bun pm version
Version boundary: Added in Bun 1.2.18

Run `bun pm version` to see the current package version. To update `package.json`, pass `patch`, `minor`, `major`, `prerelease`, or an explicit version. Use `from-git` to take the version from the latest Git tag.

```sh
bun pm version prerelease --preid beta
bun pm version 1.2.3 --no-git-tag-version
```

Use `--no-git-tag-version` to skip Git operations, `--allow-same-version` to allow the current version, and `--message=<message>` or `-m` to set the commit message.

Source: <https://bun.sh/blog/bun-v1.2.18>

### Trace installed dependencies with bun why
Version boundary: Added in Bun 1.2.19

`bun why <package>` reports the dependency chain that led to a package being installed. A quoted glob such as `bun why "@types/*"` queries multiple packages, and `--depth` and `--top` control output verbosity.

Source: <https://bun.sh/blog/bun-v1.2.19>

### Filters for bun audit
Version boundary: Added in Bun 1.2.21

`--audit-level` sets the minimum reported severity (`low`, `moderate`, `high`, or `critical`). Use `--prod` for production dependencies only and repeat `--ignore` to exclude multiple CVE IDs.

```sh
bun audit --prod --audit-level=high --ignore CVE-2023-12345 --ignore CVE-2023-67890
```

Source: <https://bun.sh/blog/bun-v1.2.21>

### Interactive dependency updates
Version boundary: Changed in Bun 1.3.2

`bun update --interactive` installs the selected updates into `node_modules`, including when run with `--latest`. It preserves `npm:` alias prefixes and version range operators in `package.json`.

Source: <https://bun.sh/blog/bun-v1.3.2>

### Compare package contents with `bun pm diff`
Version boundary: Added in Bun 1.4.0

A package name alone compares the locked version with the latest release, and the summary flags new install scripts and imports of `child_process`, `fs`, `net`, or `vm`. You can also compare two published versions or a local directory with a published version, with an optional file glob.

```sh
bun pm diff react-dom@18.2.0 18.3.1 '*.min.js'
bun pm diff ./vendored-pkg pkg@2.1.0
```

Source: <https://bun.sh/blog/bun-v1.4>

### Apply dependency audit fixes
Version boundary: Added in Bun 1.4.0

`bun audit fix` upgrades vulnerable packages to safe versions and installs them. Use `--dry-run` to preview changes or `--latest` to permit upgrades that require a new major version.

Source: <https://bun.sh/blog/bun-v1.4>

### Deduplicate compatible locked versions
Version boundary: Added in Bun 1.4.0

`bun dedupe` merges duplicate versions in `bun.lock` when one version satisfies the relevant ranges and leaves `package.json` unchanged. `bun dedupe --check` fails the check when it finds duplicates.

Source: <https://bun.sh/blog/bun-v1.4>

### Prune installed dependencies
Version boundary: Added in Bun 1.4.0

`bun prune` removes packages from `node_modules` when they are absent from `bun.lock`. Run `bun prune --production` after a build to remove dev dependencies too.

Source: <https://bun.sh/blog/bun-v1.4>

### Dependency license reports
Version boundary: Added in Bun 1.4.0

`bun pm licenses` lists dependencies by license. Use `--json` for machine-readable output and `--prod` to skip dev dependencies.

Source: <https://bun.sh/blog/bun-v1.4>

### Updating transitive dependencies
Version boundary: Changed in Bun 1.4.0

`bun update` now updates transitive dependencies. `bun update <name>` updates the package wherever it appears, and quoted patterns such as `bun update '@types/*' --latest` select multiple packages.

Source: <https://bun.sh/blog/bun-v1.4>

### Updates across multiple workspaces
Version boundary: Changed in Bun 1.4.0

`bun update --recursive` and `bun update --filter` update dependencies and write the `package.json` in every selected workspace. Both `bun update` and `bun outdated` accept repeated `--filter` flags, so you can combine positive patterns and exclude workspaces with `!`.

```sh
bun update --filter 'pkg-*' --filter '!pkg-c'
```

Source: <https://bun.sh/blog/bun-v1.4>

### Reapplying dependency patches on upgrade
Version boundary: Changed in Bun 1.4.0

The next install reapplies `patchedDependencies` in existing `node_modules` once. Shared install caches now distinguish patches using the entire patch file.

Source: <https://bun.sh/blog/bun-v1.4>

### Patching Git and tarball dependencies
Version boundary: Added in Bun 1.4

`bun patch` supports dependencies installed from Git repositories and tarballs.

Source: <https://bun.sh/blog/bun-v1.4>

### Dependency selection in `bun update`
Version boundary: Changed in Bun 1.4.0

`bun update <name>` exits with status 1 when no dependency uses that name. `bun update --production` (or `--prod`) updates only `dependencies` and `optionalDependencies`.

Source: <https://bun.sh/blog/bun-v1.4>

### Interactive updates require a terminal
Version boundary: Changed in Bun 1.4.0

`bun update -i` prints an error and exits with status 1 when stdin is not a TTY. Use `bun update` or `bun outdated` in CI or with piped stdin.

Source: <https://bun.sh/blog/bun-v1.4>

### Deprecated package versions
Version boundary: Changed in Bun 1.4.4

`bun install` warns about deprecated packages and prefers non-deprecated versions when resolving a range. `bun add pkg` skips a deprecated `latest`. Versions in `bun.lock` stay pinned until `bun update`.

Source: <https://bun.com/blog/bun-v1.4.4>

### Direct-only dependency updates
Version boundary: Added in Bun 1.4.4

`bun update --depth 0` updates dependencies declared in `package.json` and keeps transitive versions pinned in `bun.lock`.

Source: <https://bun.com/blog/bun-v1.4.4>

### Check for prunable packages
Version boundary: Added in Bun 1.4.4

`bun prune --check` previews removals without deleting packages and exits with status 1 if it would remove anything.

Source: <https://bun.com/blog/bun-v1.4.4>
