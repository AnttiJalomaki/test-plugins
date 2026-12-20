# Ecosystem, Documentation, and Migrations

## Installing and upgrading the CLI

### Platform binary package names
Version boundary: Changed in 2.9.0

Platform binaries are published as scoped `@turbo/{platform}` packages. The Node shim also resolves legacy unscoped binary package names.

Source: <https://turborepo.dev/blog/2-9>

### Catalog-aware upgrades
Version boundary: Changed in 2.10.0

The migration codemod handles package-manager catalogs when upgrading Turborepo with `npx @turbo/codemod migrate`.

Source: <https://turborepo.dev/blog/2-10>

### Android support in Termux
Version boundary: Added in 2.10.8

Turborepo runs on Android through Termux.

Source: <https://github.com/vercel/turborepo/releases/tag/v2.10.8>

### Versioned standalone archives
Version boundary: Added in 2.11.5

Turborepo publishes standalone `turbo` archives by version, so you can download a specific release without installing the npm package.

Source: <https://github.com/vercel/turborepo/releases/tag/v2.11.5>

### Standalone shell installers
Version boundary: Added in 2.11.5

Turborepo provides installer URLs for installing the standalone CLI with `curl | bash`.

Source: <https://github.com/vercel/turborepo/releases/tag/v2.11.5>

### Standalone installer upgrades and removal
Version boundary: Changed in 2.11.6

Rerunning the standalone installer can upgrade an existing installation. The POSIX installer gained an uninstall mode in 2.11.9.

Source: <https://github.com/vercel/turborepo/releases/tag/v2.11.6>, <https://github.com/vercel/turborepo/releases/tag/v2.11.9>

### Automatic CLI downloads
Version boundary: Changed in 2.11.8

Automatic downloads of Turbo use the repository's package manager.

Source: <https://github.com/vercel/turborepo/releases/tag/v2.11.8>

### Canary standalone installs
Version boundary: Added in 2.11.11

The standalone installers support canary releases.

Source: <https://github.com/vercel/turborepo/releases/tag/v2.11.11>

### glibc detection across directories
Version boundary: Changed in 2.11.16

Turborepo detects glibc when the loader and libc are installed in different directories.

Source: <https://github.com/vercel/turborepo/releases>

## Package-manager declarations and package resolution

### Custom package-manager version URLs
Version boundary: Changed in 2.4.0

The version portion of `packageManager` can be a custom URL.

Source: <https://turborepo.dev/blog/turbo-2-4>

### Yarn Berry workspace resolution
Version boundary: Changed in 2.4.0

Turborepo honors `handleTransparentWorkspaces` when resolving Yarn Berry workspace dependencies.

Source: <https://turborepo.dev/blog/turbo-2-4>

### pnpm workspace linking
Version boundary: Changed in 2.6.0

Turborepo reads `linkWorkspacePackages` from `pnpm-workspace.yaml` and honors its `deep` value.

Source: <https://turborepo.dev/blog/turbo-2-6>

### Workspace globs with a leading `./`
Version boundary: Changed in 2.8.0

Turborepo normalizes workspace globs with a leading `./`, such as `./packages/*`.

Source: <https://turborepo.dev/blog/2-8>

### Git dependencies with Bun
Version boundary: Changed in 2.8.0

Turborepo supports GitHub and Git dependencies when using Bun.

Source: <https://turborepo.dev/blog/2-8>

### Yarn resolution order
Version boundary: Changed in 2.10.13

Turborepo preserves the declaration order of Yarn `resolutions`.

Source: <https://github.com/vercel/turborepo/releases/tag/v2.10.13>

### Package alias resolution
Version boundary: Changed in 2.10.13

Resolving a package alias returns the resolved package's name.

Source: <https://github.com/vercel/turborepo/releases/tag/v2.10.13>

### Package-manager declarations
Version boundary: Added in 2.11.0

