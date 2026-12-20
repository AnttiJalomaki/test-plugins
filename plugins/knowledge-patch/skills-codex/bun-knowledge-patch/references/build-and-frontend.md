# Builds and frontend development

## Bundler options, optimization, and outputs

### Drop calls to specific functions during bundling
Version boundary: Added in Bun 1.2

The bundler can drop calls to an identifier or a dotted property access. For example, `bun build ./index.ts --outdir ./out --drop=logger.debug` drops calls to `logger.debug()`. The corresponding `Bun.build()` option is `drop: ["logger.debug"]`.

Source: <https://bun.sh/blog/bun-v1.2#other-changes>

### Failed builds reject by default
Version boundary: Changed in Bun 1.2

`Bun.build()` rejects on a build failure. Pass `throw: false` to get a resolved build result and read errors from `result.logs`.

Source: <https://bun.sh/blog/bun-v1.2#bun-build-rejects-when-it-fails>

### Linked source maps by default
Version boundary: Changed in Bun 1.2

A bare `bun build --sourcemap` now emits a linked source map in a separate file. Use `--sourcemap=inline` to embed the map in the generated JavaScript.

Source: <https://bun.sh/blog/bun-v1.2#bun-build-sourcemap>

### Asynchronous resource disposal in browser bundles
Version boundary: Changed in Bun 1.2.15

Browser bundles call `Symbol.asyncDispose` for async resources declared with `await using`.

Source: <https://bun.sh/blog/bun-v1.2.15>

### Bundler resolution through NODE_PATH
Version boundary: Added in Bun 1.2.18

The bundler searches directories specified in `NODE_PATH` when resolving imports.

```sh
NODE_PATH=./src bun build ./entry.js --outdir ./out
```

Source: <https://bun.sh/blog/bun-v1.2.18>

### Boolean source map setting in Bun.build()
Version boundary: Changed in Bun 1.2.19

Passing `sourcemap: true` to `Bun.build()` now generates a source map. The API previously generated source maps only for a supported string setting.

Source: <https://bun.sh/blog/bun-v1.2.19>

### Globs in package.json sideEffects
Version boundary: Added in Bun 1.2.21

Bun's bundler supports `*`, `?`, `**`, `[]`, and `{}` in `sideEffects` patterns. For example, `"sideEffects": ["**/*.css", "./src/setup.js"]` preserves CSS files and the setup module for their side effects while allowing other unused modules to be tree-shaken.

Source: <https://bun.sh/blog/bun-v1.2.21>

### Preserve JSX with side effects
Version boundary: Added in Bun 1.2.22

Bun treats JSX as pure by default, so it can remove JSX expressions whose results are unused. Set `jsxSideEffects` in `tsconfig.json` to preserve those expressions.

```json
{
  "compilerOptions": {
    "jsxSideEffects": true
  }
}
```

Source: <https://bun.sh/blog/bun-v1.2.22>

### Preserve function and class names during minification
Version boundary: Changed in Bun 1.2.22

Syntax minification can remove unused names from function and class expressions. To preserve them, run `bun build --minify --keep-names ./index.js` or set `keepNames: true` in the build configuration.

Source: <https://bun.sh/blog/bun-v1.2.22>

### Source maps for preserved legal comments
Version boundary: Changed in Bun 1.3.1

`bun build` source maps now map preserved multiline comments back to the original source, including comments with CRLF line endings.

Source: <https://bun.sh/blog/bun-v1.3.1>

### Bundling import.meta for CommonJS
Version boundary: Added in Bun 1.3.1

With `bun build --format=cjs`, Bun rewrites `import.meta.path` to `__filename`, `import.meta.dirname` to `__dirname`, and `import.meta.file` to `path.basename(module.filename)`. The release lists no corresponding rewrite for `import.meta.url`.

Source: <https://bun.sh/blog/bun-v1.3.1>

### ES imports of CommonJS modules in CommonJS bundles
Version boundary: Changed in Bun 1.3.1

When generating CommonJS output, the bundler ignores a CommonJS module's `__esModule` marker for interop when the importing module uses ESM syntax.

Source: <https://bun.sh/blog/bun-v1.3.1>

### Compile-time feature flags
Version boundary: Added in Bun 1.3.5

`feature()` from `bun:bundle` becomes a boolean constant at bundle time, and minification can remove unreachable branches. Enable flags with `--feature=NAME` on `bun build`, `bun run`, or `bun test`, or pass `features: ["DEBUG"]` to `Bun.build()`.

```ts
import { feature } from "bun:bundle";

if (feature("DEBUG")) console.log("Debug mode");
```

For this `app.ts`, run `bun build --feature=DEBUG --minify ./app.ts`. Repeat `--feature` to enable multiple flags in a build, and augment the `Registry` interface in `bun:bundle` with a `features` union such as `features: "DEBUG" | "PREMIUM"` to type-check flag names.

Source: <https://bun.sh/blog/bun-v1.3.5>

### Esbuild-compatible bundler metadata
Version boundary: Added in Bun 1.3.6

Set `metafile: true` in `Bun.build()` to get esbuild-compatible metadata in `result.metafile.inputs` and `result.metafile.outputs`. On the CLI, supply the destination file with `bun build ./src/index.ts --outdir ./dist --metafile ./dist/meta.json`.

Source: <https://bun.sh/blog/bun-v1.3.6>

### In-memory files in `Bun.build()`
Version boundary: Added in Bun 1.3.6

