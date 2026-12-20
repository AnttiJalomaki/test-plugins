# Modules, TypeScript, and WebAssembly

## CommonJS, ES modules, and package resolution

### Experimental `require(esm)` enabled by default
Version boundary: Changed in 23.0.0

The first `require()` of a native ES module in a process emits an experimental warning. Check `process.features.require_module` for support, or use `--no-experimental-require-module` to disable it. Top-level `await` in the imported module or any of its dependencies can cause `ERR_REQUIRE_ASYNC_MODULE`.

Source: <https://nodejs.org/en/blog/release/v23.0.0#requireesm-is-now-enabled-by-default>

### The `module-sync` exports condition
Version boundary: Added in 23.0.0

Use `module-sync` to expose one ES module to both `import` and `require()` when `require(esm)` is enabled. Its dependency graph must be synchronous for `require()` to succeed.

```json
{"exports":{"module-sync":"./index.mjs","default":"./index.cjs"}}
```

Source: <https://nodejs.org/en/blog/release/v23.0.0#requireesm-is-now-enabled-by-default>

### Stable JSON modules and import attributes
Version boundary: Changed in 23.1.0

JSON modules and import attributes are now stable. Existing imports retain their semantics.

Source: nodejs-23.1.0-changelog-v23.md

### Package metadata lookup with `module.findPackageJSON()`
Version boundary: Added in 23.2.0

`findPackageJSON()` locates a `package.json` for a module specifier and returns its path.

```js
import { findPackageJSON } from 'node:module';

const packagePath = findPackageJSON('./', import.meta.url);
```

Source: nodejs-23.2.0-changelog-v23.md

### ES module imports after a failed `require()`
Version boundary: Changed in 23.2.0

A failed `require()` of an ES module no longer blocks a later `import()` of the same module.

Source: nodejs-23.2.0-changelog-v23.md

### Experimental default module type flag
Version boundary: Removed in 23.4.0

Node.js removed the `--experimental-default-type` option.

Source: nodejs-23.4.0-changelog-v23.md

### `require(esm)` warnings in dependencies
Version boundary: Changed in 23.4.0

Node.js suppresses the experimental `require(esm)` warning for calls that originate in `node_modules`.

Source: nodejs-23.4.0-changelog-v23.md

### Opt-in `require(esm)` warnings
Version boundary: Changed in 23.5.0

Loading ES modules through `require()` emits the experimental warning only when `--trace-require-module` is enabled.

Source: nodejs-23.5.0-changelog-v23.md

### Prefix-only built-in modules
Version boundary: Changed in 23.5.0

`module.builtinModules` now includes built-ins that must be imported with the `node:` prefix.

Source: nodejs-23.5.0-changelog-v23.md

### TypeScript entry points with import.meta.main
Version boundary: Changed in 24.3.0

`import.meta.main` now works for TypeScript ES modules, allowing an entry-point guard in a TypeScript file.

Source: <https://nodejs.org/en/blog/release/v24.3.0#commits>

### CommonJS cycles through the ES module loader
Version boundary: Changed in 24.3.0

CommonJS modules loaded through the ES module loader can now form cycles through `require()` calls between those modules.

Source: <https://nodejs.org/en/blog/release/v24.3.0#commits>

### ES modules in `require.cache`
Version boundary: Changed in 24.9.0

For ES modules loaded through `require()`, only the modules directly requested by `require()` get entries in `require.cache`.

Source: <https://nodejs.org/en/blog/release/v24.9.0#commits>

### Stable `require(esm)` and CLI controls
Version boundary: Changed in 25.4.0

Loading ES modules through `require()` is now stable. Use `--require-module` to enable it explicitly or `--no-require-module` to disable it.

Source: <https://nodejs.org/en/blog/release/v25.4.0#notable-changes>

### Package imports starting with `#/`
Version boundary: Added in 25.4.0

A package can now use `#/` as a prefix for internal subpath imports. With the following `package.json`, code in the package can use `import '#/setup'` to load `setup.mjs`.

```json
{
  "imports": {
    "#/setup": "./setup.mjs"
  }
}
```

Source: <https://nodejs.org/en/blog/release/v25.4.0#notable-changes>

### Extensionless files in ES module packages
Version boundary: Changed in 26.0.0

The CommonJS exception for extensionless JavaScript files inside packages with `"type": "module"` has been removed.