Use `devEngines.packageManager` in `package.json`, including in workspace packages. Its `version` field accepts semver ranges, and the top-level `packageManager` field accepts Corepack integrity hashes.

```json
{
  "devEngines": {
    "packageManager": { "name": "pnpm", "version": "^10.0.0" }
  }
}
```

Source: <https://github.com/vercel/turborepo/releases/tag/v2.11.0>

### nub and aube support
Version boundary: Added in 2.11.0

Turborepo recognizes nub and aube as JavaScript package managers. `create-turbo` offers nub as a scaffolding option.

Source: <https://github.com/vercel/turborepo/releases/tag/v2.11.0>

### Package-manager error paths
Version boundary: Changed in 2.11.5

Package-manager errors report the source path so you can locate the file associated with the error.

Source: <https://github.com/vercel/turborepo/releases/tag/v2.11.5>

### pnpm 12 catalog entries
Version boundary: Changed in 2.11.15

Turborepo reads pnpm 12 catalog entries from `catalog.entries` in `pnpm-workspace.yaml`.

Source: <https://github.com/vercel/turborepo/releases>

### Literal asterisks in package entry targets
Version boundary: Changed in 2.11.17

Turborepo preserves literal `*` characters in targets of exact `exports` and `imports` entries.

Source: <https://github.com/vercel/turborepo/releases>

### Direct dependencies rewritten by pnpm range overrides
Version boundary: Changed in 2.11.17-canary.1

Turborepo resolves pnpm direct dependencies even when a range override rewrites them.

Source: <https://github.com/vercel/turborepo/releases>

## Lockfile support

### Stable Bun package manager support
Version boundary: Changed in 2.6.0

Turborepo understands Bun's text `bun.lock` format at `v1`. It can invalidate cached tasks by package when dependencies change, so tasks in packages with unchanged dependencies can still hit the cache.

Source: <https://turborepo.dev/blog/turbo-2-6>

### pnpm 11 lockfiles
Version boundary: Added in 2.10.0

Turborepo supports pnpm 11 multi-document lockfiles and flat patch lockfiles.

Source: <https://turborepo.dev/blog/2-10>

### `nub.lock` support
Version boundary: Added in 2.10.10

Turborepo supports repositories that use a `nub.lock` lockfile.

Source: <https://github.com/vercel/turborepo/releases/tag/v2.10.10>

### Bun lockfiles and pruning
Version boundary: Changed in 2.10.10

Turborepo accepts Bun lockfiles with `lockfileVersion: 3`. For Bun workspaces, `turbo prune` preserves object-valued `overrides`, `trustedDependencies`, workspace binaries, and Git dependency integrity metadata.

Source: <https://github.com/vercel/turborepo/releases/tag/v2.10.10>

### pnpm 6 single-package lockfiles
Version boundary: Changed in 2.10.13

Turborepo accepts pnpm 6 lockfiles from single-package projects.

Source: <https://github.com/vercel/turborepo/releases/tag/v2.10.13>

### Nested Bun package keys
Version boundary: Changed in 2.10.13

Turborepo preserves nested package keys when processing Bun lockfiles.

Source: <https://github.com/vercel/turborepo/releases/tag/v2.10.13>

### Bun lockfile version 2
Version boundary: Added in 2.11.0

Turborepo accepts Bun lockfiles with `lockfileVersion: 2`.

Source: <https://github.com/vercel/turborepo/releases/tag/v2.11.0>

### pnpm 8 single-project lockfiles
Version boundary: Changed in 2.11.10

Turborepo accepts pnpm 8 lockfiles from single-project repositories.

Source: <https://github.com/vercel/turborepo/releases/tag/v2.11.10>

### pnpm v13 lockfiles
Version boundary: Added in 2.11.12

Turborepo accepts pnpm v13 lockfiles.

Source: <https://github.com/vercel/turborepo/releases/tag/v2.11.12>

### Registry fields in Yarn Classic lockfiles
Version boundary: Changed in 2.11.17-canary.1

