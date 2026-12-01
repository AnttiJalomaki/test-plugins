---
name: typescript-knowledge-patch
description: TypeScript
version: "7.0.0"
license: MIT
metadata:
  author: Nevaberry
---


# TypeScript Compatibility Guidance

Use this skill when migrating TypeScript compiler settings, module resolution,
generic inference, checked JavaScript, or native compiler tooling.
Load the relevant reference for the detailed guidance and examples.

## Reference index

| Reference | Topics |
| --- | --- |
| [Configuration, modules, and project migration](references/configuration-and-modules.md) | Defaults, deprecated options, paths, module resolution, imports, and declaration directives |
| [JavaScript and JSDoc migration](references/javascript-and-jsdoc.md) | Checked calls, declaration output, JSDoc, classes, properties, and CommonJS |
| [Native compiler and tooling](references/native-compiler-and-tooling.md) | Installation, compiler API consumers, workers, emit, editors, and AST offsets |
| [Types and standard libraries](references/types-and-standard-library.md) | Inference, type ordering, declaration conflicts, buffers, and library APIs |

## Breaking changes and deprecations

### Compiler defaults and project inputs

TypeScript 6.0 defaults to `strict: true`, `module: esnext`, `target: es2025`,
`noUncheckedSideEffectImports: true`, and `libReplacement: false`.
Set `target` explicitly to pin the emit level: its default follows the latest
supported yearly ECMAScript edition.

With a `tsconfig.json`, `rootDir` defaults to the config's directory.
Set `"rootDir": "./src"` if a previously inferred root emitted `src/index.ts`
as `dist/index.js` and the new default emits it as `dist/src/index.js`.

The default `types` list is empty. Add `"types": ["node", "jest"]` under
`compilerOptions` when those installed packages' ambient declarations are needed.
Use `"types": ["*"]` to restore discovery of all visible `@types` packages.

If `tsconfig.json` is present, `tsc foo.ts` reports TS5112.
Use `tsc --ignoreConfig foo.ts` for the file alone or `tsc -p tsconfig.json`
for the configured project.

### Deprecated options and temporary suppression

Set `ignoreDeprecations` to `"6.0"` to keep using options that TypeScript 6.0
deprecates and still supports. TypeScript 7.0 removes those deprecated options.

| Setting or syntax | Migration guidance |
| --- | --- |
| `es5` target | Deprecated; use an external compiler for ES5 output |
| Explicit `downlevelIteration`, including `false` | Deprecated |
| Projects depending on `outFile` or `amd`, `umd`, `systemjs`, or `none` module modes | Use external build tooling |
| `esModuleInterop: false` or `allowSyntheticDefaultImports: false` | Deprecated; with interop enabled, use default imports for callable CommonJS exports, such as `import express from "express"` |
| `alwaysStrict: false` | Deprecated; update scripts relying on sloppy-mode syntax or sloppy-mode `this` |
| `module Foo {}` | Replace with `namespace Foo {}`; use `declare module "foo" {}` for ambient modules |
| Dynamic import `assert` option | Use `import("./config.json", { with: { type: "json" } })` |
| `/// <reference no-default-lib="true"/>` | Use `noLib` to omit default libraries or `libReplacement` to substitute declarations |

TypeScript 6.0 ignores `/// <amd-module name="my-module" />`.
In TypeScript 7.0, a `/// <reference no-default-lib="true" />` directive in a
declaration file no longer exempts that file from checking under `skipDefaultLibCheck`.

### Paths and module resolution

`baseUrl` is deprecated, and its implicit lookup root behavior is going away.
Replace `"baseUrl": "./src"` with paths that include the directory:
change `"paths": { "@app/*": ["app/*"] }` to
`"paths": { "@app/*": ["./src/app/*"] }`.
Add `"*": ["./src/*"]` to `paths` only if bare imports relied on resolving under `src`.

Migrate `node` / `node10` or `classic` resolution to `--module nodenext` for
direct Node.js execution. For bundled projects, pair `--moduleResolution bundler`
with `--module preserve`. TypeScript 6.0 also accepts
`--moduleResolution bundler --module commonjs` when migration needs CommonJS emit.

