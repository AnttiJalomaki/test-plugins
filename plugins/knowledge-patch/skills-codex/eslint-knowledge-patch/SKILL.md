---
name: eslint-knowledge-patch
description: "ESLint"
---

# ESLint knowledge patch

Load this skill when upgrading to ESLint 10, working with flat config, checking core rule behavior, or maintaining custom rules, tests, and integrations.

## References

- [Configuration and Migration](references/configuration-and-migration.md) covers release support, dependencies, flat config, the CLI, and programmatic linting.
- [Rules, Tests, and Integrations](references/rules-tests-and-integrations.md) covers core rules, custom rules and tests, parsers, analysis, and formatters.

## Breaking changes and deprecations

### Supported Node.js versions
Version boundary: Changed in 10.0.0

ESLint requires Node.js `^20.19.0 || ^22.13.0 || >=24`.

Source: <https://eslint.org/blog/2026/02/eslint-v10.0.0-released/>

### Legacy configuration files, flags, and comments
Version boundary: Removed in 10.0.0

ESLint no longer honors `.eslintrc.*`, `.eslintignore`, or `ESLINT_USE_FLAT_CONFIG`, and the CLI no longer accepts `--no-eslintrc`, `--env`, `--resolve-plugins-relative-to`, `--rulesdir`, or `--ignore-path`. ESLint reports `/* eslint-env */` comments as errors.

Source: <https://eslint.org/blog/2026/02/eslint-v10.0.0-released/>

### Configuration lookup starts at each linted file
Version boundary: Changed in 10.0.0

ESLint starts searching for `eslint.config.*` in the directory of each linted file, so a single run can use multiple configuration files. This is the default behavior and the `v10_config_lookup_from_file` flag has been removed.

Source: <https://eslint.org/blog/2026/02/eslint-v10.0.0-released/>

### Legacy configuration APIs
Version boundary: Removed in 10.0.0

`loadESLint()` always returns `ESLint`, and `new Linter({ configType: "eslintrc" })` throws because `"flat"` is the only supported value. `Linter` drops `defineParser()`, `defineRule()`, `defineRules()`, and `getRules()`, while `eslint/use-at-your-own-risk` drops `LegacyESLint` and `FileEnumerator` and its `shouldUseFlatConfig()` always returns `true`.

Source: <https://eslint.org/blog/2026/02/eslint-v10.0.0-released/>

### Diagnostic node-type fields
Version boundary: Removed in 10.0.0

Lint results no longer expose `LintMessage.nodeType`, and `RuleTester` error expectations no longer support `TestCaseError.type`.

Source: <https://eslint.org/blog/2026/02/eslint-v10.0.0-released/>

### Deprecated rule context members
Version boundary: Removed in 10.0.0

Replace `context.getCwd()`, `getFilename()`, `getPhysicalFilename()`, and `getSourceCode()` with `context.cwd`, `context.filename`, `context.physicalFilename`, and `context.sourceCode`, respectively. Replace `context.parserOptions` with `context.languageOptions` or `context.languageOptions.parserOptions` as appropriate, and remove uses of `context.parserPath`, which has no replacement.

Source: <https://eslint.org/blog/2026/02/eslint-v10.0.0-released/>

### Deprecated `SourceCode` methods
Version boundary: Removed in 10.0.0

Replace `getTokenOrCommentBefore(node)` and `getTokenOrCommentAfter(node)` with `getTokenBefore(node, { includeComments: true })` and `getTokenAfter(node, { includeComments: true })`. Use `isSpaceBetween()` in place of `isSpaceBetweenTokens()` and remove uses of `getJSDocComment()`, which has no replacement.

Source: <https://eslint.org/blog/2026/02/eslint-v10.0.0-released/>

### Explicit `radix` settings
Version boundary: Deprecated in 10.0.0

The `radix` rule deprecates the explicit option values `"always"` and `"as-needed"`.

Source: <https://eslint.org/blog/2026/02/eslint-v10.0.0-released/>

## Common workflows

- Check [release support and dependencies](references/configuration-and-migration.md#release-support-and-dependencies) when planning an upgrade.
- Use the [flat config reference](references/configuration-and-migration.md#flat-config) when including an ignore file, typing config, or checking parser option precedence.
- Check [CLI and programmatic linting](references/configuration-and-migration.md#cli-and-programmatic-linting) for bulk suppressions and delegated command failures.
- Check [rule options and selectors](references/rules-tests-and-integrations.md#rule-options-and-selectors) when configuring core rules and [autofixes, suggestions, and diagnostics](references/rules-tests-and-integrations.md#autofixes-suggestions-and-diagnostics) when evaluating their output.
- See [custom rules and tests](references/rules-tests-and-integrations.md#custom-rules-and-tests) for rule metadata, source access, and `RuleTester` assertions.