The `files` option maps paths to strings, blobs, typed arrays, or array buffers. In-memory files take precedence over disk files at the same path, and imports between disk and in-memory files work in both directions.

```js
await Bun.build({
  entrypoints: ["/app/index.ts"],
  files: { "/app/index.ts": 'console.log("Hello!")' },
});
```

Source: <https://bun.sh/blog/bun-v1.3.6>

### Markdown bundle reports
Version boundary: Added in Bun 1.3.8

`bun build --metafile-md` writes a Markdown module graph to `meta.md` by default, accepts a custom filename with `--metafile-md=analysis.md`, and can run alongside `--metafile` for JSON output. In `Bun.build()`, `metafile` also accepts a string path or an object with `json` and `markdown` paths.

```sh
bun build entry.js --outdir=dist --metafile=meta.json --metafile-md=analysis.md
```

```js
await Bun.build({
  entrypoints: ["./entry.js"],
  outdir: "./dist",
  metafile: { json: "meta.json", markdown: "analysis.md" },
});
```

Source: <https://bun.sh/blog/bun-v1.3.8>

### Barrel import configuration
Version boundary: Added in Bun 1.3.10

Bun can defer loading unused named re-exports from pure barrel files when their package declares `"sideEffects": false` in `package.json` or is listed in `optimizeImports`. A local export or namespace import causes all submodules to load as usual, and `export *` re-exports always load.

```js
await Bun.build({ entrypoints: ["./app.ts"], optimizeImports: ["antd"] });
```

Source: <https://bun.sh/blog/bun-v1.3.10>

### Native `using` declarations for Bun targets
Version boundary: Changed in Bun 1.3.14

Bun preserves `using` and `await using` declarations in runtime code, `Bun.Transpiler({ target: "bun" })`, and `bun build --target=bun` output, including `--compile` and `--bytecode`. The browser and Node.js targets still lower the declarations.

Source: <https://bun.sh/blog/bun-v1.3.14>

### Browser remaps for Node.js built-ins
Version boundary: Changed in Bun 1.4.0

`bun build --target=browser` honors `package.json` `browser` remaps for Node.js built-ins before selecting polyfills, including `false` to disable a module. It also honors browser remaps for extensionless `main` and index resolutions.

Source: <https://bun.sh/blog/bun-v1.4>

### Unresolved imports in bundled `catch` blocks
Version boundary: Changed in Bun 1.4.0

`bun build` allows unresolved `require()`, `require.resolve()`, and `await import()` calls inside a `catch` block. They throw at runtime if reached.

Source: <https://bun.sh/blog/bun-v1.4>

### Getter-only bundled namespace objects
Version boundary: Added in Bun 1.4.1

Pass `--no-deprecated-namespace-object-setters` to `bun build` or set `deprecatedNamespaceObjectSetters: false` in `Bun.build()` to make assignments to generated namespace objects throw. Assignments are accepted by default in this release.

Source: <https://bun.sh/blog/bun-v1.4.1#smaller-bundles-for-libraries-that-use-export-as>

### Minimum chunk size
Version boundary: Added in Bun 1.4.1

With code splitting, `--min-chunk-size` or the `minChunkSize` option in `Bun.build()` folds small chunks without top-level side effects into chunks loaded by more entries. Lazy code stays lazy, and the default of `0` disables folding.

```sh
bun build ./index.tsx --splitting --min-chunk-size=16384 --outdir out
```

Source: <https://bun.sh/blog/bun-v1.4.1#min-chunk-size>

### Module preloading for split browser builds
Version boundary: Added in Bun 1.4.1

Browser builds with splitting preload the chunks used by HTML entry points and by lazily imported modules, including nested dynamic imports. Disable the default with `--no-module-preload` or `modulePreload: false` in `Bun.build()`.

Source: <https://bun.sh/blog/bun-v1.4.1#module-preloading-for-code-split-browser-builds>

### Split synchronous `require()` calls
Version boundary: Changed in Bun 1.4.1

With `--splitting --target bun`, requiring an ES module creates a separate chunk loaded synchronously when the call runs. Use `--no-split-require` or `splitRequire: false` in `Bun.build()` to inline it as before.

Source: <https://bun.sh/blog/bun-v1.4.1#require-is-a-chunk-boundary-with-splitting-target-bun>

### Names of nested classes and functions in bundles
Version boundary: Changed in Bun 1.4.1

Unminified `bun build` preserves the `.name` of a nested class or function when a top-level binding has the same name. The nested binding is still renamed when its scope references the outer name.

Source: <https://bun.sh/blog/bun-v1.4.1#nested-classes-and-functions-keep-their-names-in-bun-build>

### Tree-shaking dynamic imports
Version boundary: Changed in Bun 1.4.1

Bun can tree-shake a dynamic `import()` even without `--splitting` when every use of its result reads a named export. For example, `const { z } = await import("zod")` bundles the same code as `import { z } from "zod"`.

Source: <https://bun.com/blog/bun-v1.4.1#tree-shaking-through-dynamic-import>

### Bundling Elysia
Version boundary: Changed in Bun 1.4.2

Bundles importing Elysia load again after a 1.4.1 regression that could rename a nested `var` to the same name as a `let` in its block, producing a `SyntaxError` at load time.

Source: <https://bun.sh/blog/bun-v1.4.2>

### Experimental module graphs
Version boundary: Added in Bun 1.4.3

