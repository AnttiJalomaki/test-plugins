# Component Testing

## Package removals and migration

### Svelte component testing package removed (1.59.1)

`@playwright/experimental-ct-svelte` is no longer available in this release.

### Experimental component packages stop receiving updates (2026-09-playwright-test-release-notes)

`@playwright/experimental-ct-react`, `@playwright/experimental-ct-react17`, and `@playwright/experimental-ct-vue` will no longer receive updates. Migrate to story-based component tests for continued updates. [Migration guide](https://playwright.dev/docs/test-components#migration-from-the-experimental-packages)

## Stories, galleries and types

### Component tests with stories and galleries (1.62.0)

Serve a gallery page that renders component stories by ID, with each story defining a scenario with its own props, mock data, or providers. The `mount` fixture returns a locator scoped to the story root with `update(props)` and `unmount()` methods, and accepts a story type parameter for prop checking.

```ts
test('expands on click', async ({ mount }) => {
  const component = await mount('components/Expandable/Stateful');
  await component.getByRole('button').click();
  await expect(component.getByTestId('expanded')).toHaveValue('true');
});
```

### Typed component story IDs (2026-09-playwright-test-release-notes)

The generated `Stories` registry can type the story IDs passed to the `mount` fixture.
