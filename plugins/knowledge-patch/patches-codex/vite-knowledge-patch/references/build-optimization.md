# Builds and Dependency Optimization

## Build inputs and watch behavior

### Plugin resolution of build inputs

Source: `8.1.5-8.2.1`.

Starting in 8.2.0, plugins can resolve entries supplied through the top-level build input option.

### Library entries derived from build inputs

Source: `8.1.5-8.2.1`.

Starting in 8.2.1, deriving a library entry from the top-level input leaves the supplied config object intact.

### Build watch options on the command line

Source: `github-changelog-part-002`.

In Vite 6, `vite build --watch` preserves the options already set in `build.watch`.

## Build manifests and asset emission

### JavaScript entries in the build manifest

Source: `6.0.1`.

Vite preserves an existing JavaScript entry in the build manifest when another output uses the same manifest key.

### JavaScript imports in the build manifest

Source: `7.2.0`.

As clarified in 7.2.5, the `imports` field in `manifest.json` lists only JavaScript chunks.

### Manifest key for combined CSS

Source: `github-changelog-part-002`.

Starting in 6.0.2, with `build.cssCodeSplit: false`, look up the combined stylesheet under the manifest key `'style.css'`. Read that record's `file` field for the emitted URL path.

### Standalone CSS entries in the build manifest

Source: `github-changelog-part-001`.

Vite 8 includes an `assets` field on manifest records for standalone CSS entry points, so manifest consumers can find assets referenced by those stylesheets.

### Worker chunks in the build manifest

Source: `2026-11-vite-release-notes`.

With `build.manifest` enabled, the build manifest now includes worker chunks so consumers can locate the emitted worker files.

### Build manifest access from the build environment

Source: `2026-11-vite-release-notes`.

Build integrations can read the manifest directly from the build environment.

### Asset emission with shared builds and combined CSS

Source: `7.1.0`.

Starting in 7.1.7, SSR builds honor `emitAssets: true` with `sharedConfigBuild: true`. Starting in 7.1.10, CSS emission also respects `emitAssets` when `cssCodeSplit: false`.

## Experimental chunk import maps

### Experimental chunk import maps

Source: `8.1`.

Set `build.chunkImportMap` to keep chunk import specifiers stable when the imported chunks change. This option is incompatible with `experimental.renderBuiltUrl`.

```js
export default {
  build: { chunkImportMap: true },
}
```

### CSS in chunk import maps

Source: `github-changelog-part-001`.

Starting in 8.2.0-beta.0, builds with `build.chunkImportMap` also map CSS chunks.

### Client chunk import maps with shared plugins

Source: `8.1.5-8.2.1`.

Starting in 8.2.1, client builds support `build.chunkImportMap` with `sharedPlugins: true`.

## Dependency discovery and optimizer configuration

### Dependency optimization in SSR

Source: `github-changelog-part-002`.

Vite 6 supports discovery and pre-bundling in SSR environments. An SSR optimizer include can target a nested dependency, for example `environments.ssr.optimizeDeps.include: ['parent-dep > nested-dep']`.

### Dependency optimizer platform

Source: `github-changelog-part-002`.

Set `optimizeDeps.esbuildOptions.platform` to select the platform esbuild targets while pre-bundling dependencies, for example `platform: 'node'` for an SSR optimizer configuration.

### Preserving the optimizer's environment

Source: `github-changelog-part-002`.

Starting in 6.0.4, when an environment sets `keepProcessEnv: true`, its dependency optimizer preserves `process.env.NODE_ENV`.

### Dependency optimizer TypeScript configuration

Source: `2026-11-vite-release-notes`.

The dependency optimizer now honors the top-level `tsconfig` option during both dependency scanning and dependency bundling.

### Plus signs in optimized dependency subpaths

Source: `8.0.1`.

Dependency optimization supports package export subpaths containing a literal `+`. For example, `import 'pkg/feature+extra'` works if `pkg` exports `./feature+extra`.

## Optimizer caching and development requests

### Dependency optimizer lockfiles

Source: `6.1.0`.

The dependency optimizer recognizes Bun's `bun.lock` text lockfile when deciding whether to reuse pre-bundled dependencies.

Source: `github-changelog-part-001`.

The dependency optimizer recognizes Rush lockfiles starting in 7.2.0-beta.0 and adds aube and nub lockfile support in 8.2.0-beta.0. These lockfiles can drive invalidation of pre-bundled dependencies when dependencies change.

### Cache directory without a package manifest

Source: `github-changelog-part-001`.

Starting in 8.1.0-beta.0, Vite can default `cacheDir` to `node_modules/.vite` when `node_modules` exists even if the project has no `package.json`.

### Dependency optimizer invalidation for patch edits

Source: `2026-11-vite-release-notes`.

Editing a dependency patch in place now invalidates cached pre-bundled dependencies even if the lockfile itself stays the same.

### Outdated optimized dependency requests

Source: `7.3.0`.

Starting in 7.3.1, set `optimizeDeps.ignoreOutdatedRequests` to `true` to ignore outdated requests for optimized dependencies during development.

```ts
export default {
  optimizeDeps: { ignoreOutdatedRequests: true },
}
```

## Interop in optimized dependencies

### External modules in optimized dependencies

Source: `6.3.0`.

Starting in 6.3.4, `require()` calls for external modules from optimized dependencies return plain objects.

### Dynamic imports of optimized CommonJS dependencies

Source: `8.1.5-8.2.1`.

Starting in 8.1.5, interop for a dynamic import of an optimized CommonJS dependency follows the importing module's format.

### Plugin-injected imports in optimized dependencies

Source: `8.1.5-8.2.1`.

Starting in 8.2.0, Vite applies import interop to imports that plugins inject into optimized dependency files.
