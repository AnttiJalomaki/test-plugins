# Builds and Dependency Optimization

## Build targets, inputs, and watch options

### Baseline browser target

*Source batch: `7.0.0`.*

Vite 7 changes the default `build.target` from `'modules'` to `'baseline-widely-available'`, targeting Chrome 107, Edge 107, Firefox 104, and Safari 16.0. Vite refreshes these minimum browser versions with each major release to match Baseline Widely Available.

### Plugin resolution of build inputs

*Source batch: `8.1.5-8.2.1`.*

Starting in 8.2.0, plugins can resolve entries supplied through the top-level build input option.

### Library entries derived from build inputs

*Source batch: `8.1.5-8.2.1`.*

Starting in 8.2.1, deriving a library entry from the top-level input leaves the supplied config object intact.

### Build watch options on the command line

In Vite 6, `vite build --watch` preserves the options already set in `build.watch`.

## Build manifests

### JavaScript manifest records

*Source batch: `6.0.1`.*

Vite preserves an existing JavaScript entry in the build manifest when another output uses the same manifest key.

*Source batch: `7.2.0`.*

As clarified in 7.2.5, the `imports` field in `manifest.json` lists only JavaScript chunks.

### Manifest key for combined CSS

Starting in 6.0.2, with `build.cssCodeSplit: false`, look up the combined stylesheet under the manifest key `'style.css'`. Read that record's `file` field for the emitted URL path.

### Standalone CSS entries in the build manifest

Vite 8 includes an `assets` field on manifest records for standalone CSS entry points, so manifest consumers can find assets referenced by those stylesheets.

### Worker chunks in the build manifest

*Source batch: `2026-11-vite-release-notes`.*

With `build.manifest` enabled, the build manifest now includes worker chunks so consumers can locate the emitted worker files.

### Build manifest access from the build environment

*Source batch: `2026-11-vite-release-notes`.*

Build integrations can read the manifest directly from the build environment.

## Asset emission and chunk import maps

### Asset emission with shared builds and combined CSS

*Source batch: `7.1.0`.*

Starting in 7.1.7, SSR builds honor `emitAssets: true` with `sharedConfigBuild: true`. Starting in 7.1.10, CSS emission also respects `emitAssets` when `cssCodeSplit: false`.

### Empty CSS output

*Source batch: `2026-11-vite-release-notes`.*

Vite 8.4.0 skips emitting empty CSS files. Build artifact consumers should allow for a stylesheet file to be absent when its output is empty.

*Source batch: `7.1.0`.*

The 7.1.0 release notes described generating CSS rather than JavaScript for empty CSS entry points. The 8.4.0 release notes say to skip empty CSS files; check the deployed version rather than assuming when the behavior changed.

### Experimental chunk import maps

*Source batch: `8.1`.*

Set `build.chunkImportMap` to keep chunk import specifiers stable when the imported chunks change. This option is incompatible with `experimental.renderBuiltUrl`.

```js
export default {
  build: { chunkImportMap: true },
}
```

### Client chunk import maps with shared plugins

*Source batch: `8.1.5-8.2.1`.*

Starting in 8.2.1, client builds support `build.chunkImportMap` with `sharedPlugins: true`.

### CSS in chunk import maps

Starting in 8.2.0-beta.0, builds with `build.chunkImportMap` also map CSS chunks.

## Dependency optimizer configuration

### Dependency optimization in SSR

Vite 6 supports discovery and pre-bundling in SSR environments. An SSR optimizer include can target a nested dependency, for example `environments.ssr.optimizeDeps.include: ['parent-dep > nested-dep']`.

### Dependency optimizer platform

Set `optimizeDeps.esbuildOptions.platform` to select the platform esbuild targets while pre-bundling dependencies, for example `platform: 'node'` for an SSR optimizer configuration.

### Preserving the optimizer's environment

Starting in 6.0.4, when an environment sets `keepProcessEnv: true`, its dependency optimizer preserves `process.env.NODE_ENV`.

### Dependency optimizer TypeScript configuration

*Source batch: `2026-11-vite-release-notes`.*

The dependency optimizer now honors the top-level `tsconfig` option during both dependency scanning and dependency bundling.

### Outdated optimized dependency requests

*Source batch: `7.3.0`.*

Starting in 7.3.1, set `optimizeDeps.ignoreOutdatedRequests` to `true` to ignore outdated requests for optimized dependencies during development.

```ts
export default {
  optimizeDeps: { ignoreOutdatedRequests: true },
}
```

## Dependency optimizer cache invalidation

### Recognized dependency lockfiles

*Source batch: `6.1.0`.*

The dependency optimizer recognizes Bun's `bun.lock` text lockfile when deciding whether to reuse pre-bundled dependencies.

The dependency optimizer recognizes Rush lockfiles starting in 7.2.0-beta.0 and adds aube and nub lockfile support in 8.2.0-beta.0. These lockfiles can drive invalidation of pre-bundled dependencies when dependencies change.

### Dependency optimizer invalidation for patch edits

*Source batch: `2026-11-vite-release-notes`.*

Editing a dependency patch in place now invalidates cached pre-bundled dependencies even if the lockfile itself stays the same.

### Cache directory without a package manifest

Starting in 8.1.0-beta.0, Vite can default `cacheDir` to `node_modules/.vite` when `node_modules` exists even if the project has no `package.json`.