Experimental `Bun.ModuleGraph` runs app instances in one process with separate module state, `require.cache`, timers, and I/O, without a security sandbox. Use `graph.run(fn, ...args)` to run a function in the graph's context, exposed as `Bun.ModuleGraph.current`, and `graph.dispose()` or `using` to tear it down like `worker.terminate()`.

Source: <https://bun.com/blog/bun-v1.4.3>

### Hashes in build output names
Version boundary: Added in Bun 1.4.3

`Bun.build()` supports `[hashN]` in output names. When split chunks with different contents collide on an eight-character `[hash]`, Bun extends both hashes until the names differ.

Source: <https://bun.com/blog/bun-v1.4.3>

### Dynamic import targets in build metafiles
Version boundary: Added in Bun 1.4.3

With `--splitting`, each dynamic `import()` record in `metafile.inputs` has an `entryPoint` field that names the input file it loads.

Source: <https://bun.com/blog/bun-v1.4.3>

## Frontend development, HTML, and hot reload

### HTML imports in static routes
Version boundary: Added in Bun 1.2

Pass an HTML import in the `static` map of `Bun.serve()`. Bun bundles the scripts and stylesheets referenced by the HTML and serves the resulting assets on static routes.

```js
import homepage from "./index.html"

Bun.serve({
  static: { "/": homepage },
  fetch: () => new Response("Not found", { status: 404 }),
})
```

Source: <https://bun.sh/blog/bun-v1.2#html-imports>

### Minification controls for HTML imports
Version boundary: Added in Bun 1.2.1

In `bunfig.toml`, set `minify = false` under `[serve.static]` to disable minification for HTML imports, or selectively set `minify.whitespace`, `minify.identifiers`, or `minify.syntax` to `false`. If unspecified, minification is off when `Bun.serve()` receives `development: true` and on when it receives `development: false`.

```toml
[serve.static]
minify = false
```

Source: <https://bun.sh/blog/bun-v1.2.1#disable-minification-in-html-imports>

### Named exports from dynamic imports of bun in Vite 6
Version boundary: Changed in Bun 1.2.2

In Vite 6, `await import("bun")` now exposes Bun's named exports directly, so `const { SQL, serve } = await import("bun")` works.

Source: <https://bun.sh/blog/bun-v1.2.2#fixed-dynamic-imports-of-bun-package>

### Frontend dev server from HTML entry points
Version boundary: Added in Bun 1.2.3

Run `bun ./index.html` to serve an HTML entry point with hot reloading and built-in React support. For multiple pages, pass a quoted glob such as `bun './**/*.html'` and Bun creates routes for the matched files.

Source: <https://bun.sh/blog/bun-v1.2.3#develop-frontend-apps-with-bun-index-html>

### Frontend setup from a TSX component
Version boundary: Added in Bun 1.2.3

Run `bun create ./MyComponent.tsx` to set up a dev server from an existing React component. Bun scans imports, installs missing dependencies, and can configure Tailwind CSS and shadcn/ui when it detects them.

Source: <https://bun.sh/blog/bun-v1.2.3#bun-create-mycomponent-tsx>

### Environment variables in HTML imports
Version boundary: Added in Bun 1.2.3

Set `env` under `[serve.static]` in `bunfig.toml` to expose matching environment variables to client code. For example, client code can read `process.env.BUN_PUBLIC_API_URL` with this configuration.

```toml
[serve.static]
env = "BUN_PUBLIC_*"
```

Source: <https://bun.sh/blog/bun-v1.2.3#environment-variables-in-html-imports>

### Reduced motion in React templates
Version boundary: Changed in Bun 1.2.4

React projects generated by `bun init` disable CSS animations when the `prefers-reduced-motion` media query matches.

Source: <https://bun.sh/blog/bun-v1.2.4#improved-accessibility-in-bun-init-templates>

### Accepting hot updates
Version boundary: Added in Bun 1.2.5

In the frontend dev server, call `import.meta.hot.accept()` to accept updates to the current module or `import.meta.hot.accept("./settings.js", (updated) => console.log(updated))` to accept updates to a dependency. Production builds eliminate HMR code, so top-level calls can often be left unguarded.

Source: <https://bun.sh/blog/bun-v1.2.5#improved-hmr-support>

### Hot update events
Version boundary: Added in Bun 1.2.5

Register and remove lifecycle listeners with `import.meta.hot.on("bun:beforeUpdate", listener)` and `import.meta.hot.off("bun:beforeUpdate", listener)`. Other events include `bun:afterUpdate`, `bun:error`, and `bun:ws:connect`, and Bun also accepts the `vite:` prefix.

Source: <https://bun.sh/blog/bun-v1.2.5#hmr-event-improvements>

### HTML imports with alternate loaders
Version boundary: Changed in Bun 1.2.10

Bun accepts non-HTML loaders for `.html` imports. Use the `text` loader to get the markup as a string, including in browser builds.

```js
import template from "./template.html" with { type: "text" };
console.log(template);
```

Source: <https://bun.sh/blog/bun-v1.2.10#fixed-html-imports-with-custom-loaders>

### Browser console logs in the dev server terminal
Version boundary: Added in Bun 1.2.12

Run `bun ./index.html --console` for frontend development or set `development.console: true` in `Bun.serve()` for full-stack development. Bun forwards browser `console.log()` and `console.error()` calls over the hot-reload WebSocket and prefixes them with `[browser]` in the server terminal.

