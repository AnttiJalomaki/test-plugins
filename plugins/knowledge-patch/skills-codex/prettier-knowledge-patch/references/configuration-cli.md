# Configuration, installation, and CLI

## Configuration files and EditorConfig

### TypeScript configuration files
Version boundary: Added in 3.5.0

Prettier recognizes `.prettierrc.{ts,mts,cts}` and `prettier.config.{ts,mts,cts}`. At release, native TypeScript support was experimental and required Node.js 22.6.0 or later, with `--experimental-strip-types` on Node.js 22.

```ts
// prettier.config.mts
import type { Config } from "prettier";

export default { singleQuote: true } satisfies Config;
```

Source: <https://prettier.io/blog/2025/02/09/3.5.0>

### JSONC package configuration under Bun
Version boundary: Added in 3.5.0

Prettier can read the `prettier` field from a JSONC `package.json` only when running with Bun 1.2 or later. To format that file, override the default `json-stringify` parser with `jsonc`.

```json
{
  "overrides": [{ "files": "package.json", "options": { "parser": "jsonc" } }]
}
```

Source: <https://prettier.io/blog/2025/02/09/3.5.0>

### ESM-only shared configuration packages
Version boundary: Changed in 3.0.3

Prettier can load a shared config package whose export is available to ESM imports and whose `exports` omit both the `require` and `default` conditions. Prettier 3.0.2 could fail with `ERR_PACKAGE_PATH_NOT_EXPORTED` for such a package.

Source: <https://raw.githubusercontent.com/prettier/prettier/main/CHANGELOG.md>

### EditorConfig lookup in Git worktrees and submodules
Version boundary: Changed in 3.9.0

A `.git` file now marks the project root for EditorConfig lookup, just as a `.git` directory does. Prettier stops looking for `.editorconfig` above a Git worktree or submodule root.

Source: <https://prettier.io/blog/2026/06/27/3.9.0>

### EditorConfig unlimited print width
Version boundary: Changed in 2.8.5

Prettier interprets `max_line_length = off` in `.editorconfig` as `printWidth: Infinity`. Prettier-specific configuration can still override the width.

Source: <https://raw.githubusercontent.com/prettier/prettier/main/CHANGELOG.md>

## Installation and entrypoints

### Yarn Plug'n'Play installation
Version boundary: Changed in 3.0.3

Yarn Plug'n'Play needs Prettier 3 to be unplugged because Prettier uses dynamic imports. Prettier declares `preferUnplugged: true` so Yarn installs it unplugged by default.

Source: <https://raw.githubusercontent.com/prettier/prettier/main/CHANGELOG.md>

### CommonJS entrypoint
Version boundary: Changed in 3.5.0 and 3.5.2

Prettier 3.5.0 added the `module-sync` export condition so `require("prettier")` could load the ESM entrypoint on compatible Node.js versions. Prettier 3.5.2 removed the condition and restored the CommonJS entrypoint because the change caused problems when both CommonJS and ESM plugins imported built-in plugins.

Source: <https://raw.githubusercontent.com/prettier/prettier/main/CHANGELOG.md>

## Parser inference and editor integration

### Parser inference for `tsconfig.json`
Version boundary: Changed in 3.2.5

Prettier infers `json` for `tsconfig.json`, reverting the `jsonc` inference introduced in 3.2.3. To keep using `jsonc`, which adds trailing commas by default, add this override to `.prettierrc`.

```json
{
  "overrides": [{ "files": ["tsconfig.json", "jsconfig.json"], "options": { "parser": "jsonc" } }]
}
```

Source: <https://raw.githubusercontent.com/prettier/prettier/main/CHANGELOG.md>

### JavaScript inference for `.frag` files
Version boundary: Changed in 3.6.0

Prettier no longer infers JavaScript for `.frag` files except `*.start.frag`, `*.end.frag`, `start.frag`, and `end.frag`. Use an `overrides` entry with `parser: "babel"` for other `.frag` files that contain JavaScript.

Source: <https://prettier.io/blog/2025/06/23/3.6.0>

### Parser inference for `.eslintrc`
Version boundary: Changed in 3.10.2

Prettier stops inferring YAML for the bare `.eslintrc` filename. `prettier --file-info .eslintrc` now reports `"inferredParser": null`.

Source: <https://raw.githubusercontent.com/prettier/prettier/main/CHANGELOG.md>

### Visual Studio Code language IDs
Version boundary: Added in 3.5.1

Prettier supports the `dockercompose` and `github-actions-workflow` language IDs in Visual Studio Code.

Source: <https://raw.githubusercontent.com/prettier/prettier/main/CHANGELOG.md>

## CLI checking and skipping files

### CLI exit status for parser inference errors
Version boundary: Changed in 3.6.0

`prettier --check` exits with status `2` when it cannot infer a parser for an explicitly passed file, a case that previously returned `0`.

Source: <https://prettier.io/blog/2025/06/23/3.6.0>

### Explicit symlinks on the CLI
Version boundary: Changed in 3.1.1

Use `--no-error-on-unmatched-pattern` to skip explicitly passed symlinks without an error, as in `prettier --no-error-on-unmatched-pattern link.js`. Prettier 3 stopped following symlinks.

Source: <https://raw.githubusercontent.com/prettier/prettier/main/CHANGELOG.md>

### Per-file opt-out pragmas
Version boundary: Added in 3.6.0

With `checkIgnorePragma: true` in configuration or the API, or `--check-ignore-pragma` on the CLI, a top-of-file comment such as `/** @noformat */` or `/** @noprettier */` skips formatting when the parser supports the feature. Most built-in parsers support it, and language plugins can implement support.

Source: <https://prettier.io/blog/2025/06/23/3.6.0>

## CLI caching

### CLI cache compatibility
Version boundary: Changed in 3.5.1

Prettier 3.5.0 changed the CLI cache format and crashes if it reads a cache file written by an older version. Prettier 3.5.1 fixes the crash.

Source: <https://raw.githubusercontent.com/prettier/prettier/main/CHANGELOG.md>

### CLI cache directory creation
Version boundary: Changed in 3.7.0

Running `prettier .` without `--cache` no longer creates an empty `node_modules/.cache/` directory.

Source: <https://prettier.io/blog/2025/11/27/3.7.0>

### Content-based CLI caching
Version boundary: Changed in 3.9.0

With `--cache --cache-strategy content`, Prettier compares file contents again, so a change can invalidate the cache even when the file size stays the same.

Source: <https://prettier.io/blog/2026/06/27/3.9.0>
