# Integrations and Ecosystem

## Vite

### Vite Environment API
Version boundary: Added in 4.1.18

The `@tailwindcss/vite` plugin supports Vite's Environment API.

Source: <https://github.com/tailwindlabs/tailwindcss/releases/tag/v4.1.18>

### Vite reloads for external sources
Version boundary: Changed in 4.2.0

With `@tailwindcss/vite`, changes to external files registered via `@source` trigger a full page reload.

Source: <https://github.com/tailwindlabs/tailwindcss/releases/tag/v4.2.0>

### Astro v5 import aliases
Version boundary: Changed in 4.2.0

`@tailwindcss/vite` supports import aliases in Astro v5.

Source: <https://github.com/tailwindlabs/tailwindcss/releases/tag/v4.2.0>

### Vite 8 support
Version boundary: Added in 4.2.2

The `@tailwindcss/vite` plugin supports Vite 8.

Source: <https://github.com/tailwindlabs/tailwindcss/releases/tag/v4.2.2>

### Vite reloads for server-only modules
Version boundary: Changed in 4.2.2

With `@tailwindcss/vite`, changes to server-only modules scanned by client CSS no longer trigger a full page reload.

Source: <https://github.com/tailwindlabs/tailwindcss/releases/tag/v4.2.2>

### Vite aliases in CSS directives
Version boundary: Changed in 4.2.4

With `@tailwindcss/vite`, paths in both `@import` and `@plugin` resolve using aliases configured in Vite. For example, with `@` mapped to the source directory, `@import "@/styles/theme.css";` loads a stylesheet and `@plugin "@/plugins/tailwind.js";` loads a plugin.

Source: <https://github.com/tailwindlabs/tailwindcss/releases/tag/v4.2.4>

### Vite directive resolution
Version boundary: Changed in 4.3.0

With `@tailwindcss/vite`, relative `@import` and `@plugin` paths resolve from the stylesheet containing the directive. For packages that expose JavaScript and browser CSS entries, `@plugin` resolves the JavaScript entry.

Source: <https://github.com/tailwindlabs/tailwindcss/releases>

### Vite processing for stylesheets using variants
Version boundary: Changed in 4.3.0

`@tailwindcss/vite` processes stylesheets whose only Tailwind directive is `@variant`.

Source: <https://github.com/tailwindlabs/tailwindcss/releases>

### Vite reloads for files awaiting module loading
Version boundary: Changed in 4.3.3

Changes to scanned files processed by Vite no longer trigger a full page reload if Vite has yet to load those files as modules.

Source: <https://github.com/tailwindlabs/tailwindcss/releases/tag/v4.3.3>

### Vite reloads for scanned files outside its module graph
Version boundary: Changed in 4.3.4

`@tailwindcss/vite` no longer forces full-page reloads for changes to scanned files Vite does not handle as modules, such as `.php` files.

Source: <https://github.com/tailwindlabs/tailwindcss/releases/tag/v4.3.4>

## webpack and Rspack

### webpack integration
Version boundary: Added in 4.2.0

The `@tailwindcss/webpack` package runs Tailwind CSS as a webpack plugin.

Source: <https://github.com/tailwindlabs/tailwindcss/releases/tag/v4.2.0>

### webpack loader configuration
Version boundary: Added in 4.2.0

Register `@tailwindcss/webpack` in the CSS rule's `use` list, after `css-loader` in the configuration array. Turbopack can also run the loader through its webpack compatibility layer.

```js
const MiniCssExtractPlugin = require("mini-css-extract-plugin");

module.exports = {
  plugins: [new MiniCssExtractPlugin()],
  module: {
    rules: [{
      test: /\.css$/i,
      use: [MiniCssExtractPlugin.loader, "css-loader", "@tailwindcss/webpack"],
    }],
  },
};
```

Source: <https://tailwindcss.com/blog/tailwindcss-v4-3>

### Import query strings in webpack
Version boundary: Changed in 4.2.3

With `@tailwindcss/webpack`, imports of the same path with different query strings are treated as distinct resources, as with `./theme.css?mode=light` and `./theme.css?mode=dark`.

Source: <https://github.com/tailwindlabs/tailwindcss/releases/tag/v4.2.3>

### Rspack installation
Version boundary: Changed in 4.3.1

Rspack projects can install `@tailwindcss/webpack` without installing `webpack` as a peer dependency.

Source: <https://github.com/tailwindlabs/tailwindcss/releases/tag/v4.3.1>

## Turbopack

