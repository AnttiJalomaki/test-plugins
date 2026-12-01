# Native Compiler and Tooling

## Installing the compiler and integrating tools

### Native preview and compiler API compatibility (7.0-native-port)

Install the native preview alongside TypeScript 6 to use `tsgo` for builds and keep the TypeScript 6 compiler API available to tools that depend on it. The preview supports `--incremental` and project-reference builds with `-b`.

```sh
npm install -D typescript@6 @typescript/native-preview
npx tsgo --noEmit
```

### Side-by-side installation for compiler API consumers (7.0.0)

Tools that use the programmatic compiler API, such as `typescript-eslint`, still need the 6.0 API. Use these `package.json` aliases to keep that API available at `typescript` and run the 7.0 compiler with `npx tsc` or the 6.0 compiler with `npx tsc6`.

```json
{
  "devDependencies": {
    "@typescript/native": "npm:typescript@^7.0.2",
    "typescript": "npm:@typescript/typescript6@^6.0.2"
  }
}
```

### Nightly releases on `typescript@next` (7.0.0)

The 7.0 release announces a move from `@typescript/native-preview` to the `next` dist-tag on the standard `typescript` package for nightly builds. Once the move takes effect, install a nightly with `npm install -D typescript@next`.

### Embedded language tooling (7.0.0)

Keep TypeScript 6.0 for tooling that embeds the compiler in Vue, MDX, Astro, and Svelte workflows. Angular projects can use the 7.0 `tsc` for project-wide checks and keep 6.0 for editor template checking.

## Editor integration and hovers

### Native editor integration (7.0-native-port)

The TypeScript 7 language service uses LSP. In VS Code, the `TypeScriptTeam.native-preview` extension can toggle back to the built-in TypeScript service for workspaces that use legacy language-service plugins.

### Language server activation (7.0.0)

Installing the TypeScript 7 extension in VS Code makes its language server the default. Use **Disable TypeScript 7 Language Server** or **Enable TypeScript 7 Language Server** in the Command Palette to switch, while the latest Visual Studio enables TypeScript 7 based on the workspace.

### Configurable hover length (5.9)

TypeScript 5.9 raises the default hover length. Set `js/ts.hover.maximumLength` in VS Code to control how much type information fits before a hover is truncated.

```json
{
  "js/ts.hover.maximumLength": 10000
}
```

## Emit and build execution

### JavaScript emit in the December 2025 preview (7.0-native-port)

Use `es2021` or newer for JavaScript emit in that preview. Keep the existing `tsc` emitter or an external transpiler for older targets and decorator transforms.

### Type-checker workers (7.0.0)

The experimental `--checkers` flag sets the number of type-checking workers. It defaults to four and accepts values as low as one. Pin the count across environments if you need to avoid differences in order-dependent type-checking results.

```sh
npx tsc --checkers 1
```

### Parallel project-reference builds (7.0.0)

With `--build`, the experimental `--builders` flag controls how many project-reference builds can run concurrently. Each active builder can use up to the number of workers set by `--checkers`, so this example can run up to 16 type-checking workers.

```sh
npx tsc --build --builders 4 --checkers 4
```

### Single-threaded compiler mode (7.0.0)

Use `--singleThreaded` to run parsing, checking, and emit on one thread when debugging or running with constrained resources.

```sh
npx tsc --singleThreaded
```

## AST consumers

### Native AST positions (7.0-native-port)

Native AST node positions count UTF-8 bytes from the start of the file. Convert the offsets for consumers that expect UTF-16 code units.