Source: <https://nodejs.org/en/blog/release/v26.0.0#semver-major-commits>

### Package maps
Version boundary: Added in 26.4.0

The module loader supports package maps for controlling package resolution.

Source: <https://nodejs.org/en/blog/release/v26.4.0>

### Deferred static module imports
Version boundary: Changed in 26.4.0

The module loader now enables deferred imports of static modules.

Source: <https://nodejs.org/en/blog/release/v26.4.0>

### Experimental text imports
Version boundary: Added in 26.5.0

Pass `--experimental-import-text` to opt in to text imports in ES modules.

```sh
node --experimental-import-text app.mjs
```

Source: <https://nodejs.org/en/blog/release/v26.5.0>

### Top-level await diagnostics for `require()`
Version boundary: Changed in 26.5.0

When diagnosing a `require()` of an ES module with top-level `await`, Node.js can print the await locations without evaluating the module.

Source: <https://nodejs.org/en/blog/release/v26.5.0>

### Resolve hooks for `require.resolve()`
Version boundary: Changed in 24.15.0

`require.resolve()` now runs through synchronous module customization hooks registered with `module.registerHooks()`, so explicit CommonJS resolution observes those hooks.

Source: <https://raw.githubusercontent.com/nodejs/node/main/doc/changelogs/CHANGELOG_V24.md>

### ES module entry-point detection
Version boundary: Added in 24.2.0

`import.meta.main` is a boolean that identifies the process entry point. Guard startup code with it so the same ES module can also be imported.

```js
if (import.meta.main) {
  console.log('Started directly')
}
```

Source: <https://raw.githubusercontent.com/nodejs/node/main/doc/changelogs/CHANGELOG_V24.md>

## Module customization hooks

### Synchronous module loader hooks
Version boundary: Added in 23.5.0

Pass `resolve` or `load` functions directly to `registerHooks()` from `node:module`. The hooks run on the registering thread for modules loaded through `import`, `require()`, and functions returned by `createRequire()`.

```mjs
import { writeFileSync } from 'node:fs';
import { createRequire, registerHooks } from 'node:module';

writeFileSync(new URL('./hook-target.mjs', import.meta.url), 'export const value = 1;');
registerHooks({
  resolve(specifier, context, nextResolve) {
    return nextResolve(specifier.replace('./hook-alias.mjs', './hook-target.mjs'), context);
  },
});

const require = createRequire(import.meta.url);
console.log(require('./hook-alias.mjs').value); // 1
console.log((await import('./hook-alias.mjs')).value); // 1
```

Source: nodejs-23.5.0-changelog-v23.md

### Optional context when chaining synchronous module hooks
Version boundary: Changed in 23.9.0

A synchronous module hook can omit the context argument when delegating with `nextResolve(specifier)` or `nextLoad(url)`.

Source: <https://nodejs.org/en/blog/release/v23.9.0#commits>

### Overriding conditions in synchronous resolve hooks
Version boundary: Changed in 24.5.0

A synchronous `resolve` hook can pass a different set of package resolution conditions to `nextResolve()`. For example, `nextResolve(specifier, { ...context, conditions: [...context.conditions, 'development'] })` adds a condition for this resolution.

Source: <https://nodejs.org/en/blog/release/v24.5.0#commits>

### Asynchronous module customization hooks
Version boundary: Changed in 24.11.1

The documentation now classifies asynchronous module customization hooks as experimental.

Source: <https://nodejs.org/en/blog/release/v24.11.1#commits>

### Null sources when combining module hooks
Version boundary: Changed in 25.1.0

Synchronous module hooks now handle a `null` source returned by an asynchronous load hook.

Source: <https://nodejs.org/en/blog/release/v25.1.0#commits>

### Stability of module customization hooks
Version boundary: Changed in 25.4.0

Synchronous hooks registered with `module.registerHooks()` are now release candidate. Asynchronous registration through `module.register()` is classified as active development.

Source: <https://nodejs.org/en/blog/release/v25.4.0#commits>

### Resolve hooks for CommonJS imports
Version boundary: Changed in 24.14.0

The ES module loader now performs a single resolution through registered hooks when importing a CommonJS module.

Source: nodejs-24.14.0-changelog-v24.md

### Asynchronous module hook registration
Version boundary: Deprecated in 25.9.0

`module.register()` is deprecated under DEP0205.

Source: <https://nodejs.org/en/blog/release/v25.9.0#commits>