Turborepo preserves the `registry` field when it writes Yarn v1 lockfile entries.

Source: <https://github.com/vercel/turborepo/releases>

## Pruning workspaces

### Git-aware pruning
Version boundary: Added in 2.4.0

`turbo prune` can respect `.gitignore` through the `--use-gitignore` flag.

Source: <https://turborepo.dev/blog/turbo-2-4>

### Yarn Berry pruning with build metadata
Version boundary: Changed in 2.4.0

`turbo prune` supports Yarn Berry's `built` dependency metadata.

Source: <https://turborepo.dev/blog/turbo-2-4>

### Pruning Bun workspaces
Version boundary: Added in 2.5.0

Run `turbo prune web` to create a partial monorepo for `web` in a Bun v1.2+ repository with a text lockfile.

Source: <https://turborepo.dev/blog/turbo-2-5>

### pnpm workspace injection during pruning
Version boundary: Changed in 2.6.0

`turbo prune` supports pnpm's `injectWorkspacePackages` setting.

Source: <https://turborepo.dev/blog/turbo-2-6>

### Pruning Bun configuration and patches
Version boundary: Changed in 2.7.0

`turbo prune` copies `bunfig.toml` into the pruned workspace and handles Bun's `patchedDependencies`.

Source: <https://turborepo.dev/blog/turbo-2-7>

### Global files in pruned workspaces
Version boundary: Added in 2.9.0

Set `futureFlags.pruneIncludesGlobalFiles` to `true` so `turbo prune` copies files matching `globalDependencies` globs into the output directory.

Source: <https://turborepo.dev/blog/2-9>

### Deprecated prune scope flag
Version boundary: Deprecated in 2.9.0

Pass the package as a positional argument, as in `turbo prune web`, to replace `turbo prune --scope=web`.

Source: <https://turborepo.dev/blog/2-9>

### Pruning pnpm workspaces with separate lockfiles
Version boundary: Changed in 2.9.0

`turbo prune` supports pnpm workspaces that use per-workspace lockfiles.

Source: <https://turborepo.dev/blog/2-9>

### Pruning pnpm workspace dependencies
Version boundary: Changed in 2.10.7

`turbo prune` preserves pnpm workspace-root dependencies and aliased dependencies.

Source: <https://github.com/vercel/turborepo/commit/ee509650ddcb3ab8aa8f5c20e64eef28879fc39b>

### Production pruning
Version boundary: Added in 2.11.0

Run `turbo prune web --production` to prune for a production install. For Bun workspaces, production pruning drops workspace dev dependencies, including those declared with wildcard ranges.

Source: <https://github.com/vercel/turborepo/releases/tag/v2.11.0>

### Task-aware package selection
Version boundary: Added in 2.11.0

Package queries and pruning can use task selection to determine which packages to include.

Source: <https://github.com/vercel/turborepo/releases/tag/v2.11.0>

### Task environment modes in pruned workspaces
Version boundary: Changed in 2.11.0

Pruning preserves the environment modes configured for tasks.

Source: <https://github.com/vercel/turborepo/releases/tag/v2.11.0>

### Yarn patches in pruned workspaces
Version boundary: Changed in 2.11.6

`turbo prune` preserves Yarn patch resolutions whose selectors use the `npm:` protocol.

Source: <https://github.com/vercel/turborepo/releases/tag/v2.11.6>

### Setup in pruned workspaces
Version boundary: Added in 2.11.8

`turbo prune` preserves setup lock declarations. As of 2.11.9, `turbo setup` can run in pruned output without a Git repository.

Source: <https://github.com/vercel/turborepo/releases/tag/v2.11.8>, <https://github.com/vercel/turborepo/releases/tag/v2.11.9>

### npm and pnpm pruning
Version boundary: Changed in 2.11.8

