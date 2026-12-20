# Modules, TypeScript, and WebAssembly

Use the version-specific guidance below. Source batch labels identify attribution; titles and prose retain any more specific release scope.

## Contents

- [Module format, entry points, and package resolution](#module-format-entry-points-and-package-resolution)
- [Synchronous ES module loading and CommonJS interoperability](#synchronous-es-module-loading-and-commonjs-interoperability)
- [Module customization hooks](#module-customization-hooks)
- [TypeScript execution and source handling](#typescript-execution-and-source-handling)
- [Compile cache and source maps](#compile-cache-and-source-maps)
- [Native addon imports](#native-addon-imports)
- [WebAssembly imports, integration, and WASI](#webassembly-imports-integration-and-wasi)
- [VM module graphs and evaluation](#vm-module-graphs-and-evaluation)

## Module format, entry points, and package resolution

### Removed default module type flag

**Source batch: 23.4.0.**

Remove `--experimental-default-type` from startup arguments. Set `"type": "module"` or `"type": "commonjs"` in `package.json`, or use `.mjs` and `.cjs` for individual files.

### Extensionless files in ES module packages

**Source batch: 26.0.0.**

Extensionless files in a `"type": "module"` package no longer get a CommonJS exception. Give files that need CommonJS semantics a `.cjs` extension. [Package rule](https://github.com/nodejs/node/pull/62176)

### ES module entry points

**Source batch: 24.2.0.**

`import.meta.main` is `true` when the current ES module is the process entry point. Guard startup code with it so other modules can import the exports without starting the application.

```js
export function main() {
  console.log('Starting');
}

if (import.meta.main) main();
```

### TypeScript ES module entry points

**Source batch: 24.3.0.**

`import.meta.main` now reports entry-point status correctly in TypeScript ES modules, so the same startup guard works in an `.mts` entry point.

### Synchronous CommonJS loading for `.cts` imports

**Source batch: 24.10.0.**

Importing a `.cts` file from an ES module now uses synchronous CommonJS loading for that file.

### Looking up package manifests

**Source batch: 23.2.0.**

`findPackageJSON()` from `node:module` returns the path to a package manifest, or `undefined` when no manifest is found. Pass `import.meta.url` as the base for a bare or relative specifier. A bare package specifier finds the manifest at that package's root.

```js
import { findPackageJSON } from 'node:module';

console.log(findPackageJSON('some-installed-package', import.meta.url));
```

### Package imports starting with `#/`

**Source batch: 25.4.0.**

The `imports` map in `package.json` accepts keys starting with `#/`. With the map below, modules in the package can use `import '#/config';` to load `src/config.js`. [Subpath imports](https://github.com/nodejs/node/pull/60864)

```json
{
  "imports": {
    "#/config": "./src/config.js"
  }
}
```

### Package maps

**Source batch: 26.4.0.**

The module loader now supports package maps for resolving package specifiers. [Package maps](https://github.com/nodejs/node/pull/62239)

### Deferred imports of static modules

**Source batch: 26.4.0.**

The module loader now supports deferred imports of static modules, allowing evaluation to wait until the imported namespace is used. [Deferred imports](https://github.com/nodejs/node/pull/63712)

### Experimental text imports

**Source batch: 26.5.0.**

Run `node --experimental-import-text app.mjs` to enable experimental text imports in the ES module loader. [Text imports](https://github.com/nodejs/node/pull/62300)

### Unreadable package manifests in 26.8.0

**Source batch: nodejs-26.6.0-changelog-part-001.**

The module loader now reports unreadable `package.json` files. Ensure the account running Node.js can read the package manifests along its resolution paths. [Manifest read errors](https://github.com/nodejs/node/pull/65223)

### Syntax checking ambiguous ES modules in 26.8.0

**Source batch: nodejs-26.6.0-changelog-part-001.**

`node --check app.js` can syntax-check an ES module whose `.js` extension and package metadata leave its module type ambiguous. [Syntax check fix](https://github.com/nodejs/node/pull/65203)

### Prefix-only built-ins in module discovery

**Source batch: 23.5.0.**

`module.builtinModules` now lists built-ins such as `node:test` with their mandatory `node:` prefix. Keep that prefix when passing a listed specifier to a loader.

### QUIC in built-in module discovery

**Source batch: 23.8.0.**

`module.builtinModules` lists `node:quic` only when QUIC is enabled with `--experimental-quic`.

## Synchronous ES module loading and CommonJS interoperability

### Synchronous ES module loading, warnings, and controls

**Source batch: 23.0.0.** Synchronous ES module package exports.

The experimental `require(esm)` support is enabled by default and warns on first use. Check `process.features.require_module` at runtime or put `"module-sync"` before `"default"` in package exports to serve the same ES module to `import` and `require()` when supported. Keep that module and its dependencies free of top-level `await` for synchronous loading.

```json
{"exports": {"module-sync": "./index.mjs", "default": "./index.cjs"}}
```

**Source batch: 23.4.0.** Synchronous ES module warnings in dependencies.

Node.js suppresses the experimental `require(esm)` warning when the `require()` call originates inside `node_modules`.

**Source batch: 23.5.0.** Opt-in warnings for synchronous ES module loading.

The experimental `require(esm)` warning is off by default. Use `--trace-require-module=all` to enable it or `--trace-require-module=no-node-modules` to exclude calls from dependencies.

**Source batch: 25.4.0.** Stable `require(esm)` and CLI controls.

Synchronous `require()` of ES modules is stable. Use `--no-require-module` to disable it or `--require-module` to enable it explicitly. [Stability and flags](https://github.com/nodejs/node/pull/60959)

### Importing after a failed synchronous require

**Source batch: 23.2.0.**

If `require()` fails because an ES module uses top-level `await`, a subsequent dynamic `import()` can load it. Repeating the synchronous load still reports `ERR_REQUIRE_ASYNC_MODULE`.

### ES modules in `require.cache`

**Source batch: 24.9.0.**

When `require()` loads an ES module, it adds the directly requested module to `require.cache`. ES modules reached through its `import` statements are tracked by the ES module loader.

### CommonJS dependency cycles through the ES module loader

**Source batch: 24.3.0.**

CommonJS modules can form `require()` cycles even when an ES module loads them through `import`.

### Top-level await diagnostics without evaluation

**Source batch: 26.5.0.**

The diagnostic for top-level `await` in ES modules loaded by `require()` now reports the relevant locations without evaluating the modules. [Top-level await diagnostics](https://github.com/nodejs/node/pull/64154)

### Races between `require()` and ES module imports

**Source batch: nodejs-26.6.0-changelog-part-002.**

In 26.1.0, `require()` can throw `ERR_REQUIRE_ESM_RACE_CONDITION` when the ES module it needs is still being loaded. Await the asynchronous import before starting code that synchronously requires the same module. [Module loading race error](https://github.com/nodejs/node/pull/62462)

## Module customization hooks

### Module hook stability and deprecation

**Source batch: 25.9.0.** Asynchronous module hook deprecation.

`module.register()`, which installs asynchronous customization hooks, is documentation-deprecated as `DEP0205`. For synchronous hooks, use `module.registerHooks()`. [Module hook deprecation](https://github.com/nodejs/node/pull/62395)

**Source batch: 24.11.0.** Experimental asynchronous module customization hooks.

The 24.11.1 docs mark the asynchronous hooks installed through `module.register()` as experimental. [Stability change](https://github.com/nodejs/node/pull/60302)

**Source batch: 24.13.0.** Module hook stability in 24.13.1.

Synchronous module hooks registered with `module.registerHooks()` reach release candidate status. Asynchronous hooks registered with `module.register()` are marked active development. [Synchronous hooks](https://github.com/nodejs/node/pull/60960) · [Asynchronous hooks](https://github.com/nodejs/node/pull/60849)

### Synchronous resolve and load hooks

**Source batch: 23.5.0.** Synchronous module loader hooks.

`registerHooks()` from `node:module` takes synchronous `resolve` and `load` functions. They run in the loading thread for `import`, `require()`, and functions returned by `createRequire()`, including when the loader scans an imported CommonJS module for named exports.

```js
import { createRequire, registerHooks } from 'node:module';

registerHooks({
  resolve(specifier, context, nextResolve) {
    return nextResolve(specifier === 'app-path' ? 'node:path' : specifier, context);
  },
});

const require = createRequire(import.meta.url);
console.log(require('app-path').basename('/app/index.js'));
console.log((await import('app-path')).basename('/app/index.js'));
```

**Source batch: 23.9.0.** Optional context when delegating synchronous module hooks.

In hooks installed with `registerHooks()`, you can omit the context argument to `nextResolve(specifier)` and `nextLoad(url)` to delegate with the current context.

```js
import { registerHooks } from 'node:module';

registerHooks({
  resolve(specifier, _context, nextResolve) {
    return nextResolve(specifier);
  },
  load(url, _context, nextLoad) {
    return nextLoad(url);
  },
});
```

**Source batch: 24.5.0.** Export conditions in synchronous resolve hooks.

Synchronous resolve hooks now honor changes to `context.conditions` passed to `nextResolve()`. Preserve the existing conditions when adding one, for example `nextResolve(specifier, { ...context, conditions: [...context.conditions, 'development'] })`.

**Source batch: 25.1.0.** Null sources with mixed module hooks.

An asynchronous CommonJS `load` hook that returns `source: null` can now be used alongside synchronous loader hooks. [Loader hook change](https://github.com/nodejs/node/pull/59929)

**Source batch: 24.14.0.** Resolve hooks for imported CommonJS modules.

An ES module import of a CommonJS module now calls the registered `resolve` hooks once for that import. This changes the event count for hooks that log resolutions. [Resolve hook fix](https://github.com/nodejs/node/pull/61529)

**Source batch: nodejs-24.20.0-changelog-part-002.** Synchronous hooks for `require.resolve()` in 24.15.0.

`require.resolve()` now goes through synchronous resolve hooks installed with `module.registerHooks()`, so explicit resolution observes the same custom rules as `require()`. [Resolve hook integration](https://github.com/nodejs/node/pull/62028)

**Source batch: 26.7.0.** Scope-bound module hooks.

The `ModuleHooks` handle returned by `registerHooks()` now implements `Symbol.dispose`. Declare it with `using` to deregister its hooks when the scope exits. [Module hook disposal](https://github.com/nodejs/node/pull/63928)

```js
import { registerHooks } from 'node:module';

{
  using hooks = registerHooks({
    resolve(specifier, context, nextResolve) {
      return nextResolve(specifier === 'app:fs' ? 'node:fs/promises' : specifier, context);
    },
  });
  await import('app:fs');
}
```

## TypeScript execution and source handling

### TypeScript stripping: input sources, syntax, and stability

**Source batch: 26.0.0.** TypeScript transformation flag removed.

Node.js removed `--experimental-transform-types`. Transpile TypeScript that needs code generation, such as enums, before running it with Node.js. [Flag removal](https://github.com/nodejs/node/pull/61803)

**Source batch: 23.2.0.** Stripping TypeScript from a source string.

Use `stripTypeScriptTypes()` from `node:module` when the TypeScript source is already in memory. Its default mode removes erasable type syntax.

```js
import { stripTypeScriptTypes } from 'node:module';

console.log(stripTypeScriptTypes('const port: number = 8080;'));
```

**Source batch: 23.6.0.** TypeScript in standard input and eval.

With type stripping enabled, `node` recognizes erasable TypeScript syntax in scripts read from stdin or passed through `--eval`.

```sh
printf '%s\n' 'const port: number = 8080; console.log(port)' | node
node --eval 'const port: number = 8080; console.log(port)'
```

**Source batch: 23.6.0.** TypeScript in worker source strings.

A worker constructed with `{ eval: true }` can evaluate a TypeScript source string when type stripping is enabled.

```js
import { Worker } from 'node:worker_threads';

new Worker('const port: number = 8080; console.log(port)', { eval: true });
```

**Source batch: 23.7.0.** Unsupported TypeScript syntax.

Type stripping reports `ERR_UNSUPPORTED_TYPESCRIPT_SYNTAX` for syntax that needs transformation, such as an `enum`. Run `node --experimental-transform-types app.ts` to enable that transformation.

**Source batch: 24.3.0.** Type stripping warning removed.

Running TypeScript with built-in type stripping no longer emits the experimental warning for stripping.

**Source batch: 25.2.0.** Stable TypeScript type stripping.

Built-in stripping of erasable TypeScript types is now stable. Run `node app.ts` for an entry point that only needs type stripping. [Stability change](https://github.com/nodejs/node/pull/60600)

### Source URLs for type-stripped CommonJS

**Source batch: nodejs-24.20.0-changelog-part-001.**

In 24.19.0, type-stripped CommonJS uses a `file:` URL for its `sourceURL`. Debugger integrations that match those script identifiers should use file URLs. [CommonJS source URLs](https://github.com/nodejs/node/pull/63705)

## Compile cache and source maps

### Module compile cache

**Source batch: 25.0.0.** Portable module compile cache.

The module compile cache can now be configured for reuse when a project and its cache move together. [Portable cache option](https://github.com/nodejs/node/pull/58797)

**Source batch: 24.12.0.** Custom module compile cache directories.

`enableCompileCache()` now honors the `directory` option, so applications can choose where to store the module compile cache. [Directory option fix](https://github.com/nodejs/node/pull/59931)

```js
import { enableCompileCache } from 'node:module';

enableCompileCache({ directory: './.node-compile-cache' });
```

**Source batch: 25.4.0.** Stable module compile cache.

The module compile cache is now stable, including programmatic opt-in through `enableCompileCache()` from `node:module`. [Compile cache stability](https://github.com/nodejs/node/pull/60971)

**Source batch: 26.8.0.** Read-only module compile cache.

Use read-only mode to consume an existing module compile cache without writing new cache entries. Portable cache access is also no longer partitioned by user ID. [Read-only mode](https://github.com/nodejs/node/pull/65302) · [Portable cache reuse](https://github.com/nodejs/node/pull/65293)

### Source maps for dependencies

**Source batch: 23.7.0.**

You can enable source-map support while skipping files under `node_modules`.

```js
import { setSourceMapsSupport } from 'node:module';
setSourceMapsSupport(true, { nodeModules: false });
```

## Native addon imports

### Native addons in ES modules

**Source batch: 23.6.0.**

Run `node --experimental-addon-modules app.mjs` to enable experimental `.node` imports such as `import addon from './addon.node'`.

**Source batch: 26.5.0.** Native addon imports enabled by default.

ES module imports of `.node` addons are now enabled by default. You can drop `--experimental-addon-modules` from the launch command. [Native addon import default](https://github.com/nodejs/node/pull/64221)

## WebAssembly imports, integration, and WASI

### WebAssembly source and instance imports

**Source batch: 24.0.0.** WebAssembly source imports.

Run ES modules with `node --experimental-wasm-modules app.mjs` to use source-phase imports. `import source mod from './math.wasm'` yields a `WebAssembly.Module` that you can instantiate with `await WebAssembly.instantiate(mod, imports)`. The flag also allows a `.wasm` entry point without a package `"type": "module"`.

**Source batch: nodejs-24.20.0-changelog-part-004.** Dynamic WebAssembly source imports in 24.2.0.

With experimental Wasm module support enabled, `await import.source('./parser.wasm')` loads a compiled `WebAssembly.Module` for explicit instantiation. The dynamic form lets you choose the module at runtime. [Dynamic source imports](https://github.com/nodejs/node/pull/58147)

**Source batch: nodejs-24.20.0-changelog-part-004.** WebAssembly global exports in 24.2.0.

The Wasm ES module loader unwraps `WebAssembly.Global` exports on the module namespace. Read the exported value directly, as in `wasm.counter`. [Wasm global exports](https://github.com/nodejs/node/pull/57525)

**Source batch: 24.5.0.** WebAssembly imports enabled by default.

Source-phase and instance-phase WebAssembly imports no longer require `--experimental-wasm-modules`. The experimental ESM integration also supports WebAssembly JavaScript string built-ins.

**Source batch: nodejs-24.20.0-changelog-part-003.** Source-phase import defaults in 24.11.1.

The default availability of `import source` becomes conditional in 24.11.1. Check the target runtime when deploying code that uses this syntax. [Source-phase import default](https://github.com/nodejs/node/pull/60364)

### WebAssembly JavaScript Promise Integration

**Source batch: 25.0.0.**

JSPI is enabled by default. Wrap an asynchronous JavaScript import in `new WebAssembly.Suspending(fn)` and wrap the corresponding Wasm export with `WebAssembly.promising(exportedFn)` to call it as a promise-returning function. [JSPI default](https://github.com/nodejs/node/pull/60014)

### WebAssembly JavaScript string constants

**Source batch: 25.9.0.**

WebAssembly loaded through the ES module loader can import JavaScript string constants. [WebAssembly string constants](https://github.com/nodejs/node/pull/62198)

### WASI instance setup in 24.4.0

**Source batch: nodejs-24.20.0-changelog-part-003.**

Use `wasi.setupInstance(instance)` to set up a WebAssembly instance on a `WASI` object independently of `start()` and `initialize()`. [WASI instance setup](https://github.com/nodejs/node/pull/57214)

## VM module graphs and evaluation

### Import phases in VM module requests

**Source batch: 24.4.0.**

The records exposed by `vm.SourceTextModule.moduleRequests` include the import phase, so a VM loader can distinguish source-phase imports from ordinary evaluation-phase imports.

### Synchronous `SourceTextModule` linkage

**Source batch: 24.8.0.**

With `--experimental-vm-modules`, pass dependency modules to `linkRequests()` in `moduleRequests` order, then call `instantiate()` once the graph is linked. Both steps are synchronous, and `evaluate()` still returns a promise.

```js
import { SourceTextModule } from 'node:vm';

const dep = new SourceTextModule('export const value = 42');
const main = new SourceTextModule('export { value } from "dep"');
dep.linkRequests([]);
main.linkRequests([dep]);
main.instantiate();
await main.evaluate();
console.log(main.namespace.value); // 42
```

### VM module evaluation

**Source batch: 24.9.0.** VM evaluation promises.

With `microtaskMode: 'afterEvaluate'`, `vm.Module#evaluate()` returns a promise in the outer context. Promises created by code inside the VM still use the VM context's microtask queue.

**Source batch: 25.1.0.** Synchronous VM module evaluation.

`vm.Module#evaluate()` can now finish synchronously when the module graph has no top-level `await`. It still returns a promise, so awaiting it also works for graphs that evaluate asynchronously. [VM evaluation change](https://github.com/nodejs/node/pull/60205)

### Top-level await in VM modules

**Source batch: 24.9.0.**

Use `SourceTextModule#hasTopLevelAwait()` to check for top-level `await` in the module's own source. After instantiation, `hasAsyncGraph()` checks the module and its dependencies.
