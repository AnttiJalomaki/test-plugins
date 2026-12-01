# Migration and Runtime Requirements

## Removed options and replacement APIs

### Removed filesystem cache option

Source: `github-changelog-part-002`.

Remove `server.fs.cachedChecks` when upgrading to Vite 6.

### Removed dependency optimizer option

Source: `2026-11-vite-release-notes`.

`optimizeDeps.rollupOptions` has been removed. Move dependency optimizer bundler settings to `optimizeDeps.rolldownOptions`.

### Alias resolver migration

Source: `github-changelog-part-001`.

Vite 8 deprecates `customResolver` on `resolve.alias` entries. Use a plugin with `enforce: 'pre'` and a `resolveId` hook for custom resolution.

### Resolver API deprecation

Source: `github-changelog-part-001`.

Vite 7 deprecates `ResolvedConfig.createResolver`. Use `createIdResolver` for environment-aware ID resolution.

### Hot update hook type

Source: `github-changelog-part-002`.

Vite 6 names the options type for the environment-aware `hotUpdate` hook `HotUpdateOptions`. Update imports that still use `HotUpdateContext`.

### Default environment options type

Source: `6.3.0`.

Vite removed `keepProcessEnv` from the `DefaultEnvironmentOptions` type.

## Deprecation warnings and CLI migration

### Future deprecation warnings

Source: `7.1.0`.

Set `future: 'warn'` to enable all available migration warnings, including those for `server.pluginContainer`, `server.reloadModule`, `server.warmupRequest`, `server.hot`, and the SSR argument in plugin hooks. The `removeSsrLoadModule` warning also covers `server.ssrFixStacktrace` and `server.ssrRewriteStacktrace`.

```ts
export default {
  future: 'warn',
}
```

### Dependency optimization commands

Source: `6.1.0`.

The standalone `vite optimize` command is deprecated. Use `vite --force` to start the dev server and re-run dependency optimization in all environments where it is enabled.

### `envFile` deprecation warning

Source: `8.1`.

Vite now warns when you set the deprecated `envFile` option.

### Config loader stabilization

Source: `2026-11-vite-release-notes`.

The `--configLoader` CLI option is stable, and its `runner` value is deprecated.

## Bundler, transform, and browser-target migration

### Rolldown migration

Source: `8`.

Vite 8 translates existing `esbuild` and `rollupOptions` settings to their Oxc and Rolldown equivalents. To isolate bundler compatibility issues before upgrading Vite, try `rolldown-vite` on Vite 7 first.

### JSX side-effect setting migration

Source: `8.1`.

Starting in 8.1.1, Vite inverts `esbuild.jsxSideEffects` when translating it to `oxc.jsx.pure`. For example, `esbuild.jsxSideEffects: true` maps to `oxc.jsx.pure: false`.

### Baseline browser target

Source: `7.0.0`.

Vite 7 changes the default `build.target` from `'modules'` to `'baseline-widely-available'`, targeting Chrome 107, Edge 107, Firefox 104, and Safari 16.0. Vite refreshes these minimum browser versions with each major release to match Baseline Widely Available.

### esbuild dependency range

Source: `7.3.0`.

Vite now depends on esbuild `^0.27.0`, up from `^0.25.0`. Use the new range if you pin Vite's esbuild dependency through a package manager override.

### Legacy minifier preference

Source: `8.1`.

Starting in 8.1.4, the legacy plugin prefers Oxc for minification.

## Testing, React, and project scaffolding

### Vitest compatibility

Source: `7`.

Vitest supports Vite 7 starting in Vitest 3.2.

### React plugin v6

Source: `8`.

`@vitejs/plugin-react` v6 uses Oxc for React Refresh and drops its Babel dependency. To opt in to React Compiler, use the plugin's `reactCompilerPreset` helper with `@rolldown/plugin-babel`. The v5 plugin still works with Vite 8, so the two upgrades can be done separately.

### nub support in create-vite

Source: `9.2.0`.

Use the nub package manager to scaffold Vite projects with `create-vite` 9.2.0.