Pruned npm workspaces support npm patches and omit optional peers from the pruned lockfile. Pruned pnpm lockfiles preserve unrecognized settings and omit unused catalog snapshots.

Source: <https://github.com/vercel/turborepo/releases/tag/v2.11.8>

## Scaffolding and generators

### Scaffolding without Git initialization
Version boundary: Added in 2.6.0

Pass `--no-git` to `create-turbo` to skip Git initialization.

Source: <https://turborepo.dev/blog/turbo-2-6>

### Concurrent generator runs
Version boundary: Changed in 2.10.11

Concurrent generator runs use separate configuration bundles to avoid interference between runs.

Source: <https://github.com/vercel/turborepo/releases/tag/v2.10.11>

### pnpm generators and esbuild
Version boundary: Changed in 2.11.1

Generators running under pnpm allow esbuild builds.

Source: <https://github.com/vercel/turborepo/releases/tag/v2.11.1>

### Generator exit status
Version boundary: Changed in 2.11.11

`turbo gen` propagates its child process's exit code.

Source: <https://github.com/vercel/turborepo/releases/tag/v2.11.11>

### Proxy bypass for downloads
Version boundary: Changed in 2.11.11

Downloads of examples and repositories honor `NO_PROXY`.

Source: <https://github.com/vercel/turborepo/releases/tag/v2.11.11>

## Repository library

### Workspace discovery without a package graph
Version boundary: Added in 2.10.13

Pass the `skipPackageGraph: true` option to `Workspace.find` in `@turbo/repository` to discover the workspace without building its package graph.

Source: <https://github.com/vercel/turborepo/releases/tag/v2.10.13>

### Package-manager discovery in `@turbo/repository`
Version boundary: Changed in 2.11.0

When a repository does not declare a package manager, `@turbo/repository` falls back to detecting it from the lockfile.

Source: <https://github.com/vercel/turborepo/releases/tag/v2.11.0>

### Repository lockfile metadata
Version boundary: Added in @turbo/repository 0.0.1-canary.25

The repository library exposes a flat list of lockfile packages for uses such as dependency metrics. Version 0.0.1-canary.26 expands the metadata available for those packages.

Source: <https://github.com/vercel/turborepo/releases/tag/v2.11.0>

## Cargo and Go workspaces

### Cargo-only repositories
Version boundary: Added in 2.10.6

Experimental Cargo support covers Cargo-only repositories and infers Cargo workspace tasks. It also provides crate-scoped verification tasks.

Source: <https://github.com/vercel/turborepo/releases/tag/v2.10.6>

### Native Cargo formatting
Version boundary: Added in 2.10.8

Turborepo provides a native formatting task for Cargo workspaces.

Source: <https://github.com/vercel/turborepo/releases/tag/v2.10.8>

### Experimental native Go workspaces
Version boundary: Added in 2.10.13

Turborepo can discover Go workspaces, track Go changes, and plan pruning for Go workspaces. It provides native Go task tables with input and output contracts, and task caching accounts for external dependency resolution and the Go toolchain environment.

Source: <https://github.com/vercel/turborepo/releases/tag/v2.10.13>

### Cargo root packages
Version boundary: Added in 2.10.13

Turborepo can discover Cargo packages declared in the root `Cargo.toml`.

Source: <https://github.com/vercel/turborepo/releases/tag/v2.10.13>

### Cargo workspace commands
Version boundary: Added in 2.11.0

Experimental Cargo workspace support includes `turbo watch` and `turbo prune`.

Source: <https://github.com/vercel/turborepo/releases/tag/v2.11.0>

### Cargo workspace package name
Version boundary: Changed in 2.11.0

With experimental Cargo workspace support, you must declare a name for the workspace package.

Source: <https://github.com/vercel/turborepo/releases/tag/v2.11.0>

### Native Go task behavior
Version boundary: Changed in 2.11.0

Experimental Go workspace support runs formatting and verification per module. Go task outputs follow Go's default binary output paths.

