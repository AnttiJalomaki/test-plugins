---
name: prettier-knowledge-patch
description: "Prettier"
---

# Prettier knowledge patch

## References

- [Angular templates and embedded styles](references/angular.md)
- [Configuration, installation, and CLI](references/configuration-cli.md)
- [JSON, YAML, and GraphQL](references/data-graphql.md)
- [Flow types and expressions](references/flow.md)
- [JavaScript, JSX, and TypeScript](references/javascript-typescript.md)
- [Markdown, MDX, and front matter](references/markdown.md)
- [Parser plugins and API integration](references/plugins-api.md)
- [CSS and SCSS](references/styles.md)
- [HTML and component templates](references/templates.md)

## Breaking changes

### Legacy JavaScript import assertions
Version boundary: Removed in 3.9.0

Prettier can no longer reliably parse or format static imports using `assert { ... }` after Babel 8 removed support. Migrate to import attributes, as in `import data from "./data.json" with { type: "json" };`.

Source: <https://prettier.io/blog/2026/06/27/3.9.0>

### Experimental JavaScript Records and Tuples
Version boundary: Removed in 3.6.0

Prettier dropped support for the experimental JavaScript Records and Tuples syntax after the proposal was withdrawn.

Source: <https://prettier.io/blog/2025/06/23/3.6.0>

### Other compatibility changes

- [CommonJS entrypoint](references/configuration-cli.md#commonjs-entrypoint)
- [CLI cache compatibility](references/configuration-cli.md#cli-cache-compatibility)
- [JavaScript inference for `.frag` files](references/javascript-typescript.md#javascript-inference-for-frag-files)
- [Parenthesized JSON values](references/data-graphql.md#parenthesized-json-values)
- [CLI exit status for parser inference errors](references/configuration-cli.md#cli-exit-status-for-parser-inference-errors)

## Planned and possible removals

- [Hermes parser for Flow](references/plugins-api.md#hermes-parser-for-flow)
- [Asynchronous parser preprocessing](references/plugins-api.md#asynchronous-parser-preprocessing)

## Common workflows

- Configure Prettier with [TypeScript configuration files](references/configuration-cli.md#typescript-configuration-files), [JSONC package configuration under Bun](references/configuration-cli.md#jsonc-package-configuration-under-bun), or [file URLs for plugins and explicit config files](references/plugins-api.md#file-urls-for-plugins-and-explicit-config-files).
- Manage formatting runs with [per-file opt-out pragmas](references/configuration-cli.md#per-file-opt-out-pragmas), [cursor offsets with range formatting](references/configuration-cli.md#cursor-offsets-with-range-formatting), and [content-based CLI caching](references/configuration-cli.md#content-based-cli-caching).
- Select a JavaScript or TypeScript parser with [OXC](references/plugins-api.md#oxc-parsers-for-javascript-and-typescript) or [Yuku](references/plugins-api.md#yuku-plugin-for-javascript-and-typescript), or select [Hermes for Flow](references/plugins-api.md#hermes-parser-for-flow).
- Inspect parser inference through [configured plugins in file information](references/plugins-api.md#configured-plugins-in-file-information) and [plugin precedence during parser inference](references/plugins-api.md#plugin-precedence-during-parser-inference).
- Format templates in Markdown with [Angular code fences](references/angular.md#angular-code-fences-in-markdown) or [LWC code fences](references/markdown.md#lwc-code-fences-in-markdown).
