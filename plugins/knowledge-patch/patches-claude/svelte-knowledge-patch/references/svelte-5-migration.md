# Svelte 5 migration

## Upgrade dependencies

### Upgrading from Svelte 3

For projects on Svelte 3, complete the Svelte 4 migration before upgrading to Svelte 5. [Svelte 4 migration guide](https://svelte.dev/docs/svelte/v4-migration-guide)

_Source batch: `5.0.0`._

### Vite plugin upgrade

The Svelte 5 release pairs `svelte@^5` with `@sveltejs/vite-plugin-svelte@^4.0.0` for the upgrade from Svelte 4.

```json
{
  "devDependencies": {
    "@sveltejs/vite-plugin-svelte": "^4.0.0",
    "svelte": "^5"
  }
}
```

_Source batch: `5`._

## Convert components and finish migration

### Per-component migration in VS Code

With a component open in VS Code and the Svelte extension installed, run **Migrate Component to Svelte 5 Syntax** from the Command Palette to convert that component.

_Source batch: `5`._

### `let:` directives with a `children` snippet

Svelte 5.57.2 rejects `let:` directives on a component invocation that also supplies a `children` snippet. When migrating a default slot, pass its values as arguments to the snippet and declare them as snippet parameters. [Release change](https://github.com/sveltejs/svelte/pull/18873)

_Source batch: `2026-10-svelte-release-notes`._

### Reactive assignments retained by the migrator

The Svelte 5.57.2 migrator preserves a dependency-free `$:` assignment when it cannot convert it to a declaration. Check the retained assignment when finishing the component’s migration. [Release change](https://github.com/sveltejs/svelte/pull/18817)

_Source batch: `2026-10-svelte-release-notes`._
