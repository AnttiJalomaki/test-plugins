---
name: typescript-knowledge-patch
description: "Use when configuring or upgrading TypeScript 5.9, 6.0, or 7.0, or checking 7.1 prerelease changes."
---

# TypeScript Knowledge Patch

## Reference index

- [Configuration, Modules, and Project Migration](references/configuration-and-modules.md)
- [JavaScript and JSDoc Migration](references/javascript-and-jsdoc.md)
- [Native Compiler and Tooling](references/native-compiler-and-tooling.md)
- [Types and Standard Libraries](references/types-and-standard-library.md)

## Breaking changes and deprecations

- [Compiler options and emit](references/configuration-and-modules.md#compiler-options-and-emit)
- [Module resolution and interop](references/configuration-and-modules.md#module-resolution-and-interop)
- [Removed JavaScript and JSDoc syntax and patterns](references/javascript-and-jsdoc.md#removed-syntax-and-patterns)
- [Legacy namespace syntax](references/types-and-standard-library.md#legacy-namespace-syntax)

### Hard errors for 6.0 deprecations
Version boundary: Changed in 7.0.0

Compiler options and syntax deprecated in 6.0 now produce hard errors. To surface these diagnostics before upgrading, check the project in 6.0 without `ignoreDeprecations`.

Source: <https://devblogs.microsoft.com/typescript/announcing-typescript-7-0/>

### Suppressing compiler option deprecations
Version boundary: Changed in 6.0

Set `"ignoreDeprecations": "6.0"` under `compilerOptions` to suppress diagnostics for options deprecated in this release. Those options are slated for removal in 7.0.

Source: <https://devblogs.microsoft.com/typescript/announcing-typescript-6-0/>

## Common workflows

- [Generate a project configuration](references/configuration-and-modules.md#additional-settings-generated-by-tsc---init)
- [Compile explicit input files with a project config present](references/configuration-and-modules.md#explicit-input-files-with-a-project-config)
- [Migrate legacy module resolution](references/configuration-and-modules.md#migrating-legacy-module-resolution)
- [Run TypeScript 6.0 and 7.0 side by side](references/native-compiler-and-tooling.md#side-by-side-installation-with-typescript-60)
- [Compare declaration outputs during migration](references/native-compiler-and-tooling.md#stable-type-ordering-for-migration-checks)
- [Configure parallel project-reference builds](references/native-compiler-and-tooling.md#parallel-project-reference-builds)
- [Switch editor language servers](references/native-compiler-and-tooling.md#editor-language-server-activation)

## TypeScript 7.1 prereleases

- [7.1 Beta import attributes in ambient modules](references/configuration-and-modules.md#import-attributes-in-ambient-modules)
- [7.1 RC experimental WebAssembly package](references/native-compiler-and-tooling.md#experimental-webassembly-package)
