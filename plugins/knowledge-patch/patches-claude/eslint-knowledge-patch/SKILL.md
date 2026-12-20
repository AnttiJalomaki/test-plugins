---
name: eslint-knowledge-patch
description: >-
  Use when migrating to ESLint 10 or checking version-specific changes to
  ESLint configuration, rules, tests, and integrations through 10.16.0.
---

# ESLint knowledge patch

## References

- [Configuration and Migration](references/configuration-and-migration.md)
- [Rules, Tests, and Integrations](references/rules-tests-and-integrations.md)

## Breaking changes

### Supported Node.js versions
Version boundary: Changed in 10.0.0

ESLint requires Node.js `^20.19.0 || ^22.13.0 || >=24`.

Source: <https://eslint.org/blog/2026/02/eslint-v10.0.0-released/>

### Configuration lookup starts at each linted file
Version boundary: Changed in 10.0.0

ESLint starts searching for `eslint.config.*` in the directory of each linted file, so a single run can use multiple configuration files. This is the default behavior and the `v10_config_lookup_from_file` flag has been removed.

Source: <https://eslint.org/blog/2026/02/eslint-v10.0.0-released/>

### Legacy configuration files, flags, and comments
Version boundary: Removed in 10.0.0

ESLint no longer honors `.eslintrc.*`, `.eslintignore`, or `ESLINT_USE_FLAT_CONFIG`, and the CLI no longer accepts `--no-eslintrc`, `--env`, `--resolve-plugins-relative-to`, `--rulesdir`, or `--ignore-path`. ESLint reports `/* eslint-env */` comments as errors.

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

## Deprecations

### Explicit `radix` settings
Version boundary: Deprecated in 10.0.0

The `radix` rule deprecates the explicit option values `"always"` and `"as-needed"`.

Source: <https://eslint.org/blog/2026/02/eslint-v10.0.0-released/>

### TypeScript `this` parameters in `max-params`
Version boundary: Added in 10.0.0

Use `"max-params": ["error", { max: 2, countThis: "never" }]` to exclude any TypeScript `this` parameter when counting parameters. The new `countThis` option supersedes the deprecated `countVoidThis`.

Source: <https://eslint.org/blog/2026/02/eslint-v10.0.0-released/>

## Common workflows

- [Check version support and dependencies](references/configuration-and-migration.md#check-version-support-and-dependencies).
- [Write flat config](references/configuration-and-migration.md#write-flat-config).
- [Use the CLI and programmatic API](references/configuration-and-migration.md#use-the-cli-and-programmatic-api).
- [Declare rule metadata and options](references/rules-tests-and-integrations.md#declare-rule-metadata-and-options) and [work with source, scope, and code paths](references/rules-tests-and-integrations.md#work-with-source-scope-and-code-paths).
- [Test rules and integrate lint results](references/rules-tests-and-integrations.md#test-rules-and-integrate-lint-results).
- Review core rule behavior for [identifiers, scope, and TypeScript](references/rules-tests-and-integrations.md#check-identifiers-scope-and-typescript), [control flow and callbacks](references/rules-tests-and-integrations.md#check-control-flow-and-callbacks), [calls and expressions](references/rules-tests-and-integrations.md#check-calls-and-expressions), and [properties and function names](references/rules-tests-and-integrations.md#check-properties-and-function-names).
- [Review fixes and suggestions](references/rules-tests-and-integrations.md#review-fixes-and-suggestions).
