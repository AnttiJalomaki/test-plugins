---
name: eslint-knowledge-patch
description: "ESLint"
---

# ESLint knowledge patch

## References

- [Configuration and Migration](references/configuration-and-migration.md) — support, dependencies, flat config, CLI, and programmatic APIs.
- [Rules, Tests, and Integrations](references/rules-tests-and-integrations.md) — custom rules, parsers, testing, formatters, and core rule behavior.

## Breaking changes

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
- [TypeScript `this` parameters in `max-params`](references/rules-tests-and-integrations.md#typescript-this-parameters-in-max-params)

## Common workflows

- Upgrade ESLint and review [runtime, dependencies, and support](references/configuration-and-migration.md#runtime-dependencies-and-support) and [legacy configuration APIs](references/configuration-and-migration.md#legacy-configuration-apis).
- Set up [flat config and parser options](references/configuration-and-migration.md#flat-config-and-parser-options), including [TypeScript configuration](references/configuration-and-migration.md#jiti-minimum-for-typescript-configuration) and [ignore files](references/configuration-and-migration.md#includeignorefile-from-eslintconfig).
- Use [CLI and programmatic APIs](references/configuration-and-migration.md#cli-and-programmatic-apis), including [programmatic bulk suppressions](references/configuration-and-migration.md#programmatic-bulk-suppressions).
- Maintain [custom rules](references/rules-tests-and-integrations.md#custom-rule-apis), [parsers](references/rules-tests-and-integrations.md#parsers-and-scope-analysis), and [rule tests and formatters](references/rules-tests-and-integrations.md#rule-tests-formatters-and-timing). Check removals of [rule context members](references/rules-tests-and-integrations.md#deprecated-rule-context-members) and [SourceCode methods](references/rules-tests-and-integrations.md#deprecated-sourcecode-methods).
- Check [core rule options and selectors](references/rules-tests-and-integrations.md#core-rule-options-and-selectors), [language and scope checks](references/rules-tests-and-integrations.md#language-and-scope-checks), [function and object checks](references/rules-tests-and-integrations.md#function-and-object-checks), [diagnostic locations](references/rules-tests-and-integrations.md#core-rule-diagnostic-locations), and [autofixes and suggestions](references/rules-tests-and-integrations.md#autofixes-and-suggestions).
