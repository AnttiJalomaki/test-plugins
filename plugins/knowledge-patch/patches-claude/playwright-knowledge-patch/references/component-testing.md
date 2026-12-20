# Component Testing

## Package removals and migration

### Svelte component testing package
Version boundary: Removed in 1.59.0

Playwright removed `@playwright/experimental-ct-svelte`.

Source: <https://playwright.dev/docs/release-notes>

### Experimental component packages stop receiving updates
Version boundary: Changed in 1.63.0

The experimental `@playwright/experimental-ct-react`, `@playwright/experimental-ct-react17`, and `@playwright/experimental-ct-vue` packages will no longer receive updates. To move to the stories model, follow the [migration guide](https://playwright.dev/docs/test-components#migration-from-the-experimental-packages).

Source: <https://github.com/microsoft/playwright/releases/tag/v1.63.0>

## Stories and galleries

### Component testing with stories and galleries
Version boundary: Changed in 1.62.0

Serve a gallery page that renders stories on demand, each wrapping a component in one scenario. The `mount` fixture navigates to the gallery and returns a locator scoped to the story root, as in `const component = await mount('components/Expandable/Stateful')`. Pass a story type as a type argument to check props and use the locator’s `update(props)` or `unmount()` to rerender or tear down the story.

Source: <https://github.com/microsoft/playwright/releases/tag/v1.62.0>

### Typed component story IDs
Version boundary: Added in 1.63.0

The generated `Stories` registry can now type story IDs passed to the `mount()` fixture.

Source: <https://github.com/microsoft/playwright/releases/tag/v1.63.0>