### Runtime warning for asynchronous module hooks
Version boundary: Changed in 26.0.0

Calling `module.register()` now triggers a runtime deprecation warning under DEP0205.

Source: <https://nodejs.org/en/blog/release/v26.0.0#deprecations-and-removals>

### Disposable module hooks
Version boundary: Added in 26.7.0

The `ModuleHooks` object returned by `registerHooks()` implements `Symbol.dispose`. Declare it with `using` to deregister the hooks when the scope exits.

```mjs
import { registerHooks } from 'node:module'

{
  using hooks = registerHooks({
    resolve: (specifier, context, nextResolve) => nextResolve(specifier, context),
  })
  await import('node:path')
}
```

Source: <https://raw.githubusercontent.com/nodejs/node/v26.7.0/doc/changelogs/CHANGELOG_V26.md>

## TypeScript

### TypeScript stripping with `module.stripTypeScriptTypes()`
Version boundary: Added in 23.2.0

Use `stripTypeScriptTypes()` from `node:module` to remove type annotations from TypeScript source text.

```js
import { stripTypeScriptTypes } from 'node:module';

const javascript = stripTypeScriptTypes('const count: number = 1;');
```

Source: nodejs-23.2.0-changelog-v23.md

### Built-in TypeScript support status
Version boundary: Changed in 23.2.0

Node.js classifies its built-in TypeScript support as active development.

Source: nodejs-23.2.0-changelog-v23.md

### TypeScript in standard input and evaluated workers
Version boundary: Added in 23.6.0

Node.js can evaluate TypeScript from standard input and in workers created with `eval: true`. This uses experimental type stripping, which this release enables by default.

```sh
printf '%s\n' 'const count: number = 1; console.log(count);' | node
```

```js
import { Worker } from 'node:worker_threads';

new Worker('const count: number = 1; console.log(count);', { eval: true });
```

Source: <https://nodejs.org/en/blog/release/v23.6.0#other-notable-changes>

### Error code for unsupported TypeScript syntax
Version boundary: Added in 23.7.0

Node.js reports `ERR_UNSUPPORTED_TYPESCRIPT_SYNTAX` when type stripping encounters syntax that requires transformation, such as a TypeScript `enum`.

Source: <https://nodejs.org/en/blog/release/v23.7.0#notable-changes>

### Type stripping warning removed
Version boundary: Changed in 24.3.0

Built-in TypeScript type stripping no longer emits an experimental warning.

Source: <https://nodejs.org/en/blog/release/v24.3.0#notable-changes>

### Stable TypeScript type stripping
Version boundary: Changed in 25.2.0

Built-in TypeScript type stripping is now stable.

Source: <https://nodejs.org/en/blog/release/v25.2.0#notable-changes>

### TypeScript transformation flag
Version boundary: Removed in 26.0.0

The CLI flag `--experimental-transform-types` has been removed.

Source: <https://nodejs.org/en/blog/release/v26.0.0#deprecations-and-removals>

### Source URLs for type-stripped CommonJS
Version boundary: Changed in 26.4.0

Type-stripped CommonJS scripts use a `file:` URL as their `sourceURL`.

Source: <https://raw.githubusercontent.com/nodejs/node/main/doc/changelogs/CHANGELOG_V26.md>

## Module compile cache

### Portable module compile cache
Version boundary: Added in 25.0.0

The module compile cache has an opt-in portable mode that can preserve cache reuse when a project moves.

Source: <https://nodejs.org/en/blog/release/v25.0.0#semver-minor-commits>

### Compile cache directory option
Version boundary: Changed in 24.12.0

`module.enableCompileCache()` now honors the `directory` option when choosing where to store the module compile cache.

```js
import { enableCompileCache } from 'node:module';

enableCompileCache({ directory: './.node-compile-cache' });
```

Source: <https://nodejs.org/en/blog/release/v24.12.0#commits>

### Stable module compile cache
Version boundary: Changed in 25.4.0

The module compile cache is now stable.

Source: <https://nodejs.org/en/blog/release/v25.4.0#notable-changes>

### Read-only module compile cache
Version boundary: Added in 26.8.0

The module compile cache can run in read-only mode to use existing cached entries without writing new ones.

Source: <https://nodejs.org/en/blog/release/v26.8.0>

### Portable compile cache across user IDs
Version boundary: Changed in 26.8.0

