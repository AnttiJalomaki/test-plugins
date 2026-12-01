# Prettier configuration and runtime

## Loading configuration

### TypeScript configuration files (Prettier 3.5.0)

Prettier discovers `.prettierrc` and `prettier.config` files with `.ts`, `.mts`, or `.cts` extensions. At release, native loading required Node.js 22.6.0 or later, with `--experimental-strip-types` on Node.js 22.

```ts
// prettier.config.mts
const tabWidth: number = 4;
export default { tabWidth };
```

```sh
NODE_OPTIONS="--experimental-strip-types" prettier . --write
```

### Config lookup starts in the file path's parent

Since 3.1.1, `prettier.resolveConfigFile("test.js")` searches from the parent of `test.js` even if `test.js` happens to be a directory containing its own config.

### Import-only shared configurations

Prettier 3.0.3 can load a shared configuration referenced by package name even when the package's `exports` offers only an `import` condition. Prettier 3.0.2 could fail with `ERR_PACKAGE_PATH_NOT_EXPORTED`.

## JSONC and overrides

### JSONC package configuration under Bun (Prettier 3.5.0)

When run with Bun 1.2 or later, Prettier can read the `prettier` field from a `package.json` that uses JSONC. Formatting that file still requires a `jsonc` parser override because `package.json` defaults to `json-stringify`.

```jsonc
{
  // package.json
  "prettier": {
    "overrides": [
      { "files": "package.json", "options": { "parser": "jsonc" } }
    ]
  }
}
```

### JSON parser defaults for configuration files

Prettier 3.2.5 defaults `tsconfig.json` to `json`, and 3.2.4 restored `json` for `.eslintrc.json`. Use a `jsonc` override to opt into JSONC formatting, which adds trailing commas by default.

```json
{
  "overrides": [
    { "files": ["tsconfig.json", "jsconfig.json"], "options": { "parser": "jsonc" } }
  ]
}
```

### Dotfiles in configuration overrides

Since 1.18.1, configuration override globs can match dotfiles. For example, an override using `"files": "*.json"` can match `.eslintrc.json`.

## EditorConfig

### EditorConfig lookup in Git worktrees and submodules (Prettier 3.9.0)

A `.git` file now marks the project boundary for EditorConfig lookup. Prettier stops there before reaching the parent directories of a worktree or submodule.

### EditorConfig `max_line_length = off`

With EditorConfig enabled, Prettier 2.8.5 and later interpret `max_line_length = off` as `printWidth: Infinity`, disabling width-based wrapping unless Prettier configuration overrides it.

## Runtime and package installation

### CommonJS entrypoint in 3.5.0–3.5.2

In 3.5.0 and 3.5.1, the `module-sync` export condition lets `require("prettier")` select the ESM entrypoint on compatible Node.js versions. Version 3.5.2 restores the CommonJS entrypoint after compatibility problems when CommonJS and ESM plugins both imported built-in plugins.

### Yarn Plug'n'Play installation

Yarn Plug'n'Play automatically unplugs Prettier starting in 3.0.3 because the package declares `preferUnplugged: true`. On 3.0.0–3.0.2, use `yarn unplug prettier` so Prettier's dynamic imports work under Plug'n'Play.
