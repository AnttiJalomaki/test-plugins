# Configuration, Modules, and Project Migration

## Defaults and project compilation

### Compiler defaults (6.0)

The defaults are now `strict: true`, `module: esnext`, `target: es2025`, `noUncheckedSideEffectImports: true`, and `libReplacement: false`. Set `target` explicitly to pin the emit level, since its default follows the latest supported yearly ECMAScript edition.

### Additional options enabled by `tsc --init` (5.9)

A plain `tsc --init` now sets `moduleDetection` to `force` and enables `verbatimModuleSyntax`, `isolatedModules`, and `noUncheckedSideEffectImports` in the generated config. It also enables `declaration` and `declarationMap` alongside `sourceMap`.

### Project root for emitted paths (6.0)

With a `tsconfig.json`, `rootDir` now defaults to the config's directory. Set `"rootDir": "./src"` if relying on inference previously put `src/index.ts` at `dist/index.js` and the new default puts it at `dist/src/index.js`.

### Global type packages are opt-in (6.0)

The default `types` list is now empty, so add `"types": ["node", "jest"]` under `compilerOptions` when you need those installed packages' ambient declarations. Use `"types": ["*"]` to restore automatic discovery of all visible `@types` packages.

### Explicit input files with a project config (6.0)

If `tsconfig.json` is present, `tsc foo.ts` reports TS5112. Run `tsc --ignoreConfig foo.ts` to compile the file on its own or `tsc -p tsconfig.json` to compile the configured project.

## Deprecated options and config migration

### Temporary suppression of 6.0 deprecations (6.0.0)

Set `ignoreDeprecations` to `"6.0"` to keep using options that 6.0 deprecates and still supports. TypeScript 7.0 removes those deprecated options.

```json
{
  "compilerOptions": {
    "ignoreDeprecations": "6.0"
  }
}
```

### Legacy targets and emit options (6.0)

The `es5` target and any explicit `downlevelIteration` setting, including `false`, are deprecated. Use an external compiler for ES5 output, or external build tooling for projects that depend on `outFile` or the legacy `amd`, `umd`, `systemjs`, or `none` module modes.

### Path aliases without `baseUrl` (6.0)

`baseUrl` is deprecated, and its implicit lookup root behavior is going away. Replace `"baseUrl": "./src"` and `"paths": { "@app/*": ["app/*"] }` with `"paths": { "@app/*": ["./src/app/*"] }`, adding `"*": ["./src/*"]` to `paths` only if you relied on bare imports resolving under `src`.

### CommonJS interop defaults (6.0)

`esModuleInterop: false` and `allowSyntheticDefaultImports: false` are deprecated. With interop enabled, use a default import for callable CommonJS exports, for example `import express from "express"`.

### Strict-mode parsing and emit (6.0)

`alwaysStrict: false` is deprecated. Update scripts that depend on sloppy-mode syntax or sloppy-mode `this` behavior.

### `ts5to6` config migration (6.0.0)

The experimental codemod can adjust `baseUrl` and `rootDir` across a codebase during the upgrade. [ts5to6](https://github.com/andrewbranch/ts5to6)

## Module resolution and imports

### Replacing legacy module resolution (6.0)

Migrate from `node` (also called `node10`) or `classic` to `--module nodenext` for direct Node.js execution, or pair `--moduleResolution bundler` with `--module preserve` for bundled projects. TypeScript 6.0 also accepts `--moduleResolution bundler --module commonjs` for projects that need CommonJS emit during the migration.

### Node.js 20 module mode and implied target (5.9)

Use `--module node20` to pin module behavior to Node.js 20. When `target` is omitted, this mode defaults to `es2023`.

### Package subpath imports starting with `#/` (6.0)

With `moduleResolution` set to `nodenext` or `bundler`, a package can use `"imports": { "#/*": "./dist/*" }` in `package.json` and write `import "#/utils.js"`. On Node.js 20, use a release that supports the `#/` prefix.

### Module modes for `import defer` (5.9)

Use `import defer` with `--module preserve` or `--module esnext`. TypeScript emits the namespace import as written, so the runtime or bundler needs to support it.

```ts
// feature.ts
export const value = 42;

// main.ts
import defer * as feature from "./feature.js";
console.log(feature.value);
```

### Import attributes in dynamic imports (6.0)

The deprecation of import assertions also covers the `assert` option in dynamic imports. Use `import("./config.json", { with: { type: "json" } })`.

## Namespace syntax and declaration directives

### Namespace declarations (6.0)

Replace the legacy `module Foo {}` syntax with `namespace Foo {}`. Use `declare module "foo" {}` for ambient modules.

### Default library directives (6.0)

Replace `/// <reference no-default-lib="true"/>` with `noLib` to omit the default library declarations, or use `libReplacement` to substitute library declarations.

### AMD module names (6.0.0)

TypeScript 6.0 ignores the triple-slash directive `/// <amd-module name="my-module" />`.

### `skipDefaultLibCheck` and declaration directives (7.0.0)

A `/// <reference no-default-lib="true" />` directive in a declaration file no longer exempts that file from checking under `skipDefaultLibCheck`.
