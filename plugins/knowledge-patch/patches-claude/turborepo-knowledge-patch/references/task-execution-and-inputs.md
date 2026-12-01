# Task execution and inputs

## Run tasks and manage their lifetime

### Sidecar tasks and shutdown

Use `with` to launch a long-running task alongside another task. Set `tasks.dev` in `apps/web/turbo.json` to this value to start `api#start` whenever `web` runs `dev`. (2.5.0)

```json
{
  "with": ["api#start"],
  "persistent": true,
  "cache": false
}
```

Starting in 2.11.3, Turborepo stops tasks started via `with` when their parent task exits. [#14163](https://github.com/vercel/turborepo/pull/14163) (2026-09-turbo-release-notes-2)

Turborepo forwards `SIGINT` and `SIGTERM` to running tasks and waits for their cleanup. Press Ctrl+C again to force exit. (2.10.0)

### Implicit runs and repeatable options

Run `turbo --filter=web build` to place a flag before the task name while using the implicit `run` command. [#14037](https://github.com/vercel/turborepo/pull/14037) (2026-09-turbo-release-notes-1)

Turborepo 2.11.2 restores support for passing a repeatable option more than once in a command. [#14106](https://github.com/vercel/turborepo/pull/14106) (2026-09-turbo-release-notes-2)

### Root task scripts and Windows execution

Root task scripts can invoke non-recursive `turbo` commands starting in 2.11.10. [#14814](https://github.com/vercel/turborepo/pull/14814) (2026-10-turbo-release-notes)

Interactive Windows tasks run in a pseudoterminal. Turborepo passes `ComSpec` and `PATHEXT` to Windows tasks by default. (2.10.0)

Turborepo now invokes `pnpm` directly when running tasks on Windows. (2.10.12)

## Define task inputs and dependency hashes

### Workspace-relative and just-in-time inputs

Prefix an input glob with `$TURBO_ROOT$/` to resolve it from the workspace root regardless of the package's location. (2.5.0)

```json
{
  "tasks": {
    "build": {
      "inputs": ["$TURBO_ROOT$/important-file.txt"]
    }
  }
}
```

Use a structured input with `"mode": "jit"` to hash generated files after upstream tasks finish. Exclude the same paths from the startup inputs if `$TURBO_DEFAULT$` would include them. From 2.10.6, task-level affected detection also matches JIT inputs. (2.10.0)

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

### Selected dependency outputs

Use `"mode": "dependencyOutputs"` with `from` to select task dependencies and `globs` to select the output files that contribute to the downstream hash. Here, an upstream edit that leaves the emitted declarations unchanged can preserve the downstream cache hit. (2.10.0)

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

A bare upstream output directory such as `"outputs": ["dist"]` now works with downstream `dependencyOutputs` globs that match files within that directory. [#13932](https://github.com/vercel/turborepo/pull/13932) (2026-09-turbo-release-notes-1)

### Git ignore rules and transient files

When Turborepo hashes task inputs manually, it applies `.gitignore` rules from nested parent directories of the input files. (2.10.10)

Turborepo honors `.gitignore` when hashing task inputs in source trees without Git metadata, such as unpacked source archives. (2.10.11)

An input file that disappears during task input hashing no longer causes the run to fail. (2.10.11)

### Tracked outputs, symlinks, and executable permissions

Starting in 2.11.11, Git-tracked task outputs are eligible for task input hashing. Turborepo 2.11.12 skips this step when Git is unusable. [#14831](https://github.com/vercel/turborepo/pull/14831) · [#15047](https://github.com/vercel/turborepo/pull/15047) (2026-11-turbo-release-notes)

In 2.11.11, hashing a symlink input includes its target's contents when the target is inside the repository. Input hashing follows links only within the repository. [#14825](https://github.com/vercel/turborepo/pull/14825) · [#14964](https://github.com/vercel/turborepo/pull/14964) (2026-11-turbo-release-notes)

Turborepo 2.11.11 adds opt-in hashing of executable permissions through a future flag. [#14859](https://github.com/vercel/turborepo/pull/14859) (2026-11-turbo-release-notes)

### Experimental CI and native workspace inputs

Changing `experimentalCI` now changes task hashes and can cause cache misses. [#14038](https://github.com/vercel/turborepo/pull/14038) (2026-09-turbo-release-notes-1)

Changes to inputs of native workspace tasks now affect their cache keys. [#13947](https://github.com/vercel/turborepo/pull/13947) (2026-09-turbo-release-notes-1)

### Native tool configuration inputs

Native Ruff and pytest task hashes include configuration between the workspace root and uv members, and native Cargo lint task hashes include Clippy configuration. `turbo prune` carries uv tool configuration into the pruned workspace. [#14447](https://github.com/vercel/turborepo/pull/14447) · [#14448](https://github.com/vercel/turborepo/pull/14448) · [#14449](https://github.com/vercel/turborepo/pull/14449) (2026-10-turbo-release-notes)

## Rerun tasks in Watch Mode

### Experimental cache writes

Pass `--experimental-write-cache` to let Watch Mode write task results to the cache. `turbo watch` requires a task name. (2.4.0)

```bash
turbo watch dev --experimental-write-cache
```

### Task inputs and scoped restarts

Set `futureFlags.watchUsingTaskInputs` to `true` to rerun only tasks whose `inputs` match the changed files. (2.9.0)

With `futureFlags.watchUsingTaskInputs` enabled, a file matching a task's `$TURBO_ROOT$/` input glob can trigger that task in Watch Mode. [#13926](https://github.com/vercel/turborepo/pull/13926) (2026-09-turbo-release-notes-1)

Watch Mode scopes interruptible task restarts to affected tasks. (2.7.0)

### Configuration and workspace discovery

`turbo watch` loads task configuration from `turbo.jsonc`. (2.6.0)

`turbo watch` now supports single-package repositories. (2.9.0)

File watching also works for repositories on non-root volumes on macOS. (2.8.0)

Starting in 2.11.11, Watch Mode discovers new workspace packages during a run. From 2.11.12, a file watcher rescan alone no longer reruns every watched task. [#14858](https://github.com/vercel/turborepo/pull/14858) · [#15040](https://github.com/vercel/turborepo/pull/15040) (2026-11-turbo-release-notes)

## Run native toolchain tasks

### Native dependencies and command overrides

Turborepo preserves native task dependencies across entry points. [#14047](https://github.com/vercel/turborepo/pull/14047) (2026-09-turbo-release-notes-1)

A task's `command` field can override the native command for a toolchain, such as using nextest for Rust tests. The override preserves the task's metadata and bypasses the toolchain's inferred cache inputs and outputs. [#13313](https://github.com/vercel/turborepo/pull/13313) · [#13316](https://github.com/vercel/turborepo/pull/13316) · [#14073](https://github.com/vercel/turborepo/pull/14073) · [#13915](https://github.com/vercel/turborepo/pull/13915) · [#13354](https://github.com/vercel/turborepo/pull/13354) (2026-09-turbo-release-notes-2)

### Cargo workspace discovery and commands

Turborepo 2.10.6 supports Cargo-only repositories and infers Cargo workspace tasks. It skips caching Cargo artifacts whose output paths it cannot resolve. (2.10.0)

A Cargo package defined in the workspace root's `Cargo.toml` can participate in the native task graph. [#13856](https://github.com/vercel/turborepo/pull/13856) (2026-09-turbo-release-notes-1)

Supply a name explicitly when configuring the Cargo workspace as a package. [#13312](https://github.com/vercel/turborepo/pull/13312) (2026-09-turbo-release-notes-2)

Turborepo can run formatting as a native task for Cargo packages. (2.10.8)

`turbo watch` and `turbo prune` support Cargo workspaces. Cargo verification tasks can run for individual crates. [#13280](https://github.com/vercel/turborepo/pull/13280) · [#13281](https://github.com/vercel/turborepo/pull/13281) · [#13398](https://github.com/vercel/turborepo/pull/13398) (2026-09-turbo-release-notes-2)

### Cargo caching and compiler diagnostics

Native Cargo `run` tasks are uncached. Cacheable native Cargo tasks require a current `Cargo.lock`, and their cache entries are scoped to the host platform. [#13335](https://github.com/vercel/turborepo/pull/13335) · [#13339](https://github.com/vercel/turborepo/pull/13339) · [#13337](https://github.com/vercel/turborepo/pull/13337) (2026-09-turbo-release-notes-2)

Native Cargo tasks can still run when Turborepo fails to determine the compiler identity. [#13857](https://github.com/vercel/turborepo/pull/13857) (2026-09-turbo-release-notes-1)

Turborepo `2.10.13-canary.1` explains why caching is disabled for Cargo tasks, including library builds that run without caching. [#13854](https://github.com/vercel/turborepo/pull/13854) · [#13855](https://github.com/vercel/turborepo/pull/13855) (github-releases)

### Python and uv workspace discovery

Turborepo discovers uv workspaces and runs native uv tasks. It hashes the relevant dependency closure from the uv lockfile, detects uv workspace changes in Watch Mode, and supports pruning uv workspaces with `turbo prune`. (2.10.8)

Turborepo `2.10.13-canary.1` uses uv's workspace metadata when resolving Python workspaces. [#13848](https://github.com/vercel/turborepo/pull/13848) (github-releases)

Turborepo `2.10.13-canary.1` supports Python virtual environments for Python task execution. [#13849](https://github.com/vercel/turborepo/pull/13849) (github-releases)

In 2.11.11, uv workspace discovery keeps workspace members nested under excluded directories. [#14894](https://github.com/vercel/turborepo/pull/14894) (2026-11-turbo-release-notes)

### Python quality tasks, caching, and diagnostics

Turborepo can now discover pytest tasks in Python projects. (2.10.10)

Turborepo derives native Python quality tasks from the project's declared tooling dependencies. The inferred tasks participate in the task graph and their inputs contribute to the cache key. [#13669](https://github.com/vercel/turborepo/pull/13669) · [#13672](https://github.com/vercel/turborepo/pull/13672) · [#13674](https://github.com/vercel/turborepo/pull/13674) · [#13676](https://github.com/vercel/turborepo/pull/13676) (2026-09-turbo-release-notes-2)

Turborepo now caches native uv tool tasks, so a later run can reuse a cached result when the task hash matches. (2.10.11)

Turborepo `2.10.13-canary.1` explains why uv task caching is disabled and reports failures when probing uv's identity. [#13852](https://github.com/vercel/turborepo/pull/13852) · [#13853](https://github.com/vercel/turborepo/pull/13853) (github-releases)

### Experimental native Go workspaces

Go workspace packages and native Go tasks can participate in Turborepo's graphs, change detection, run summaries, and pruning. Go task caching tracks task inputs and outputs, external dependency resolution, and the Go toolchain environment. [#13955](https://github.com/vercel/turborepo/pull/13955) · [#13957](https://github.com/vercel/turborepo/pull/13957) · [#13958](https://github.com/vercel/turborepo/pull/13958) · [#13963](https://github.com/vercel/turborepo/pull/13963) (2026-09-turbo-release-notes-1)

Turborepo derives short names for Go workspace packages and runs formatting and verification per module. Go binary outputs follow Go's default output paths. [#14086](https://github.com/vercel/turborepo/pull/14086) · [#14070](https://github.com/vercel/turborepo/pull/14070) · [#14072](https://github.com/vercel/turborepo/pull/14072) · [#14079](https://github.com/vercel/turborepo/pull/14079) (2026-09-turbo-release-notes-2)

Starting in 2.11.4, Turborepo rejects a secondary `go.work` only if Go reads it for a workspace member. [#14183](https://github.com/vercel/turborepo/pull/14183) (2026-09-turbo-release-notes-2)
