# Configuration and Migration

## Migrate configurations and deprecated options

### Configuration migration

(biome-changelog-v1-part-002)

In 1.1.0, `biome migrate --write` creates `biome.json` from `rome.json` and keeps the original file. Configuration lookup gives `biome.json` priority. In 1.5.0, `biome migrate` also updates an outdated `$schema`.

### ESLint configuration migration

(1.7-guide)

`biome migrate eslint` supports flat and legacy configurations, including legacy `extends` and `.eslintignore`. It needs Node.js to resolve plugins and extended configurations, and YAML input is unsupported.

`--write` can overwrite existing Biome settings, including setting `linter.rules.recommended` to `false`. Use `--include-inspired` to migrate rules whose Biome counterparts are similar rather than equivalent.

```sh
biome migrate eslint --write --include-inspired
```

### ESLint package-level ignores

(1.8.0)

`biome migrate eslint` reads `eslintIgnore` in `package.json` and attempts to translate ESLint's gitignore-style patterns. For example, it translates `/src` to `./src`.

### React rule migration from ESLint

(2026-10-biomejs-biome-release-notes)

`biome migrate eslint` supports the `react/self-closing-comp` and `react/no-render-return-value` rules.

### Prettier overrides and ignore patterns

(1.7-guide)

`biome migrate prettier --write` maps Prettier's `overrides[].files` to Biome's `overrides[].include` and attempts to translate `.prettierignore` globs. JavaScript configurations require Node.js. JSON5, TOML, and YAML input are unsupported.

```json
{
  "overrides": [
    { "include": ["*.json"], "formatter": { "indentWidth": 2 } }
  ]
}
```

### Prettier line endings

(biome-changelog-v1-part-001)

Starting in 1.6.2, migrating Prettier's `"endOfLine": "auto"` maps to LF in Biome v1.

### Prettier bracket spacing migration

(2026-10-biomejs-biome-release-notes)

`biome migrate prettier` maps `bracketSpacing` to `formatter.bracketSpacing` at the top level and in overrides, so the migrated setting applies to JSON and GraphQL as well as JavaScript.

```json
{ "formatter": { "bracketSpacing": false } }
```

### Prettier migration of Markdown frontmatter

(2026-11-biomejs-biome-release-notes)

`biome migrate prettier` writes `markdown.parser.frontmatter: true` so migrated projects parse YAML frontmatter as Prettier does.

### Binary override

(biome-changelog-v1-part-002)

From 1.3.0, set `BIOME_BINARY` to select the binary to run. This replaces the deprecated `ROME_BINARY` variable.

### Indentation option rename

(biome-changelog-v1-part-002)

In 1.3.0, use `indentWidth` in `formatter`, `javascript.formatter`, and `json.formatter` in place of `indentSize`. The corresponding flags are `--indent-width`, `--javascript-formatter-indent-width`, and `--json-formatter-indent-width`.

### Trailing-comma option rename

(1.8.0)

Use `javascript.formatter.trailingCommas` and `--trailing-commas`. Their singular forms are deprecated.

### Legacy line-ending option

(biome-changelog-v1-part-002)

Version 1.4.0 introduces line-ending control under `formatter.lineFeed` and the `biome format --line-feed` option.

### Scanner-ignore migration

(2.3.0)

`files.experimentalScannerIgnores` is deprecated. Run `biome migrate --write` after upgrading to migrate the configuration to force-ignore patterns in `files.includes`.

### Linter rule presets

(2.5-guide)

Use `linter.rules.preset: "all"` to enable all rules outside the nursery. The top-level `linter.rules.recommended` flag is deprecated. Run `biome migrate --write` to migrate, for example from `recommended: true` to the following preset.

```json
{ "linter": { "rules": { "preset": "recommended" } } }
```

### Rule objects: level-only syntax and required levels

(1.7.0)

A rule with no options accepts an object containing just `level`.

```json
{ "linter": { "rules": { "style": { "noDefaultExport": { "level": "off" } } } } }
```

(2.5.1)

