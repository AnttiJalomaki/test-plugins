---
name: bun-knowledge-patch
description: "Bun"
---

# Bun knowledge patch

Use this skill when developing with or upgrading Bun. Check each item against the Bun version in use.

## References

- [Builds and frontend development](references/build-and-frontend.md)
- [Databases and storage](references/databases-and-storage.md)
- [HTTP and networking](references/http-and-networking.md)
- [Node.js compatibility](references/node-compatibility.md)
- [Packages and workspaces](references/packages-and-workspaces.md)
- [Runtime APIs and platforms](references/runtime-and-platform.md)
- [Testing](references/testing.md)

## Breaking changes and deprecations

### Failed builds reject by default
Version boundary: Changed in Bun 1.2

`Bun.build()` rejects on a build failure. Pass `throw: false` to get a resolved build result and read errors from `result.logs`.

Source: <https://bun.sh/blog/bun-v1.2#bun-build-rejects-when-it-fails>

### Linked source maps by default
Version boundary: Changed in Bun 1.2

A bare `bun build --sourcemap` now emits a linked source map in a separate file. Use `--sourcemap=inline` to embed the map in the generated JavaScript.

Source: <https://bun.sh/blog/bun-v1.2#bun-build-sourcemap>

### Built-in HTTP routing
Version boundary: Changed in Bun 1.2.3

`Bun.serve()` renamed `static` to `routes`. The route map supports method-specific handlers, async responses, and typed parameters on `req.params`. The `fetch` handler is optional when `routes` is set.

```ts
Bun.serve({
  routes: {
    "/users/:id": {
      GET: (req) => Response.json({ id: req.params.id }),
    },
  },
})
```

Source: <https://bun.sh/blog/bun-v1.2.3#built-in-routing-for-bun-serve>

### Subprocess option types
Version boundary: Changed in Bun 1.3.2

Replace the deprecated `Bun.Spawn.OptionsObject` alias with `Bun.Spawn.BaseOptions` or the specific `spawn` or `spawnSync` options type. The subprocess declarations cover `detached`, `onDisconnect` for IPC channel closure, and `lazy` to defer stdout and stderr reads until accessed.

Source: <https://bun.sh/blog/bun-v1.3.2>

### React types dependency
Version boundary: Removed in Bun 1.3.3

`@types/bun` drops its dependency on `@types/react`.

Source: <https://bun.sh/blog/bun-v1.3.3>

### Compile target type rename
Version boundary: Changed in Bun 1.3.7

Update TypeScript references from `Bun.Build.Target` to `Bun.Build.CompileTarget` for executable compilation targets.

Source: <https://bun.sh/blog/bun-v1.3.7>

### WebSocket client agent option
Version boundary: Removed in Bun 1.3.6

Bun's global `WebSocket` constructor no longer accepts `agent`. For an `http.Agent`, import `WebSocket` from `ws` and pass `{ agent }` to that constructor.

Source: <https://bun.sh/blog/bun-v1.4>

### Removed HTTP server inspector option
Version boundary: Removed in Bun 1.3.14

Bun silently ignores the former `Bun.serve({ inspector: true })` option. Use `bun --inspect server.ts` to attach a debugger.

Source: <https://bun.sh/blog/bun-v1.4>

### Workspace installs default to the isolated linker
Version boundary: Changed in Bun 1.3

When `package.json` defines `workspaces`, Bun defaults to isolated installs. Each package can access only its declared dependencies. To opt out, run `bun install --linker=hoisted` or set the linker in `bunfig.toml`.

```toml
[install]
linker = "hoisted"
```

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

### Lockfile versions 2 and 3
Version boundary: Changed in Bun 1.4.0

