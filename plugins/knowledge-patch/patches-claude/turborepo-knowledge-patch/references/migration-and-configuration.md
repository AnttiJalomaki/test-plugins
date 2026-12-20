# Migration and configuration

## Configuration files, schemas, and inheritance

### Schema from the installed package
Version boundary: Added in 2.4.0

After installing dependencies, point the root `turbo.json` at the schema shipped with the installed version of `turbo`. A nested package configuration may need a path such as `../../node_modules/turbo/schema.json` to reach the root installation.

```json
{
  "$schema": "./node_modules/turbo/schema.json"
}
```

Source: <https://turborepo.dev/blog/turbo-2-4>

### JSONC configuration
Version boundary: Added in 2.5.0

Use `turbo.jsonc` for configuration with comments. Affected detection treats `turbo.jsonc` as a global dependency by default, and `turbo prune` copies it into the pruned workspace.

Source: <https://turborepo.dev/blog/turbo-2-5>

### Trailing commas in `turbo.json`
Version boundary: Added in 2.6.0

`turbo.json` accepts trailing commas.

```jsonc
{
  "tasks": {
    "build": { "dependsOn": ["^build"] },
  },
}
```

Source: <https://turborepo.dev/blog/turbo-2-6>

### Versioned schema upgrades
Version boundary: Changed in 2.6.0

The upgrade codemod updates `$schema` when the schema reference specifies a version.

Source: <https://turborepo.dev/blog/turbo-2-6>

### Extending configurations from workspace packages
Version boundary: Added in 2.7.0

Reference another workspace package's `turbo.json` in `extends` by its package name. This `apps/docs/turbo.json` inherits tasks defined in the `web` package's configuration.

```json
{
  "extends": ["//", "web"]
}
```

Source: <https://turborepo.dev/blog/turbo-2-7>

### Extending inherited arrays
Version boundary: Added in 2.7.0

Use `$TURBO_EXTENDS$` to append entries to an inherited array. For example, set the package's `tasks.build.outputs` to `["$TURBO_EXTENDS$", ".next/**"]` to keep the inherited outputs and add `.next/**`. An array without the keyword replaces the inherited array.

Source: <https://turborepo.dev/blog/turbo-2-7>

### Relative configuration directory
Version boundary: Changed in 2.7.0

Turborepo resolves a relative `TURBO_CONFIG_DIR_PATH` to an absolute path before validating it.

Source: <https://turborepo.dev/blog/turbo-2-7>

### Versioned schema subdomains
Version boundary: Changed in 2.8.0

The docs recommend using a versioned subdomain for `$schema`. The codemod includes the `update-versioned-schema-json` transformer.

Source: <https://turborepo.dev/blog/2-8>

### Grouped global configuration
Version boundary: Added in 2.9.0

Set `futureFlags.globalConfiguration` to `true` in `turbo.json` to opt in to moving top-level global settings under a `global` key.

Source: <https://turborepo.dev/blog/2-9>

### Catalog-aware upgrades
Version boundary: Changed in 2.10.0

The migration codemod handles package-manager catalogs when upgrading Turborepo with `npx @turbo/codemod migrate`.

Source: <https://turborepo.dev/blog/2-10>

### Package-level JSONC
Version boundary: Changed in 2.10.13

Turborepo detects `turbo.jsonc` in individual workspace packages, for example `apps/web/turbo.jsonc`.

Source: <https://github.com/vercel/turborepo/releases/tag/v2.10.13>

### Merge order for inherited package configurations
Version boundary: Changed in 2.11.17-canary.1

Turborepo merges package configurations in the order they appear in `extends`.

Source: <https://github.com/vercel/turborepo/releases>

## Environment linting

### ESLint 9 Flat Config
Version boundary: Added in 2.4.0

`eslint-config-turbo` and `eslint-plugin-turbo` support ESLint 9 Flat Config and remain compatible with ESLint 8. Spread the preset array from `eslint-config-turbo` into your flat config, or register the plugin directly to enable its rule.

```js
import turbo from "eslint-plugin-turbo";

export default [
  {
    plugins: { turbo },
    rules: { "turbo/no-undeclared-env-vars": "error" },
  },
];
```

Source: <https://turborepo.dev/blog/turbo-2-4>

### Biome checks for undeclared environment variables
Version boundary: Added in Biome 2.3.10

Biome 2.3.10 and later automatically activates the Turborepo domain based on repository dependencies. The `noUndeclaredEnvVars` rule can flag undeclared environment variable usage that can cause unexpected cache hits, and must be enabled manually while it is in the nursery group.

