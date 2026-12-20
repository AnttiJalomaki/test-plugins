# Configuration and Migration

## Migration and runtime requirements

### Legacy configuration APIs
Version boundary: Removed in 10.0.0

`loadESLint()` always returns `ESLint`, and `new Linter({ configType: "eslintrc" })` throws because `"flat"` is the only supported value. `Linter` drops `defineParser()`, `defineRule()`, `defineRules()`, and `getRules()`, while `eslint/use-at-your-own-risk` drops `LegacyESLint` and `FileEnumerator` and its `shouldUseFlatConfig()` always returns `true`.

Source: <https://eslint.org/blog/2026/02/eslint-v10.0.0-released/>

### Jiti minimum for TypeScript configuration
Version boundary: Changed in 10.0.0

When loading TypeScript configuration files with Jiti, ESLint requires `jiti` 2.2.0 or later.

Source: <https://eslint.org/blog/2026/02/eslint-v10.0.0-released/>

### Node.js ICU support
Version boundary: unversioned, documented as of 2026-08-19

Node.js must be built with ICU support to run ESLint.

Source: <https://github.com/eslint/eslint/releases?page=1>

### Minimum supported TypeScript version
Version boundary: unversioned, documented as of 2026-08-19

The documented minimum supported TypeScript version is 5.3.

Source: <https://github.com/eslint/eslint/releases?page=2>

### `@eslint/js` peer dependency
Version boundary: Added in ESLint 10.0.1

`@eslint/js` declares `eslint` as a peer dependency.

Source: <https://github.com/eslint/eslint/releases?page=2>

### Minimum `minimatch` version
Version boundary: Changed in 10.14.0

ESLint raises its minimum `minimatch` dependency to `10.2.6` to avoid a vulnerability in brace expansion.

Source: <https://github.com/eslint/eslint/releases/tag/v10.14.0>

### Minimum `minimatch` version
Version boundary: Changed in 10.15.0

ESLint requires `minimatch` 11.0.1 or later.

Source: <https://github.com/eslint/eslint/releases/tag/v10.15.0>

## Flat config and AST selectors

### Parser option precedence
Version boundary: unversioned, documented as of 2026-08-19

When the same setting is supplied both ways, `languageOptions.parserOptions` takes precedence over `languageOptions`.

Source: <https://github.com/eslint/eslint/releases?page=1>

### `includeIgnoreFile` from `eslint/config`
Version boundary: Added in 10.4.0

Import `includeIgnoreFile` from `eslint/config` to include an ignore file in flat config.

```js
import { fileURLToPath } from "node:url";
import { includeIgnoreFile } from "eslint/config";

export default [
  includeIgnoreFile(fileURLToPath(new URL(".gitignore", import.meta.url))),
];
```

Source: <https://github.com/eslint/eslint/releases?page=1>

### `ConfigObject` from `eslint/config`
Version boundary: Added in 10.8.0

Use `import type { ConfigObject } from "eslint/config"` to type an individual flat config object.

Source: <https://github.com/eslint/eslint/releases?page=1>

### `:is()` alias in AST selectors
Version boundary: unversioned, documented as of 2026-08-19

Use `:is()` as an alias for `:matches()` to match any of several AST selectors. This config reports both `for…in` and `for…of` loops.

```js
export default [{
  rules: {
    "no-restricted-syntax": ["error", ":is(ForInStatement, ForOfStatement)"],
  },
}];
```

Source: <https://github.com/eslint/eslint/releases?page=2>

### Serializable rule options
Version boundary: unversioned, documented as of 2026-11-27

ESLint's documentation discourages non-serializable values in rule options.

Source: <https://github.com/eslint/eslint/releases/tag/v10.15.0>

## CLI and ESLint API

### Programmatic bulk suppressions
Version boundary: Added in 10.1.0

ESLint's programmatic API now supports bulk suppressions.

Source: <https://github.com/eslint/eslint/releases?page=2>

### Delegated command failures
Version boundary: Changed in 10.4.1

ESLint's CLI propagates failures from commands it delegates to.

Source: <https://github.com/eslint/eslint/releases?page=1>

### `ESLint.CalculatedConfig` type
Version boundary: Added in 10.16.0

Use `ESLint.CalculatedConfig` for the calculated configuration from `ESLint#calculateConfigForFile()`.

```ts
import { ESLint } from "eslint";

const config: ESLint.CalculatedConfig | undefined =
  await new ESLint().calculateConfigForFile("src/index.js");
```

Source: <https://github.com/eslint/eslint/releases/tag/v10.16.0>

## Release support

### ESLint 9 maintenance deadline
Version boundary: unversioned, documented as of 2026-02-06

ESLint 9.x reaches end of life on 2026-08-06. For continued support after that date, upgrade or consider long-term support options.

Source: <https://eslint.org/version-support/>

### ESLint release status and commercial support
Version boundary: unversioned, documented as of 2026-12-21

ESLint 10.x is the current release line, with maintenance and end-of-life dates listed as TBD. For end-of-life release lines, including `v9.0.0` through `v9.39.5`, commercial support provides drop-in replacements kept up to date for security and compliance issues.

Source: <https://eslint.org/version-support/>