Portable compile cache entries now share the same cache layout across user IDs.

Source: <https://nodejs.org/en/blog/release/v26.8.0>

## Native addon imports

### Experimental native addon imports
Version boundary: Added in 23.6.0

The ES module loader adds experimental support for importing native addons.

Source: <https://nodejs.org/en/blog/release/v23.6.0#commits>

### Native addon imports enabled by default
Version boundary: Changed in 26.5.0

ES module imports of native addons are enabled by default.

Source: <https://nodejs.org/en/blog/release/v26.5.0>

## WebAssembly, WASI, and VM modules

### WebAssembly source-phase imports
Version boundary: Added in 24.0.0

With the experimental `--experimental-wasm-modules` flag, `import source` provides a compiled `WebAssembly.Module` that code can instantiate with its own imports. For a module with no imports, use the following in an ES module.

```js
import source wasm from './module.wasm'
const instance = await WebAssembly.instantiate(wasm)
```

Source: <https://nodejs.org/en/blog/release/v24.0.0#semver-minor-commits>

### WebAssembly global exports
Version boundary: Changed in 24.2.0

WebAssembly module namespaces expose the underlying values of global exports, unwrapping their `WebAssembly.Global` objects.

Source: <https://nodejs.org/en/blog/release/v24.2.0#commits>

### Import phases on VM module requests
Version boundary: Added in 24.4.0

In the experimental VM modules API, entries in `SourceTextModule.moduleRequests` expose the import phase through their `phase` property. For example, an `import source` request has phase `source`.

Source: <https://nodejs.org/en/blog/release/v24.4.0#commits>

### WebAssembly module imports enabled by default
Version boundary: Changed in 24.5.0

Source-phase imports and instance-phase imports such as `import * as wasm from './module.wasm'` now work without `--experimental-wasm-modules`. WebAssembly modules can also import from JavaScript modules. The implementation and the Phase 3 WebAssembly ESM integration proposal are still subject to change.

Source: <https://nodejs.org/en/blog/release/v24.5.0#unflag---experimental-wasm-modules>

### JavaScript string built-ins for WebAssembly modules
Version boundary: Added in 24.5.0

WebAssembly modules loaded through the ESM integration can use the `js-string` built-ins.

Source: <https://nodejs.org/en/blog/release/v24.5.0#commits>

### Synchronous linkage for VM modules
Version boundary: Added in 24.8.0

`vm.SourceTextModule` supports synchronous module linking.

Source: <https://nodejs.org/en/blog/release/v24.8.0#commits>

### VM evaluation promise context
Version boundary: Changed in 24.9.0

With `microtaskMode: 'afterEvaluate'`, `vm.Module.evaluate()` returns a promise from the outer context.

Source: <https://nodejs.org/en/blog/release/v24.9.0#commits>

### Top-level await detection in VM modules
Version boundary: Added in 24.9.0

Call `hasTopLevelAwait()` on a `vm.SourceTextModule` to check whether the module itself contains top-level `await`.

Source: <https://nodejs.org/en/blog/release/v24.9.0#commits>

### WebAssembly JavaScript Promise Integration
Version boundary: Changed in 25.0.0

JavaScript Promise Integration (JSPI) is enabled in the bundled V8, so WebAssembly can call asynchronous JavaScript imports.

Source: <https://nodejs.org/en/blog/release/v25.0.0#semver-patch-commits>

### Default availability of source-phase imports
Version boundary: Changed in 25.1.0

Source-phase imports are now disabled by default under some conditions.

Source: <https://nodejs.org/en/blog/release/v25.1.0#commits>

### Conditionally synchronous VM module evaluation
Version boundary: Changed in 25.1.0

Evaluation through `vm.Module.evaluate()` can now be synchronous.

Source: <https://nodejs.org/en/blog/release/v25.1.0#commits>

### JavaScript string constants in WebAssembly modules
Version boundary: Added in 25.9.0

WebAssembly modules loaded through the ES module loader can use JavaScript string constant imports.

Source: <https://nodejs.org/en/blog/release/v25.9.0#commits>

### WASI instance setup
Version boundary: Added in 24.4.0

Call `wasi.setupInstance(instance)` to associate an instantiated WebAssembly module with a `WASI` object before invoking the module's exports.

Source: <https://raw.githubusercontent.com/nodejs/node/main/doc/changelogs/CHANGELOG_V24.md>
