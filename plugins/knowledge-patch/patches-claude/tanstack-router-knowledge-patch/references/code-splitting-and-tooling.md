# Code Splitting, Route Generation, and Build Tooling

## Automatic and lazy route splitting

### Vite plugin order for automatic splitting

Automatic file-route splitting runs in the bundler plugin. In Vite, register `tanstackRouter` before the React plugin.

```ts
import { defineConfig } from 'vite'
import react from '@vitejs/plugin-react'
import { tanstackRouter } from '@tanstack/router-plugin/vite'

export default defineConfig({
  plugins: [tanstackRouter({ autoCodeSplitting: true }), react()],
})
```

### Lazy file route options

`createLazyFileRoute` accepts four options: `component`, `errorComponent`, `pendingComponent`, and `notFoundComponent`. Keep route matching and data-loading options in the critical route file.

### File-route loader splitting

Automatic file-route splitting keeps loaders eager by default. To split `loader`, opt in through the bundler plugin's automatic code-splitting options.

### Lazy components on route revisits

Source batch: `1.170.28`.

When you revisit a code-split route, the router reuses its resolved lazy component, avoiding the pending UI caused by loading that component again.

## Virtual paths and physical route generation

### Dots in virtual routes

Dots stay literal in explicit virtual paths and pathless layout IDs. For example, `route('/releases/v1.2', 'release.tsx')` keeps `v1.2` as one URL segment.

### Literal underscores in route paths

Leading and trailing underscores are literal in virtual `route()` paths, including under pathless layouts. Physical filenames use bracket escapes, so `[_]docs[_]/index.tsx` keeps `_docs_` in the generated index path. Index generation also preserves escaped underscores in `physical()` prefixes and `__virtual.ts` subtrees.

### Physical mounts of virtual subtrees

A `physical()` mount can target a subtree rooted by `__virtual.ts`. The generator resolves paths through nested virtual layouts that mount additional physical routes.

### Virtual route config imports

The generator uses `jiti` to load virtual route config files and resolves their imports using `tsconfig.json` path aliases.

### Regex metacharacters in route tokens

File-based route generation accepts custom `routeToken` and `indexToken` strings that start with regex metacharacters, such as `"+route"` and `"+index"`.

### Generated route tree ordering

When routes tie on segment count and index-token ordering, the generator sorts the tied routes by `routePath`, making their order in `routeTree.gen.ts` reproducible across machines.

## Build transforms and bundlers

### Angle-bracket assertions in route files

Route and Start import-protection transforms accept TypeScript angle-bracket assertions such as `<Config>value` when the filename identifies a plain `.ts` file.

### Multiple router plugin instances

Each router plugin instance uses its own route metadata. Multiple instances in a build can transform their own route files independently.

### Bundler compatibility

The router plugin supports Rsbuild and accepts Vite 8 and `vite-plugin-solid@3.0.0-0` as peer versions.

## Fast Refresh and hot updates

### React route component Fast Refresh

React Fast Refresh preserves state for automatically split route components, including components declared with lowercase function names. Lowercase function declarations also preserve state in unsplit root route options such as shell, pending, and error components.

### Vite Fast Refresh for typed root routes

Vite Fast Refresh recognizes root routes created with a type argument, such as `createRootRouteWithContext<RouterContext>()`.

### Aliased route imports during HMR

Aliased route imports retain their generated route properties after a hot update.

### React route HMR on webpack and Rspack

The router plugin's React route HMR works on webpack and Rspack when the optional `react-refresh` runtime is absent.

## Package skills and CLI

### Intent skills and CLI

Router and Start packages provide agent skills and CLI entry points through `@tanstack/intent`.

### Loading published React Router skills

Source batch: `2026-10-tanstack-react-router-release-notes`.

Use package-qualified `intent load` IDs of the form `@tanstack/<package>#<skill>` for skill references across installed packages. React Router 1.170.46 publishes these three skills.

```sh
intent load @tanstack/react-router#react-router
intent load @tanstack/react-router#compositions/router-query
intent load @tanstack/react-router#lifecycle/migrate-from-react-router
```
