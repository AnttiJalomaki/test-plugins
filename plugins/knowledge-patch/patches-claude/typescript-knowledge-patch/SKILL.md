---
name: typescript-knowledge-patch
description: Load when configuring, upgrading, or troubleshooting TypeScript 5.9 through 7.0 projects, including module resolution, JavaScript and JSDoc migration, and native compiler tooling.
---

# TypeScript Knowledge Patch

## Reference index

- [Configuration, Modules, and Project Migration](references/configuration-and-modules.md)
- [JavaScript and JSDoc Migration](references/javascript-and-jsdoc.md)
- [Native Compiler and Tooling](references/native-compiler-and-tooling.md)
- [Types and Standard Libraries](references/types-and-standard-library.md)

## Breaking changes and deprecations

### Hard errors for 6.0 deprecations
Version boundary: Changed in 7.0.0

Compiler options and syntax deprecated in 6.0 now produce hard errors. To surface these diagnostics before upgrading, check the project in 6.0 without `ignoreDeprecations`.

Source: <https://devblogs.microsoft.com/typescript/announcing-typescript-7-0/>

### Compiler defaults
Version boundary: Changed in 6.0

`strict` and `noUncheckedSideEffectImports` now default to `true`, `libReplacement` to `false`, and `module` to `esnext`. The default `target` tracks the latest supported ECMAScript specification version, which is `es2025` in 6.0.

Source: <https://devblogs.microsoft.com/typescript/announcing-typescript-6-0/>

### Suppressing compiler option deprecations
Version boundary: Changed in 6.0

Set `"ignoreDeprecations": "6.0"` under `compilerOptions` to suppress diagnostics for options deprecated in this release. Those options are slated for removal in 7.0.

Source: <https://devblogs.microsoft.com/typescript/announcing-typescript-6-0/>

## Common workflows

### Migrating legacy module resolution
Version boundary: Changed in 6.0

`moduleResolution: classic` was removed, and `node` (also called `node10`) is deprecated. Projects targeting Node.js directly should usually move to `--module nodenext`, while projects using a bundler or Bun can use `--module preserve --moduleResolution bundler`. To keep CommonJS emit, TypeScript now also accepts `--module commonjs --moduleResolution bundler`.

Source: <https://devblogs.microsoft.com/typescript/announcing-typescript-6-0/>

### Side-by-side installation with TypeScript 6.0
Version boundary: Added in 7.0.0

The `typescript` 7.0 package provides `tsc`, and `@typescript/typescript6` provides `tsc6` and re-exports the 6.0 compiler API. For tools that import `typescript` as a peer dependency, use these aliases to give them the 6.0 API while `npx tsc` runs 7.0.

```json
{
  "devDependencies": {
    "@typescript/native": "npm:typescript@^7.0.2",
    "typescript": "npm:@typescript/typescript6@^6.0.2"
  }
}
```

Source: <https://devblogs.microsoft.com/typescript/announcing-typescript-7-0/>
