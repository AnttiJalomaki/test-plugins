# Configuration and Migration

- [Migration and deprecated configuration](#migration-and-deprecated-configuration)
- [Configuration discovery and inheritance](#configuration-discovery-and-inheritance)
- [File selection and VCS ignores](#file-selection-and-vcs-ignores)
- [Lint configuration, levels, and domains](#lint-configuration-levels-and-domains)

## Migration and deprecated configuration

### ESLint migration

(1.7-guide) `biome migrate eslint` supports flat and legacy configurations, including legacy `extends` and `.eslintignore`. It needs Node.js to resolve plugins and extended configurations, and YAML input is unsupported.

`--write` can overwrite existing Biome settings, including setting `linter.rules.recommended` to `false`. Use `--include-inspired` to migrate rules whose Biome counterparts are similar rather than equivalent.

```sh
biome migrate eslint --write --include-inspired
```

(1.8.0) `biome migrate eslint` reads `eslintIgnore` in `package.json` and attempts to translate ESLint's gitignore-style patterns. For example, it translates `/src` to `./src`.

(2026-10-biomejs-biome-release-notes) `biome migrate eslint` supports the `react/self-closing-comp` and `react/no-render-return-value` rules.

### Prettier migration

(1.7-guide) `biome migrate prettier --write` maps Prettier's `overrides[].files` to Biome's `overrides[].include` and attempts to translate `.prettierignore` globs. JavaScript configurations require Node.js. JSON5, TOML, and YAML input are unsupported.

```json
{
  "overrides": [
    { "include": ["*.json"], "formatter": { "indentWidth": 2 } }
  ]
}
```

(2026-10-biomejs-biome-release-notes) `biome migrate prettier` maps `bracketSpacing` to `formatter.bracketSpacing` at the top level and in overrides, so the migrated setting applies to JSON and GraphQL as well as JavaScript.

```json
{ "formatter": { "bracketSpacing": false } }
```

Starting in 1.6.2, migrating Prettier's `"endOfLine": "auto"` maps to LF in Biome v1.

(2026-11-biomejs-biome-release-notes) `biome migrate prettier` writes `markdown.parser.frontmatter: true` so migrated projects parse YAML frontmatter as Prettier does.

### Configuration migration

In 1.1.0, `biome migrate --write` creates `biome.json` from `rome.json` and keeps the original file. Configuration lookup gives `biome.json` priority. In 1.5.0, `biome migrate` also updates an outdated `$schema`.

### Scanner-ignore migration

(2.3.0) `files.experimentalScannerIgnores` is deprecated. Run `biome migrate --write` after upgrading to migrate the configuration to force-ignore patterns in `files.includes`.

### Linter rule presets

(2.5-guide) Use `linter.rules.preset: "all"` to enable all rules outside the nursery. The top-level `linter.rules.recommended` flag is deprecated. Run `biome migrate --write` to migrate, for example from `recommended: true` to the following preset.

```json
{ "linter": { "rules": { "preset": "recommended" } } }
```

### Indentation option rename

In 1.3.0, use `indentWidth` in `formatter`, `javascript.formatter`, and `json.formatter` in place of `indentSize`. The corresponding flags are `--indent-width`, `--javascript-formatter-indent-width`, and `--json-formatter-indent-width`.

### Trailing-comma option rename

(1.8.0) Use `javascript.formatter.trailingCommas` and `--trailing-commas`. Their singular forms are deprecated.

### Binary override

From 1.3.0, set `BIOME_BINARY` to select the binary to run. This replaces the deprecated `ROME_BINARY` variable.

## Configuration discovery and inheritance

### Hidden and user-level configuration files

(2.4-guide) Biome checks for `biome.json`, `biome.jsonc`, `.biome.json`, and `.biome.jsonc` in that order within each directory. Discovery checks the working directory, its parents, and then the user config location. On Linux this uses `$XDG_CONFIG_HOME` with `~/.config/biome` as the fallback. On macOS use `~/Library/Application Support/biome`. On Windows use `%APPDATA%\biome\config`.

### Configuration paths

(1.7-guide) Both `--config-path` and `BIOME_CONFIG_PATH` now accept a configuration file path as well as a directory.

```sh
biome format --config-path=./config/biome.json ./src
```

Biome 1.4.0 adds `--config-path` to `biome lsp-proxy` and `biome start`. Pass a configuration directory with `biome lsp-proxy --config-path=./config` to load `./config/biome.json`.

### Shared and nested configurations

(2.0-guides) A nested package configuration needs `"root": false` unless it uses `"extends": "//"`, which inherits the monorepo root configuration and implies `root: false`. Biome applies package settings when run from either the monorepo root or a package.

```json
{ "extends": "//", "formatter": { "enabled": false } }
```

(2.1.0) When a configuration uses `extends`, the consuming configuration determines its own root status. The extended configuration’s `root` field is ignored.

(1.7.0) `extends` accepts JSONC config files. For configuration exported by a package, resolution starts at the CLI working directory or the language server's project root.

```json
{ "extends": ["./config/base.jsonc"] }
```

(2.0-guides) In an `extends` array, local file references resolve from the directory of the consuming configuration. Later entries override earlier ones, and local settings apply last. Shared files cannot extend other files in turn. Paths inside a shared config, such as `files.includes` globs, also resolve from the consuming configuration, so the same `src/**` glob can target each package's own source tree.

### Overrides and their matching scope

(2.0-guides) The configuration reference specifies that the first matching `overrides[].includes` entry supplies the overrides for a file. Place narrower entries first and include any shared settings they need.

```json
{
  "overrides": [
    { "includes": ["src/legacy/**"], "formatter": { "lineWidth": 120 } },
    { "includes": ["src/**"], "formatter": { "lineWidth": 100 } }
  ]
}
```

**Overlapping overrides in 1.8.2** (1.8.0) Matching overrides accumulate. If one override sets `noDebugger` to `"warn"` and a later matching override leaves it unset, the first override's setting survives even when the base configuration sets the rule to `"off"`.

(1.9.0) A configuration that uses `extends` keeps the shared `overrides` entries and appends its local entries to them. ESLint and Prettier migrations also preserve override entries already in the Biome configuration.

### EditorConfig

(1.9-guide) Enable `formatter.useEditorconfig` to read the project-root `.editorconfig`. Explicit Biome settings take precedence.

```json
{ "formatter": { "useEditorconfig": true } }
```

(1.9.0) `biome ci` applies opted-in EditorConfig settings starting in 1.9.1. From 1.9.2 the language server applies the settings when formatting and reloads them when `.editorconfig` changes.

(2026-11-biomejs-biome-release-notes) Numeric ranges in `.editorconfig` section names accept negative endpoints. For example, `[{-3..3}]` matches filenames from `-3` through `3`.

## File selection and VCS ignores

### Ordered includes and tool scopes

(2.0-guides) Use `files.includes` for the overall set of files. A leading `!` excludes matches after a positive pattern, and a later positive pattern can add them back. Use `src/**` to include a directory tree and `!dist` to exclude a directory and its contents. A recursive `**` must occupy an entire path segment.

The `formatter.includes`, `linter.includes`, and `assist.includes` lists narrow the set selected by `files.includes`. Here, linting is limited to `src` and skips `.test.js` files except `smoke.test.js`.

```json
{
  "files": { "includes": ["src/**", "scripts/**"] },
  "linter": { "includes": ["src/**", "!**/*.test.js", "**/smoke.test.js"] }
}
```

### Project-root exclusions

(2026-10-biomejs-biome-release-notes) When you check the project root, `files.includes` exclusions stop at that root. An exclusion that matches a parent directory no longer skips the entire project.

### Ignored nested configuration files

(2.1.0) The scanner skips nested configuration files explicitly ignored by the root configuration.

### Project-aware initialization

(2.3.0) `biome init` enables Git VCS integration with `vcs.useIgnoreFile: true` when it finds a supported ignore file. It adds a force-ignore pattern when it detects a `dist/` directory.

### VCS ignore sources and matching

(2026-11-biomejs-biome-release-notes) Biome combines coexisting `.gitignore` and `.ignore` rules, respects nested ignore precedence, and reloads the rules when ignore files change. Matching uses logical paths for symlinked and external inputs and normalizes stdin paths.

(2.5-guide) With `vcs.useIgnoreFile` enabled, `.git/info/exclude` is respected alongside `.gitignore`, including in linked worktrees.

**Git ignore file lookup in 2.4.8** (2.4.0) When `vcs.root` is set, Biome looks for `.gitignore` relative to that root.

Starting in 1.5.0, the CLI also considers `.gitignore` in the user's home directory when it exists.

### Legacy file selection

Starting in 1.5.2, a file must pass both global and tool-level filters. An omitted `include` includes all files at that level, `overrides` only change settings for selected files, and a tool's `include` cannot bring back a file excluded by `files.ignore`. Starting in 1.6.0, use `files.ignore` to skip traversing an entire directory, since `files.include` alone still lets Biome walk unselected directories.

```json
{ "files": { "include": ["src"], "ignore": ["src/generated"] } }
```

In 1.5.0, `include` and `ignore` accept gitignore-style patterns. Use a leading `!` in an ignore pattern to allow a matching file through.

```json
{ "files": { "ignore": ["**/*.generated.js", "!**/fixture.generated.js"] } }
```

### Protected files and project manifests

(2026-10-biomejs-biome-release-notes) Biome 2.6.4 protects `pnpm-lock.yaml` from processing.

Biome 1.6.0 can format `composer.json`, `deno.json`, `jsconfig.json`, `package.json`, and `tsconfig.json`. Add a file to `files.ignore` if another tool formats it. `composer.lock`, `npm-shrinkwrap.json`, `package-lock.json`, and `yarn.lock` retain their built-in protection.

### Unknown files and empty runs

Use `files.ignoreUnknown: true` or `--files-ignore-unknown` to suppress diagnostics for unsupported files, which 1.5.0 reports as warnings by default. Use `--no-errors-on-unmatched` to permit a run that processes zero files.

```sh
biome format --files-ignore-unknown=true --no-errors-on-unmatched ./src
```

## Lint configuration, levels, and domains

### Rule object levels

(2.5.1) When you configure a lint rule as an object, include its `level`. Biome now rejects rule objects with a missing level.

```json
{
  "linter": { "rules": { "correctness": { "noUnusedVariables": { "level": "warn" } } } }
}
```

(1.7.0) A rule with no options accepts an object containing just `level`.

```json
{ "linter": { "rules": { "style": { "noDefaultExport": { "level": "off" } } } } }
```

### Group severity and recommended rules

(2.0-guides) A group under `linter.rules` accepts `"on"` to enable its rules at their individual default severities, `"off"` to disable the group, or `"info"`, `"warn"`, or `"error"` to assign a uniform severity. On stable builds, use `nursery: { "recommended": true }` to opt into recommended nursery rules even when the top-level recommended set is enabled.

```json
{ "linter": { "rules": { "a11y": "warn", "nursery": { "recommended": true } } } }
```

(1.7.0) Set the group's `all` to `false` to disable its recommended rules with the top-level `recommended` setting set to `true` or omitted.

```json
{ "linter": { "rules": { "recommended": true, "suspicious": { "all": false } } } }
```

Starting in 1.5.3, a lint override enables the recommended preset only when the override requests it. In 1.6.4, an explicitly enabled rule can run even when its group's `recommended` or `all` is `false`.

```json
{ "linter": { "rules": { "suspicious": { "all": false, "noDebugger": "error" } } } }
```

### Per-rule fix policy

(1.8.0) Set `fix` alongside a rule's `level` to classify its code action as `safe` or `unsafe`, or set it to `none` to suppress the action.

```json
{ "linter": { "rules": { "style": { "useTemplate": { "level": "warn", "fix": "safe" } } } } }
```

### Informational lint severity

(1.8.0) A rule can use `"info"` as its severity, for example `"noDebugger": "info"`. Informational diagnostics leave the exit status unaffected, including when `--error-on-warnings` is set.

### Domain activation

(2.0-guides) Set a domain under `linter.domains` to `"recommended"` for its recommended rules outside the nursery, `"all"` for all of its rules including nursery rules, or `"none"` to disable it. Declared dependencies can activate domains automatically. For example, `react` activates with React 16 or newer, `next` with Next.js 14 or newer, `vue` with Vue 3 or newer, and `test` with `jest` ≥26, `mocha` ≥8, `ava` ≥2, or `vitest` ≥1. The test domain recognizes globals such as `describe`, `it`, and `expect`. The `playwright` domain activates with `@playwright/test` ≥1 and recognizes `test` and `expect`. React and Solid domain rules can conflict.

```json
{ "linter": { "domains": { "react": "recommended", "solid": "none" } } }
```

(2.4.0) From 2.4.7, dependency detection can activate domains even when `linter.domains` is configured. From 2.4.9, setting a whole group such as `linter.rules.correctness` to `"error"` enables its domain-specific rules only if the corresponding domain or the individual rule is also enabled.
