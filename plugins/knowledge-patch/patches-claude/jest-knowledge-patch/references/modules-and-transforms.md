# Modules and Transforms

## Native ESM loading and CommonJS interoperability

### Detecting support for requiring ES modules — source batch 30.1-30.3

In the Jest test environment, `process.features.require_module` is `false`, so feature checks take the fallback branch for CommonJS `require()` of ES modules.

### Requiring ES modules — source batch 30.4.0

On Node 24.9 and later, Jest supports CommonJS `require()` of ES modules that can be evaluated synchronously, with no top-level `await` in the module or its dependencies.

### ESM syntax in unmarked JavaScript files — source batch 30.4.0

Jest can load a `.js` file with ESM syntax as native ESM even without a `"type": "module"` declaration. On Node 24.9 and later, `require()` also tries the ESM loader if the CommonJS parser rejects the file's ESM syntax.

### Transformed ES modules on older Node versions

On Node versions older than 24.9, `require()` of a file marked as ESM can fall back to a configured transform that converts it to CommonJS. If it still contains untransformed ESM syntax, Jest reports `ERR_REQUIRE_ESM`.

### Explicit CommonJS module boundaries

Untransformed ESM syntax in a `.cjs` file or in a `.js` file in a `"type": "commonjs"` package produces a CommonJS parse error.

### Importing CommonJS from ESM — source batch 30.4.0

In 30.4.0, Jest unwraps Babel-style `__esModule` defaults and shares the CommonJS module instance across ESM importers. In 30.4.1, the default import is always `module.exports`, and in 30.4.2, named imports also work for own properties on function-valued `module.exports`.

## Module metadata and identity

### Native ESM metadata and file URLs — source batch 30-guide

Jest's native ESM mode supports `import.meta` and `file://` URLs for module-relative references.

### Module specifier resolution in native ESM — source batch 30.0.0

Use `import.meta.resolve(specifier)` to resolve a specifier relative to the current module in Jest's native ESM mode. That mode also exposes `import.meta.filename` and `import.meta.dirname` for the current file's path and directory.

### Test files as module entry points

`import.meta.main` is `true` in the ES module test file and `false` in its dependencies. Jest now also provides a non-null `require.main` in CommonJS test files.

### ES module identity with query strings and fragments

Jest uses the full URL as the ES module identity, so distinct query strings or fragments produce separate module instances. The suffix is also visible in `import.meta.url`.

## Resolution and imports

### Package imports in native ESM (30.5.1) — source batch 2026-09-jest-release-notes

Jest again resolves ESM specifiers such as `import '#dep'` using the package's `"imports"` map in `package.json`. [Jest change #16413](https://github.com/jestjs/jest/pull/16413)

### ESM import attributes — source batch 30.4.0

Jest validates TC39 import attributes on ESM imports.

```js
import settings from './settings.json' with {type: 'json'};
```

### Mapping built-in module specifiers (30.5.1)

`moduleNameMapper` matches the specifier as written again, reversing the 30.5.0 normalization of built-in names. Use a pattern such as `^(?:node:)?fs$` to match both `fs` and `node:fs`.

### Mapped resolution with explicit paths — source batch 30.4.0

`require.resolve(specifier, {paths})` now honors Jest's `moduleNameMapper` when resolving the specifier with explicit search paths.

### Preserving symlinks during resolution

Jest's default resolver honors Node's `--preserve-symlinks` flag and `NODE_PRESERVE_SYMLINKS` environment variable. For example, run `NODE_PRESERVE_SYMLINKS=1 npx jest` to preserve symlink paths during resolution.

### Package exports with the module-sync condition

Jest recognizes the `module-sync` condition in a package's `exports`, allowing `require()` to select the synchronous ES module entry point that Node would select.

### Custom resolvers written as ES modules

The Jest `resolver` option can point to an ES module. `require()` of an ES module with an async-only custom resolver throws `ERR_REQUIRE_ASYNC_MODULE`.

### Detecting synchronous resolution and transformation — source batch 30.4.0

`Resolver.canResolveSync()` returns false for a custom resolver that exposes only an async hook. `ScriptTransformer.canTransformSync(filename)` lets a caller check whether it can transform a particular file synchronously.

## ESM mocks

### Virtual ESM mocks — source batch 30.4.0

Virtual module registrations made with `jest.unstable_mockModule()` now take effect for ESM imports.

### Automocking native ES modules

On Node 24.9 and later, static imports, dynamic `import()`, and `require()` honor automocking and manual `__mocks__` for synchronously evaluable ES module graphs. Automocking uses the real module namespace and requires a graph without top-level `await`, an async-only resolver, or an async-only transformer.

### Explicit mock factories for ES modules

`jest.unstable_mockModule()` now applies when `require()` loads the mocked ES module directly. On Node 24.9 and later it also applies to static imports of mocked `data:` URLs.

### Isolating ES module mocks

ES module mock instances first loaded inside `jest.isolateModules()` or `jest.isolateModulesAsync()` stay scoped to the callback.

## Test sandbox module APIs

### Node loader hooks inside tests

Calls to `module.register()` and `module.registerHooks()` inside tests now throw because those hooks would attach to the loader running Jest itself.

### Built-in modules from the test sandbox

Inside a test, `process.getBuiltinModule('process')` returns the sandbox's `process`, and `process.getBuiltinModule('node:module')` returns the sandbox's hooked module API.

## Transforms and TypeScript

### TypeScript files without a transformer (`main`)

Jest uses Node's type stripping for `.ts`, `.mts`, and `.cts` source files that have no matching Jest transformer.

### Babel coverage for TypeScript module extensions — source batch 30.4.0

`babel-jest` can collect coverage from `.mts` and `.cts` files.

### Babel transformer configuration type — source batch 30.1-30.3

TypeScript code that configures `babel-jest` can import its `TransformerConfig` type directly.

```ts
import type {TransformerConfig} from 'babel-jest';
```