```json
{
  "linter": {
    "rules": {
      "nursery": { "noUndeclaredEnvVars": "error" }
    }
  }
}
```

Source: <https://turborepo.dev/blog/turbo-2-7>

### Global configuration in the ESLint environment rule
Version boundary: Changed in 2.11.15

The `turbo/no-undeclared-env-vars` rule reads the `global` block in the Turborepo configuration.

Source: <https://github.com/vercel/turborepo/releases>

### Optional ESLint peer dependency
Version boundary: Changed in 2.11.15

`eslint-plugin-turbo` declares its `eslint` peer dependency as optional.

Source: <https://github.com/vercel/turborepo/releases>

## CLI installation and scaffolding

### Scaffolding without Git initialization
Version boundary: Added in 2.6.0

Pass `--no-git` to `create-turbo` to skip Git initialization.

Source: <https://turborepo.dev/blog/turbo-2-6>

### Platform binary package names
Version boundary: Changed in 2.9.0

Platform binaries are published as scoped `@turbo/{platform}` packages. The Node shim also resolves legacy unscoped binary package names.

Source: <https://turborepo.dev/blog/2-9>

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

### Proxy bypass for downloads
Version boundary: Changed in 2.11.11

Downloads of examples and repositories honor `NO_PROXY`.

Source: <https://github.com/vercel/turborepo/releases/tag/v2.11.11>

### glibc detection across directories
Version boundary: Changed in 2.11.16

Turborepo detects glibc when the loader and libc are installed in different directories.

Source: <https://github.com/vercel/turborepo/releases>

## Repository setup and managed tools

See [Removed setup requirements and policy](../SKILL.md#removed-setup-requirements-and-policy).

### Experimental repository setup
Version boundary: Added in 2.11.8

An experimental future flag enables `turbo setup` to provision repository tools. In 2.11.9, setup policy can be set only in the root `turbo.json`, with overrides at the CLI.

Source: <https://github.com/vercel/turborepo/releases/tag/v2.11.8>, <https://github.com/vercel/turborepo/releases/tag/v2.11.9>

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

### Commands with managed tools
Version boundary: Added in 2.11.9

`turbo exec` runs a command in the managed environment, and `turbo run` and `turbo watch` can activate managed tools for tasks. The `verify-system` policy can lock and verify system Node.js and pnpm for use by `turbo run` and `turbo exec`, including on musl hosts.

Source: <https://github.com/vercel/turborepo/releases/tag/v2.11.9>

### Setup platforms
Version boundary: Added in 2.11.9

Managed setup supports native Windows x64 and refuses Windows ARM64 hosts, even with an emulated x64 Turbo binary. Linux setup selects artifacts based on the host's libc.

Source: <https://github.com/vercel/turborepo/releases/tag/v2.11.9>

### Setup in pruned workspaces
Version boundary: Added in 2.11.8

`turbo prune` preserves setup lock declarations. As of 2.11.9, `turbo setup` can run in pruned output without a Git repository.

Source: <https://github.com/vercel/turborepo/releases/tag/v2.11.8>, <https://github.com/vercel/turborepo/releases/tag/v2.11.9>

### Shell activation for managed tools
Version boundary: Added in 2.11.9

A shell hook activates managed tools and exports runtime variables in Bash, Zsh, fish, and PowerShell. The Unix installer leaves the hook uninstalled by default.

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

### Package managers in managed runs
Version boundary: Changed in 2.11.12

A managed run resolves the package manager for each task.

Source: <https://github.com/vercel/turborepo/releases/tag/v2.11.12>

### Managed runtimes when host tools do not match
Version boundary: Changed in 2.11.17

Setup provisions managed runtimes when host tools are unavailable or incompatible.

Source: <https://github.com/vercel/turborepo/releases>

### Dated Rust toolchains in setup
Version boundary: Changed in 2.11.17

Setup validates dated Rust channels against the selected toolchain.

Source: <https://github.com/vercel/turborepo/releases>

### Host-provided setup tools
Version boundary: Added in 2.11.15

`TURBO_SETUP_HOST_TOOLS` lets setup use host-provided tools.

Source: <https://github.com/vercel/turborepo/releases>

### Python setup plans
Version boundary: Changed in 2.11.15

Setup plans skip downloading and running uv when planning Python setup.

Source: <https://github.com/vercel/turborepo/releases>
