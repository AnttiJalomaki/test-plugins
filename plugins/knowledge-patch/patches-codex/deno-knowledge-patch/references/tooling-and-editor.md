# Type Checking, Tasks, CLI, and Editor Tooling

## Runtime installation, caches, and diagnostics

### Cache cleaning preview (2.8.3)

`deno clean --dry-run` now previews a full cache clean. It also works without an `--except` entry point.

### Default V8 heap limit (2.1.0-update-2)

Deno bases V8's default heap limit on available system memory, so the default can vary across hosts. [Release change](https://github.com/denoland/deno/pull/26868)

### Delta upgrades (2.8-guide)

`deno upgrade` uses verified deltas when available and falls back to the full archive if a delta step fails. Use `deno upgrade --no-delta` to force the full download.

### Emit cache configuration (2.3.0)

`DENO_EMIT_CACHE_MODE` controls caching of Deno's emitted JavaScript.

### Incorrect version reported by 2.3.0 (2.3.0)

Deno 2.3.0 reports the wrong version because of a release error. Upgrade with `deno upgrade 2.3.1`.

### LTS release cadence (2.0-guide)

The first LTS branch starts with version 2.1 and receives critical fixes backported for six months. The next LTS branch is cut from the latest stable release.

### LTS upgrades (2.0.0)

Use `deno upgrade --lts` to select the LTS release channel.

### Native Windows on Arm builds (2.7-guide)

Deno ships native Windows Arm64 binaries for `aarch64-pc-windows-msvc`. The PowerShell installer supports this target.

### Pull-request builds (2.8-guide)

`deno upgrade pr 34227` downloads and installs the CI build for that pull request, using an installed and authenticated `gh` CLI. Save the binary separately with `deno upgrade --output ./deno-pr pr 34227` or preview with `deno upgrade --dry-run pr 34227`.

### Selective cache cleaning (2.3.0)

Run `deno clean --except ./main.ts` to clear cached data while keeping what Deno needs to run `main.ts`.

### Signed Windows runtime (2.3.0-update-2)

