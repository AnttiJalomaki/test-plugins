---
name: prettier-knowledge-patch
description: Use when upgrading or configuring Prettier or checking version-specific formatting, parser inference, CLI, API, or plugin behavior.
---

# Prettier knowledge patch

## References

- [Angular formatting](references/angular.md)
- [Prettier CLI and formatting APIs](references/cli-and-api.md)
- [Prettier configuration and runtime](references/configuration.md)
- [JSON, GraphQL, and YAML formatting](references/data-languages.md)
- [Flow formatting](references/flow.md)
- [JavaScript and TypeScript formatting](references/javascript-and-typescript.md)
- [Markdown and MDX formatting](references/markdown.md)
- [Prettier parsers and plugin APIs](references/plugins.md)
- [CSS and SCSS formatting](references/styles.md)
- [HTML and component template formatting](references/templates.md)

## Breaking changes and compatibility

- [Legacy JavaScript import assertions](references/javascript-and-typescript.md#legacy-javascript-import-assertions)
- [Experimental JavaScript Records and Tuples](references/javascript-and-typescript.md#experimental-javascript-records-and-tuples)
- [CommonJS entrypoint](references/configuration.md#commonjs-entrypoint)
- [Parser inference for `.eslintrc`](references/configuration.md#parser-inference-for-eslintrc)
- [JavaScript inference for `.frag` files](references/javascript-and-typescript.md#javascript-inference-for-frag-files)
- [Parenthesized JSON values](references/data-languages.md#parenthesized-json-values)
- [CLI exit status for parser inference errors](references/cli-and-api.md#cli-exit-status-for-parser-inference-errors)
- [CLI cache compatibility](references/cli-and-api.md#cli-cache-compatibility)

## Deprecations and announced plans

- [Hermes parser for Flow](references/plugins.md#hermes-parser-for-flow)
- [Asynchronous parser preprocessing](references/plugins.md#asynchronous-parser-preprocessing)

## Common workflows

- Set up [TypeScript configuration files](references/configuration.md#typescript-configuration-files) or [ESM-only shared configuration packages](references/configuration.md#esm-only-shared-configuration-packages).
- Find [optional parsers](references/plugins.md#optional-parsers), or check [configured plugins in file information](references/plugins.md#configured-plugins-in-file-information) and [plugin precedence during parser inference](references/plugins.md#plugin-precedence-during-parser-inference).
- Check [per-file opt-out pragmas](references/cli-and-api.md#per-file-opt-out-pragmas), [cursor offsets with range formatting](references/cli-and-api.md#cursor-offsets-with-range-formatting), or [CLI caching](references/cli-and-api.md#cli-cache).
- Look up [Angular template expressions](references/angular.md#template-expressions) or [code fences in Markdown](references/markdown.md#front-matter-and-code-fences).
