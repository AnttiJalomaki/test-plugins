# Prettier CLI and formatting APIs

## CLI execution and file selection

### Experimental CLI (Prettier 3.6.0)

Enable the experimental CLI with `--experimental-cli` or `PRETTIER_EXPERIMENTAL_CLI=1`.

```sh
prettier . --check --experimental-cli
PRETTIER_EXPERIMENTAL_CLI=1 prettier . --check
```

### Parser inference errors in CLI checks (Prettier 3.6.0)

`prettier --check` exits with status `2` when it cannot infer a parser for an explicitly passed file. Prettier 3.5 could report the error and still exit with status `0`.

### Skipping explicitly passed symbolic links

Prettier 3 does not follow symbolic links. Since 3.1.1, `prettier --no-error-on-unmatched-pattern --check path/to/link.js` skips an explicitly passed symlink without failing.

### Sapling metadata ignored by default

Starting in 2.8.4, Prettier skips Sapling's `.sl/` directory by default.

## Skipping formatting with pragmas

### Per-file opt-out pragmas (Prettier 3.6.0)

Enable `--check-ignore-pragma` on the CLI or set `checkIgnorePragma: true` in config or API options. With a parser that supports it, a top-of-file `@noformat` or `@noprettier` comment skips formatting for the whole file.

```js
/** @noformat */
export const identity = [1,0,0, 0,1,0, 0,0,1];
```

## Caching

### Content-based CLI caching (Prettier 3.9.0)

`--cache --cache-strategy content` detects content edits that leave a file's size unchanged. The earlier bug could reuse a cached result after such an edit.

### CLI cache directory creation (Prettier 3.7.0)

Running `prettier .` without `--cache` leaves `node_modules/.cache/` uncreated.

## Configuration URLs and cursor tracking

### File URLs in the API (Prettier 3.6.0)

The public `plugins` option and the `config` option of `prettier.resolveConfig()` accept `file:` URL objects and strings.

```js
const options = await prettier.resolveConfig("src/example.js", {
  config: new URL("./prettier.config.mjs", import.meta.url),
});
await prettier.format("const x=1", {
  ...options,
  filepath: "src/example.js",
  plugins: [new URL("./plugin.mjs", import.meta.url)],
});
```

### Cursor tracking during range formatting

Pass `cursorOffset`, `rangeStart`, and `rangeEnd` together to `prettier.formatWithCursor()`. Prettier 3.1.1 corrected the CLI help and documentation to reflect that these options already worked together.

### Cursor tracking with nested embedded content (Prettier 3.6.0)

Formatting with `cursorOffset` can handle nested embedded content, such as a Markdown TypeScript fence containing an inline Angular template. That combination could previously fail with a duplicate-cursor error.
