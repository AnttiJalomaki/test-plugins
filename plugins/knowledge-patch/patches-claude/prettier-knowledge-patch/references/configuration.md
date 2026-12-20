# Prettier configuration and runtime

See [TypeScript configuration files](../SKILL.md#typescript-configuration-files) for TypeScript config support.

## Loading packages and configuration

### Yarn Plug'n'Play installation

Version boundary: Changed in 3.0.3

Yarn Plug'n'Play needs Prettier 3 to be unplugged because Prettier uses dynamic imports. Prettier declares `preferUnplugged: true` so Yarn installs it unplugged by default.

Source: <https://raw.githubusercontent.com/prettier/prettier/main/CHANGELOG.md>

### ESM-only shared configuration packages

Version boundary: Changed in 3.0.3

Prettier can load a shared config package whose export is available to ESM imports and whose `exports` omit both the `require` and `default` conditions. Prettier 3.0.2 could fail with `ERR_PACKAGE_PATH_NOT_EXPORTED` for such a package.

Source: <https://raw.githubusercontent.com/prettier/prettier/main/CHANGELOG.md>

### CommonJS entrypoint

Version boundary: Changed in 3.5.0 and 3.5.2

Prettier 3.5.0 added the `module-sync` export condition so `require("prettier")` could load the ESM entrypoint on compatible Node.js versions. Prettier 3.5.2 removed the condition and restored the CommonJS entrypoint because the change caused problems when both CommonJS and ESM plugins imported built-in plugins.

Source: <https://raw.githubusercontent.com/prettier/prettier/main/CHANGELOG.md>

### JSONC package configuration under Bun

Version boundary: Added in 3.5.0

Prettier can read the `prettier` field from a JSONC `package.json` only when running with Bun 1.2 or later. To format that file, override the default `json-stringify` parser with `jsonc`.

```json
{
  "overrides": [{ "files": "package.json", "options": { "parser": "jsonc" } }]
}
```

Source: <https://prettier.io/blog/2025/02/09/3.5.0>

### File URLs for plugins and explicit config files

Version boundary: Added in 3.6.0

Public APIs with a `plugins` option accept `file:` URL objects or strings. `prettier.resolveConfig()` also accepts both forms in `options.config`.

```js
import prettier from "prettier";

await prettier.getSupportInfo({
  plugins: [new URL("./plugin.mjs", import.meta.url)],
});
await prettier.resolveConfig("src/index.js", {
  config: new URL("./.prettierrc.json", import.meta.url),
});
```

Source: <https://prettier.io/blog/2025/06/23/3.6.0>

## EditorConfig and editor integration

### EditorConfig unlimited print width

Version boundary: Changed in 2.8.5

Prettier interprets `max_line_length = off` in `.editorconfig` as `printWidth: Infinity`. Prettier-specific configuration can still override the width.

Source: <https://raw.githubusercontent.com/prettier/prettier/main/CHANGELOG.md>

### EditorConfig lookup in Git worktrees and submodules

Version boundary: Changed in 3.9.0

A `.git` file now marks the project root for EditorConfig lookup, just as a `.git` directory does. Prettier stops looking for `.editorconfig` above a Git worktree or submodule root.

Source: <https://prettier.io/blog/2026/06/27/3.9.0>

### Visual Studio Code language IDs

Version boundary: Added in 3.5.1

Prettier supports the `dockercompose` and `github-actions-workflow` language IDs in Visual Studio Code.

Source: <https://raw.githubusercontent.com/prettier/prettier/main/CHANGELOG.md>

### Plugin loading in the VS Code extension

Version boundary: Changed in 3.7.3

Prettier restores plugin loading in the VS Code extension after a regression in `prettier.getFileInfo()`.

Source: <https://raw.githubusercontent.com/prettier/prettier/main/CHANGELOG.md>

## Parser overrides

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