The experimental [ts5to6 codemod](https://github.com/andrewbranch/ts5to6)
can adjust `baseUrl` and `rootDir` across a codebase during the upgrade.

### Buffer assignability and generic inference

TypeScript 5.9 tightens buffer assignability: a plain `Uint8Array` with its
default `ArrayBufferLike` backing type can fail a DOM `BufferSource` check.
Use `Uint8Array<ArrayBuffer>` for views backed by an `ArrayBuffer`; pass `.buffer`
to APIs taking the backing buffer. Update `@types/node` first for Node.js `Buffer` errors.

Fixes for leaked type variables can change inferred types or cause new errors
in existing generic calls. Pass intended type arguments explicitly when inference changes.
TypeScript 6.0 can report new errors in function expressions passed to generic calls,
especially callbacks for generic JSX components. Supply the component's type argument
explicitly if a JSX callback fails checking because of inference.

Run `tsc --stableTypeOrdering` to compare declaration output or diagnostics using
TypeScript 7.0's type ordering. If it exposes an inference error, try an explicit
type argument or annotate the value passed to the generic function.
TypeScript 7.0 always uses stable type ordering; remove `stableTypeOrdering: false`.

### Checked JavaScript and JSDoc in the native port

Required parameters typed `any`, `unknown`, or `undefined` must be supplied even
with `strict: false`; calls may still omit a parameter typed `void`.
Generated `.d.ts` files from JavaScript can change shape, especially with source
errors or suppression by `@ts-ignore` or `@ts-expect-error`. Review them before publishing.

Use `typeof value` for the type of a value in JSDoc. Use `any` and `string`
explicitly where code relied on the old treatment of `Object` and `String`.
Replace postfix JSDoc `T!` with `T`.

TypeScript 7 ignores `@overload` on arrows and other function expressions.
Use multiple call signatures in a variable-level `@type`, with an implementation
return annotation satisfying all signatures. Put arrow assertion signatures on
the variable using `@type`.

Migrate constructor functions and prototype assignments to `class`, including
functions tagged `@class` or `@constructor`. Initialize intermediate objects before
assigning nested properties. Choose a whole `module.exports = value` assignment
or individual property assignments, removing redundant `module.exports = {}`
initializers when assigning properties.

See the JavaScript reference for Closure-style types, rest and optional parameters,
scope and attachment, assertions, property initialization, and CommonJS inference.

## Native compiler and tooling

### Preserve compiler API access

Tools using the programmatic compiler API, such as `typescript-eslint`, still need
the 6.0 API. These `package.json` aliases keep it available at `typescript` while
allowing `npx tsc` to run the 7.0 compiler and `npx tsc6` to run the 6.0 compiler:

```json
{
  "devDependencies": {
    "@typescript/native": "npm:typescript@^7.0.2",
    "typescript": "npm:@typescript/typescript6@^6.0.2"
  }
}
```

Keep TypeScript 6.0 for tooling that embeds the compiler in Vue, MDX, Astro,
and Svelte workflows. Angular projects can use the 7.0 `tsc` for project-wide
checks and keep 6.0 for editor template checking.

### Concurrency and debugging

The experimental `--checkers` flag sets type-checking workers, defaults to four,
and accepts values as low as one. Pin the count across environments if you need
to avoid differences in order-dependent type-checking results.

With `--build`, experimental `--builders` controls concurrent project-reference
builds. Each active builder can use up to the number of workers set by `--checkers`:

```sh
npx tsc --build --builders 4 --checkers 4
```

That example can run up to 16 type-checking workers. Use `--singleThreaded` to run
parsing, checking, and emit on one thread for debugging or constrained resources.

## Module, library, and editor features

### Generated configuration and imports

A plain `tsc --init` sets `moduleDetection` to `force` and enables
`verbatimModuleSyntax`, `isolatedModules`, and `noUncheckedSideEffectImports`.
It also enables `declaration` and `declarationMap` alongside `sourceMap`.

Use `import defer` with `--module preserve` or `--module esnext`.
TypeScript emits the namespace import as written, so runtime or bundler support is needed.

Use `--module node20` to pin module behavior to Node.js 20.
When `target` is omitted, this mode defaults to `es2023`.

With `moduleResolution: nodenext` or `bundler`, a package can use
`"imports": { "#/*": "./dist/*" }` in `package.json` and `import "#/utils.js"`.
On Node.js 20, use a release that supports the `#/` prefix.

### Standard library declarations

Use `es2025` as a `target` or `lib` value for declarations including `RegExp.escape`,
`Promise.try`, iterator helpers, and newer `Set` methods.

Enable `Temporal` types with `target: esnext` and default libraries, or put
`esnext.temporal` in `lib`. With runtime support, use expressions such as
`Temporal.Now.instant().add({ hours: 24 })`.

The `esnext` library declares `getOrInsert` and `getOrInsertComputed` on both
`Map` and `WeakMap`. `cache.getOrInsertComputed(key, compute)` calls `compute(key)`
only when the key is absent.

The `dom` library includes synchronous and asynchronous iterable declarations
for DOM APIs. Existing `dom.iterable` and `dom.asynciterable` entries can be dropped;
those libraries are empty in TypeScript 6.0.

### Editor controls and native offsets

Set VS Code's `js/ts.hover.maximumLength` to control how much type information
fits before hover truncation. TypeScript 5.9 raises the default hover length.

Installing the TypeScript 7 VS Code extension makes its language server the default.
Switch with **Disable TypeScript 7 Language Server** or
**Enable TypeScript 7 Language Server** in the Command Palette.
The latest Visual Studio enables TypeScript 7 based on the workspace.

Native AST node positions count UTF-8 bytes from the start of the file.
Convert offsets for consumers expecting UTF-16 code units.
