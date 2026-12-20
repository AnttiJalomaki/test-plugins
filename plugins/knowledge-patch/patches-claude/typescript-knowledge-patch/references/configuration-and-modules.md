# Configuration, Modules, and Project Migration

## Compiler options and emit

### Compiler defaults
Version boundary: Changed in 6.0

`strict` and `noUncheckedSideEffectImports` now default to `true`, `libReplacement` to `false`, and `module` to `esnext`. The default `target` tracks the latest supported ECMAScript specification version, which is `es2025` in 6.0.

Source: <https://devblogs.microsoft.com/typescript/announcing-typescript-6-0/>

### Project root for emitted paths
Version boundary: Changed in 6.0

With a `tsconfig.json`, `rootDir` defaults to the directory containing the config. Inference still applies when running `tsc` without a config. If you relied on an inferred `./src` root, set `"rootDir": "./src"` to keep outputs such as `dist/index.js` directly under `dist`.

Source: <https://devblogs.microsoft.com/typescript/announcing-typescript-6-0/>

### Global type packages are opt-in
Version boundary: Changed in 6.0

The default `types` is now `[]`. List the packages that should contribute globals, for example `"types": ["node", "jest"]` under `compilerOptions`, or use `"types": ["*"]` to restore automatic enumeration.

Source: <https://devblogs.microsoft.com/typescript/announcing-typescript-6-0/>

### ES5 target and downlevel iteration
Version boundary: Deprecated in 6.0

`es2015` is the minimum supported target going forward, and any explicit `downlevelIteration` setting, including `false`, produces a deprecation error. If you still need ES5 output, use an external compiler on the source or on TypeScript’s output.

Source: <https://devblogs.microsoft.com/typescript/announcing-typescript-6-0/>

### JavaScript strict mode
Version boundary: Deprecated in 6.0

`alwaysStrict: false` is deprecated, and TypeScript assumes JavaScript strict-mode semantics. Sloppy-mode code that uses reserved words as identifiers must rename them, and code that relies on sloppy-mode `this` may need changes.

Source: <https://devblogs.microsoft.com/typescript/announcing-typescript-6-0/>

### Single-file emit with `outFile`
Version boundary: Removed in 6.0

If your project used `--outFile` to concatenate its inputs into a single output file, move that step to an external bundler.

Source: <https://devblogs.microsoft.com/typescript/announcing-typescript-6-0/>

## Module resolution and interop

### Migrating legacy module resolution
Version boundary: Changed in 6.0

`moduleResolution: classic` was removed, and `node` (also called `node10`) is deprecated. Projects targeting Node.js directly should usually move to `--module nodenext`, while projects using a bundler or Bun can use `--module preserve --moduleResolution bundler`. To keep CommonJS emit, TypeScript now also accepts `--module commonjs --moduleResolution bundler`.

Source: <https://devblogs.microsoft.com/typescript/announcing-typescript-6-0/>

### Legacy `module` values
Version boundary: Deprecated in 6.0

Projects using `amd`, `umd`, `systemjs`, or `none` for `module` can move to an ESM-emitting mode or use a bundler or another compiler. The `amd-module` directive no longer has any effect.

Source: <https://devblogs.microsoft.com/typescript/announcing-typescript-6-0/>

### Path aliases without `baseUrl`
Version boundary: Deprecated in 6.0

`baseUrl` no longer supplies an implicit module lookup root. For a former `baseUrl` of `./src`, move the prefix into each `paths` target, such as `"@app/*": ["./src/app/*"]`, and add `"*": ["./src/*"]` if you relied on the old fallback lookup. The experimental `ts5to6` tool can adjust `baseUrl` and `rootDir` across a codebase.

Source: <https://devblogs.microsoft.com/typescript/announcing-typescript-6-0/>

### CommonJS interop
Version boundary: Deprecated in 6.0

The compiler deprecates setting `esModuleInterop` or `allowSyntheticDefaultImports` to `false` and assumes the enabled behavior. Imports that relied on the old behavior may need a default import such as `import express from "express"`.

Source: <https://devblogs.microsoft.com/typescript/announcing-typescript-6-0/>

### Import assertions
Version boundary: Deprecated in 6.0

Import assertions now produce an error, including the `assert` option in dynamic `import()` calls. Use `with { type: "json" }` in a static import or `import("./data.json", { with: { type: "json" } })` for a dynamic import.

Source: <https://devblogs.microsoft.com/typescript/announcing-typescript-6-0/>

### Module modes for `import defer`
Version boundary: Added in 5.9

`import defer` requires `--module preserve` or `--module esnext`. TypeScript preserves the syntax in its output, so use a runtime that supports it or a bundler that transforms it. Accessing a property of the imported namespace triggers evaluation.

```ts
import defer * as feature from "./some-feature.js";
console.log(feature.specialConstant);
```

Source: <https://devblogs.microsoft.com/typescript/announcing-typescript-5-9/>

### Default target for `--module node20`
Version boundary: Added in 5.9

`--module node20` models Node.js 20 and implies `--target es2023` unless you set a target explicitly.

Source: <https://devblogs.microsoft.com/typescript/announcing-typescript-5-9/>

### Package subpath imports starting with `#/`
Version boundary: Added in 6.0

With `moduleResolution` set to `nodenext` or `bundler`, TypeScript resolves package-local imports such as `import * as utils from "#/utils.js"` through the `imports` field in `package.json`. Newer Node.js 20 releases support this prefix.

```json
{
  "type": "module",
  "imports": { "#/*": "./dist/*" }
}
```

Source: <https://devblogs.microsoft.com/typescript/announcing-typescript-6-0/>

## Project setup

### Additional settings generated by `tsc --init`
Version boundary: Changed in 5.9

Running `tsc --init` without other flags now generates a config with `declaration`, `declarationMap`, `verbatimModuleSyntax`, `isolatedModules`, and `noUncheckedSideEffectImports` enabled. It also sets `jsx` to `react-jsx` and `moduleDetection` to `force`.

Source: <https://devblogs.microsoft.com/typescript/announcing-typescript-5-9/>

### Explicit input files with a project config
Version boundary: Changed in 6.0

Running `tsc foo.ts` in a directory containing a `tsconfig.json` now reports TS5112. Use `tsc --ignoreConfig foo.ts` to compile the explicit file with TypeScript’s defaults.

Source: <https://devblogs.microsoft.com/typescript/announcing-typescript-6-0/>

## TypeScript 7.1 Beta

### Import attributes in ambient modules
Version boundary: Added in 7.1 Beta

Ambient module declarations can account for import attributes when describing the shape of an imported module.

Source: <https://devblogs.microsoft.com/typescript>