See also [Turbopack setup with CSS modules](../SKILL.md#turbopack-setup-with-css-modules).

### Turbopack loader for Next.js
Version boundary: Added in 4.3.4

Use `@tailwindcss/turbopack` to run Tailwind CSS as a Turbopack loader in Next.js.

Source: <https://github.com/tailwindlabs/tailwindcss/releases/tag/v4.3.4>

## PostCSS

### PostCSS import resolution without `from`
Version boundary: Changed in 4.3.0

When `result.opts.from` is absent, `@tailwindcss/postcss` resolves imports relative to `base`.

Source: <https://github.com/tailwindlabs/tailwindcss/releases>

### PostCSS type declarations for ESM
Version boundary: Changed in 4.3.1

`@tailwindcss/postcss` provides ESM type declarations to ESM importers.

Source: <https://github.com/tailwindlabs/tailwindcss/releases/tag/v4.3.1>

### Compatibility with newer PostCSS patch releases
Version boundary: Changed in 4.3.2

This update fixes type errors when `@tailwindcss/postcss` is used with newer PostCSS patch releases.

Source: <https://github.com/tailwindlabs/tailwindcss/releases>

### PostCSS rebuilds after preprocessor changes
Version boundary: Changed in 4.3.3

`@tailwindcss/postcss` rebuilds when a preprocessor such as Sass changes the input CSS while the input file on disk stays unchanged.

Source: <https://github.com/tailwindlabs/tailwindcss/releases/tag/v4.3.3>

### PostCSS asset URLs after import inlining
Version boundary: Changed in 4.3.4

In optimized builds, `@tailwindcss/postcss` rewrites relative `url(…)` references from stylesheets inlined before the plugin runs, such as `@import`s inlined by Vite.

Source: <https://github.com/tailwindlabs/tailwindcss/releases/tag/v4.3.4>

## CLI

### CLI output to standard output
Version boundary: Changed in 4.1.18

The CLI can write generated CSS to `/dev/stdout` without hanging.

```sh
npx @tailwindcss/cli -i ./input.css -o /dev/stdout
```

Source: <https://github.com/tailwindlabs/tailwindcss/releases/tag/v4.1.18>

### Module paths in the standalone CLI
Version boundary: Added in 4.2.3

The standalone CLI honors `NODE_PATH` when resolving modules.

```sh
NODE_PATH="$PWD/shared/node_modules" ./tailwindcss -i ./input.css -o ./output.css
```

Source: <https://github.com/tailwindlabs/tailwindcss/releases/tag/v4.2.3>

### Silent CLI builds
Version boundary: Added in 4.3.1

Pass `--silent` to `@tailwindcss/cli` to suppress its output.

```sh
npx @tailwindcss/cli -i ./input.css -o ./output.css --silent
```

Source: <https://github.com/tailwindlabs/tailwindcss/releases/tag/v4.3.1>

### Missing source directories in Windows watch mode
Version boundary: Changed in 4.3.2

On Windows, `@tailwindcss/cli` in `--watch` mode keeps running when an `@source` directive points to a directory that does not exist.

Source: <https://github.com/tailwindlabs/tailwindcss/releases/tag/v4.3.2>

### Watching input CSS in ignored directories
Version boundary: Changed in 4.3.2

`@tailwindcss/cli` in `--watch` mode rebuilds when the input CSS file changes, even when it is in an ignored directory.

Source: <https://github.com/tailwindlabs/tailwindcss/releases/tag/v4.3.2>

### Polling in CLI watch mode
Version boundary: Added in 4.3.3

Use `--watch --poll` with `@tailwindcss/cli` when filesystem events are unreliable or unavailable. Pass `--poll=<ms>` to set the interval in milliseconds. One-off builds and polling watch mode work even if `@parcel/watcher` can't load.

```sh
npx @tailwindcss/cli -i ./input.css -o ./output.css --watch --poll=500
```

Source: <https://github.com/tailwindlabs/tailwindcss/releases/tag/v4.3.3>

### Standalone CLI on macOS 27
Version boundary: Changed in 4.3.4

The standalone macOS CLI binaries have a valid code signature so macOS 27 can launch them.

Source: <https://github.com/tailwindlabs/tailwindcss/releases/tag/v4.3.4>

## WASM source scanning

### WASM fallback for source scanning
Version boundary: Changed in 4.3.4

`@tailwindcss/oxide-wasm32-wasi` installs on all platforms. `@tailwindcss/oxide` loads it only when no native binding is available.

Source: <https://github.com/tailwindlabs/tailwindcss/releases/tag/v4.3.4>

### WASM loading and later source scans
Version boundary: Changed in 4.3.5

`@tailwindcss/oxide-wasm32-wasi` loads in cases that previously hung, including WebContainers and runs with `NAPI_RS_FORCE_WASI=error`. It also detects changed and newly added source files after the first scan.

Source: <https://github.com/tailwindlabs/tailwindcss/releases/tag/v4.3.5>

## Tailwind Plus and Headless UI

### Interactive plain HTML blocks in Tailwind Plus
Version boundary: unversioned, documented as of 2026-12-20

Every Tailwind Plus UI block has an accessible, interactive plain HTML example. That includes dialogs, dropdowns, and command palettes for projects using vanilla JavaScript.

Source: <https://tailwindcss.com/blog>

### Sibling dialogs in Headless UI for React
Version boundary: Added in Headless UI v2.1

Headless UI for React supports rendering multiple dialogs as siblings in the component tree.

Source: <https://tailwindcss.com/blog>
