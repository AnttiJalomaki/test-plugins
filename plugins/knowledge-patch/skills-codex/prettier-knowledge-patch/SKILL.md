---
name: prettier-knowledge-patch
description: "Prettier"
---

# Prettier knowledge patch

Load this skill when upgrading Prettier, investigating a formatting or parser change, or configuring Prettier or its plugins.

## References

- [Configuration, installation, and CLI](references/configuration-cli.md)
- [Plugins and API integration](references/plugins-api.md)
- [JavaScript, JSX, and TypeScript](references/javascript-typescript.md)
- [Flow declarations, types, and expressions](references/flow.md)
- [Angular templates and inline styles](references/angular.md)
- [HTML and component templates](references/templates.md)
- [CSS and SCSS](references/styles.md)
- [Markdown, MDX, and front matter](references/markdown.md)
- [JSON, YAML, and GraphQL](references/data-graphql.md)

## Breaking changes and compatibility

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
- [CLI exit status for parser inference errors](references/configuration-cli.md#cli-exit-status-for-parser-inference-errors)
- [JavaScript inference for `.frag` files](references/configuration-cli.md#javascript-inference-for-frag-files)
- [Parser inference for `.eslintrc`](references/configuration-cli.md#parser-inference-for-eslintrc)
- [Parenthesized JSON values](references/data-graphql.md#parenthesized-json-values)

## Release plans and plugin guidance

- [Hermes parser for Flow](references/plugins-api.md#hermes-parser-for-flow)
- [Asynchronous parser preprocessing](references/plugins-api.md#asynchronous-parser-preprocessing)

## Common workflows

- Set up [configuration files and EditorConfig](references/configuration-cli.md#configuration-files-and-editorconfig).
- Manage [CLI caching](references/configuration-cli.md#cli-caching) and [per-file opt-out pragmas](references/configuration-cli.md#per-file-opt-out-pragmas).
- Load [parser plugins](references/plugins-api.md#parser-plugins-and-loading) and check [parser inference and file information](references/plugins-api.md#parser-inference-and-file-information).
- Look up [front matter and code fences](references/markdown.md#front-matter-and-code-fences) or [Angular template blocks](references/angular.md#template-blocks-and-control-flow).
