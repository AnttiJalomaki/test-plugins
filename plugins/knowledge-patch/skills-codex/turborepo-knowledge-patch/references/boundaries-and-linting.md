# Package Boundaries and Environment Linting

## Boundary checks and imports

### Experimental package boundaries
Version boundary: Added in 2.4.0

Run `turbo boundaries` to detect imports of files outside the importing package's directory and imports of packages absent from its dependencies.

Source: <https://turborepo.dev/blog/turbo-2-4>

### Experimental package boundary rules and imports
Version boundary: Added in 2.5.0

Experimental boundary checks support package rules, package names as tags, TypeScript path aliases, and import attributes.

Source: <https://turborepo.dev/blog/turbo-2-5>

### Package boundary checks
Version boundary: Changed in 2.10.0

`turbo boundaries` detects circular package dependencies and can resolve TypeScript imports with a `.js` extension to the corresponding `.ts` files.

Source: <https://turborepo.dev/blog/2-10>

### Dynamic imports in boundary checks
Version boundary: Changed in 2.10.6

`turbo boundaries` checks dynamic imports.

Source: <https://github.com/vercel/turborepo/releases/tag/v2.10.6>

### Git-ignored files in boundary checks
Version boundary: Changed in 2.11.3

`turbo boundaries` skips files ignored by Git.

Source: <https://github.com/vercel/turborepo/releases/tag/v2.11.3>

## Package and task cycles

### Package-cycle diagnostics
Version boundary: Changed in 2.4.0

When the package graph contains a cycle, the diagnostic suggests alternative sets of directed dependency edges to remove. Removing every edge in any one suggested set breaks the reported cycle.

Source: <https://turborepo.dev/blog/turbo-2-4>

### Task graph cycle validation
Version boundary: Changed in 2.9.0

Package dependency cycles are allowed as long as the task graph is acyclic. In two mutually dependent packages, a task with no task dependencies can run, while a `build` task with `"dependsOn": ["^build"]` in both packages creates a task cycle and fails.

Source: <https://turborepo.dev/blog/2-9>

## Environment linting

### ESLint 9 Flat Config
Version boundary: Added in 2.4.0

`eslint-config-turbo` and `eslint-plugin-turbo` support ESLint 9 Flat Config and remain compatible with ESLint 8. Spread the preset array from `eslint-config-turbo` into your flat config, or register the plugin directly to enable its rule.

```js
import turbo from "eslint-plugin-turbo";

export default [
  {
    plugins: { turbo },
    rules: { "turbo/no-undeclared-env-vars": "error" },
  },
];
```

Source: <https://turborepo.dev/blog/turbo-2-4>

### Biome checks for undeclared environment variables
Version boundary: Added in Biome 2.3.10

Biome 2.3.10 and later automatically activates the Turborepo domain based on repository dependencies. The `noUndeclaredEnvVars` rule can flag undeclared environment variable usage that can cause unexpected cache hits, and must be enabled manually while it is in the nursery group.

```json
{
  "linter": {
    "rules": {
      "nursery": { "noUndeclaredEnvVars": "error" }
    }
  }
}
```

Source: <https://turborepo.dev/blog/turbo-2-7>
