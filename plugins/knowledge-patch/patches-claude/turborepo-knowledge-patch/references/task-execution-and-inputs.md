# Task execution and inputs

## Running and selecting tasks

### Passthrough arguments for package tasks
Version boundary: Changed in 2.5.0

Tasks selected with `package#task` receive passthrough arguments.

Source: <https://turborepo.dev/blog/turbo-2-5>

### Tasks omitted by filters
Version boundary: Changed in 2.5.0

When a filter omits a requested task, the run skips that task without raising an error for the omission.

Source: <https://turborepo.dev/blog/turbo-2-5>

### Windows task execution
Version boundary: Changed in 2.10.0

Windows tasks receive `ComSpec` and `PATHEXT` by default. Interactive tasks on Windows use a pseudoterminal (PTY).

Source: <https://turborepo.dev/blog/2-10>

### Leading flags with implicit runs
Version boundary: Changed in 2.10.13

When omitting the `run` subcommand, you can put flags before the task name, as in `turbo --filter=web build`.

Source: <https://github.com/vercel/turborepo/releases/tag/v2.10.13>

### Repeatable CLI options
Version boundary: Changed in 2.11.2

CLI options that support repetition can again be passed more than once in an invocation.

Source: <https://github.com/vercel/turborepo/releases/tag/v2.11.2>

### Turbo commands in root tasks
Version boundary: Changed in 2.11.10

Root tasks can invoke non-recursive Turbo commands.

Source: <https://github.com/vercel/turborepo/releases/tag/v2.11.10>

### Root JavaScript dependency scope
Version boundary: Changed in 2.11.13

Root JavaScript dependencies apply only to JavaScript tasks and root tasks.

Source: <https://github.com/vercel/turborepo/releases/tag/v2.11.13>

## Task dependencies and shutdown

### Sidecar tasks
Version boundary: Added in 2.5.0

Use `with` on a persistent task to start its long-running runtime dependencies alongside it. Set `tasks.dev` in the web package’s `turbo.json` to the following object so starting `web#dev` also starts `api#start`.

```json
{
  "with": ["api#start"],
  "persistent": true,
  "cache": false
}
```

Source: <https://turborepo.dev/blog/turbo-2-5>

### Continue when task dependencies succeed
Version boundary: Added in 2.5.0

Use `turbo run test --continue=dependencies-successful` to continue after failures. All of a task’s dependencies must succeed before that task can run.

Source: <https://turborepo.dev/blog/turbo-2-5>

### Shutdown on SIGHUP
Version boundary: Changed in 2.6.0

Turborepo shuts down gracefully on `SIGHUP`.

Source: <https://turborepo.dev/blog/turbo-2-6>

### Deprecated parallel flag
Version boundary: Deprecated in 2.9.0

For long-running tasks that need to run together, migrate from `--parallel` to `persistent` and `with` in `turbo.json`.

Source: <https://turborepo.dev/blog/2-9>

### Graceful task shutdown
Version boundary: Changed in 2.10.0

Turborepo automatically forwards Ctrl+C, `SIGINT`, or `SIGTERM` to tasks and waits for them to exit so their cleanup can finish. Press Ctrl+C again to force exit.

Source: <https://turborepo.dev/blog/2-10>

### Native task dependencies
Version boundary: Changed in 2.10.13

Native tasks retain their task dependencies across entry points.

Source: <https://github.com/vercel/turborepo/releases/tag/v2.10.13>

### Sidecar shutdown
Version boundary: Changed in 2.11.3

When a parent task exits, Turborepo stops the sidecar tasks started through its `with` field.

Source: <https://github.com/vercel/turborepo/releases/tag/v2.11.3>

### Task exclusions in dependencies
Version boundary: Changed in 2.11.11

Task exclusions also apply when Turborepo resolves task dependencies.

Source: <https://github.com/vercel/turborepo/releases/tag/v2.11.11>

## Watch Mode

### Experimental Watch Mode cache writes
Version boundary: Added in 2.4.0

Opt in to cache writes in Watch Mode with `turbo watch dev --experimental-write-cache`.

Source: <https://turborepo.dev/blog/turbo-2-4>

### JSONC in Watch Mode
Version boundary: Changed in 2.6.0

`turbo watch` supports repositories configured with `turbo.jsonc`.

Source: <https://turborepo.dev/blog/turbo-2-6>

### Interruptible task restarts in Watch Mode
Version boundary: Changed in 2.7.0

Watch Mode can restart interruptible tasks more selectively after changes.

Source: <https://turborepo.dev/blog/turbo-2-7>

### Watch Mode on macOS volumes
Version boundary: Changed in 2.8.0

Watch Mode supports non-root volumes on macOS.

Source: <https://turborepo.dev/blog/2-8>

### Daemon use in runs and Watch Mode
Version boundary: Removed in 2.9.0

`turbo run` and `turbo watch` no longer use the daemon. The `--daemon` and `--no-daemon` flags, the `TURBO_DAEMON` environment variable, and the `daemon` configuration key are deprecated.

Source: <https://turborepo.dev/blog/2-9>

### Watch Mode in single-package workspaces
Version boundary: Changed in 2.9.0

`turbo watch` runs in single-package workspaces.

Source: <https://turborepo.dev/blog/2-9>

### Root-relative inputs in Watch Mode
Version boundary: Changed in 2.10.13

With task-level Watch Mode filtering enabled, changes to workspace-root inputs can trigger reruns of tasks that declare those inputs.

Source: <https://github.com/vercel/turborepo/releases/tag/v2.10.13>

### Workspace discovery in Watch Mode
Version boundary: Changed in 2.11.11

Watch Mode discovers workspace packages added while it is running. Version 2.11.12 removes the blanket rerun of every watch task after a file watcher rescan.

Source: <https://github.com/vercel/turborepo/releases/tag/v2.11.11>, <https://github.com/vercel/turborepo/releases/tag/v2.11.12>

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

## Native tasks

### pytest task discovery
Version boundary: Added in 2.10.10

Turborepo can discover `pytest` tasks.

Source: <https://github.com/vercel/turborepo/releases/tag/v2.10.10>

### Native Cargo formatting
Version boundary: Added in 2.10.8

Turborepo provides a native formatting task for Cargo workspaces.

Source: <https://github.com/vercel/turborepo/releases/tag/v2.10.8>

### Python virtual environments
Version boundary: Added in 2.10.13

Turborepo supports Python virtual environments for native Python tasks.

Source: <https://github.com/vercel/turborepo/releases/tag/v2.10.13>

### Native task listings
Version boundary: Changed in 2.10.13

Task listings include tasks provided by native toolchains.

Source: <https://github.com/vercel/turborepo/releases/tag/v2.10.13>

### Per-toolchain task commands
Version boundary: Added in 2.11.0

The task `command` field can override the command Turborepo runs for a toolchain. A Rust workspace can use a command override to run its tests through nextest.

Source: <https://github.com/vercel/turborepo/releases/tag/v2.11.0>

### Dependency-driven Python quality tasks
Version boundary: Added in 2.11.0

Turborepo can derive native Python quality tasks from declared tool dependencies in uv workspaces and hash their inputs for caching.

Source: <https://github.com/vercel/turborepo/releases/tag/v2.11.0>

### Native Go task behavior
Version boundary: Changed in 2.11.0

Experimental Go workspace support runs formatting and verification per module. Go task outputs follow Go's default binary output paths.

Source: <https://github.com/vercel/turborepo/releases/tag/v2.11.0>