The distributed `deno.exe` is code-signed on Windows. You can verify its publisher before deploying the runtime. [Release notes](https://deno.com/blog/v2.3#code-signing-on-windows)

### Single-threaded V8 (2.3.0)

Use `deno run --v8-flags=--single-threaded main.ts` to pass V8's single-threaded flag.

### Symlinked cleanup roots (2.9.4)

`deno clean` rejects a `node_modules` cleanup root that is itself a symlink. [Release change](https://github.com/denoland/deno/pull/36190)

### Upgrade archive cache (2.7-guide)

`deno upgrade` reuses downloaded release archives in `$DENO_DIR/dl/` and keeps the ten most recent canary archives. `deno clean` also removes the upgrade cache.

### Upgrade checksum verification (2.7-guide)

Pass the SHA-256 digest from the platform archive’s `.sha256sum` file as `deno upgrade --checksum="$archive_sha256" 2.7.0` to verify the upgrade archive.

### Web Cache location (2.1.0)

Run `deno info` to see the filesystem location of Deno's Web Cache.

### XDG cache location on macOS (2.2.0)

When `DENO_DIR` is unset, Deno on macOS honors `XDG_CACHE_HOME` and uses its `deno` subdirectory as the cache directory.

## Jupyter notebooks

### CodeMirror mode in Jupyter kernel metadata (2.9.4)

Deno's Jupyter kernel reports `codemirror_mode` as a string in its language metadata. [Release change](https://github.com/denoland/deno/pull/36241)

### Cross-cell notebook type checking (2.3-guide)

In VS Code Jupyter notebooks, Deno's type checker now resolves variables, imports, and type declarations from other cells.

### Jupyter cell syntax (2.4.0-update-2)

Jupyter cells support `for await...of` loops and honor the `tsx` media type when parsing cells. [Async iteration](https://github.com/denoland/deno/pull/29114) [TSX parsing](https://github.com/denoland/deno/pull/29712)

### Jupyter kernel names (2.4-guide)

`deno jupyter --install --name=deno_kernel --display="Deno 2.4"` sets the kernelspec identifier and the label shown in the kernel selector. Add `--force` to replace an existing kernelspec with the same name.

### Notebook image inputs (2.1-guide)

`Deno.jupyter.image()` accepts a local path or bytes for a JPEG or PNG image, as in `Deno.jupyter.image("./logo.png")`.

### Rich Jupyter cell output (2.0-guide)

Notebooks running with `deno jupyter` can display images, plots, and HTML in cell output.

### WebGPU notebook output (2.2-guide)

Deno notebooks can display a `GPUTexture` as an image and a `GPUBuffer` as text.

## CLI execution, environment files, and preloads

### Argument separators in the Node CLI shim (2.9.6)

The Node CLI shim preserves an explicit `--` separator when translating command arguments. [Release change](https://github.com/denoland/deno/pull/36435)

### CLI logging (2.0.0)

Set `DENO_LOG=debug` to enable debug logging from the Deno CLI.

### CLI option separator before the entry point (2026-09-denoland-deno-release-notes)

The CLI preserves an explicit `--` before the entry point. Use `deno run -- main.ts` to end option parsing before the script path. [Release change](https://github.com/denoland/deno/pull/36835)

### Colon-delimited task names (2.0.0)

`deno run` can resolve configured task names containing a colon, such as `deno run dev:api`.

### CommonJS preloads (2.6-guide)

Run `deno run --require ./setup.cjs main.ts` to execute a CommonJS setup module before the entry point.

### Config discovery for JSR entry points (2.9.4)

Deno discovers the local project configuration when launching a `jsr:` entry point. [Release change](https://github.com/denoland/deno/pull/35838)

### Data URL preloads (2.5.0)

`--preload` accepts a `data:` URL, preserving the comma that separates the media type from the module body.

```sh
deno run --preload='data:text/javascript,console.log(%22preloaded%22)' ./main.ts
```

### Graceful watch restarts (2.8-guide)

`--watch` sends `SIGTERM` and dispatches unload and Node exit events before restarting, with a 500 ms grace period before a hard kill. `--watch-exclude` applies to subsequent file-change events as well as the initial scan.

### Import map entry points (2.4-guide)

`deno run` resolves bare entry points through the import map, including exact aliases and prefix mappings to JSR, npm, or HTTP modules. With this `deno.json`, run `deno run file-server`.

```json
{"imports": {"file-server": "jsr:@std/http/file-server"}}
```

### Multiple environment files (2.1-guide)

Repeat the flag to load multiple files, as in `deno run --env-file=.env --env-file=.env.local main.ts`.

### Node CLI shim (2.9-guide)

When no `node` executable is available, Deno places a shim on `PATH` that translates Node CLI arguments for tools that launch `node`. Set `DENO_DISABLE_NODE_SHIM=1` to disable it.

### npm preloads (2.8.1)

Both `--preload` and `--import` accept `npm:` specifiers. For example, `deno run --import npm:reflect-metadata/lite main.ts` loads the npm module before the entry point.

### Preload flag alias (2.4.0)

`--import` is an alias for `--preload`. For example, `deno run --import ./setup.ts ./main.ts` loads the setup module before the entry point.

### Preload modules (2.4-guide)

`deno run --preload ./setup.ts ./main.ts` evaluates `setup.ts` before the entry point, so setup code can initialize globals before application code loads. `deno test` and `deno bench` also accept `--preload`.

### Preload modules in watch mode (2.9.2)

Use `deno run --watch --preload ./setup.ts ./main.ts` to run a setup module before the entry point on each watched run. [Release change](https://github.com/denoland/deno/pull/35792)

### REPL arguments (2.0.0)

`deno repl -- alpha beta` makes `alpha` and `beta` available as `Deno.args` in the REPL.

### Standalone file watching (2.9.0)

Use `deno watch --help` for the new standalone file-watching command's arguments. [Release change](https://github.com/denoland/deno/pull/35301)

### Terminal color override (2.3-guide)

Set `FORCE_COLOR` to force colored terminal output.

### Watch and hot-reload logs (2.1.0)

Watch and hot-reload logs identify which file changed.

### Watch restarts and raw imports (2.8.2)

Watch mode tracks files imported dynamically as text or bytes and restores the original working directory before a restart.

### Watched environment files (2.5-guide)

Run `deno run --watch --env-file=.env main.ts` to reload environment variables when `.env` changes.

## Tasks and the task shell

### Ad hoc task shell commands (2.1-guide)

`deno task --eval "echo hello"` executes a command through the cross-platform task shell without a task entry in `deno.json`.

### Commandless tasks (2.2-guide)

A task can omit `command` and run only its dependencies. Use `"tasks": {"dev": {"dependencies": ["dev-client", "dev-server"]}}` alongside the definitions for `dev-client` and `dev-server`.

### Frozen task execution (2.2.0)

Run `deno task --frozen build` to make the task command fail if its dependency resolution would need to update the lockfile.

### npm script environment variables (2.9.0)

Scripts from `package.json` run by `deno task` receive npm lifecycle environment variables, along with `npm_execpath`, `npm_node_execpath`, and `npm_command`. [Lifecycle variables](https://github.com/denoland/deno/pull/35252) [Executable and command variables](https://github.com/denoland/deno/pull/35317)

### Optional tasks (2.9-guide)

`deno task --if-present build` exits successfully if the task is missing.

### Parallel recursive tasks (2.8.2)

`deno task --recursive build` now runs the selected workspace members’ tasks concurrently.

### Parallel task output (2.8-guide)

Output lines from concurrent `deno task` tasks carry their task names as prefixes, including output from subprocesses.

### Task and script discovery (2.5-guide)

Running `deno run` without arguments lists the available tasks from `deno.json` and scripts from `package.json`.

### Task arguments and termination (2.2-guide)

`deno task` passes command-line arguments only to the requested root task. On Unix it forwards OS signals to subtasks, and on Windows terminating a task also terminates its subprocess.

### Task binaries in ancestor directories (2.8.1)

In bring-your-own-`node_modules` mode, `deno task` searches ancestor `node_modules/.bin` directories. Tasks in workspace members can use executables installed at the workspace root.

### Task descriptions and dependencies (2.1-guide)

Use `description` for text in the task listing, replacing the former `deno.jsonc` comment convention. `dependencies` names prerequisites in the same package, and the runner parallelizes independent tasks, runs shared prerequisites once, and rejects cycles.

```json
{
  "tasks": {
    "build": "echo build",
    "generate": "echo generate",
    "release": {
      "description": "Prepare the release",
      "command": "echo ready",
      "dependencies": ["build", "generate"]
    }
  }
}
```

### Task environment files (2.8.2)

Use `deno task --env-file=.env dev` to load a dotenv file for a task run.

### Task input and output caching (2.9-guide)

For a Deno task with a command, declare `files` and optional `output` globs to skip unchanged runs and restore cached outputs when at least one input file matches. The cache key includes input contents, the command and arguments, listed `env` values, dependency fingerprints, and the host OS, architecture, and Deno version.

```json
{
  "tasks": {
    "build": {
      "command": "deno run --allow-read=src --allow-write=dist build.ts",
      "files": ["build.ts", "src/**/*.ts"],
      "output": ["dist/**"]
    }
  }
}
```

### Task name wildcards (2.2-guide)

`deno task "start-*"` runs matching tasks in parallel. Quote the pattern so the task runner receives the literal `*`, which can appear anywhere in the pattern.

### Task shell error handling (2.8-guide)

Use `set -e` or `set -o errexit` in a task command to abort the surrounding sequential list on the first nonzero exit, and `set +e` to disable it. The shell also supports the POSIX null command `:`.

### Task shell expansions (2.3.0)

The `deno task` shell supports backtick command substitution and basic tilde expansion. This task prints the working directory and the home directory.

```json
{"tasks": {"dirs": "echo `pwd` ~"}}
```

### Task shell pipeline and glob options (2.7-guide)

Start a piped task with `set -o pipefail`, for example `set -o pipefail && deno lint **/*.ts | tee lint-output.txt`, so a lint failure fails the pipeline. `shopt` controls `nullglob`, `failglob`, and `globstar`, and `failglob` now defaults to off, so an unmatched glob no longer fails the task by default.

### Task wildcard exclusions (2.8.2)

Task-name wildcard patterns support exclusion groups so a single task run can select a family of tasks while omitting some matches. [Task exclusion groups](https://github.com/denoland/deno/pull/34506)

### Workspace member tasks (2.9.5)

Run `deno task --members build` from the workspace root to run `build` only in workspace members. [Release change](https://github.com/denoland/deno/pull/35748)

### Workspace task concurrency (2.9-guide)

Run `deno task --recursive --jobs 1 build` to run workspace tasks sequentially. `--jobs` (also `-j` or `--concurrency`) overrides `DENO_JOBS`, with the number of available CPUs as the default.

### Workspace task selection (2.1-guide)

`deno task --recursive dev` runs `dev` across workspace members. Use `deno task --filter "client/" dev` to select a member by path.

## Editor integration and diagnostics

### Dependency path completions (2.1.0-update-2)

The language server suggests relative dependency paths in `deno.json` and `package.json`. [Release change](https://github.com/denoland/deno/pull/26137)

### Dependency specifier completions (2.8.2)

The language server completes `jsr:`, `npm:`, and `node:` specifiers in `imports` in `deno.json` and `deno.jsonc`. It also completes npm package export subpaths.

### Documentation and JSR lint diagnostics (2.8.3)

The language server reports `deno doc --lint` diagnostics and flags `no-slow-types` violations in JSR packages.

### Dynamic task completions (2.6-guide)

Regenerate shell completions with `deno completions --dynamic bash`, substituting your shell, to complete `deno task` with names from the current project's `deno.json`.

### Editor auto-imports (2.4-guide)

Deno’s language server suggests bare workspace specifiers, mapped npm specifiers, and patched JSR packages when adding imports.

### Editor configuration outside a workspace (2.4.0-update-2)

The language server honors the `deno.config` editor setting when working outside a workspace. [Release change](https://github.com/denoland/deno/pull/29420)

### Editor diagnostics for type-only npm imports (2.4.0-update-2)

Type-only npm imports are exempt from the language server’s missing-export diagnostic. [Release change](https://github.com/denoland/deno/pull/29888)

### Editor exclusions for `no-slow-types` (2.9.3)

The language server honors `lint.rules.exclude` for `no-slow-types` diagnostics. To suppress the rule in the editor, add it to the exclusions in `deno.json`. [Release change](https://github.com/denoland/deno/pull/35924)

```json
{ "lint": { "rules": { "exclude": ["no-slow-types"] } } }
```

### Editor requests for npm dependency files (2.9.0-update-2)

The Deno language server handles requests for files opened directly from `node_modules`. [Release change](https://github.com/denoland/deno/pull/35176)

### Editor support for npm type augmentations (2.2.0-update-2)

The language server handles triple-slash type reference directives and picks up `ImportMeta` augmentations declared by npm packages. [Language server changes](https://github.com/denoland/deno/pull/27690)

### Environment files for editor tests (2.9.0)

The Deno language server's test runner honors `--env-file` from the `test` task in `deno.json`. [Release change](https://github.com/denoland/deno/pull/34905)

### Import maps in the editor (2.8.3)

The language server reports diagnostics on import map files and shows the resolved mapping when you hover over an import.

### Inferred types in the language server (2.9.0-update-2)

The Deno language server exposes an inferred-type request for editor integrations. [Release change](https://github.com/denoland/deno/pull/35099)

### Interactive inlay hints (2.1.0-update-2)

The language server supports interactive inlay hints in compatible editors. [Release change](https://github.com/denoland/deno/pull/26382)

### JSR packages with only prereleases in the editor (2026-09-denoland-deno-release-notes)

The language server resolves the newest prerelease when a JSR package has no stable release. [Release change](https://github.com/denoland/deno/pull/36655)

### Language server project support (2.2-guide)

The language server understands `compilerOptions.rootDirs`, `compilerOptions.types`, ambient imports, and wildcard module augmentations. It completes `.wasm` imports, adds `node:` to builtin auto-imports, and supports editor formatting for Sass, Less, SQL, Svelte, and Vue files.

### Language server settings and auto-imports (2.1-guide)

`deno.json` formatting settings take precedence over editor settings, and the language server honors `unstable`. Auto-import quick fixes support type imports and honor `typescript.preferences.preferTypeOnlyAutoImports`, and completions cover npm dependencies and `@deno-types` directives.

### Lint rule completions (2.1.0-update-2)

The editor can complete lint rule names in `deno.json`. [Release change](https://github.com/denoland/deno/pull/26515)

### Pull-based language server diagnostics (2.5.0-update-2)

LSP clients can request diagnostics from Deno’s language server through the pull diagnostics protocol. [Release change](https://github.com/denoland/deno/pull/30325)

### Script path completion in zsh (2026-10-deno-release-notes)

Deno's zsh completions now suggest script paths after `deno run` with no flags or arguments. [Release change](https://github.com/denoland/deno/pull/36976)

### TypeScript configuration reloads in the editor (2.6.0-update-2)

The language server picks up changes to `tsconfig.json` as soon as the file changes. [Release notes](https://deno.com/blog/v2.6#faster-type-checking-with-tsgo-and-language-server-improvements)

### Unresolved imports in declaration entry points (2.9.0-update-2)

The Deno language server reports `TS2307` for unresolved imports in `.d.ts` entry points. [Release change](https://github.com/denoland/deno/pull/35469)

### WebAssembly changes in the editor (2.9.1-update-2)

The Deno language server watches `.wasm` files for changes, so it can pick up rebuilt WebAssembly modules. [Release change](https://github.com/denoland/deno/pull/35560)

## Type checking and TypeScript configuration

### Ambient modules and custom import schemes (2.6.0-update-2)

Deno's type checker handles bare ambient module declarations and is more tolerant of nonstandard import schemes used by framework tooling and custom loaders. [Release notes](https://deno.com/blog/v2.6#faster-type-checking-with-tsgo-and-language-server-improvements)

### Brotli types in DOM and worker projects (2.8.1)

The `dom` and `webworker` libraries include `"brotli"` in their `CompressionFormat` type.

### Bundled TypeScript and V8 (2.8.0)

Deno bundles TypeScript 6.0.3 and V8 14.9. Its type declarations include `Math.sumPrecise()` and `Intl.Locale.prototype.variants`.

### Bundler-style TypeScript resolution (2.5-guide)

Deno honors `"compilerOptions": {"moduleResolution": "bundler"}` in `tsconfig.json` for framework projects using `deno check` and the language server.

### CommonJS npm declarations (2.9.0-update-2)

The type checker uses an npm package’s `package.json` to determine whether its `.d.ts` files describe CommonJS modules. This affects how those declarations are interpreted when checking imports from the package. [Release change](https://github.com/denoland/deno/pull/35166)

### Default Node type declarations (2.8-guide)

`deno check` and the language server include `lib.node` by default, so ambient types such as `NodeJS.Timeout` and `Buffer` resolve without extra configuration. The default `@types/node` major matches `process.versions.node`, which reports Node 24 in this release.

### Directory-wide type checking (2.3-guide)

`deno check` with no arguments behaves like `deno check .` and checks the current directory.

### Erasable TypeScript syntax (2.3.0)

Deno's checker uses TypeScript 5.8 and supports `erasableSyntaxOnly`. Set it in `deno.json` to flag syntax that requires a runtime transform, such as enums and parameter properties.

```json
{"compilerOptions": {"erasableSyntaxOnly": true}}
```

### Experimental TypeScript checker (2.6-guide)

Use `deno check --unstable-tsgo main.ts` or `DENO_UNSTABLE_TSGO=1 deno check main.ts` to opt into `tsgo`.

### JavaScript checking from the CLI (2.7-guide)

`deno check --check-js main.js` enables JavaScript type checking without adding `// @ts-check` or setting `compilerOptions.checkJs`.

### JSDoc import tags (2.2-guide)

`deno check` resolves JSDoc `@import` references in JavaScript as type-only dependencies. For example, given an exported function `add` in `add.ts`:

```js
/** @import { add } from "./add.ts" */
/** @param {typeof add} fn */
export function addHere(fn) {
  return fn(1, 2);
}
```

### npm declaration resolution (2.3.0)

Deno's type checker understands `typesVersions` and version-qualified export conditions such as `"types@>=5.8"` in npm packages' `package.json`.

### Performance observer types (2.9.1-update-2)

Deno's built-in TypeScript declarations include `PerformanceObserver` and `PerformanceObserverEntryList`. [Release change](https://github.com/denoland/deno/pull/35640)

### TypeScript 5.7 (2.2.0)

Deno's built-in type checker now uses TypeScript 5.7.

### TypeScript configuration and editor support (2.6-guide)

`compilerOptions.paths` participates in module resolution, `isolatedDeclarations` is supported, and `skipLibCheck` applies to module graph errors in declarations. If the project installs its own `@types/node`, Deno uses that version. The language server supports `source.organizeImports`, recognizes `describe` and `it` test cases, and leaves the lockfile alone during cache on save.

### TypeScript project configuration and discovery

**2.4-guide:** Deno discovers `tsconfig.json` alongside `deno.json` or `package.json`. It reads `references`, `extends`, `files`, `include`, and `exclude` from these configurations.

**2.4.0:** Automatic `tsconfig.json` discovery requires a `deno.json` or `package.json`. Use `deno check --no-config main.ts` to turn off config discovery.

**2.3.0:** Deno's type checker now detects a `tsconfig.json` at the workspace root.

### TypeScript source in npm packages (2.2.0-update-2)

Deno can use TypeScript source in npm packages during type checking. Use JavaScript entry points for runtime imports from npm packages. [Type checking change](https://github.com/denoland/deno/pull/27853)

### TypeScript version and byte buffer types (2.5.0)

Deno's built-in checker uses TypeScript 5.9.2. Its declarations specify `Uint8Array<ArrayBuffer>` for `TextEncoder.encode()`, the awaited result of `Response.bytes()`, and the chunks read from `Response.body`.

### Verbatim module syntax in emitted JavaScript (2.8.2)

Deno’s emit pipeline honors `compilerOptions.verbatimModuleSyntax`. With this setting enabled, use `import type` for imports that should disappear from the emitted JavaScript.

### Virtual roots for type checking

**2.5.0:** Deno now reads `compilerOptions.rootDirs` from `tsconfig.json`. This lets relative imports type-check across separate source and generated directories as though they shared one root.

```json
{"compilerOptions": {"rootDirs": ["./src", "./generated"]}}
```

**2.2.0:** `deno check` supports `compilerOptions.rootDirs`, including when sloppy imports are enabled. Set `"compilerOptions": {"rootDirs": ["./src", "./generated"]}` in `deno.json` to resolve relative imports during type checking as if both directories formed one tree.

### Watched type checking (2.8.0)

Run `deno check --watch main.ts` to repeat type checking when the entry point or its dependencies change.

### Workspace compiler options (2.2-guide)

Set `compilerOptions` in a member’s own `deno.json`, for example `{"compilerOptions": {"lib": ["dom", "esnext"]}}` in `client/deno.json`. This lets the client use DOM types while inheriting root settings such as `checkJs`.

## Debugging and profiling

### Console output for inspectors opened on demand (2.9.4)

Console output is forwarded to inspector sessions even when Deno started without `--inspect`. [Release change](https://github.com/denoland/deno/pull/35795)

### CPU profiling (2.8-guide)

`deno run --cpu-prof --cpu-prof-flamegraph --cpu-prof-md main.ts` writes a V8 `.cpuprofile`, an interactive SVG flame graph, and a Markdown report at exit. Use `--cpu-prof` alone to collect the V8 profile.

### Inspector hostnames with dynamic ports (2.8.1)

Use `deno run --inspect=localhost:0 main.ts` to resolve `localhost` and let the OS choose the inspector port.

### Inspector network body retrieval (2.8.0)

Network events are available under plain `--inspect`. CDP clients can retrieve buffered bodies through `Network.getRequestPostData` and `Network.getResponseBody`.

### Inspector request host checks (2.9.5)

The inspector validates the HTTP `Host` header on incoming requests, including requests forwarded by a proxy. [Release change](https://github.com/denoland/deno/pull/36348)

### Network inspection (2.8-guide)

Start with `deno run --inspect-wait --allow-net main.ts` and attach through `chrome://inspect`. Use the DevTools Network tab to inspect `fetch()`, `node:http` and `node:https` client requests, and WebSockets, including connections accepted through `Deno.upgradeWebSocket()`. The CDP network events also reach `node:inspector` clients.

### Source maps at runtime (2.6-guide)

Deno uses `//# sourceMappingURL=...` comments at runtime to map exception stack frames back to their original source.

### Starting the inspector on demand (2.9.2)

On systems with `SIGUSR1`, send that signal to a running Deno process to start the inspector server, for example with `kill -s USR1 "$DENO_PID"`. [Release change](https://github.com/denoland/deno/pull/35738)

### Worker debugging and inspector addresses (2.7-guide)

Web Workers appear in Chrome DevTools and VS Code when attached to Deno’s inspector. `--inspect=9229` selects the local port, `--inspect=192.168.0.1` uses port 9229 on that host, and `--inspect=:0` asks the OS to assign a port. Use `--inspect-publish-uid` for compatible debugger launch configurations.

### Worker inspector notifications (2.8.1)

Inspector clients receive `NodeWorker.attachedToWorker` for workers that start after worker inspection is enabled.