Source: <https://github.com/vercel/turborepo/releases/tag/v2.11.0>

### Secondary Go workspace files
Version boundary: Changed in 2.11.4

In experimental Go workspaces, Turborepo rejects secondary `go.work` files only when Go reads them for workspace members.

Source: <https://github.com/vercel/turborepo/releases/tag/v2.11.4>

## Python and uv workspaces

### pytest task discovery
Version boundary: Added in 2.10.10

Turborepo can discover `pytest` tasks.

Source: <https://github.com/vercel/turborepo/releases/tag/v2.10.10>

### uv workspace support
Version boundary: Added in 2.10.8

Turborepo can discover uv workspaces, run native uv tasks, watch workspace changes, and prune uv workspaces. It also hashes uv lockfile dependency closures.

Source: <https://github.com/vercel/turborepo/releases/tag/v2.10.8>

### uv workspace metadata
Version boundary: Changed in 2.10.13

Turborepo uses uv workspace metadata when resolving workspace membership.

Source: <https://github.com/vercel/turborepo/releases/tag/v2.10.13>

### Python virtual environments
Version boundary: Added in 2.10.13

Turborepo supports Python virtual environments for native Python tasks.

Source: <https://github.com/vercel/turborepo/releases/tag/v2.10.13>

### Dependency-driven Python quality tasks
Version boundary: Added in 2.11.0

Turborepo can derive native Python quality tasks from declared tool dependencies in uv workspaces and hash their inputs for caching.

Source: <https://github.com/vercel/turborepo/releases/tag/v2.11.0>

### uv workspace exclusions
Version boundary: Changed in 2.11.11

A uv workspace keeps members nested under excluded directories.

Source: <https://github.com/vercel/turborepo/releases/tag/v2.11.11>

## Mixed-toolchain workspaces

### Packages sharing a directory
Version boundary: Changed in 2.11.0

When multiple packages share the current directory, Turborepo infers all of them. Affected detection can attribute changes to every package that owns the changed path, and task logs stay separate for each package.

Source: <https://github.com/vercel/turborepo/releases/tag/v2.11.0>

### Root JavaScript dependency scope
Version boundary: Changed in 2.11.13

Root JavaScript dependencies apply only to JavaScript tasks and root tasks.

Source: <https://github.com/vercel/turborepo/releases/tag/v2.11.13>

### Shared package names across toolchains
Version boundary: Added in 2.11.15-canary.7

Packages from different toolchains can use the same name in one repository.

Source: <https://github.com/vercel/turborepo/releases>

## Managed toolchain setup

### Experimental repository setup
Version boundary: Added in 2.11.8

An experimental future flag enables `turbo setup` to provision repository tools. In 2.11.9, setup policy can be set only in the root `turbo.json`, with overrides at the CLI.

Source: <https://github.com/vercel/turborepo/releases/tag/v2.11.8>, <https://github.com/vercel/turborepo/releases/tag/v2.11.9>

### Removed setup requirements and policy
Version boundary: Removed in 2.11.11

`turbo setup` drops the `verify-system` policy and the requirement to Git-ignore `.turbo/`.

Source: <https://github.com/vercel/turborepo/releases/tag/v2.11.11>

### JavaScript toolchain setup
Version boundary: Added in 2.11.8

Setup reads native Node.js version and JavaScript package-manager declarations and can provision locked Node.js and pnpm as well as an independently pinned npm. In 2.11.9, setup also supports Yarn Classic, modern Yarn, and Bun, including Bun-only repositories without a Node.js declaration.

Source: <https://github.com/vercel/turborepo/releases/tag/v2.11.8>, <https://github.com/vercel/turborepo/releases/tag/v2.11.9>

### Go, Python, and Rust toolchain setup
Version boundary: Added in 2.11.9

Setup can resolve and provision Go from Go toolchain declarations, uv and Python from root version requests, and Rust from root `rust-toolchain` files. It provisions locked Python through managed uv and locked Rust toolchains through repository-scoped rustup.

