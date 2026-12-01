# Configuration, installation, and CLI

## Configuration files and discovery

### TypeScript configuration files (3.5.0)

Prettier discovers `.prettierrc` and `prettier.config` files with `.ts`, `.mts`, or `.cts` extensions. At release, native loading required Node.js 22.6.0 or later, with `--experimental-strip-types` on Node.js 22.

```ts
// prettier.config.mts
const tabWidth: number = 4;
export default { tabWidth };
```

```sh
NODE_OPTIONS="--experimental-strip-types" prettier . --write
```

### JSONC package configuration under Bun (3.5.0)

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

### Import-only shared configurations

Prettier 3.0.3 can load a shared configuration referenced by package name even when the package's `exports` offers only an `import` condition. Prettier 3.0.2 could fail with `ERR_PACKAGE_PATH_NOT_EXPORTED`.

### Config lookup starts in the file path's parent

Since 3.1.1, `prettier.resolveConfigFile("test.js")` searches from the parent of `test.js` even if `test.js` happens to be a directory containing its own config.

### Dotfiles in configuration overrides

Since 1.18.1, configuration override globs can match dotfiles. For example, an override using `"files": "*.json"` can match `.eslintrc.json`.

## EditorConfig

### EditorConfig lookup in Git worktrees and submodules (3.9.0)

A `.git` file now marks the project boundary for EditorConfig lookup. Prettier stops there before reaching the parent directories of a worktree or submodule.

### EditorConfig `max_line_length = off`

With EditorConfig enabled, Prettier 2.8.5 and later interpret `max_line_length = off` as `printWidth: Infinity`, disabling width-based wrapping unless Prettier configuration overrides it.

## Runtime and editor compatibility

### CommonJS entrypoint in 3.5.0–3.5.2

In 3.5.0 and 3.5.1, the `module-sync` export condition lets `require("prettier")` select the ESM entrypoint on compatible Node.js versions. Version 3.5.2 restores the CommonJS entrypoint after compatibility problems when CommonJS and ESM plugins both imported built-in plugins.

### Yarn Plug'n'Play installation

Yarn Plug'n'Play automatically unplugs Prettier starting in 3.0.3 because the package declares `preferUnplugged: true`. On 3.0.0–3.0.2, use `yarn unplug prettier` so Prettier's dynamic imports work under Plug'n'Play.

### Visual Studio Code language IDs in 3.5.1

Prettier 3.5.1 recognizes the `dockercompose` and `github-actions-workflow` language IDs in Visual Studio Code.

### VS Code plugin loading in 3.7.3

Prettier 3.7.3 restores plugin loading for the VS Code extension after a regression in `prettier.getFileInfo()`.

## CLI controls and file selection

### Experimental CLI (3.6.0)

Enable the experimental CLI with `--experimental-cli` or `PRETTIER_EXPERIMENTAL_CLI=1`.

```sh
prettier . --check --experimental-cli
PRETTIER_EXPERIMENTAL_CLI=1 prettier . --check
```

### Per-file opt-out pragmas (3.6.0)

Enable `--check-ignore-pragma` on the CLI or set `checkIgnorePragma: true` in config or API options. With a parser that supports it, a top-of-file `@noformat` or `@noprettier` comment skips formatting for the whole file.

```js
/** @noformat */
export const identity = [1,0,0, 0,1,0, 0,0,1];
```

### Parser inference errors in CLI checks (3.6.0)

`prettier --check` exits with status `2` when it cannot infer a parser for an explicitly passed file. Prettier 3.5 could report the error and still exit with status `0`.

### Skipping explicitly passed symbolic links

Prettier 3 does not follow symbolic links. Since 3.1.1, `prettier --no-error-on-unmatched-pattern --check path/to/link.js` skips an explicitly passed symlink without failing.

### Sapling metadata ignored by default

Starting in 2.8.4, Prettier skips Sapling's `.sl/` directory by default.

## Caching

### Content-based CLI caching (3.9.0)

`--cache --cache-strategy content` detects content edits that leave a file's size unchanged. The earlier bug could reuse a cached result after such an edit.

### CLI cache directory creation (3.7.0)

Running `prettier .` without `--cache` leaves `node_modules/.cache/` uncreated.
