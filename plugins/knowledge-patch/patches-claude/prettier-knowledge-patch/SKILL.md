---
name: prettier-knowledge-patch
description: Use for version-specific Prettier formatting, parser, plugin, CLI, API, and configuration changes.
---

# Prettier knowledge patch

## References

- [Angular](references/angular.md)
- [CLI and formatting APIs](references/cli-and-api.md)
- [Configuration and runtime](references/configuration.md)
- [JSON, GraphQL, and YAML](references/data-languages.md)
- [Flow](references/flow.md)
- [JavaScript and TypeScript](references/javascript-and-typescript.md)
- [Markdown and MDX](references/markdown.md)
- [Parsers and plugin APIs](references/plugins.md)
- [CSS and SCSS](references/styles.md)
- [HTML and component templates](references/templates.md)

## Breaking changes and deprecations

### Legacy JavaScript import assertions

Version boundary: Removed in 3.9.0

Prettier can no longer reliably parse or format static imports using `assert { ... }` after Babel 8 removed support. Migrate to import attributes, as in `import data from "./data.json" with { type: "json" };`.

Source: <https://prettier.io/blog/2026/06/27/3.9.0>

### Experimental JavaScript Records and Tuples

Version boundary: Removed in 3.6.0

Prettier dropped support for the experimental JavaScript Records and Tuples syntax after the proposal was withdrawn.

Source: <https://prettier.io/blog/2025/06/23/3.6.0>

### Compatibility changes

- [CommonJS entrypoint](references/configuration.md#commonjs-entrypoint)
- [JavaScript inference for `.frag` files](references/configuration.md#javascript-inference-for-frag-files)
- [CLI cache compatibility](references/cli-and-api.md#cli-cache-compatibility)
- [CLI exit status for parser inference errors](references/cli-and-api.md#cli-exit-status-for-parser-inference-errors)
- [Parenthesized JSON values](references/data-languages.md#parenthesized-json-values)
- [Plugin precedence during parser inference](references/plugins.md#plugin-precedence-during-parser-inference)

### Parser and plugin plans

- [Hermes parser for Flow](references/plugins.md#hermes-parser-for-flow)
- [Asynchronous parser preprocessing](references/plugins.md#asynchronous-parser-preprocessing)

## Common workflows

### TypeScript configuration files

Version boundary: Added in 3.5.0

Prettier recognizes `.prettierrc.{ts,mts,cts}` and `prettier.config.{ts,mts,cts}`. At release, native TypeScript support was experimental and required Node.js 22.6.0 or later, with `--experimental-strip-types` on Node.js 22.

```ts
// prettier.config.mts
import type { Config } from "prettier";

export default { singleQuote: true } satisfies Config;
```

Source: <https://prettier.io/blog/2025/02/09/3.5.0>

### Per-file opt-out pragmas

Version boundary: Added in 3.6.0

With `checkIgnorePragma: true` in configuration or the API, or `--check-ignore-pragma` on the CLI, a top-of-file comment such as `/** @noformat */` or `/** @noprettier */` skips formatting when the parser supports the feature. Most built-in parsers support it, and language plugins can implement support.

Source: <https://prettier.io/blog/2025/06/23/3.6.0>

### Parser setup and caching

- [Installing parser plugins](references/plugins.md#parser-installation)
- [Parser inference for `tsconfig.json`](references/configuration.md#parser-inference-for-tsconfigjson)
- [JSONC package configuration under Bun](references/configuration.md#jsonc-package-configuration-under-bun)
- [Content-based CLI caching](references/cli-and-api.md#content-based-cli-caching)