Source: <https://github.com/vercel/turborepo/releases/tag/v2.11.9>

### Toolchain locks and repair
Version boundary: Added in 2.11.8

Setup can create or reconcile `turbo.lock`, explicitly refresh the lock, and force a reinstall of locked tools. It can provision Node.js and pnpm from a frozen lock, with frozen setup in CI supported in 2.11.9.

Source: <https://github.com/vercel/turborepo/releases/tag/v2.11.8>, <https://github.com/vercel/turborepo/releases/tag/v2.11.9>

### Clone-local setup
Version boundary: Added in 2.11.9

Use `turbo setup --no-lock` to provision tools for the current clone without writing `turbo.lock`. Plain `turbo run` can activate those tools and include their selections in task hashes.

Source: <https://github.com/vercel/turborepo/releases/tag/v2.11.9>

### Setup plans and readiness
Version boundary: Added in 2.11.8

Use `turbo setup --check` to check installed tools without changing them. In 2.11.9, setup plans can show proposed first-lock and refresh actions, distinguish tool repair from lock changes, and report locked dependency actions in plans and checks.

Source: <https://github.com/vercel/turborepo/releases/tag/v2.11.8>, <https://github.com/vercel/turborepo/releases/tag/v2.11.9>

### Dependency installation during setup
Version boundary: Added in 2.11.9

Plain `turbo setup` provisions tools and reports skipped dependency work. Setup can also install locked npm, pnpm, and Bun dependencies, install Yarn dependencies immutably, sync uv from the committed `uv.lock`, prefetch locked Cargo dependencies, or prefetch Go modules without changing `go.mod` or `go.sum`.

Source: <https://github.com/vercel/turborepo/releases/tag/v2.11.9>

### Setup download sources
Version boundary: Added in 2.11.8

Tool downloads honor proxy and certificate settings. In 2.11.9, root setup policy can specify credential-free mirrors, and offline setup can reuse verified cached tool artifacts, trusted installations, and native dependency caches.

Source: <https://github.com/vercel/turborepo/releases/tag/v2.11.8>, <https://github.com/vercel/turborepo/releases/tag/v2.11.9>

### Additional repository tools
Version boundary: Added in 2.11.9

The root setup policy can declare additional tools. Setup locks and verifies their artifacts, detects changes to their declarations, and makes the installed binaries available to managed `turbo run` and `turbo exec` invocations.

Source: <https://github.com/vercel/turborepo/releases/tag/v2.11.9>

### Setup platforms
Version boundary: Added in 2.11.9

Managed setup supports native Windows x64 and refuses Windows ARM64 hosts, even with an emulated x64 Turbo binary. Linux setup selects artifacts based on the host's libc.

Source: <https://github.com/vercel/turborepo/releases/tag/v2.11.9>

### Shared managed tool store
Version boundary: Changed in 2.11.11

Managed tools use a shared content-addressed store across repositories, and per-repository setup state moves into the user store. On macOS, managed tools are stored under `~/.local/share`. This release removes the separate setup artifact cache and automatic tool store cleanup.

Source: <https://github.com/vercel/turborepo/releases/tag/v2.11.11>

### Managed tool verification and repair
Version boundary: Changed in 2.11.11

Setup takes over managed tool verification from ordinary runs. Plain `turbo setup` repairs managed installations whose executable is missing.

Source: <https://github.com/vercel/turborepo/releases/tag/v2.11.11>

### Setup progress and dependency installation
Version boundary: Changed in 2.11.11

Setup reports `turbo.lock` progress. Starting in 2.11.12, setup can install dependencies in parallel, and `turbo setup --verbose` enables verbose output.

Source: <https://github.com/vercel/turborepo/releases/tag/v2.11.11>, <https://github.com/vercel/turborepo/releases/tag/v2.11.12>

