# Configuration and Task Inputs

## Configuration syntax, schemas, and editor support

### Schema from the installed package

(2.4.0) Point `$schema` in the root `turbo.json` at the installed `turbo` package to match editor validation and completion to your Turborepo version. Resolve the path from the config file, for example `../../node_modules/turbo/schema.json` in a nested package config.

```json
{
  "$schema": "./node_modules/turbo/schema.json"
}
```

### Trailing commas in `turbo.json`

(2.6.0) `turbo.json` accepts trailing commas.

```jsonc
{
  "tasks": {
    "build": {
      "outputs": ["dist/**"],
    },
  },
}
```

### Package-level JSONC

(2026-09-turbo-release-notes-1) Turborepo now discovers `turbo.jsonc` in individual workspace packages, so a package can use JSONC for its local task configuration. [#13875](https://github.com/vercel/turborepo/pull/13875)

### Task references in JSONC editors

(2026-09-turbo-release-notes-3) The Turborepo language server resolves task references in JSONC configuration. [#14298](https://github.com/vercel/turborepo/pull/14298)

### Relative configuration directory

(2.7.0) Turborepo resolves a relative `TURBO_CONFIG_DIR_PATH` to an absolute path before validating it.

## Configuration inheritance and global settings

### Extending another package's configuration

(2.7.0) List a workspace package by name in a package's `extends` array to inherit tasks from that package's `turbo.json`. This `apps/docs/turbo.json` inherits from the root configuration and the configuration of the `web` package.

```json
{
  "extends": ["//", "web"]
}
```

### Extending configuration arrays

(2.7.0) Start an array with `$TURBO_EXTENDS$` to keep inherited entries and append local ones. The associated future flag is `turboExtendsKeyword`. This package configuration adds `.next/**` to the root build outputs.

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

### Grouped global settings

(2.9.0) Enable `futureFlags.globalConfiguration` to move repository-wide settings under a top-level `global` object in `turbo.json`. Future flags can be enabled individually and affect the global hash.

```json
{ "futureFlags": { "globalConfiguration": true } }
```

## Task descriptions and tags

### Task descriptions

(2.8.0) Set `description` on a task in `turbo.json` to record its purpose alongside its configuration. The field is informational and leaves task execution unchanged.

```json
{
  "tasks": {
    "build": {
      "description": "Compiles TypeScript and bundles the application"
    }
  }
}
```

### Task tags

(2026-10-turbo-release-notes) Turborepo 2.11.6 adds task tags that participate in configuration inheritance. The CLI can select tasks by tag, and `turbo query` exposes tags and supports filtering both tasks and packages by tag. [#14342](https://github.com/vercel/turborepo/pull/14342) · [#14343](https://github.com/vercel/turborepo/pull/14343) · [#14344](https://github.com/vercel/turborepo/pull/14344) · [#14345](https://github.com/vercel/turborepo/pull/14345)

## Root-relative and just-in-time inputs

### Workspace-relative task inputs

(2.5.0) Prefix an input glob with `$TURBO_ROOT$/` to resolve it from the workspace root regardless of the package's location.

```json
{
  "tasks": {
    "build": {
      "inputs": ["$TURBO_ROOT$/important-file.txt"]
    }
  }
}
```

### Just-in-time input hashing

(2.10.0) Use a structured input with `"mode": "jit"` to hash generated files after upstream tasks finish. Exclude the same paths from the startup inputs if `$TURBO_DEFAULT$` would include them. From 2.10.6, task-level affected detection also matches JIT inputs.

```json
{
  "tasks": {
    "codegen": { "cache": false },
    "build": {
      "dependsOn": ["codegen"],
      "inputs": [
        "$TURBO_DEFAULT$",
        "!src/generated/**",
        { "mode": "jit", "globs": ["src/generated/**"] }
      ]
    }
  }
}
```

## Hashing dependency outputs

### Hashing selected dependency outputs

(2.10.0) Use `"mode": "dependencyOutputs"` with `from` to select task dependencies and `globs` to select the output files that contribute to the downstream hash. Here, an upstream edit that leaves the emitted declarations unchanged can preserve the downstream cache hit.

```json
{
  "tasks": {
    "check-types": {
      "dependsOn": ["^check-types"],
      "outputs": ["dist/**"],
      "inputs": [
        "$TURBO_DEFAULT$",
        { "mode": "dependencyOutputs", "from": ["^check-types"], "globs": ["dist/**/*.d.ts"] }
      ]
    }
  }
}
```

### Directory outputs in dependency hashes

(2026-09-turbo-release-notes-1) A bare upstream output directory such as `"outputs": ["dist"]` now works with downstream `dependencyOutputs` globs that match files within that directory. [#13932](https://github.com/vercel/turborepo/pull/13932)

## Git ignore rules, tracked outputs, and transient inputs

### Nested Git ignore rules in manual hashing

(2.10.10) When Turborepo hashes task inputs manually, it applies `.gitignore` rules from nested parent directories of the input files.

### Git ignore rules without Git metadata

(2.10.11) Turborepo honors `.gitignore` when hashing task inputs in source trees without Git metadata, such as unpacked source archives.

### Transient task inputs

(2.10.11) An input file that disappears during task input hashing no longer causes the run to fail.

### Git-tracked outputs as inputs

(2026-11-turbo-release-notes) Starting in 2.11.11, Git-tracked task outputs are eligible for task input hashing. Turborepo 2.11.12 skips this step when Git is unusable. [#14831](https://github.com/vercel/turborepo/pull/14831) · [#15047](https://github.com/vercel/turborepo/pull/15047)

## Symlinks, executable permissions, and experimental CI hashes

### Symlink inputs

(2026-11-turbo-release-notes) In 2.11.11, hashing a symlink input includes its target's contents when the target is inside the repository. Input hashing follows links only within the repository. [#14825](https://github.com/vercel/turborepo/pull/14825) · [#14964](https://github.com/vercel/turborepo/pull/14964)

### Executable permission hashing

(2026-11-turbo-release-notes) Turborepo 2.11.11 adds opt-in hashing of executable permissions through a future flag. [#14859](https://github.com/vercel/turborepo/pull/14859)

### Task hashes include experimental CI

(2026-09-turbo-release-notes-1) Changing `experimentalCI` now changes task hashes and can cause cache misses. [#14038](https://github.com/vercel/turborepo/pull/14038)

## Environment passthrough and exclusions

### Task environment passthrough

(2.4.0) `DISPLAY` is passed through by default. A task's `passThroughEnv` can use `!` patterns to exclude built-in variables or variables inherited from `globalPassThroughEnv`.

```json
{
  "globalPassThroughEnv": ["CI_TOKEN"],
  "tasks": {
    "build": {
      "passThroughEnv": ["!DISPLAY", "!CI_TOKEN"]
    }
  }
}
```

### Environment passthrough in Strict Mode

(2.9.0) Child processes receive `TURBO_*` variables in Strict Mode. `FORCE_COLOR` and `NO_COLOR` are also built-in passthrough variables.

### Windows environment passthrough

(2026-09-turbo-release-notes-1) On Windows, tasks receive `LOCALAPPDATA` by default, including in Strict Mode. [#14056](https://github.com/vercel/turborepo/pull/14056)

### XDG environment passthrough

(2026-09-turbo-release-notes-2) Variables matching `XDG_DATA_*` pass through to tasks by default, including in Strict Mode. [#13145](https://github.com/vercel/turborepo/pull/13145)

### Temporary directories in Strict Mode

(2026-11-turbo-release-notes) In 2.11.11, `TMPDIR` passes through to tasks in Strict Mode. [#14970](https://github.com/vercel/turborepo/pull/14970)

## Framework environment inference and task hashes

### Framework environment inference

(2026-09-turbo-release-notes-1) Turborepo now recognizes Remix for framework inference. Nuxt tasks infer `NUXT_ENV_*`, and Next.js tasks infer `NEXT_DEPLOYMENT_ID`. [#14060](https://github.com/vercel/turborepo/pull/14060) · [#14065](https://github.com/vercel/turborepo/pull/14065)

### Task environment and hashing

(2026-10-turbo-release-notes) Repository tasks receive `SDKROOT` automatically. An environment variable declared for a task still contributes to its cache hash when a `globalEnv` exclusion removes the inferred variable, and `@react-router/dev` alone no longer triggers Remix environment inference. [#14353](https://github.com/vercel/turborepo/pull/14353) · [#14805](https://github.com/vercel/turborepo/pull/14805) · [#14800](https://github.com/vercel/turborepo/pull/14800)