```ts
import homepage from "./index.html";

Bun.serve({
  development: { console: true, hmr: true },
  routes: { "/": homepage },
});
```

Source: <https://bun.sh/blog/bun-v1.2.12>

### Hot reloading in older Chrome versions
Version boundary: Changed in Bun 1.2.13

The dev server uses `ws:` and `wss:` URLs for hot reloading, so the connection also works on older Chrome versions that require those schemes in the `WebSocket` constructor.

Source: <https://bun.sh/blog/bun-v1.2.13>

### React templates without a TTY
Version boundary: Added in Bun 1.2.14

Select a React template without a TTY using `bun init --react`, `bun init --react=tailwind` for Tailwind CSS, or `bun init --react=shadcn` for shadcn/ui.

Source: <https://bun.sh/blog/bun-v1.2.14>

### Automatic workspace folders in Chrome DevTools
Version boundary: Added in Bun 1.2.15

Bun's frontend dev server supports Chrome DevTools automatic workspace folders, so you can edit local source files from DevTools.

Source: <https://bun.sh/blog/bun-v1.2.15>

### Production builds for server-side HTML imports
Version boundary: Added in Bun 1.2.17

When a server uses an imported HTML file as a route, `bun build --target=bun` bundles its referenced scripts and stylesheets ahead of time and configures the server to serve them. Use `--compile` to package the server and frontend into a single executable.

```sh
bun build ./src/server.ts --target=bun --outdir ./dist
bun build ./src/server.ts --compile --outfile=my-app
```

Source: <https://bun.sh/blog/bun-v1.2.17>

### Browser module URLs during hot reload
Version boundary: Changed in Bun 1.2.20

With the frontend dev server's hot module replacement enabled, `import.meta.url` in the browser uses `window.location.origin` as its origin.

Source: <https://bun.sh/blog/bun-v1.2.20>

### CSS view-transition class selectors
Version boundary: Changed in Bun 1.3.2

The CSS bundler accepts class arguments in view-transition pseudo-elements such as `::view-transition-old(.slide-out)`, `::view-transition-new(.fade-in)`, `::view-transition-group(.card)`, and `::view-transition-image-pair(.hero)`.

Source: <https://bun.sh/blog/bun-v1.3.2>

### Root-relative assets in compiled HTML routes
Version boundary: Changed in Bun 1.3.11

HTML routes built with `bun build --compile` use root-relative asset URLs such as `/chunk-abc.js`, so a nested route like `/foo/` loads its assets from the server root.

Source: <https://bun.sh/blog/bun-v1.3.11>

### Headless browsers with `Bun.WebView`
Version boundary: Added in Bun 1.3.12

`Bun.WebView` defaults to the system WebKit on macOS and can drive Chrome or Chromium across platforms. The Chrome backend can detect an installed browser or take `backend: { type: "chrome", path, argv }`. Selector actions wait for the element to be attached, visible, stable, and unobscured. Set `dataStore` for a persistent profile or `console` to capture page logs. On Chrome, CDP events arrive as `MessageEvent`s with their parameters in `event.data`.

```js
await using view = new Bun.WebView({ backend: "chrome", width: 800, height: 600 });
await view.navigate("https://bun.sh");
console.log(await view.evaluate("document.title"));
await Bun.write("page.jpg", await view.screenshot({ format: "jpeg", quality: 90 }));
```

Source: <https://bun.sh/blog/bun-v1.3.12>

### JavaScript asset imports in standalone HTML
Version boundary: Changed in Bun 1.3.13

With `bun build --compile --target browser --outdir ./dist ./src/index.html`, a JavaScript file-loader import such as `import logo from "./logo.svg"` now resolves to a `data:` URL inside the HTML output.

Source: <https://bun.sh/blog/bun-v1.3.13>

### Production sourcemaps for HTML routes
Version boundary: Changed in Bun 1.4.0

`Bun.serve()` stops serving sourcemaps for HTML routes by default in production. Development mode still serves them, and `bunfig.toml` can set the behavior explicitly.

```toml
[serve.static]
sourcemap = "linked"
```

Source: <https://bun.sh/blog/bun-v1.4>

### Built-in React Compiler
Version boundary: Added in Bun 1.4.0

Opt into React's compiler for components and hooks with `bun build --react-compiler` or `reactCompiler: true` in `Bun.build()`. Bun runs the compiler directly, so the build needs no Babel or SWC plugin.

```js
await Bun.build({
  entrypoints: ["./src/index.tsx"],
  outdir: "./dist",
  reactCompiler: true,
});
```

Source: <https://bun.sh/blog/bun-v1.4>

## Standalone executables and bytecode

### Bytecode cache files
Version boundary: Added in Bun 1.2

Run `bun build --bytecode --outdir=dist app.ts` to emit `app.jsc` alongside `app.js`. The flag also works with `--compile`.

Source: <https://bun.sh/blog/bun-v1.2#bytecode-caching>

### Code signing for macOS executables
Version boundary: Added in Bun 1.2.4

Single-file executables that `bun build --compile` produces for macOS can be code signed.

Source: <https://bun.sh/blog/bun-v1.2.4#codesign-single-file-executables-on-macos>

### Compile-time constants for static files
Version boundary: Added in Bun 1.2.4

Set `define` under `[serve.static]` in `bunfig.toml` to inline constants into static files. Replacement values support arbitrary JSON, so a script referenced by an HTML entry point can read `CONFIG.version` as `"1.0"` with this configuration.

