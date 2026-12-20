# Native Compiler and Tooling

## Compiler API and native preview

### Compiler API compatibility
Version boundary: Changed in 7.0

The native compiler does not support the 6.0 compiler API. You can install `typescript` 6.0 alongside `@typescript/native-preview`, using 6.0 for tools that need its API or language-service plugins and `tsgo` for type-checking.

Source: typescript-7-progress.md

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

### Downlevel emit in the December native preview
Version boundary: unversioned, documented as of 2026-07-08

In the December 2025 native preview, downlevel JavaScript emit realistically went back only to `es2021`, with no support for compiling decorators.

Source: typescript-7-progress.md

### Nightly builds on the `next` tag
Version boundary: Changed in 7.0.0

The 7.0 announcement says nightly builds will soon resume on the standard package’s `next` tag, following their publication through `@typescript/native-preview`. Install from that tag with `npm install -D typescript@next`.

Source: <https://devblogs.microsoft.com/typescript/announcing-typescript-7-0/>

### Native AST positions
Version boundary: Changed in 7.0

AST node positions count UTF-8 bytes from the start of the file, so an offset after non-ASCII text can differ from its UTF-16 index in a JavaScript string.

Source: <https://raw.githubusercontent.com/microsoft/typescript-go/main/CHANGES.md>

## Build diagnostics and parallelism

### Stable type ordering for migration checks
Version boundary: Added in 6.0

Use `tsc --stableTypeOrdering` to match 7.0’s type ordering when comparing outputs such as emitted declarations. The flag is only intended for migration diagnostics. An inference error it exposes may benefit from an explicit type argument or variable annotation.

Source: <https://devblogs.microsoft.com/typescript/announcing-typescript-6-0/>

### Mandatory stable type ordering
Version boundary: Changed in 7.0.0

`stableTypeOrdering` defaults to `true` and cannot be disabled.

Source: <https://devblogs.microsoft.com/typescript/announcing-typescript-7-0/>

### Type-checker worker count
Version boundary: Added in 7.0.0

The experimental `--checkers` flag defaults to four workers. Use `npx tsc --checkers 1` for single-threaded type-checking, or pin the same count across environments because changing it may rarely change order-dependent results.

Source: <https://devblogs.microsoft.com/typescript/announcing-typescript-7-0/>

### Parallel project-reference builds
Version boundary: Added in 7.0.0

The experimental `--builders` flag controls how many project-reference builders can run at once in `--build` mode. The counts multiply, so `npx tsc --build --builders 4 --checkers 4` can run up to 16 type-checkers at once, and changing the builder count should preserve results.

Source: <https://devblogs.microsoft.com/typescript/announcing-typescript-7-0/>

### Compiler-wide single-threading
Version boundary: Added in 7.0.0

Run `npx tsc --singleThreaded` to disable parallelism across the compiler, including parsing, type-checking, and emit.

Source: <https://devblogs.microsoft.com/typescript/announcing-typescript-7-0/>

## Editor and embedded-language tooling

### Configurable maximum hover length
Version boundary: Added in 5.9

Use `js/ts.hover.maximumLength` in VS Code to control when hover text is truncated. The default limit also increased in 5.9.

```json
{
  "js/ts.hover.maximumLength": 1000
}
```

Source: <https://devblogs.microsoft.com/typescript/announcing-typescript-5-9/>

### Editor language server activation
Version boundary: Changed in 7.0.0

Installing the dedicated TypeScript 7 extension in VS Code makes its language server the default. Use **Disable TypeScript 7 Language Server** or **Enable TypeScript 7 Language Server** in the command palette to switch, while the latest Visual Studio enables TypeScript 7 based on the workspace.

Source: <https://devblogs.microsoft.com/typescript/announcing-typescript-7-0/>

### Embedded-language tooling
Version boundary: Changed in 7.0.0

Projects using Vue, MDX, Astro, or Svelte need to keep using TypeScript 6.0 for now. Angular projects can use 7.0’s `tsc` for project-wide error detection and 6.0 for editor support.

Source: <https://devblogs.microsoft.com/typescript/announcing-typescript-7-0/>

## TypeScript 7.1 RC

### Experimental WebAssembly package
Version boundary: Added in 7.1 RC

An experimental WebAssembly package makes it easier to run TypeScript 7.1 in browsers and WASI runtimes.

Source: <https://devblogs.microsoft.com/typescript>
