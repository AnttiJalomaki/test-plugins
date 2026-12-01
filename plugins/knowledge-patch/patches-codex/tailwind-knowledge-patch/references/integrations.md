# Integrations and Ecosystem

## Vite directives and builds

### Vite Environment API (4.1.18)

The `@tailwindcss/vite` plugin supports Vite’s Environment API.

### Vite 8 support (4.2.2)

Upgrade `@tailwindcss/vite` to 4.2.2 to use the plugin with Vite 8.

### Vite aliases in CSS directives (4.2.4)

With `@tailwindcss/vite` 4.2.4, `@import` and `@plugin` both resolve paths using Vite’s `resolve.alias` configuration.

### Vite directive resolution (4.3.0)

Relative `@import` and `@plugin` paths resolve from the stylesheet that declares them. For package references in `@plugin`, the Vite integration selects the package’s JavaScript entry even when it also declares a browser CSS entry.

### Vite stylesheets using `@variant` (4.3.0-update-2)

`@tailwindcss/vite` processes stylesheets whose only Tailwind directive is `@variant`.

## Vite source reloads

### Vite reloads for external sources (4.2.0)

Changes to external files registered with `@source` trigger a full page reload when using `@tailwindcss/vite`.

### Vite reloads for server-only modules (4.2.2)

`@tailwindcss/vite` skips full page reloads for changes to server-only modules that client CSS scans for classes.

### Vite reloads for files with unloaded modules (4.3.3-update-2)

`@tailwindcss/vite` skips the full page reload for changes to scanned files that Vite processes and has yet to load as modules.

### Vite reloads for files outside its module graph (2026-11-tailwindcss-release-notes)

`@tailwindcss/vite` skips full-page reloads for changes to scanned sources that Vite does not handle as modules, such as PHP templates.

## PostCSS imports, assets, rebuilds, and types

### PostCSS import resolution without `from` (4.3.0)

When a PostCSS invocation omits `from`, `@tailwindcss/postcss` resolves relative imports from its configured `base` directory.

### PostCSS rebuilds on preprocessor output changes (4.3.3-update-2)

`@tailwindcss/postcss` rebuilds when a preprocessor such as Sass changes the CSS passed to PostCSS while the input file on disk stays the same.

### PostCSS asset URLs after import inlining (2026-11-tailwindcss-release-notes)

In optimized builds, `@tailwindcss/postcss` rebases relative `url()` references even when a tool such as Vite inlines the imported stylesheet before PostCSS runs.

### PostCSS type declarations for ESM (4.3.1)

ESM imports of `@tailwindcss/postcss` resolve to the package's ESM type declarations.

## webpack, Rspack, and Turbopack

### webpack plugin (4.2.0)

Install `@tailwindcss/webpack` to run Tailwind CSS as a webpack plugin.

### Rspack installation (4.3.1)

Rspack projects can install `@tailwindcss/webpack` with Rspack as the sole bundler dependency.

### Import query strings in webpack (4.2.3)

`@tailwindcss/webpack` treats imports of the same path with different query strings as distinct resources.

### Turbopack loader for Next.js (2026-11-tailwindcss-release-notes)

Install `@tailwindcss/turbopack` to run Tailwind CSS as a Turbopack loader in Next.js. Omit `as: '*.css'` from the Turbopack loader rule so CSS Modules work.

## CLI output, module resolution, and platforms

### CLI output to standard output (4.1.18)

The CLI can write CSS to `/dev/stdout` when you pass that device as the output path.

```sh
npx @tailwindcss/cli -i ./input.css -o /dev/stdout
```

### Silent CLI builds (4.3.1)

Pass `--silent` to `@tailwindcss/cli` to suppress its output messages while writing the compiled CSS to the output file.

```sh
npx @tailwindcss/cli -i ./input.css -o ./output.css --silent
```

### Module paths in the standalone CLI (4.2.3)

The standalone `tailwindcss` CLI honors `NODE_PATH` when resolving modules.

### Standalone CLI on macOS 27 (2026-11-tailwindcss-release-notes)

Use the signed standalone macOS binaries from 4.3.4 or later to run the CLI on macOS 27.

### WASM fallback for source scanning (2026-11-tailwindcss-release-notes)

Tailwind 4.3.4 installs `@tailwindcss/oxide-wasm32-wasi` on all platforms and loads it automatically when native bindings are unavailable. Use 4.3.5 in WebContainers so the WASM scanner loads and detects changed and newly created files after the initial scan.

## Watching files and dependencies

### Polling in CLI watch mode (4.3.3-update-2)

Use `--watch --poll` with `@tailwindcss/cli` when filesystem events are unreliable or unavailable. Use `--poll=<ms>` to set the interval in milliseconds. One-off builds and polling watch builds work even when `@parcel/watcher` cannot load.

```sh
npx @tailwindcss/cli -i ./input.css -o ./output.css --watch --poll=500
```

### CLI watch recovery (4.3.1)

A CLI build running with `--watch` resumes rebuilding when a deleted tracked dependency is restored.

### Missing source directories in Windows watch builds (4.3.2)

On Windows, `@tailwindcss/cli --watch` can run when a directory registered with `@source` is missing.

### Watching an input stylesheet in an ignored directory (4.3.2)

`@tailwindcss/cli --watch` rebuilds when the input stylesheet passed to `-i` changes, including when the stylesheet is in an ignored directory.

### Watch mode for symlinked sources (2026-11-tailwindcss-release-notes)

Watch mode detects edits to symlinked files registered with `@source`, even when the real paths fall outside all scanned directories.

## Plugin types and CSS processing

### Plugin configuration type (4.3.0)

`tailwindcss/plugin` exports `PluginWithConfig`, which TypeScript can use to name the inferred type of a configured plugin.

### Native CSS mixin calls (4.3.1)

Tailwind preserves the native `@apply --name(...)` syntax used to call CSS mixins.

```css
@mixin --card-padding() {
  @result { padding: 1rem; }
}

.card {
  @apply --card-padding();
}
```

### CSS nesting without Lightning CSS (4.3.3-update-2)

Tailwind handles nested CSS when Lightning CSS is disabled or absent, including in `@tailwindcss/browser` and Tailwind Play.

## Components and class formatting

### Interactive HTML blocks in Tailwind Plus (tailwind-news)

Every Tailwind Plus block now includes accessible interactive behavior in its plain HTML example. Use the HTML examples for dialogs, dropdowns, and command palettes in projects without a React or Vue dependency.

### Sibling dialogs in Headless UI for React (tailwind-news)

Headless UI v2.1 for React supports rendering multiple `Dialog` components as siblings in the React tree.

### Prettier class-list cleanup (tailwind-news)

`prettier-plugin-tailwindcss` can remove extra whitespace and duplicate classes when sorting class lists. For example, `class="p-4  p-4"` becomes `class="p-4"`.
