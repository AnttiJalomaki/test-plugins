# Configuration and manager

## Distribution and Vite configuration

### ESM-only distribution

Source batch: `9.0-10.0`.

Storybook 10 publishes only ES modules and requires Node support for loading them with `require()`. The release notes list Node 20.16+, 22.19+, or 24+.

### Vite configuration loader

Source batch: `10.5.0`.

Set `configLoader` in the Vite builder options to select how Vite loads its configuration. In a Vite framework’s options, use `builder: { configLoader: 'runner' }` to select the runner loader.

### Vite Plus compatibility

Source batch: `10.5.0`.

The optional `vite-plus` peer dependency range includes `0.2.x`.

### Vite preview build stats

Source batch: `2026-11-storybookjs-storybook-release-notes`.

Starting in Storybook 10.6.8, Vite builds that emit `preview-stats.json` include the full bundler graph in that file.

## Project initialization

### pnpm catalogs during initialization

Source batch: `10.5.0`.

`storybook init` supports pnpm catalogs when adding Vitest addon dependencies.

### Prerelease community frameworks in init

Source batch: `2026-11-storybookjs-storybook-release-notes`.

Starting in Storybook 10.6.7, `storybook init` supports prerelease versions of community frameworks.

## Sidebar, manager, and display parameters

### Default tag exclusion

Source batch: `9.0-10.0`.

The sidebar can exclude stories by tag. Set the initial filter state in `.storybook/main.ts` to hide stories tagged `experimental` by default.

```ts
export default {
  tags: { experimental: { defaultFilterSelection: 'exclude' } },
};
```

### Manager favicon override

Source batch: `10.5.0`.

Add a favicon link to `.storybook/manager-head.html` to override the manager favicon. For a favicon served from a Storybook static directory, use `<link rel="icon" href="./favicon.ico" />`.

### Legacy viewport default

Source batch: `10.5.0`.

Storybook warns on the legacy `viewport.defaultViewport` parameter. Set the initial viewport in the preview’s `initialGlobals`, for example `initialGlobals: { viewport: { value: 'mobile1', isRotated: false } }`.

### Measure and Outline per story

Source batch: `10.5.0`.

Measure and Outline honor their `disable` parameters. To turn off both for a story, use `parameters: { measure: { disable: true }, outline: { disable: true } }`.

## Security patches and embedding

### Storybook 10 security patches

Source batch: `2026-10-storybookjs-storybook-release-notes`.

Storybook 10.6.2 contains fixes for `GHSA-f2ph-cmg5-wxc8` and `GHSA-px85-f4q5-jh77`.

### Dev server embedding and preview messages

Source batch: `2026-10-storybookjs-storybook-release-notes`.

Storybook 8.6.19 and 9.1.21 restrict dev server iframe embedding to localhost origins. The preview accepts `postMessage` traffic only from known manager origins.

### StackBlitz dev server embedding

Source batch: `2026-11-storybookjs-storybook-release-notes`.

Storybook 10.6.6 restores support for embedding the dev server in StackBlitz.
