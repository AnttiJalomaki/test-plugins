---
name: eslint-knowledge-patch
description: Use when upgrading to ESLint 10, setting up flat config, or checking version-specific changes to ESLint rules, tests, and integrations.
---

# ESLint knowledge patch

## References

- [Configuration and Migration](references/configuration-and-migration.md)
- [Rules, Tests, and Integrations](references/rules-tests-and-integrations.md)

## ESLint 10 breaking changes

- [Legacy configuration APIs](references/configuration-and-migration.md#legacy-configuration-apis)
- [Changes for rule and parser authors](references/rules-tests-and-integrations.md#eslint-10-changes-for-rule-and-parser-authors)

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

## Deprecations

- [Explicit `radix` settings](references/rules-tests-and-integrations.md#explicit-radix-settings)
- [`countVoidThis` in `max-params`](references/rules-tests-and-integrations.md#typescript-this-parameters-in-max-params)

## Common workflows

- Set parser options, include an ignore file, or type a config object. [Flat config and AST selectors](references/configuration-and-migration.md#flat-config-and-ast-selectors)
- Check runtime and dependency requirements or plan an upgrade. [Migration and runtime requirements](references/configuration-and-migration.md#migration-and-runtime-requirements) · [Release support](references/configuration-and-migration.md#release-support)
- Use bulk suppressions or type the calculated configuration. [CLI and ESLint API](references/configuration-and-migration.md#cli-and-eslint-api)
- Write a custom rule, check test assertions, or adapt a formatter. [Rule metadata and source analysis](references/rules-tests-and-integrations.md#rule-metadata-and-source-analysis) · [Rule testing, formatting, and timing](references/rules-tests-and-integrations.md#rule-testing-formatting-and-timing)
- Check changes to core rule options, reports, and fixes. [Core rule options and diagnostic locations](references/rules-tests-and-integrations.md#core-rule-options-and-diagnostic-locations) · [Scopes, identifiers, and bindings](references/rules-tests-and-integrations.md#scopes-identifiers-and-bindings) · [Control flow and calls](references/rules-tests-and-integrations.md#control-flow-and-calls) · [Objects and functions](references/rules-tests-and-integrations.md#objects-and-functions) · [Autofixes and suggestions](references/rules-tests-and-integrations.md#autofixes-and-suggestions)
