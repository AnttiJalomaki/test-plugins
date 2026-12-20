---
name: typescript-knowledge-patch
description: "TypeScript"
---

# TypeScript knowledge patch

## References

- [Configuration, Modules, and Project Migration](references/configuration-and-modules.md)
- [JavaScript and JSDoc Migration](references/javascript-and-jsdoc.md)
- [Native Compiler and Tooling](references/native-compiler-and-tooling.md)
- [Types and Standard Libraries](references/types-and-standard-library.md)

## Breaking changes

### Hard errors for 6.0 deprecations
Version boundary: Changed in 7.0.0

Compiler options and syntax deprecated in 6.0 now produce hard errors. To surface these diagnostics before upgrading, check the project in 6.0 without `ignoreDeprecations`.

Source: <https://devblogs.microsoft.com/typescript/announcing-typescript-7-0/>

- [Compiler defaults and project layout](references/configuration-and-modules.md#compiler-defaults-and-project-layout)
- [Parameter types and function signatures](references/javascript-and-jsdoc.md#parameter-types-and-function-signatures)
- [JavaScript declarations and assignments](references/javascript-and-jsdoc.md#javascript-declarations-and-assignments)
- [Compiler API compatibility](references/native-compiler-and-tooling.md#compiler-api-compatibility)
- [Type inference and assignability](references/types-and-standard-library.md#type-inference-and-assignability)

## Deprecations

### Suppressing compiler option deprecations
Version boundary: Changed in 6.0

Set `"ignoreDeprecations": "6.0"` under `compilerOptions` to suppress diagnostics for options deprecated in this release. Those options are slated for removal in 7.0.

Source: <https://devblogs.microsoft.com/typescript/announcing-typescript-6-0/>

- [Compiler option and syntax migration](references/configuration-and-modules.md#compiler-option-and-syntax-migration)
- [Import assertions](references/configuration-and-modules.md#import-assertions)
- [JSDoc syntax and tags](references/javascript-and-jsdoc.md#jsdoc-syntax-and-tags)

## Common workflows

### Explicit input files with a project config
Version boundary: Changed in 6.0

Running `tsc foo.ts` in a directory containing a `tsconfig.json` now reports TS5112. Use `tsc --ignoreConfig foo.ts` to compile the explicit file with TypeScript’s defaults.

Source: <https://devblogs.microsoft.com/typescript/announcing-typescript-6-0/>

- [Module resolution and import syntax](references/configuration-and-modules.md#module-resolution-and-import-syntax)
- [Compiler installation and API compatibility](references/native-compiler-and-tooling.md#compiler-installation-and-api-compatibility)
- [Build and type-checking options](references/native-compiler-and-tooling.md#build-and-type-checking-options)
- [Editor integration](references/native-compiler-and-tooling.md#editor-integration)
- [Standard library declarations](references/types-and-standard-library.md#standard-library-declarations)
