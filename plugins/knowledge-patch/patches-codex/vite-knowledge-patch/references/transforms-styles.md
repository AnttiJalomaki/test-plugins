# Transforms, TypeScript, and Styles

## CSS configuration and SSR behavior

### PostCSS config discovery

Source: `github-changelog-part-002`.

Vite 6 looks for PostCSS configuration only as far up as the workspace root by default. Keep shared PostCSS configuration at or below that root for automatic discovery.

### CSS text imports during SSR development

Source: `github-changelog-part-002`.

Vite 6 removes the default export of plain stylesheets in SSR development. Use `import css from './style.css?inline'` when the server module needs the stylesheet text.

### SSR CSS minification

Source: `github-changelog-part-002`.

Vite 6 defaults `build.cssMinify` to `'esbuild'` for SSR builds. Set `build.cssMinify: false` to keep emitted CSS unminified.

### CSS externalization in SSR

Source: `2026-11-vite-release-notes`.

Vite now keeps CSS imports in its processing pipeline by default in SSR.

### CSS source maps in development

Source: `2026-11-vite-release-notes`.

Move `css.devSourcemap` to `dev.sourcemap.css` to configure CSS source maps in development.

```js
export default { dev: { sourcemap: { css: true } } }
```

## Sass compiler selection and import resolution

### Sass compiler and worker defaults

Source: `github-changelog-part-001`.

Vite 7 removes Sass's legacy API and defaults `css.preprocessorMaxWorkers` to `true`. If a config sets `css.preprocessorOptions.sass.api` or `css.preprocessorOptions.scss.api` to `'legacy'`, remove that setting to use the compiler API.

### Sass compiler fallback

Source: `7.2.0`.

If the installed `sass-embedded` package lacks its platform binary, Vite falls back to the `sass` package when it is installed.

### Sass path resolution

Source: `7.0.1`.

When handling Sass imports, Vite skips its resolver for paths that are already resolved.

### TypeScript path aliases in stylesheet imports

Source: `8.1`.

Starting in 8.1.1, `resolve.tsconfigPaths` also enables TypeScript path alias resolution for CSS and Sass `@import` statements.

### Package subpath imports in CSS URLs

Source: `2026-11-vite-release-notes`.

CSS `url()` can resolve `#` specifiers through the package's `imports` map. For example, map `#logo` to an SVG in `package.json` and reference it from a stylesheet in the package.

```json
{ "imports": { "#logo": "./src/logo.svg" } }
```

```css
.logo { background-image: url('#logo'); }
```

## Lightning CSS transforms and minification

### CSS preprocessors with Lightning CSS

Source: `6.3.0`.

CSS preprocessors work with `css.transformer: 'lightningcss'`. Starting in 6.3.2, Lightning CSS also uses `css.lightningcss` options when it minifies CSS.

### Lightning CSS dependency

Source: `8.0.0`.

Vite 8 installs `lightningcss` as a regular dependency, so CSS minification with Lightning CSS works out of the box.

### Lightning CSS minification with an ES6 target

Source: `8.0.1`.

Lightning CSS can minify CSS in builds configured with `build.target: 'es6'`.

### Lightning CSS imports and file dependencies

Source: `8.1`.

With `css.transformer: 'lightningcss'`, stylesheets can import external CSS files and plugins can register file dependencies.

### Lightning CSS visitors during minification

Source: `8.1.5-8.2.1`.

Starting in 8.2.1, Vite skips the configured Lightning CSS visitor during minification so its transformations are applied only once.

## CSS scoping and emitted stylesheets

### Styles scoped to importer exports

Source: `6.2.0`.

A stylesheet import can be tied to specific exports of the module that imports it, so styles can follow the exports that need them.

Source: `7.1.0`.

The `cssScopeTo` feature is now stable.

### Empty CSS output: selected guidance and conflicting earlier claim

Source: `2026-11-vite-release-notes`.

**Vite 8.4.0:** Vite skips emitting empty CSS files. Build artifact consumers should allow for a stylesheet file to be absent when its output is empty.

Source: `7.1.0`.

**Vite 7.1.0:** The release notes described generating CSS rather than JavaScript for empty CSS entry points. The 8.4.0 release notes say to skip empty CSS files; check the deployed version rather than assuming when the behavior changed.

### Inline stylesheet minification

Source: `github-changelog-part-001`.

Vite 8.3.0-beta.0 minifies CSS inside HTML `<style>` tags during builds.

## TypeScript metadata and define diagnostics

### TypeScript decorator metadata

Source: `8`.

Vite automatically honors `emitDecoratorMetadata` in `tsconfig.json`, so projects can remove plugins used solely to emit decorator metadata.

### `process.env` define warning

Source: `6.3.0`.

Vite warns when `define['process.env']` contains a `path` key with a value.
