# Migration and Runtime Requirements

## Removed options and API migrations

### Removed dependency optimizer option

*Source batch: `2026-11-vite-release-notes`.*

`optimizeDeps.rollupOptions` has been removed. Move dependency optimizer bundler settings to `optimizeDeps.rolldownOptions`.

### Alias resolver migration

Vite 8 deprecates `customResolver` on `resolve.alias` entries. Use a plugin with `enforce: 'pre'` and a `resolveId` hook for custom resolution.

### Resolver API deprecation

Vite 7 deprecates `ResolvedConfig.createResolver`. Use `createIdResolver` for environment-aware ID resolution.

### Hot update hook type

Vite 6 names the options type for the environment-aware `hotUpdate` hook `HotUpdateOptions`. Update imports that still use `HotUpdateContext`.

### Default environment options type

*Source batch: `6.3.0`.*

Vite removed `keepProcessEnv` from the `DefaultEnvironmentOptions` type.

### Removed filesystem cache option

Remove `server.fs.cachedChecks` when upgrading to Vite 6.

### Dependency optimization commands

*Source batch: `6.1.0`.*

The standalone `vite optimize` command is deprecated. Use `vite --force` to start the dev server and re-run dependency optimization in all environments where it is enabled.

## Migration warnings and configuration loading

### Future deprecation warnings

*Source batch: `7.1.0`.*

Set `future: 'warn'` to enable all available migration warnings, including those for `server.pluginContainer`, `server.reloadModule`, `server.warmupRequest`, `server.hot`, and the SSR argument in plugin hooks. The `removeSsrLoadModule` warning also covers `server.ssrFixStacktrace` and `server.ssrRewriteStacktrace`.

```ts
export default {
  future: 'warn',
}
```

### `envFile` deprecation warning

*Source batch: `8.1`.*

Vite now warns when you set the deprecated `envFile` option.

### Config loader stabilization

*Source batch: `2026-11-vite-release-notes`.*

The `--configLoader` CLI option is stable, and its `runner` value is deprecated.

### JSON imports in Vite configuration

In 8.3.0-beta.0, the config loader warns about named imports from JSON. Import the whole JSON object as the default import and read the properties from it.

## Bundler, plugin, and toolchain compatibility

### Rolldown migration

*Source batch: `8`.*

Vite 8 translates existing `esbuild` and `rollupOptions` settings to their Oxc and Rolldown equivalents. To isolate bundler compatibility issues before upgrading Vite, try `rolldown-vite` on Vite 7 first.

### React plugin v6

*Source batch: `8`.*

`@vitejs/plugin-react` v6 uses Oxc for React Refresh and drops its Babel dependency. To opt in to React Compiler, use the plugin's `reactCompilerPreset` helper with `@rolldown/plugin-babel`. The v5 plugin still works with Vite 8, so the two upgrades can be done separately.

### Vitest compatibility

*Source batch: `7`.*

Vitest supports Vite 7 starting in Vitest 3.2.

### esbuild dependency range

*Source batch: `7.3.0`.*

Vite now depends on esbuild `^0.27.0`, up from `^0.25.0`. Use the new range if you pin Vite's esbuild dependency through a package manager override.

### nub support in create-vite

*Source batch: `9.2.0`.*

Use the nub package manager to scaffold Vite projects with `create-vite` 9.2.0.