```toml
[serve.static]
define = { CONFIG = "{ \"version\": \"1.0\", \"beta\": false }" }
```

Source: <https://bun.sh/blog/bun-v1.2.4#define-support-in-bunfig-toml-for-static-files>

### Imports from `bun` in bytecode builds
Version boundary: Changed in Bun 1.2.10

Bytecode builds support imports from `bun`, including named imports, namespace imports, and `require("bun")`.

Source: <https://bun.sh/blog/bun-v1.2.10#fixed-bytecode-compilation-with-bun-module-imports>

### Run a single-file executable as the Bun CLI
Version boundary: Added in Bun 1.2.16

Set `BUN_BE_BUN` to launch a single-file executable as the Bun CLI, bypassing its embedded entry point.

Source: <https://bun.sh/blog/bun-v1.2.16>

### Default executable path for an index entry point
Version boundary: Changed in Bun 1.2.17

When the default output path for an `index` entry point would be an existing directory, `bun build --compile` uses the entry point's path without its extension. For example, `bun build ./src/index.ts --compile` writes `./src/index`.

Source: <https://bun.sh/blog/bun-v1.2.17>

### Authenticode signing for standalone Windows executables
Version boundary: Added in Bun 1.2.19

On Windows, executables built with `bun build --compile` can be signed after the build with an Authenticode tool such as `signtool.exe`.

Source: <https://bun.sh/blog/bun-v1.2.19>

### Executables from Bun.build()
Version boundary: Added in Bun 1.2.21

Set `compile` to `true` for the current platform, a target string to cross-compile, or an object with options such as `target` and `outfile`. Bundler plugins work when compiling executables.

```js
await Bun.build({
  entrypoints: ["./cli.ts"],
  compile: { target: "bun-linux-x64-musl", outfile: "./my-app" },
});
```

Source: <https://bun.sh/blog/bun-v1.2.21>

### Embedded runtime flags for executables
Version boundary: Added in Bun 1.2.21

Pass a quoted string of runtime flags to `--compile-exec-argv`. The executable applies them at launch and exposes them in `process.execArgv`.

```sh
bun build ./index.ts --compile --outfile=my-app --compile-exec-argv="--smol --user-agent=MyApp/1.0"
```

Source: <https://bun.sh/blog/bun-v1.2.21>

### Metadata for standalone Windows executables
Version boundary: Added in Bun 1.2.21

Pass `--windows-title`, `--windows-publisher`, `--windows-version`, `--windows-description`, or `--windows-copyright` to `bun build --compile` to set metadata visible in Windows Explorer. In `Bun.build()`, set the corresponding properties under `compile.windows`, as in `Bun.build({ entrypoints: ["./app.js"], compile: { windows: { title: "My App", version: "1.2.3.4" } } })`.

Source: <https://bun.sh/blog/bun-v1.2.21>

### Compile an HTML entry point into an executable
Version boundary: Added in Bun 1.3

Pass an HTML file directly to `bun build --compile` to produce a standalone executable that serves the bundled app.

```sh
bun build --compile ./index.html --outfile myapp
```

Source: <https://bun.sh/blog/bun-v1.3>

### Source maps for executables built through Bun.build()
Version boundary: Changed in Bun 1.3.1

With `compile: true`, `Bun.build()` emits external source maps even if `sourcemap: "inline"` is requested. This lets stack traces show the original file names and line numbers.

Source: <https://bun.sh/blog/bun-v1.3.1>

### Configuration loading in standalone executables
Version boundary: Added in Bun 1.3.3

Standalone executables normally look for `.env` and `bunfig.toml` in their working directory at runtime. Disable each lookup independently at build time with its CLI flag or `Bun.build()` compile option.

```sh
bun build --compile --no-compile-autoload-dotenv --no-compile-autoload-bunfig app.ts
```

```js
await Bun.build({
  entrypoints: ["./app.ts"],
  compile: { autoloadDotenv: false, autoloadBunfig: false },
});
```

Source: <https://bun.sh/blog/bun-v1.3.3>

### Runtime loading of tsconfig.json and package.json in standalone executables
Version boundary: Changed in Bun 1.3.4

Executables built with `bun build --compile` skip loading `tsconfig.json` and `package.json` from disk at runtime by default. Opt in separately with the corresponding flag below or with `autoloadTsconfig: true` and `autoloadPackageJson: true` in the `compile` options for `Bun.build()`.

```sh
bun build --compile --compile-autoload-tsconfig --compile-autoload-package-json ./app.ts
```

Source: <https://bun.sh/blog/bun-v1.3.4>

### Local Bun binary for cross-compilation
Version boundary: Added in Bun 1.3.6

Pass `--compile-executable-path` to use a local Bun executable for the target platform and skip the usual npm download during cross-compilation.

```sh
bun build --compile --target=bun-linux-x64 --compile-executable-path=/path/to/bun-linux-x64 app.ts
```

Source: <https://bun.sh/blog/bun-v1.3.6>

### Arguments to standalone executables
Version boundary: Changed in Bun 1.3.7

An executable built with `--compile-exec-argv` passes `--version`, `-v`, `--help`, and `-h` through to application code. Standalone executables also parse `BUN_OPTIONS` as Bun runtime options.

Source: <https://bun.sh/blog/bun-v1.3.7>

### Compile target type rename
Version boundary: Changed in Bun 1.3.7

Update TypeScript references from `Bun.Build.Target` to `Bun.Build.CompileTarget` for executable compilation targets.

