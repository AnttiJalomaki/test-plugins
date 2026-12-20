# Configuration and Task Inputs

## Configuration files and schemas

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

### Package-level JSONC
Version boundary: Changed in 2.10.13

Turborepo detects `turbo.jsonc` in individual workspace packages, for example `apps/web/turbo.jsonc`.

Source: <https://github.com/vercel/turborepo/releases/tag/v2.10.13>

### Task references in JSONC editors
Version boundary: Changed in 2.11.5

The Turborepo language server resolves task references using the JSONC syntax tree, so editor navigation can resolve references in JSONC configuration files.

Source: <https://github.com/vercel/turborepo/releases/tag/v2.11.5>

## Task definitions and configuration inheritance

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

### Merge order for inherited package configurations
Version boundary: Changed in 2.11.17-canary.1

Turborepo merges package configurations in the order they appear in `extends`.

Source: <https://github.com/vercel/turborepo/releases>

### Task descriptions
Version boundary: Added in 2.8.0

A task in `turbo.json` can have an optional `description` string. Descriptions are informational and have no effect on task execution.

```json
{
  "tasks": {
    "build": { "description": "Compiles TypeScript and bundles the application" }
  }
}
```

Source: <https://turborepo.dev/blog/2-8>

### Per-toolchain task commands
Version boundary: Added in 2.11.0

The task `command` field can override the command Turborepo runs for a toolchain. A Rust workspace can use a command override to run its tests through nextest.

Source: <https://github.com/vercel/turborepo/releases/tag/v2.11.0>

### Package-specific toolchain commands
Version boundary: Changed in 2.11.15

When a task defines a per-toolchain command map, Turborepo resolves the command against each package's own toolchain.

Source: <https://github.com/vercel/turborepo/releases>

### Task tags
Version boundary: Added in 2.11.6

Task tags participate in configuration inheritance, and the CLI can select tasks by tag. `turbo query` can expose and filter tags on both tasks and packages.

Source: <https://github.com/vercel/turborepo/releases/tag/v2.11.6>

## Task inputs and hashing

### Workspace-root task inputs
Version boundary: Added in 2.5.0

Set `"inputs": ["$TURBO_ROOT$/important-file.txt"]` on a task to resolve that input from the workspace root regardless of the package’s location.

Source: <https://turborepo.dev/blog/turbo-2-5>

### Just-in-time input hashing
Version boundary: Added in 2.10.0

Use a `mode: "jit"` object in `inputs` to hash generated files after upstream tasks finish. This example excludes the generated files from the default inputs and hashes them after `codegen` completes.

```json
{
  "tasks": {
    "codegen": { "cache": false },
    "build": {
      "dependsOn": ["codegen"],
      "inputs": ["$TURBO_DEFAULT$", "!src/generated/**", {
        "mode": "jit",
        "globs": ["src/generated/**"]
      }]
    }
  }
}
```

Source: <https://turborepo.dev/blog/2-10>

### Hashing selected dependency outputs
Version boundary: Added in 2.10.0

Use `mode: "dependencyOutputs"` in `inputs` to hash matching output files after the dependencies selected by `from` finish. For those dependencies, the selected files take the place of the dependency task hashes.

```json
{
  "tasks": {
    "check-types": {
      "dependsOn": ["^check-types"],
      "outputs": ["dist/**"],
      "inputs": ["$TURBO_DEFAULT$", {
        "mode": "dependencyOutputs",
        "globs": ["dist/**/*.d.ts"],
        "from": ["^check-types"]
      }]
    }
  }
}
```

Source: <https://turborepo.dev/blog/2-10>

### Nested `.gitignore` rules in manual hashing
Version boundary: Changed in 2.10.10

When Turborepo hashes inputs manually, it applies `.gitignore` patterns from nested parent directories.

Source: <https://github.com/vercel/turborepo/releases/tag/v2.10.10>

### Git ignore rules without Git metadata
Version boundary: Changed in 2.10.11

Turborepo applies `.gitignore` rules even when Git metadata is unavailable.

Source: <https://github.com/vercel/turborepo/releases/tag/v2.10.11>

### Transient task inputs
Version boundary: Changed in 2.10.11

Turborepo can tolerate task input files that disappear while it processes them.

Source: <https://github.com/vercel/turborepo/releases/tag/v2.10.11>

### Native workspace task inputs
Version boundary: Changed in 2.10.13

Files declared as inputs to native workspace tasks contribute to their task hashes.

Source: <https://github.com/vercel/turborepo/releases/tag/v2.10.13>

### Directory outputs in dependency hashes
Version boundary: Changed in 2.10.13

With `mode: "dependencyOutputs"`, Turborepo normalizes a dependency's bare directory output, such as `"outputs": ["dist"]`, when matching output files to include in the downstream task hash.

Source: <https://github.com/vercel/turborepo/releases/tag/v2.10.13>

### Task hashes include `experimentalCI`
Version boundary: Changed in 2.10.13

Turborepo includes `experimentalCI` in task hashes, so changing the setting can invalidate cached results.

Source: <https://github.com/vercel/turborepo/releases/tag/v2.10.13>

### Native tool configuration inputs
Version boundary: Changed in 2.11.8

Native uv tasks hash Ruff and pytest configuration between the workspace root and its members, and pruning carries uv tool configuration into the output. Native Cargo lint tasks hash Clippy configuration.