When you configure a lint rule as an object, include its `level`. Biome now rejects rule objects with a missing level.

```json
{
  "linter": { "rules": { "correctness": { "noUnusedVariables": { "level": "warn" } } } }
}
```

## Locate and share configuration

### Configuration paths for CLI and daemon commands

(1.7-guide)

Both `--config-path` and `BIOME_CONFIG_PATH` now accept a configuration file path as well as a directory.

```sh
biome format --config-path=./config/biome.json ./src
```

(biome-changelog-v1-part-002)

Biome 1.4.0 adds `--config-path` to `biome lsp-proxy` and `biome start`. Pass a configuration directory with `biome lsp-proxy --config-path=./config` to load `./config/biome.json`.

### Shared and JSONC configuration

(1.7.0)

`extends` accepts JSONC config files. For configuration exported by a package, resolution starts at the CLI working directory or the language server's project root.

```json
{ "extends": ["./config/base.jsonc"] }
```

### Nested configurations in monorepos

(2.0-guides)

A nested package configuration needs `"root": false` unless it uses `"extends": "//"`, which inherits the monorepo root configuration and implies `root: false`. Biome applies package settings when run from either the monorepo root or a package.

```json
{ "extends": "//", "formatter": { "enabled": false } }
```

### Paths in shared configurations

(2.0-guides)

In an `extends` array, local file references resolve from the directory of the consuming configuration. Later entries override earlier ones, and local settings apply last. Shared files cannot extend other files in turn. Paths inside a shared config, such as `files.includes` globs, also resolve from the consuming configuration, so the same `src/**` glob can target each package's own source tree.

### Root flags in shared configurations

(2.1.0)

When a configuration uses `extends`, the consuming configuration determines its own root status. The extended configuration’s `root` field is ignored.

### Hidden and user-level configuration files

(2.4-guide)

Biome checks for `biome.json`, `biome.jsonc`, `.biome.json`, and `.biome.jsonc` in that order within each directory. Discovery checks the working directory, its parents, and then the user config location. On Linux this uses `$XDG_CONFIG_HOME` with `~/.config/biome` as the fallback. On macOS use `~/Library/Application Support/biome`. On Windows use `%APPDATA%\biome\config`.

## Apply overrides

### Overlapping overrides in 1.8.2

(1.8.0)

Matching overrides accumulate. If one override sets `noDebugger` to `"warn"` and a later matching override leaves it unset, the first override's setting survives even when the base configuration sets the rule to `"off"`.

### Inherited overrides

(1.9.0)

A configuration that uses `extends` keeps the shared `overrides` entries and appends its local entries to them. ESLint and Prettier migrations also preserve override entries already in the Biome configuration.

### First matching override

(2.0-guides)

The configuration reference specifies that the first matching `overrides[].includes` entry supplies the overrides for a file. Place narrower entries first and include any shared settings they need.

```json
{
  "overrides": [
    { "includes": ["src/legacy/**"], "formatter": { "lineWidth": 120 } },
    { "includes": ["src/**"], "formatter": { "lineWidth": 100 } }
  ]
}
```

## Select files and control traversal

### Biome 1.x file selection

(biome-changelog-v1-part-001)

Starting in 1.5.2, a file must pass both global and tool-level filters. An omitted `include` includes all files at that level, `overrides` only change settings for selected files, and a tool's `include` cannot bring back a file excluded by `files.ignore`. Starting in 1.6.0, use `files.ignore` to skip traversing an entire directory, since `files.include` alone still lets Biome walk unselected directories.

```json
{ "files": { "include": ["src"], "ignore": ["src/generated"] } }
```

### Negated file patterns

(biome-changelog-v1-part-002)

In 1.5.0, `include` and `ignore` accept gitignore-style patterns. Use a leading `!` in an ignore pattern to allow a matching file through.

```json
{ "files": { "ignore": ["**/*.generated.js", "!**/fixture.generated.js"] } }
```

### Ordered includes and tool scopes

(2.0-guides)