Source: <https://bun.sh/blog/bun-v1.3.7>

### ESM bytecode in standalone executables
Version boundary: Added in Bun 1.3.9

`bun build --compile` accepts `--bytecode` with `--format=esm`. When `--bytecode` is set and `--format` is omitted, the format defaults to CommonJS.

```sh
bun build index.js --compile --bytecode --format=esm
```

Source: <https://bun.sh/blog/bun-v1.3.9>

### Linux x64 compile targets in TypeScript
Version boundary: Changed in Bun 1.3.9

`Bun.Build.CompileTarget` now includes `bun-linux-x64-baseline` and `bun-linux-x64-modern` for cross-compiling with `Bun.build()`.

Source: <https://bun.sh/blog/bun-v1.3.9>

### Self-contained HTML builds
Version boundary: Added in Bun 1.3.10

`bun build --compile --target=browser ./index.html` inlines bundled JavaScript and CSS and turns asset references into `data:` URLs, so the resulting HTML can open directly via `file://`. Every entry point must be an `.html` file, and splitting must be disabled.

```js
await Bun.build({ entrypoints: ["./index.html"], target: "browser", compile: true });
```

Source: <https://bun.sh/blog/bun-v1.3.10>

### Standalone executable deployment on Linux
Version boundary: Changed in Bun 1.3.12

Standalone executables from `bun build --compile` run on Linux with execute-only permissions such as `chmod 111`. Builds produced on NixOS or Guix use the standard ELF interpreter path, so they can run across generations and on other compatible Linux systems.

Source: <https://bun.sh/blog/bun-v1.3.12>

### Assets in standalone executables
Version boundary: Added in Bun 1.4.0

Use `bun build ./build/index.js --compile --asset ./build/client --outfile server` to embed a directory under its original name, or repeat `--asset` to include multiple files or directories. Resolve paths relative to `import.meta.dir` in the embedded `/$bunfs/` tree, which supports `existsSync()`, `statSync()`, `lstatSync()`, `accessSync()`, and directory listing with `readdirSync()` or `fs.promises.readdir()`, including `withFileTypes` and `recursive`.

Source: <https://bun.sh/blog/bun-v1.4>

### Standalone executables on WSL1
Version boundary: Changed in Bun 1.4

Linux standalone executables produced by `bun build --compile` run on WSL1.

Source: <https://bun.sh/blog/bun-v1.4>

### Native libraries in standalone executables
Version boundary: Changed in Bun 1.4

`dlopen()` from `bun:ffi` can load a native library embedded with `bun build --compile`.

Source: <https://bun.sh/blog/bun-v1.4>

### Limit ahead-of-time bytecode for nested functions
Version boundary: Added in Bun 1.4.1

Use `--bytecode-depth` to limit how many levels of nested functions are compiled to bytecode ahead of time. Deeper functions compile on their first call.

```sh
bun build --compile --bytecode --bytecode-depth=1 ./app.ts --outfile app
```

Source: <https://bun.sh/blog/bun-v1.4.1#smaller-bytecode>

### Cross-compile standalone executables with bytecode
Version boundary: Added in Bun 1.4.1

`--compile --bytecode` supports cross-compilation, including Windows x64 targets from macOS or Linux.

```sh
bun build --compile --bytecode --target=bun-windows-x64 ./app.ts
```

Source: <https://bun.sh/blog/bun-v1.4.1#cross-compile-with-bytecode>

### Standalone executable output directory
Version boundary: Changed in Bun 1.4.1

With neither `outfile` nor `outdir`, `Bun.build({ compile: true })` again writes the executable to the working directory.

Source: <https://bun.sh/blog/bun-v1.4.1#bun-build-compile>

### Compile cache environment in standalone executables
Version boundary: Changed in Bun 1.4.1

Executables produced by `bun build --compile` ignore the `NODE_COMPILE_CACHE` environment variable.

Source: <https://bun.sh/blog/bun-v1.4.1#other-improvements>

### Entry points in compiled builds with splitting
Version boundary: Changed in Bun 1.4.1

With `bun build --compile --splitting`, a chunk can dynamically import the entry point. The entry point's external source map is written to `<outfile>.map`.

Source: <https://bun.com/blog/bun-v1.4.1#bun-build-compile>

### Embedded file limit for Linux executables
Version boundary: Changed in Bun 1.4.1

`bun build --compile` now fails at build time when targeting Linux with more than 4 GiB of embedded files.

Source: <https://bun.com/blog/bun-v1.4.1#bun-build-compile>

### Profile-guided bytecode layout
Version boundary: Added in Bun 1.4.3

Use `bun build ./app.ts --compile --bytecode --bytecode-order=a.order,b.order` to lay out the executable's bytecode using profiles from real runs, with the most common profile first, or set `compile: { bytecodeOrder: "./myapp.order" }` in `Bun.build()`. Profiles match functions by their syntax hashes and can come from older builds, and `bytecodeOrderStats()` from `bun:jsc` reports how many loaded functions the profile covered.

Source: <https://bun.com/blog/bun-v1.4.3>

### JIT policy for compiled executables
Version boundary: Added in Bun 1.4.3

Set `--compile-jit-policy <n>` or `compile: { jitPolicy: n }` in `Bun.build()` to scale the JIT tier-up thresholds and keep run-once startup code in the interpreter longer. Call `Bun.unsafe.setJITPolicy(1)` once the app is interactive.

Source: <https://bun.com/blog/bun-v1.4.3>