Source: <https://github.com/vercel/turborepo/releases/tag/v2.11.8>

### Git-tracked outputs in task input hashes
Version boundary: Changed in 2.11.11

Git-tracked outputs contribute to task input hashes. Starting in 2.11.12, this behavior requires usable Git.

Source: <https://github.com/vercel/turborepo/releases/tag/v2.11.11>, <https://github.com/vercel/turborepo/releases/tag/v2.11.12>

### Symlink targets in task input hashes
Version boundary: Changed in 2.11.11

Input hashing follows symlinks and hashes target contents only within the repository. Task inputs located outside the repository use Git hashing.

Source: <https://github.com/vercel/turborepo/releases/tag/v2.11.11>

### Executable permissions in task input hashes
Version boundary: Added in 2.11.11

With the corresponding future flag enabled, executable permissions contribute to task input hashes.

Source: <https://github.com/vercel/turborepo/releases/tag/v2.11.11>

## Task environment

### Task environment passthrough
Version boundary: Changed in 2.4.0

`DISPLAY` is passed through to tasks by default. A task's `passThroughEnv` can negate built-in passthrough entries and entries from `globalPassThroughEnv`.

Source: <https://turborepo.dev/blog/turbo-2-4>

### Wildcard exclusions for inferred environment variables
Version boundary: Changed in 2.8.0

Wildcard exclusions can exclude framework-inferred environment variables.

Source: <https://turborepo.dev/blog/2-8>

### Built-in task environment passthrough
Version boundary: Changed in 2.9.0

Strict Mode passes `TURBO_*` environment variables through to child processes. `FORCE_COLOR` and `NO_COLOR` are also built-in passthrough variables.

Source: <https://turborepo.dev/blog/2-9>

### Windows task execution
Version boundary: Changed in 2.10.0

Windows tasks receive `ComSpec` and `PATHEXT` by default. Interactive tasks on Windows use a pseudoterminal (PTY).

Source: <https://turborepo.dev/blog/2-10>

### Windows environment passthrough
Version boundary: Changed in 2.10.13

On Windows, Turborepo passes `LOCALAPPDATA` through to tasks by default.

Source: <https://github.com/vercel/turborepo/releases/tag/v2.10.13>

### Framework environment inference
Version boundary: Added in 2.10.13

Framework environment inference now supports Remix and includes `NUXT_ENV_*` for Nuxt and `NEXT_DEPLOYMENT_ID` for Next.js.

Source: <https://github.com/vercel/turborepo/releases/tag/v2.10.13>

### XDG environment passthrough
Version boundary: Changed in 2.11.0

Turborepo passes `XDG_DATA_*` environment variables through to tasks by default.

Source: <https://github.com/vercel/turborepo/releases/tag/v2.11.0>

### SDK selection in tasks
Version boundary: Changed in 2.11.7

Turborepo passes `SDKROOT` through to repository tasks.

Source: <https://github.com/vercel/turborepo/releases/tag/v2.11.7>

### Environment inference and task hashes
Version boundary: Changed in 2.11.10

Explicit task environment variables stay in the task hash when `globalEnv` excludes inferred variables. `@react-router/dev` no longer serves as a package match for Remix environment inference.

Source: <https://github.com/vercel/turborepo/releases/tag/v2.11.10>

### Temporary directories in Strict Mode
Version boundary: Changed in 2.11.11

Strict Mode preserves `TMPDIR` in the task environment.

Source: <https://github.com/vercel/turborepo/releases/tag/v2.11.11>

### Node certificate and npm identity passthrough
Version boundary: Changed in 2.11.15

Turborepo passes Node CA environment variables and `NPM_ID_TOKEN` through to tasks by default.

Source: <https://github.com/vercel/turborepo/releases>

### Azure workload identity passthrough
Version boundary: Changed in 2.11.17

Turborepo passes Azure workload identity environment variables through to tasks by default.

Source: <https://github.com/vercel/turborepo/releases>

## Microfrontends

### Local microfrontend proxy
Version boundary: Added in 2.6.0

Put `microfrontends.json` in the parent app and run `turbo dev` to use the proxy at `localhost:3024`. This configuration sends `/docs` and its subpaths to port 3001 and all other requests to port 3000.

```json
{
  "$schema": "https://turborepo.dev/microfrontends/schema.json",
  "applications": {
    "web": { "development": { "local": 3000 } },
    "docs": {
      "development": { "local": 3001 },
      "routing": [{ "paths": ["/docs", "/docs/:path*"] }]
    }
  }
}
```

Source: <https://turborepo.dev/blog/turbo-2-6>

### Microfrontend proxy selection
Version boundary: Added in 2.6.0

Installing `@vercel/microfrontends` in the repository makes Turborepo use that package's proxy for local development.

Source: <https://turborepo.dev/blog/turbo-2-6>

### Root microfrontend configuration
Version boundary: Changed in 2.7.0

Repositories using `@vercel/microfrontends` can place `microfrontends.json` at the repository root.

Source: <https://turborepo.dev/blog/turbo-2-7>

### Local microfrontend routing
Version boundary: Changed in 2.11.6

The local microfrontend proxy matches route patterns with negative lookaheads the same way production does.

Source: <https://github.com/vercel/turborepo/releases/tag/v2.11.6>