New `bun.lock` files use `lockfileVersion: 2`, which requires an integrity hash for npm tarballs outside the configured registry and rejects `/`, `\`, and `..` in git dependency entries. Bun still loads v0/v1 without those checks and `bun install` migrates them, while lockfiles using nested or version-scoped overrides use version 3 and require a Bun version that can read it.

Source: <https://bun.sh/blog/bun-v1.4>

### Directory resolution of dot specifiers
Version boundary: Changed in Bun 1.4.0

In `import` or `require()`, `"."` and `".."` resolve through the directory's index or `package.json` `main`. Name the sibling file explicitly if that is what you want to load.

Source: <https://bun.sh/blog/bun-v1.4>

### CSS imports at runtime
Version boundary: Changed in Bun 1.4.0

Runtime `.css` imports export `{}` in place of the absolute file path, including in workers and with `require()`. Bundle `.module.css` imports to obtain a class-name map.

Source: <https://bun.sh/blog/bun-v1.4>

### Removed `bun feedback` command
Version boundary: Removed in Bun 1.4.0

The Bun CLI no longer includes `bun feedback`.

Source: <https://bun.sh/blog/bun-v1.4>

### Recursive directory removal in `node:fs`
Version boundary: Removed in Bun 1.4.0

`fs.rmdir()` throws `ERR_INVALID_ARG_VALUE` for `{ recursive: true }`. Use `fs.rm()` for recursive removal.

```js
import { rm } from "node:fs/promises";
await rm("build", { recursive: true, force: true });
```

Source: <https://bun.sh/blog/bun-v1.4>

### Recursive `fs.rmdir()` restored
Version boundary: Changed in Bun 1.4.1

`fs.rmdir(path, { recursive: true })` removes the directory recursively again after throwing in Bun 1.4.0.

Source: <https://bun.sh/blog/bun-v1.4.1#node-js-compatibility-improvements>

### WebAssembly module descriptors
Version boundary: Removed in Bun 1.4.1

`WebAssembly.Module.imports()` and `WebAssembly.Module.exports()` now omit the nonstandard `type` field from their descriptors.

Source: <https://bun.sh/blog/bun-v1.4.1#upgraded-javascriptcore>

### Solid JSX runtime selection
Version boundary: Changed in Bun 1.4.3

With `jsxImportSource: "solid-js"` in `tsconfig.json`, the bundler emits calls for the automatic JSX runtime. `jsx = "solid"` and `--jsx-runtime=solid` now produce errors.

Source: <https://bun.com/blog/bun-v1.4.3>

### Deprecated package versions
Version boundary: Changed in Bun 1.4.4

`bun install` warns about deprecated packages and prefers non-deprecated versions when resolving a range. `bun add pkg` skips a deprecated `latest`. Versions in `bun.lock` stay pinned until `bun update`.

Source: <https://bun.com/blog/bun-v1.4.4>

## Common workflows

### Frontend dev server from HTML entry points
Version boundary: Added in Bun 1.2.3

Run `bun ./index.html` to serve an HTML entry point with hot reloading and built-in React support. For multiple pages, pass a quoted glob such as `bun './**/*.html'` and Bun creates routes for the matched files.

Source: <https://bun.sh/blog/bun-v1.2.3#develop-frontend-apps-with-bun-index-html>

### Production builds for server-side HTML imports
Version boundary: Added in Bun 1.2.17

When a server uses an imported HTML file as a route, `bun build --target=bun` bundles its referenced scripts and stylesheets ahead of time and configures the server to serve them. Use `--compile` to package the server and frontend into a single executable.

```sh
bun build ./src/server.ts --target=bun --outdir ./dist
bun build ./src/server.ts --compile --outfile=my-app
```

Source: <https://bun.sh/blog/bun-v1.2.17>

### Package metadata command rename
Version boundary: Changed in Bun 1.2.17

Use `bun info` to query registry package metadata. `bun pm view` still works as an alias.

Source: <https://bun.sh/blog/bun-v1.2.17>

### Built-in TypeScript checking
Version boundary: Added in Bun 1.4.3

Run `bun check` to read the project's `tsconfig.json` and report TypeScript errors like `tsc`, without installing the `typescript` package. Run `bun test --check` to report TypeScript errors during a test run.

Source: <https://bun.com/blog/bun-v1.4.3>

### Built-in formatter and configuration
Version boundary: Added in Bun 1.4.4

`bun fmt` reads Prettier and oxfmt configs, `.editorconfig` and `.prettierignore`, and honors `// prettier-ignore`. Run `bun fmt --init` to generate `[fmt]` in `bunfig.toml`. In a monorepo, Bun looks up from the working directory for the nearest `bunfig.toml` with `[fmt]`. It skips `*.min.js`, `*.min.css` and lockfiles unless you pass them explicitly.

```toml
[fmt]
printWidth = 100
sortImports = true
```

`sortImports`, `sortTailwindcss`, `sortPackageJson` and `jsdoc` are off by default. Bun supports the Tailwind CSS, package.json and Svelte plugins internally, including their options. Svelte formatting is on by default without a Prettier config. With a Prettier config it requires the Svelte plugin in the config, and `svelte = false` or `--no-svelte` disables it. Languages such as Astro can fall back to the project's Prettier, while an unsupported plugin such as `prettier-plugin-jsdoc` causes Bun to skip the affected files and exit with code 2.

Source: <https://bun.com/blog/bun-v1.4.4>

### JUnit test reports
Version boundary: Added in Bun 1.2

Run `bun test --reporter=junit --reporter-outfile=junit.xml` to write a JUnit XML report. To enable it in `bunfig.toml`, set `junit = "junit.xml"` under `[test.reporter]`.

Source: <https://bun.sh/blog/bun-v1.2#junit-support>

### Test file isolation and worker processes
Version boundary: Added in Bun 1.3.13

`bun test --isolate` enables experimental per-file isolation in the same process, resetting globals and cleaning up sockets, timers, and subprocesses between files. `bun test --parallel[=N]` uses up to `N` worker processes, defaults to the CPU count, and enables isolation within each worker, with grouped console output and `JEST_WORKER_ID` and `BUN_TEST_WORKER_ID` set in the worker environment.

```sh
bun test --isolate ./tests
bun test --parallel=8 ./tests
```

Source: <https://bun.sh/blog/bun-v1.3.13>
