# Build, Publish, and Deploy

Use the batch attributions beside each topic for version-specific behavior.

## Compile standalone applications

### Bundled standalone executables

(2.8.2) Use the unstable `deno compile --bundle` flag to bundle a program before embedding it in the executable. `deno compile --bundle --minify main.ts` also minifies the bundle.
Workers get separate bundles, and embedding is limited to npm packages reached by the bundle, with support for CommonJS and native add-ons.

### Compile size reporting

(2.2-guide) `deno compile` reports included files and their sizes, including contents from `node_modules`.

(2.2.0) The `deno compile` size report also lists remote modules and reports the size of the embedded metadata.

### Compiled executable detection

(2.3-guide) Read the boolean `Deno.build.standalone` to check whether the program is running as an executable built with `deno compile`.

### Compiled filesystem and runtime imports

(2.8.2) Inside a compiled executable, `process.chdir()` can enter an embedded directory. The virtual filesystem also includes workspace `package.json` files.

(2.8.2) A compiled executable can transpile TypeScript modules imported at runtime and load CommonJS files from the host filesystem.

### Compiled global npm installations

(2.7-guide) `deno install --global --compile -A npm:prettier` installs the package’s command as a standalone executable that can run on a machine without Deno.

(2.7.0) `deno install -g --compile` accepts `--allow-scripts` to let specified npm packages run their lifecycle scripts during installation.

```sh
deno install -g --compile --allow-scripts=npm:esbuild npm:esbuild
```

### Compiling for Windows on Arm