### Ahead-of-time compilation
Version boundary: Added in Bun 1.5

Bun can compile TypeScript and JavaScript to machine code ahead of time.

Source: <https://bun.sh/blog>

## Bundler plugins, loaders, and macros

### Native bundler hook before parsing
Version boundary: Added in Bun 1.2

The `onBeforeParse` hook runs immediately before parsing and must be implemented in a Node-API addon. Register it in `setup(build)` with `build.onBeforeParse(filter, { napiModule: addon, symbol: "replace_foo_with_bar" })`, where `symbol` names the native callback.

Source: <https://bun.sh/blog/bun-v1.2#onbeforeparse>

### Svelte bundler plugin
Version boundary: Added in Bun 1.2.5

`bun-plugin-svelte` supports TypeScript in Svelte components and HMR in the frontend dev server. Set `development: true` for dev features and `false` for production.

```js
import { SveltePlugin } from "bun-plugin-svelte";

await Bun.build({
  entrypoints: ["src/index.ts"],
  outdir: "dist",
  target: "browser",
  plugins: [SveltePlugin({ development: true })],
});
```

Source: <https://bun.sh/blog/bun-v1.2.5#svelte-support-in-the-bundler-and-dev-server>

### CSS Modules
Version boundary: Added in Bun 1.2.5

The bundler treats `.module.css` files as CSS Modules and generates unique names for local classes and IDs. With `import styles from "./button.module.css"`, use `styles.button` for the generated class. Use `composes` to combine classes from the same file, another CSS Module, or the global scope.

Source: <https://bun.sh/blog/bun-v1.2.5#support-for-css-modules>

### Svelte package export condition
Version boundary: Changed in Bun 1.2.6

`bun-plugin-svelte` honors the `"svelte"` condition in a package's exports when resolving imports.

Source: <https://bun.sh/blog/bun-v1.2.6#fixed-svelte-export-conditions-in-bun-plugin-svelte>

### Svelte TypeScript module imports
Version boundary: Changed in Bun 1.2.6

`bun-plugin-svelte` transpiles `.svelte.ts` modules before compiling them, so components can import their exports with statements such as `import { helper } from "./helper.svelte.ts"`.

Source: <https://bun.sh/blog/bun-v1.2.6#fixed-svelte-module-imports-in-bun-plugin-svelte>

### Build completion hooks
Version boundary: Added in Bun 1.2.22

Register `build.onEnd()` in a bundler plugin's `setup` method to receive the `BuildOutput` after a successful or failed build.

```js
await Bun.build({
  entrypoints: ["./index.ts"],
  plugins: [{
    name: "report-build",
    setup(build) {
      build.onEnd(result => console.log(result.success));
    },
  }],
});
```

Source: <https://bun.sh/blog/bun-v1.2.22>

### Bundler plugin hooks for entry points
Version boundary: Changed in Bun 1.2.22

`Bun.build()` runs plugin `onResolve` and `onLoad` hooks for entry points. Use `onResolve` to intercept an entry point and resolve it as a virtual module.

Source: <https://bun.sh/blog/bun-v1.2.22>

### Loader type declarations
Version boundary: Changed in Bun 1.3.3

Bun's TypeScript `Loader` type now includes `"css"`, `"jsonc"`, `"yaml"`, and `"html"`.

Source: <https://bun.sh/blog/bun-v1.3.3>

### Bundler settings and JSON values in macros
Version boundary: Changed in Bun 1.4.1

Macros run by `bun build` or `Bun.build()` now honor define, loader, and tsconfig settings. A macro that returns `Response.json({ ok: true })` is inlined as the JSON object.

Source: <https://bun.com/blog/bun-v1.4.1#bun-build>

## TypeScript, JSX, and project tooling

### TypeScript declarations alongside Node.js and DOM types
Version boundary: Changed in Bun 1.2.7

Bun revised its TypeScript declarations for compatibility with Node.js and DOM declarations. In setups where the `Buffer` argument previously failed the `Uint8Array` type check, `Buffer.from("foo").equals(Buffer.from("bar"))` now type-checks.

Source: <https://bun.sh/blog/bun-v1.2.7>

### Environment variable types in `process.env`
Version boundary: Changed in Bun 1.2.8

Types declared in `Bun.Env` now apply to `process.env` as well as `Bun.env`.

Source: <https://bun.sh/blog/bun-v1.2.8>

### Web API declarations without DOM types
Version boundary: Changed in Bun 1.2.8

Bun's TypeScript declarations support `AbortSignal.abort()`, `AbortSignal.timeout()`, `AbortSignal.any()`, and `BroadcastChannel` without DOM types. `URLSearchParams` declarations work with `@types/node` whether the DOM library is enabled or disabled.

Source: <https://bun.sh/blog/bun-v1.2.8>

### TypeScript module default for new projects
Version boundary: Changed in Bun 1.2.14

The default `compilerOptions.module` in new projects changed from `"ESNext"` to `"Preserve"`, which preserves the module syntax you write. The same setting is recommended for existing projects.

Source: <https://bun.sh/blog/bun-v1.2.14>

### Node-compatible types for web globals without the DOM library
Version boundary: Changed in Bun 1.2.19

When the TypeScript DOM library is absent, `@types/bun` fills in globals such as `EventSource` and `Performance` using the corresponding Node-compatible types. When the library is present, the declarations merge with the DOM types.

Source: <https://bun.sh/blog/bun-v1.2.19>