### Host-provided setup tools
Version boundary: Added in 2.11.15

`TURBO_SETUP_HOST_TOOLS` lets setup use host-provided tools.

Source: <https://github.com/vercel/turborepo/releases>

### Python setup plans
Version boundary: Changed in 2.11.15

Setup plans skip downloading and running uv when planning Python setup.

Source: <https://github.com/vercel/turborepo/releases>

### Managed runtimes when host tools do not match
Version boundary: Changed in 2.11.17

Setup provisions managed runtimes when host tools are unavailable or incompatible.

Source: <https://github.com/vercel/turborepo/releases>

### Dated Rust toolchains in setup
Version boundary: Changed in 2.11.17

Setup validates dated Rust channels against the selected toolchain.

Source: <https://github.com/vercel/turborepo/releases>

## Managed tools in tasks

### Commands with managed tools
Version boundary: Added in 2.11.9

`turbo exec` runs a command in the managed environment, and `turbo run` and `turbo watch` can activate managed tools for tasks. The `verify-system` policy can lock and verify system Node.js and pnpm for use by `turbo run` and `turbo exec`, including on musl hosts.

Source: <https://github.com/vercel/turborepo/releases/tag/v2.11.9>

### Shell activation for managed tools
Version boundary: Added in 2.11.9

A shell hook activates managed tools and exports runtime variables in Bash, Zsh, fish, and PowerShell. The Unix installer leaves the hook uninstalled by default.

Source: <https://github.com/vercel/turborepo/releases/tag/v2.11.9>

### Package managers in managed runs
Version boundary: Changed in 2.11.12

A managed run resolves the package manager for each task.

Source: <https://github.com/vercel/turborepo/releases/tag/v2.11.12>

## Documentation and agent guidance

### Agent Skill
Version boundary: Added in 2.8.0

Install the Turborepo Agent Skill with `npx skills add vercel/turborepo` to give your coding agent Turborepo and monorepo guidance.

Source: <https://turborepo.dev/blog/2-8>

### Markdown documentation
Version boundary: Added in 2.8.0

Request Markdown with `curl -sL -H 'Accept: text/markdown' https://turborepo.dev/repo/docs` or append `.md` to a documentation route, as in <https://turborepo.dev/docs.md>. Discover pages through the machine-readable sitemap at <https://turborepo.dev/sitemap.md>.

Source: <https://turborepo.dev/blog/2-8>

### Versioned documentation
Version boundary: Added in 2.7.6

Version-specific documentation is hosted on release subdomains. For example, the 2.7.6 docs are at <https://v2-7-6.turborepo.dev/docs>.

Source: <https://turborepo.dev/blog/2-8>

### Documentation search from the CLI
Version boundary: Added in 2.8.0

Run `turbo docs "package configurations"` to print the documentation pages matching that query.

Source: <https://turborepo.dev/blog/2-8>

### Documentation bundled with the npm package
Version boundary: Added in 2.11.5

The `turbo` npm package ships a local copy of the documentation for the installed release.

Source: <https://github.com/vercel/turborepo/releases/tag/v2.11.5>

### Version-matched agent guidance
Version boundary: Added in 2.11.5

Turborepo provides coding-agent guidance that corresponds to the Turborepo release in use.

Source: <https://github.com/vercel/turborepo/releases/tag/v2.11.5>

### Agent guidance default
Version boundary: Changed in 2.11.8

Automatic agent guidance is disabled by default.

Source: <https://github.com/vercel/turborepo/releases/tag/v2.11.8>

### WebMCP for documentation
Version boundary: Added in 2.11.10

The Turborepo documentation site exposes WebMCP to clients that support it.

Source: <https://github.com/vercel/turborepo/releases/tag/v2.11.10>

### Turborepo add skill
Version boundary: Added in 2.11.12

Turborepo provides an agent skill named `turborepo@add`.

Source: <https://github.com/vercel/turborepo/releases/tag/v2.11.12>
