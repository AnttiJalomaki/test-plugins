# Configuration and Migration

## Migrate configuration discovery and ignores

### Legacy configuration is removed

*Source batch: `10.0.0`.*

Migrate `.eslintrc.*` and `.eslintignore` to flat config, and replace `/* eslint-env */` comments, which now produce lint errors. ESLint ignores `ESLINT_USE_FLAT_CONFIG` and removes the CLI flags `--no-eslintrc`, `--env`, `--resolve-plugins-relative-to`, `--rulesdir`, and `--ignore-path`.

### Flat config lookup starts at each linted file

*Source batch: `10.0.0`.*

ESLint searches upward for `eslint.config.*` from each file’s directory, so a single monorepo lint run can use multiple configuration files. Remove the `v10_config_lookup_from_file` flag because this lookup is now the default.

### `includeIgnoreFile` from `eslint/config`

*Source batch: `10.8.1`.*

ESLint 10.4.0 exposes `includeIgnoreFile()` from `eslint/config`. Use it to load an ignore file into flat config.

```js
import { includeIgnoreFile } from "eslint/config";
import { fileURLToPath } from "node:url";

export default [includeIgnoreFile(fileURLToPath(new URL(".gitignore", import.meta.url)))];
```

## Select runtimes and dependency versions

### Node.js version requirements

*Source batch: `10.0.0`.*

ESLint 10 requires Node.js `^20.19.0 || ^22.13.0 || >=24`. Update CI and editor runtimes that use older releases in the Node.js 20 or 22 lines, or any Node.js 21 or 23 release.

### Node.js ICU support

*Source batch: `10.8.1`.*

ESLint 10.5.0 documents ICU support as a Node.js prerequisite. Use a Node.js build with ICU enabled when selecting a custom runtime for ESLint.

### Jiti minimum for TypeScript configuration

*Source batch: `10.0.0`.*

If ESLint loads your TypeScript configuration through `jiti`, use `jiti` 2.2.0 or later.

### Minimum TypeScript version

*Source batch: `10.2.0`.*

The ESLint 10.0.3 documentation specifies TypeScript 5.3 as the minimum supported version for consumers of ESLint’s type definitions.

### @eslint/js peer dependency

*Source batch: `10.2.0`.*

The ESLint 10.0.1 release adds `eslint` as a peer dependency of `@eslint/js`. When installing both packages, use an ESLint version within the preset’s peer dependency range.

### Bundled Espree and ESLint Scope types

*Source batch: `10.0.0`.*

Espree 11.1.0 and ESLint Scope 9.1.0 ship their own type definitions. Migrate from `@types/espree` and `@types/eslint-scope` and check for type differences in integrations.

### Minimum `minimatch` dependency versions

*Source batch: `2026-10-eslint-release-notes`.*

ESLint 10.14.0 raises its `minimatch` dependency floor to `10.2.6` for the brace-expansion security fix. Update any override that pins ESLint's copy below that version.

*Source batch: `2026-11-eslint-release-notes`.*

ESLint 10.15.0 raises its `minimatch` dependency floor to `11.0.1`. Update any override that pins ESLint's copy below that version.

## Configure parser settings, types, and rule options

### Parser options take precedence

*Source batch: `10.8.1`.*

When a parser setting appears in both `languageOptions` and `languageOptions.parserOptions`, the value inside `parserOptions` takes precedence. ESLint 10.5.0 clarifies this in the configuration documentation.

### `ConfigObject` from `eslint/config`

*Source batch: `10.8.1`.*

ESLint 10.8.0 exports `ConfigObject` from `eslint/config` for typing flat config objects.

```ts
import type { ConfigObject } from "eslint/config";

const config: ConfigObject = { rules: { "no-debugger": "error" } };
export default [config];
```

### Serializable rule options

*Source batch: `2026-11-eslint-release-notes`.*

The ESLint 10.15.0 documentation recommends serializable values in rule options. For example, pass a string identifier that a custom rule can resolve to a callback.

## Run the CLI and manage cached results

### Delegated CLI command failures

*Source batch: `10.8.1`.*

ESLint 10.4.1 propagates failures from delegated CLI commands, so calling scripts can detect those failures through ESLint’s exit status.

### Cached results for cross-file rules

*Source batch: `2026-09-eslint-release-notes`.*

With `--cache`, a change in a dependency can leave stale lint results for an unchanged file. Omit `--cache` when you need fresh results from cross-file rules.

## Plan maintenance

### ESLint 9 end of life

*Source batch: `10.0.0`.*

ESLint 9’s end-of-life date is 2026-08-06. Its maintenance window covers only critical fixes, including security fixes, and cross-major compatibility fixes.
