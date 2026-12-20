# Prettier CLI and formatting APIs

## CLI cache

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

## Explicit file arguments and exit status

### Explicit symlinks on the CLI
Version boundary: Changed in 3.1.1

Use `--no-error-on-unmatched-pattern` to skip explicitly passed symlinks without an error, as in `prettier --no-error-on-unmatched-pattern link.js`. Prettier 3 stopped following symlinks.

Source: <https://raw.githubusercontent.com/prettier/prettier/main/CHANGELOG.md>

### CLI exit status for parser inference errors
Version boundary: Changed in 3.6.0

`prettier --check` exits with status `2` when it cannot infer a parser for an explicitly passed file, a case that previously returned `0`.

Source: <https://prettier.io/blog/2025/06/23/3.6.0>

## Formatting controls

### Per-file opt-out pragmas
Version boundary: Added in 3.6.0

With `checkIgnorePragma: true` in configuration or the API, or `--check-ignore-pragma` on the CLI, a top-of-file comment such as `/** @noformat */` or `/** @noprettier */` skips formatting when the parser supports the feature. Most built-in parsers support it, and language plugins can implement support.

Source: <https://prettier.io/blog/2025/06/23/3.6.0>

### Cursor offsets with range formatting
Version boundary: Changed in 3.1.1

The documentation and CLI help now reflect that `cursorOffset` can be used together with `rangeStart` and `rangeEnd`. This combination already worked before 3.1.1.

Source: <https://raw.githubusercontent.com/prettier/prettier/main/CHANGELOG.md>
