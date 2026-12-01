# Resolution and Module Interoperability

## Environment built-ins and SSR package resolution

### Built-in modules per environment

Source: `6.1.0`.

Set `resolve.builtins` for an environment to identify modules its runtime provides. With `ssr.target: 'webworker'` and SSR externalization enabled, Vite recognizes Node-like built-in specifiers.

```ts
export default {
  environments: {
    edge: { resolve: { builtins: ['cloudflare:workers'] } },
  },
}
```

### SSR external package conditions

Source: `7.1.0`.

SSR resolves externalized packages using the environment's `resolve.externalConditions`, whose defaults now include `module-sync`. Import `defaultExternalConditions` from `vite` to keep those defaults when adding your own conditions.

```ts
import { defaultExternalConditions } from 'vite'

export default {
  ssr: {
    resolve: {
      externalConditions: [...defaultExternalConditions, 'custom'],
    },
  },
}
```

### Merging externalization settings

Source: `7.2.0`.

Starting in 7.2.5, Vite preserves `external: true` when merging configurations.

### Uninitialized SSR exports

Source: `6.3.0`.

Starting in 6.3.5, reading an uninitialized export during SSR yields `undefined`. This can happen when modules in a circular dependency access each other's exports during initialization.

## Import resolution, aliases, and symlinks

### TypeScript path aliases

Source: `8`.

Set `resolve.tsconfigPaths` to `true` to resolve aliases from `tsconfig.json` `paths`. This is off by default.

```ts
export default {
  resolve: { tsconfigPaths: true },
}
```

### TypeScript resolution from JavaScript

Source: `6.1.0`.

A JavaScript module can import a TypeScript file using the JavaScript extension in its relative specifier, such as `import './helper.js'` for `helper.ts`.

### Default `.mts` resolution

Source: `6.3.0`.

Extensionless imports can resolve `.mts` files through the default `resolve.extensions` list.

### File URL resolution

Source: `6.1.0`.

Resolution preserves the query string and fragment in `file:` URLs, including asset import queries such as `?raw`.

### Symlinked project roots

Source: `github-changelog-part-001`.

Starting in 8.2.2, `resolve.preserveSymlinks: true` also preserves symlinks when Vite resolves the project root.

### Dynamic package subpath imports

Source: `github-changelog-part-001`.

In 8.3.0-beta.0, dynamic `import()` can resolve `#` specifiers through the package's `package.json` `imports` map.

## Configuration loading and TypeScript configuration

### Disabling `.env` file loading

Source: `6.3.0`.

Set `envDir` to `false` to skip loading `.env` files.

```ts
export default {
  envDir: false,
}
```

### Top-level TypeScript configuration

Source: `github-changelog-part-001`.

Vite 8.3.0-beta.0 adds a top-level `tsconfig` option for selecting the project's TypeScript configuration.

### Package imports in bundled config

Source: `github-changelog-part-002`.

Starting in 6.0.3, the bundle config loader bundles local files reached via the package's `imports` map, such as a config helper imported as `#config-helper`.

### Module resolution in bundled ESM config

Source: `github-changelog-part-001`.

Starting in 7.2.0-beta.0, ESM Vite configs can call `import.meta.resolve()` even with the bundle config loader.

### Native config dependency tracking

Source: `github-changelog-part-001`.

Starting in 8.1.0-beta.0, `vite --configLoader native` tracks files imported by the Vite config so their changes can trigger a restart.

### JSON imports in Vite configuration

Source: `github-changelog-part-001`.

In 8.3.0-beta.0, the config loader warns about named imports from JSON. Import the whole JSON object as the default import and read the properties from it.

### Shebangs in config files

Source: `7.2.0`.

Starting in 7.2.5, Vite can load config files that begin with a shebang.

## Module metadata in config and SSR

### Entry-point checks in bundled config and SSR

Source: `7.1.0`.

Vite supports `import.meta.main` in config files loaded by the bundle config loader and in SSR modules executed by the Node.js module runner.

### Module resolution from SSR code

Source: `7.1.0`.

SSR modules executed by the module runner can call `import.meta.resolve(specifier)` to resolve a specifier relative to the current module.

## WebAssembly imports and initialization

### WebAssembly initialization in SSR

Source: `8`.

Server-rendered modules can import and initialize WebAssembly with the `.wasm?init` suffix.

```js
import init from './example.wasm?init'

export const instance = await init()
```

### Direct WebAssembly ESM imports

Source: `8.1`.

Import named exports directly from a `.wasm` file and call them from JavaScript.

```js
import { add } from './add.wasm'

console.log(add(1, 2))
```

### WebAssembly globals and string built-ins

Source: `github-changelog-part-001`.

In 8.2.0-beta.0, direct `.wasm` imports unwrap `WebAssembly.Global` exports to their values and enable the `js-string` built-ins.

### WebAssembly source-phase imports

Source: `2026-11-vite-release-notes`.

Use `import source` with a `.wasm` file to obtain a `WebAssembly.Module` that you can instantiate yourself.

```js
import source wasmModule from './example.wasm'

export const instance = await WebAssembly.instantiate(wasmModule)
```