### Environment variable type declarations
Version boundary: Changed in Bun 1.2.19

Augmenting the type of `import.meta.env` no longer adds those fields to the type of `process.env`.

Source: <https://bun.sh/blog/bun-v1.2.19>

### TypeScript 5.9 type compatibility
Version boundary: Changed in Bun 1.2.20

`@types/bun` supports TypeScript 5.9. The `ArrayBuffer` declaration conflict no longer requires `skipLibCheck: true`.

Source: <https://bun.sh/blog/bun-v1.2.20>

### JSX options in Bun.build()
Version boundary: Added in Bun 1.2.23

Set JSX transform options in the `jsx` object passed to `Bun.build()`, including `runtime` (`"automatic"` or `"classic"`), `importSource`, and `development`. The object also accepts `factory`, `fragment`, and `sideEffects`.

```js
await Bun.build({
  entrypoints: ["./index.jsx"],
  outdir: "./dist",
  jsx: { runtime: "automatic", importSource: "preact", development: true },
});
```

Source: <https://bun.sh/blog/bun-v1.2.23>

### DOM type precedence
Version boundary: Changed in Bun 1.3

When the TypeScript DOM library is enabled, `@types/bun` always prefers the DOM types. Bun-specific options, such as the extra options accepted by its `WebSocket` constructor, can then produce type errors.

Source: <https://bun.sh/blog/bun-v1.3>

### React types dependency
Version boundary: Removed in Bun 1.3.3

`@types/bun` drops its dependency on `@types/react`.

Source: <https://bun.sh/blog/bun-v1.3.3>

### Compatibility with Node.js 25 types
Version boundary: Changed in Bun 1.3.5

`@types/bun` works with `@types/node@25`, including the changed `process.noDeprecation` type in `@types/node@25.0.2`.

Source: <https://bun.sh/blog/bun-v1.3.5>

### Standard ECMAScript decorators
Version boundary: Added in Bun 1.3.10

Bun transpiles TC39 stage 3 decorators when `experimentalDecorators` is disabled or omitted in `tsconfig.json`, including private auto-accessors, field decorators with `addInitializer()`, and `Symbol.metadata`. Set `experimentalDecorators: true` to use legacy TypeScript decorators.

```ts
function double<This>(
  _target: ClassAccessorDecoratorTarget<This, number>,
  _context: ClassAccessorDecoratorContext<This, number>,
) {
  return { init: (value: number) => value * 2 };
}

class Counter {
  @double accessor #count = 1;
  get count() {
    return this.#count;
  }
}

console.log(new Counter().count); // 2
```

Source: <https://bun.sh/blog/bun-v1.3.10>

### Legacy decorators with metadata
Version boundary: Changed in Bun 1.3.11

In `tsconfig.json`, `emitDecoratorMetadata: true` selects legacy decorator semantics even without `experimentalDecorators: true`. `Bun.Transpiler` now honors the legacy decorators and metadata settings from the supplied TypeScript configuration.

Source: <https://bun.sh/blog/bun-v1.3.11>

### JSX runtime selection
Version boundary: Changed in Bun 1.4.0

In `tsconfig.json`, `"jsx": "react-jsx"` makes `bun run` and `bun build` use `jsx` and `jsxs` from `<pkg>/jsx-runtime` by default. Choose `"react-jsxdev"` for the development runtime, and account for an explicit `NODE_ENV` taking precedence.

Source: <https://bun.sh/blog/bun-v1.4>

### TypeScript assignment semantics for class fields
Version boundary: Changed in Bun 1.4.0

Set `"useDefineForClassFields": false` to put instance field initializers into the constructor after parameter-property assignments and omit plain declaration-only fields. Private and decorated fields retain their declarations, and static fields and classes with a computed non-literal field key keep their existing behavior.

Source: <https://bun.sh/blog/bun-v1.4>

### TypeScript types from import attributes
Version boundary: Added in Bun 1.4.1

With TypeScript 7.1 or later, `bun-types` uses the import's `with { type }` attribute for `text`, `file`, `md`, `markdown`, `toml`, `yaml`, `jsonc`, `json5`, `xml`, `sqlite`, and `html`. For example, `import html from "./index.html" with { type: "text" }` gives a `string`, while older TypeScript versions use the file extension.

Source: <https://bun.sh/blog/bun-v1.4.1#import-attributes-are-typed-on-typescript-7-1>

### Built-in TypeScript checking
Version boundary: Added in Bun 1.4.3

Run `bun check` to read the project's `tsconfig.json` and report TypeScript errors like `tsc`, without installing the `typescript` package. Run `bun test --check` to report TypeScript errors during a test run.

Source: <https://bun.com/blog/bun-v1.4.3>

### Solid JSX runtime selection
Version boundary: Changed in Bun 1.4.3

With `jsxImportSource: "solid-js"` in `tsconfig.json`, the bundler emits calls for the automatic JSX runtime. `jsx = "solid"` and `--jsx-runtime=solid` now produce errors.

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

### Run the built-in formatter or type checker past a package script
Version boundary: Added in Bun 1.4.4

Use `bun check --no-script -b` to run the type checker in build mode when `package.json` defines a `check` script. `bun fmt --no-script` likewise selects the built-in formatter.

Source: <https://bun.com/blog/bun-v1.4.4>

### Built-in linter
Version boundary: Added in Bun 1.5

Bun includes a linter for checking source code.

Source: <https://bun.sh/blog>
