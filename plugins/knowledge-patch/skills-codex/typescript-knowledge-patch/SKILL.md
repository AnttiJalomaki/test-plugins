---
name: typescript-knowledge-patch
description: "TypeScript"
---

# TypeScript Knowledge Patch

## References

- [Configuration, Modules, and Project Migration](references/configuration-and-modules.md)
- [JavaScript and JSDoc Migration](references/javascript-and-jsdoc.md)
- [Native Compiler and Tooling](references/native-compiler-and-tooling.md)
- [Types and Standard Libraries](references/types-and-standard-library.md)

## Breaking changes and deprecations

### Hard errors for 6.0 deprecations
Version boundary: Changed in 7.0.0

Compiler options and syntax deprecated in 6.0 now produce hard errors. To surface these diagnostics before upgrading, check the project in 6.0 without `ignoreDeprecations`.

Source: <https://devblogs.microsoft.com/typescript/announcing-typescript-7-0/>

### Migration by task

- [Compiler defaults and project migration](references/configuration-and-modules.md#compiler-defaults-and-project-migration) and [module resolution and emit](references/configuration-and-modules.md#module-resolution-and-emit)
- [JavaScript checking and declaration emit](references/javascript-and-jsdoc.md#javascript-checking-and-declaration-emit) and [JSDoc annotations](references/javascript-and-jsdoc.md#jsdoc-annotations)
- [Type checking and inference](references/types-and-standard-library.md#type-checking-and-inference) and [standard libraries](references/types-and-standard-library.md#standard-libraries)
- [Compiler API and emit](references/native-compiler-and-tooling.md#compiler-api-and-emit)

## Common workflows

- [Generate a compiler config with `tsc --init`](references/configuration-and-modules.md#additional-settings-generated-by-tsc---init)
- [Install TypeScript 7.0 alongside 6.0](references/native-compiler-and-tooling.md#side-by-side-installation-with-typescript-60)
- [Compare migration outputs with stable type ordering](references/native-compiler-and-tooling.md#stable-type-ordering-for-migration-checks)
- [Run parallel project-reference builds](references/native-compiler-and-tooling.md#parallel-project-reference-builds)
- [Switch the editor language server](references/native-compiler-and-tooling.md#editor-language-server-activation)