Use `files.includes` for the overall set of files. A leading `!` excludes matches after a positive pattern, and a later positive pattern can add them back. Use `src/**` to include a directory tree and `!dist` to exclude a directory and its contents. A recursive `**` must occupy an entire path segment.

The `formatter.includes`, `linter.includes`, and `assist.includes` lists narrow the set selected by `files.includes`. Here, linting is limited to `src` and skips `.test.js` files except `smoke.test.js`.

```json
{
  "files": { "includes": ["src/**", "scripts/**"] },
  "linter": { "includes": ["src/**", "!**/*.test.js", "**/smoke.test.js"] }
}
```

### Scanner exclusions

(2.0-guides)

Files excluded from direct processing can still be indexed when an included file imports them and a project-domain rule is enabled. This can include `.d.ts` files and `package.json` manifests in `node_modules`. The scanner can also discover nested `biome.json` and `.gitignore` files through ordinary excludes. Prefix a glob with `!!` in `files.includes` to exclude it from scanning as well. `files.experimentalScannerIgnores` takes literal path segments such as `"dist"` and excludes matching paths from indexing and type inference.

```json
{ "files": { "includes": ["**", "!**/generated", "!!**/dist"] } }
```

### Ignored nested configuration files

(2.1.0)

The scanner skips nested configuration files explicitly ignored by the root configuration.

### Project-root exclusions

(2026-10-biomejs-biome-release-notes)

When you check the project root, `files.includes` exclusions stop at that root. An exclusion that matches a parent directory no longer skips the entire project.

### Unknown files and empty runs

(biome-changelog-v1-part-002)

Use `files.ignoreUnknown: true` or `--files-ignore-unknown` to suppress diagnostics for unsupported files, which 1.5.0 reports as warnings by default. Use `--no-errors-on-unmatched` to permit a run that processes zero files.

```sh
biome format --files-ignore-unknown=true --no-errors-on-unmatched ./src
```

### Formatter coverage for project manifests

(biome-changelog-v1-part-001)

Biome 1.6.0 can format `composer.json`, `deno.json`, `jsconfig.json`, `package.json`, and `tsconfig.json`. Add a file to `files.ignore` if another tool formats it. `composer.lock`, `npm-shrinkwrap.json`, `package-lock.json`, and `yarn.lock` retain their built-in protection.

### Protected pnpm lockfiles

(2026-10-biomejs-biome-release-notes)

Biome 2.6.4 protects `pnpm-lock.yaml` from processing.

## Apply VCS ignore files

### Home-directory ignore file

(biome-changelog-v1-part-002)

Starting in 1.5.0, the CLI also considers `.gitignore` in the user's home directory when it exists.

### Git ignore file lookup in 2.4.8

(2.4.0)

When `vcs.root` is set, Biome looks for `.gitignore` relative to that root.

### Repository-local Git exclusions

(2.5-guide)

With `vcs.useIgnoreFile` enabled, `.git/info/exclude` is respected alongside `.gitignore`, including in linked worktrees.

### VCS ignore matching

(2026-11-biomejs-biome-release-notes)

Biome combines coexisting `.gitignore` and `.ignore` rules, respects nested ignore precedence, and reloads the rules when ignore files change. Matching uses logical paths for symlinked and external inputs and normalizes stdin paths.

## Read EditorConfig settings

### Opt-in EditorConfig

(1.9-guide)

Enable `formatter.useEditorconfig` to read the project-root `.editorconfig`. Explicit Biome settings take precedence.

```json
{ "formatter": { "useEditorconfig": true } }
```

### EditorConfig in CI and editors

(1.9.0)

`biome ci` applies opted-in EditorConfig settings starting in 1.9.1. From 1.9.2 the language server applies the settings when formatting and reloads them when `.editorconfig` changes.

### Negative EditorConfig ranges

(2026-11-biomejs-biome-release-notes)

Numeric ranges in `.editorconfig` section names accept negative endpoints. For example, `[{-3..3}]` matches filenames from `-3` through `3`.
