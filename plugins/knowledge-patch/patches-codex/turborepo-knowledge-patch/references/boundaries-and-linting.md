# Package Boundaries and Environment Linting

## Experimental package boundaries

### Experimental package boundaries

(2.4.0) Use `turbo boundaries` to find imports of files outside a package's directory and imports of packages missing from its declared dependencies.

### Package boundary checks

(2.5.0) Package names can serve as tags in experimental boundary rules. Boundary checks also resolve `tsconfig` path aliases.

### Import attributes in boundary checks

(2.7.0) `turbo boundaries` can parse imports that use import attributes.

### Package boundary checks

(2.10.0) `turbo boundaries` detects circular package dependencies and resolves `.js` import specifiers to `.ts` files in TypeScript. As of 2.10.6, it also checks dynamic imports.

### Files skipped by boundary checks

(2026-09-turbo-release-notes-2) `turbo boundaries` skips `node_modules` and ignores relative imports that resolve there. Starting in 2.11.3, it also skips files ignored by Git. [#13191](https://github.com/vercel/turborepo/pull/13191) · [#13284](https://github.com/vercel/turborepo/pull/13284) · [#14137](https://github.com/vercel/turborepo/pull/14137)

## Package and task graph cycles

### Task graph cycle validation

(2.9.0) A package dependency cycle is allowed as long as the resulting task graph is acyclic. Independent tasks in two mutually dependent packages can run. If both packages configure `build` with `"dependsOn": ["^build"]`, the resulting build-task cycle still fails validation.

### Package-cycle diagnostics

(2.4.0) A package-graph cycle error now suggests sets of dependency edges to remove. Removing every edge in any one suggested set breaks the reported cycle.

### Peer dependencies in the package graph

(2.10.0) Turborepo excludes `peerDependencies` from package graph edges. A peer declaration alone no longer provides an edge for `^` task dependencies.

## ESLint Flat Config

### ESLint Flat Config

(2.4.0) `eslint-config-turbo` and `eslint-plugin-turbo` support ESLint 9 Flat Config and remain compatible with ESLint 8. Spread the flat shareable config into the exported array, or register the plugin directly in `eslint.config.mjs`.

```js
import turbo from "eslint-plugin-turbo";

export default [
  {
    plugins: { turbo },
    rules: { "turbo/no-undeclared-env-vars": "error" },
  },
];
```

## Biome environment checks

### Biome checks for undeclared environment variables

(2.7.0) Biome 2.3.10 detects the Turborepo domain from repository dependencies. Enable the nursery rule in `biome.json` to catch environment variables missing from the Turborepo configuration.

```json
{
  "linter": {
    "rules": {
      "nursery": {
        "noUndeclaredEnvVars": "error"
      }
    }
  }
}
```
