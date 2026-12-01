# Svelte 5 migration

## Upgrade sequence and tooling

### Upgrading from Svelte 3

Source batch: `5.0.0`.

For projects on Svelte 3, complete the Svelte 4 migration before upgrading to Svelte 5. [Svelte 4 migration guide](https://svelte.dev/docs/svelte/v4-migration-guide)

### Vite plugin upgrade

Source batch: `5`.

The Svelte 5 release pairs `svelte@^5` with `@sveltejs/vite-plugin-svelte@^4.0.0` for the upgrade from Svelte 4.

```json
{
  "devDependencies": {
    "@sveltejs/vite-plugin-svelte": "^4.0.0",
    "svelte": "^5"
  }
}
```

### Per-component migration in VS Code

Source batch: `5`.

With a component open in VS Code and the Svelte extension installed, run **Migrate Component to Svelte 5 Syntax** from the Command Palette to convert that component.

## Finishing component migrations

### `let:` directives with a `children` snippet

Source batch: `2026-10-svelte-release-notes`.

Svelte 5.57.2 rejects `let:` directives on a component invocation that also supplies a `children` snippet. When migrating a default slot, pass its values as arguments to the snippet and declare them as snippet parameters. [Release change](https://github.com/sveltejs/svelte/pull/18873)

### Reactive assignments retained by the migrator

Source batch: `2026-10-svelte-release-notes`.

The Svelte 5.57.2 migrator preserves a dependency-free `$:` assignment when it cannot convert it to a declaration. Check the retained assignment when finishing the component’s migration. [Release change](https://github.com/sveltejs/svelte/pull/18817)