(2.9.3) `deno compile` accepts `aarch64-pc-windows-msvc` as a target for standalone Windows Arm64 executables. [Release change](https://github.com/denoland/deno/pull/36004)

```sh
deno compile --target aarch64-pc-windows-msvc main.ts
```

### Embedded assets and file selection

(2.1-guide) Embed local files and directories with `deno compile --include ./names.csv --include ./data/ main.ts`. Use normal filesystem APIs such as `Deno.readTextFile()` with paths relative to `import.meta.dirname` to read the embedded assets.

(2.3-guide) Use `deno compile --include folder --exclude folder/sub_folder main.ts` to embed a directory while leaving out a subtree.

(2.8-guide) Declare assets and exclusions in `deno.json` with `{"compile": {"include": ["./assets"], "exclude": ["./assets/tests"]}}` so each `deno compile` invocation uses the same file selection.

(2.9-guide) Run `deno compile --include-as-is dist/ --allow-read server.ts` to embed assets verbatim alongside any modules processed by `--include`. Read embedded assets through the filesystem APIs, for example `Deno.readTextFileSync(import.meta.dirname + "/dist/index.html")`.

### Framework-aware compilation

(2.8-guide) `deno compile .` detects the framework, runs `deno task build`, and generates a standalone entry point for supported projects. Detection covers Next.js, Astro, Fresh, Remix, SvelteKit, Nuxt, SolidStart, TanStack Start, and Vite SSR.

### Native dependencies in compiled executables

(2.3-guide) `deno compile` can embed FFI libraries and Node native add-ons. For an entry point that uses an add-on such as bcrypt, compile it with `deno compile --allow-ffi --allow-env main.ts`.

### Persistent storage in executables

(2.9-guide) Default `Deno.openKv()`, `localStorage`, and `caches` persist in the platform's app-data directory under an identity derived from the compile output filename. Set it explicitly with `deno compile --unstable-kv --app-name notes --output notes main.ts` to share storage between builds or keep it when renaming the executable.

### Preloads in compiled executables

(2.6.0) `deno compile` accepts `--preload`. With `deno compile --preload ./setup.ts ./main.ts`, the executable evaluates `setup.ts` before `main.ts` at startup.

### Relaunching compiled Node CLIs

(2.8-guide) In a standalone binary `process.argv[1]` is `Deno.execPath()`. When the binary relaunches itself, Deno strips the duplicate executable path from `argv`, and `node:child_process` calls to `spawn` and `fork` inside the binary skip Node-to-Deno CLI argument translation.

### Self-extracting executables

(2.7-guide) `deno compile --self-extracting -o my-app main.ts` makes the executable unpack embedded files on its first run so native addons and other code can use them as real files. It extracts next to the executable if writable or uses the platform’s data directory (`~/.local/share/`, `~/Library/Application Support/`, or `%LOCALAPPDATA%`).

### Sloppy imports in compiled executables

(2.2.0) Run `deno compile --unstable-sloppy-imports main.ts` to compile an entry point that uses extensionless imports such as `import "./util"` for `util.ts`.

### Watched compilation

(2.8.3) Run `deno compile --watch --output app main.ts` to rebuild the executable when source files change.

### Windows executable signing and icons

(2.0-guide) Windows executables built with `deno compile` support code signing and custom icons.

## Bundle and emit JavaScript and declarations

### Browser module replacements in bundles

(2.8.1) `deno bundle --platform browser` honors object-valued `browser` fields in `package.json`. This map substitutes a browser implementation for the package's server module.

```json
{
  "browser": {
    "./server.js": "./browser.js"
  }
}
```

### Bundled type declarations

(2.9-guide) `deno bundle mod.ts --outdir dist --declaration` writes `dist/mod.js` and `dist/mod.d.ts`. Each entry point gets one declaration file with re-exports inlined.

### Bundled WebAssembly

(2.8.3) `deno bundle` instantiates regular `.wasm` imports, so bundled code can call the module's exports directly.

### Bundler targets and workers

(2.6-guide) `Deno.bundle()` can run inside Web Workers and returns output bytes typed as `Uint8Array<ArrayBuffer>`. `cloudflare:` and `bun:` imports stay external by default, browser bundles avoid injecting `createRequire`, and `--watch` reloads HTML entry points.

### Bundling npm library entry points

(2.5.0) An npm package can be the entry point even if its manifest has no `bin` entry. For example, run `deno bundle --output chalk.js npm:chalk@5` to bundle the library.

### Bundling on Android

(2.6.0) `deno bundle` now runs on Android.

### Bundling with a bare source map flag

(2026-09-denoland-deno-release-notes) Run `deno bundle --sourcemap --output bundle.js main.ts` to request source maps without specifying a mode. [Release change](https://github.com/denoland/deno/pull/36723)

### CSS stylesheet imports in bundles

(2.9.1-update-2) `deno bundle` emits a constructable `CSSStyleSheet` for a CSS raw import. Bundled code can use the imported sheet in `adoptedStyleSheets`. [Release change](https://github.com/denoland/deno/pull/35598)

### Declaration diagnostics for bundled assets

(2026-09-denoland-deno-release-notes) Deno suppresses diagnostics from bundled assets during declaration emission. [Release change](https://github.com/denoland/deno/pull/36716)

### esbuild downloads in workspaces

(2.9.6) The bundler downloads esbuild independently of the workspace's npm registry configuration. [Release change](https://github.com/denoland/deno/pull/36467)

### HTML bundle entry points

(2.5-guide) Use `deno bundle --outdir dist index.html` to bundle the referenced scripts, rewrite their paths in the output HTML, and link bundled CSS imported by the scripts. The generated assets have content-hashed filenames, and `Deno.bundle()` also accepts HTML in `entrypoints`.

### JavaScript bundling

(2.4-guide) The experimental `deno bundle` command returns as a single-file JavaScript bundler for JavaScript and TypeScript, including npm and JSR dependencies. The platform defaults to `deno`.

```sh
deno bundle --platform browser --minify --sourcemap=external --output bundle.js app.jsx
```

### Main-module checks in bundled JSR entry points

(2.6.0-update-2) The bundler preserves `import.meta.main` checks in JSR entry points, so code can distinguish direct execution from being imported. [Release notes](https://deno.com/blog/v2.6#bundler-improvements)

### Optional dependencies in bundles

(2.5.0) The bundler allows fallible dynamic `import()` and `require()` calls. An optional module can be unavailable at build time when the code handles the load failure.

### Package side effects in bundles

(2.8.1) `deno bundle` reads `sideEffects` from `package.json` when tree shaking. Set `"sideEffects": false` for a package whose modules can safely be omitted when their exports are unused.

### Preserve names in minified bundles

(2.7.0) Pass `--keep-names` to `deno bundle` to preserve function and class names used at runtime, such as by code that reads `.name`.

```sh
deno bundle --minify --keep-names --output bundle.js main.ts
```

### Programmatic bundling

(2.5-guide) Run the bundling script with `deno run --unstable-bundle bundle.ts` to use the experimental `Deno.bundle()` API.

```ts
await Deno.bundle({
  entrypoints: ["./index.tsx"],
  outputDir: "dist",
  platform: "browser",
  minify: true,
});
```

(2.9.5) `Deno.bundle()` honors the calling runtime's file permissions. Grant access to the files the bundler needs. [Release change](https://github.com/denoland/deno/pull/36107)

### Raw imports in watched bundles

(2.9.3) `deno bundle --watch` preserves raw imports across rebuilds. [Release change](https://github.com/denoland/deno/pull/36040)

### Standalone JavaScript emission

(2.8-guide) `deno transpile greeter.ts -o greeter.js` emits JavaScript from TypeScript, JSX, or TSX and preserves the module specifiers. Use `--outdir` for multiple files, `--source-map separate` or `--source-map inline` for maps, and `--declaration` for `.d.ts` output.

## Publish packages and create npm tarballs

### Disable publishing for a package

(2.6-guide) Set `"publish": false` in a package's `deno.json` to prevent it from being published to JSR, including during workspace publishing.

### npm tarballs and Deno shims

(2.8-guide) Run `deno pack --output my-package.tgz` to build an npm-publishable tarball from the modules reachable from the exports declared in `deno.json`. It emits JavaScript, declarations, and an ESM `package.json`, rewriting JSR imports to `@jsr` package names, npm specifiers to bare names, and relative `.ts` imports to `.js` while preserving `Deno.*` calls.

For a `deno.json` such as `{"name": "@scope/my-lib", "version": "1.0.0", "exports": "./mod.ts"}`, `deno pack --dry-run` previews the files. Use `--allow-slow-types` to bypass the fast-check step.

(2.8.1) `deno pack` no longer injects `@deno/shim-deno`. If an npm package relies on the shim to use `Deno.*` APIs under Node, include the shim explicitly.

(2.9.0) `deno pack` includes assets matched by `publish.include` in `deno.json`, for example `"publish": {"include": ["mod.ts", "assets/**"]}`. [Release change](https://github.com/denoland/deno/pull/35331)

(2.9.4) `deno pack` can include files whose paths exceed the tar name field length. [Release change](https://github.com/denoland/deno/pull/36105)

### Partial workspace publishing

(2.9.0) `deno publish` continues processing a workspace after one package fails. A failed publish command can therefore leave some packages published. [Release change](https://github.com/denoland/deno/pull/35133)

### Publish-time version override

(2.1-guide) `deno publish --set-version 0.2.0` overrides the `deno.json` version when publishing a single package.

### Publishing import.meta.resolve calls

(2.5.0) `deno publish` expands import map aliases in calls such as `import.meta.resolve("@std/path")`, so published code can resolve the dependency without the project's import map.

### Publishing private packages

(2.9.6) `deno publish` authenticates the package existence check, allowing it to check private packages with the publishing credentials. [Release change](https://github.com/denoland/deno/pull/36656)

### Publishing versions already on the registry

(2.9.0) `deno publish` skips already-published versions before type checking them. [Release change](https://github.com/denoland/deno/pull/35134)

### Publishing workspace packages

(2.0-guide) Run `deno publish` from the workspace root to publish its packages to JSR. The command determines the publish order from dependencies between the packages.

### Raw imports in published packages

(2.4.0) `deno publish` rejects packages that use text or bytes imports.

(2.8.3) `deno publish` accepts stable imports using `with { type: "text" }`.

### WebAssembly imports in published packages

(2.8.2) `deno publish` resolves and rewrites import specifiers inside `.wasm` modules, so those imports can rely on mappings during development.

## Deploy, Subhosting, and infrastructure

### Built-in observability dashboards on Deno Deploy

(release-and-news-index) Use the Deno Deploy dashboards to inspect logs, traces, and metrics for a deployed application. [Deno Deploy observability walkthrough](https://deno.com/blog/build-a-game-with-deno-6)

### Deploy commands and CLI selection

(2.4.0) `deno deploy` is now enabled by default. Run `deno deploy --help` to see its available commands.

(2.9.0-update-2) `deno deploy` selects the latest deploy CLI release from JSR. [Release change](https://github.com/denoland/deno/pull/35493)

(2026-09-denoland-deno-release-notes) Arguments passed through `deno deploy` and `deno sandbox` reach the delegated CLI once. [Release change](https://github.com/denoland/deno/pull/36722)

### Deploy file selection

(2.7.0) Use `deploy.include` and `deploy.exclude` in `deno.json` to control which files are uploaded for deployment.

```json
{
  "deploy": {
    "include": ["main.ts", "public/**"],
    "exclude": ["public/**/*.map"]
  }
}
```

(2.9.1-update-2) Deno preserves `deploy.include` entries from workspace member configurations when selecting files for deployment. [Release change](https://github.com/denoland/deno/pull/34788)

### Domain associations through the Subhosting API

(release-and-news-index) Manage custom domains and wildcard domains programmatically. Subdomains can point to different deployments. [Subhosting domain associations](https://deno.com/blog/subhosting-flexible-domain-association)

### KV backups through the Subhosting API

(release-and-news-index) Configure a Subhosting KV database through the API to back up to S3-compatible object storage you control. [Subhosting KV backups](https://deno.com/blog/subhosting-kv-backup)

### Terraform for Deploy and Subhosting

(release-and-news-index) Terraform can provision and manage Deno Deploy and Deno Subhosting projects. [Terraform walkthrough](https://deno.com/blog/terraform)
