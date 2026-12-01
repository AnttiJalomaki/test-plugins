# Transforms, TypeScript, and Styles

## TypeScript configuration and JavaScript transforms

### Top-level TypeScript configuration

Vite 8.3.0-beta.0 adds a top-level `tsconfig` option for selecting the project's TypeScript configuration.

### TypeScript decorator metadata

*Source batch: `8`.*

Vite automatically honors `emitDecoratorMetadata` in `tsconfig.json`, so projects can remove plugins used solely to emit decorator metadata.

### JSX side-effect setting migration

*Source batch: `8.1`.*

Starting in 8.1.1, Vite inverts `esbuild.jsxSideEffects` when translating it to `oxc.jsx.pure`. For example, `esbuild.jsxSideEffects: true` maps to `oxc.jsx.pure: false`.

### Exact optional property types

*Source batch: `7.2.0`.*

Vite's type declarations now explicitly allow `undefined` on affected optional properties when TypeScript's `exactOptionalPropertyTypes` is enabled.

### `process.env` define warning

*Source batch: `6.3.0`.*

Vite warns when `define['process.env']` contains a `path` key with a value.

## Stylesheet processing and imports

### PostCSS config discovery

Vite 6 looks for PostCSS configuration only as far up as the workspace root by default. Keep shared PostCSS configuration at or below that root for automatic discovery.

### CSS text imports during SSR development

Vite 6 removes the default export of plain stylesheets in SSR development. Use `import css from './style.css?inline'` when the server module needs the stylesheet text.

### CSS externalization in SSR

*Source batch: `2026-11-vite-release-notes`.*

Vite now keeps CSS imports in its processing pipeline by default in SSR.

### CSS preprocessors with Lightning CSS

*Source batch: `6.3.0`.*

CSS preprocessors work with `css.transformer: 'lightningcss'`. Starting in 6.3.2, Lightning CSS also uses `css.lightningcss` options when it minifies CSS.

### Lightning CSS imports and file dependencies

*Source batch: `8.1`.*

With `css.transformer: 'lightningcss'`, stylesheets can import external CSS files and plugins can register file dependencies.

### CSS scoped to importer exports

*Source batch: `6.2.0`.*

A stylesheet import can be tied to specific exports of the module that imports it, so styles can follow the exports that need them.

*Source batch: `7.1.0`.*

The `cssScopeTo` feature is now stable.

### Package subpath imports in CSS URLs

*Source batch: `2026-11-vite-release-notes`.*

CSS `url()` can resolve `#` specifiers through the package's `imports` map. For example, map `#logo` to an SVG in `package.json` and reference it from a stylesheet in the package.

```json
{ "imports": { "#logo": "./src/logo.svg" } }
```

```css
.logo { background-image: url('#logo'); }
```

### CSS source maps in development

*Source batch: `2026-11-vite-release-notes`.*

Move `css.devSourcemap` to `dev.sourcemap.css` to configure CSS source maps in development.

```js
export default { dev: { sourcemap: { css: true } } }
```

### Retrying CSS preloads

*Source batch: `2026-11-vite-release-notes`.*

If a CSS preload fails, retrying the import can retry the failed stylesheet request.

## Sass compiler configuration and resolution

### Sass compiler and worker defaults

Vite 7 removes Sass's legacy API and defaults `css.preprocessorMaxWorkers` to `true`. If a config sets `css.preprocessorOptions.sass.api` or `css.preprocessorOptions.scss.api` to `'legacy'`, remove that setting to use the compiler API.

### Sass path resolution

*Source batch: `7.0.1`.*

When handling Sass imports, Vite skips its resolver for paths that are already resolved.

### Sass compiler fallback

*Source batch: `7.2.0`.*

If the installed `sass-embedded` package lacks its platform binary, Vite falls back to the `sass` package when it is installed.

## CSS and legacy minification

### Lightning CSS dependency

*Source batch: `8.0.0`.*

Vite 8 installs `lightningcss` as a regular dependency, so CSS minification with Lightning CSS works out of the box.

### Lightning CSS minification with an ES6 target

*Source batch: `8.0.1`.*

Lightning CSS can minify CSS in builds configured with `build.target: 'es6'`.

### Lightning CSS visitors during minification

*Source batch: `8.1.5-8.2.1`.*

Starting in 8.2.1, Vite skips the configured Lightning CSS visitor during minification so its transformations are applied only once.

### SSR CSS minification

Vite 6 defaults `build.cssMinify` to `'esbuild'` for SSR builds. Set `build.cssMinify: false` to keep emitted CSS unminified.

### Inline stylesheet minification

Vite 8.3.0-beta.0 minifies CSS inside HTML `<style>` tags during builds.

### Legacy minifier preference

*Source batch: `8.1`.*

Starting in 8.1.4, the legacy plugin prefers Oxc for minification.
