# Story authoring and docs

## Docs deprecation

### ExternalDocs deprecation

Source batch: `10.5.0`.

`ExternalDocs` is deprecated.

## UI authoring and validation

### Story and test authoring in the UI

Source batch: `9.0-10.0`.

Storybook 9 can create and edit stories from the UI. With the Test Codegen addon, record interactions, add assertions, and save the generated test from Storybook.

### UI story authoring validation

Source batch: `2026-10-storybookjs-storybook-release-notes`.

Storybook 8.6.19 and 9.1.21 limit component searches and story save paths to the project root. Story creation validates the component export name, and saving validates the story name and arg keys as identifiers.

## CSF factories and composed stories

### React CSF Factories preview

Source batch: `9.0-10.0`.

CSF Factories are in Preview for React in Storybook 10. A factory-based preview infers the types for metadata and stories, and existing CSF files can stay in their current format.

```ts
import preview from '../.storybook/preview';
import Button from './Button';

const meta = preview.meta({ component: Button });
export const Primary = meta.story({ args: { label: 'Button', primary: true } });
```

### CSF factory modules in Docs

Source batch: `10.5.0`.

Docs blocks can resolve CSF factory modules that use only named exports.

### Controls for composed stories

Source batch: `10.5.0`.

Controls load for stories from composed Storybook refs, including when a user opens a composed story through a direct link.

## Docs metadata and actions

### IDs for standalone MDX

Source batch: `10.5.0`.

Set `id` on the standalone page’s `<Meta>` block to choose an explicit ID, for example `<Meta title="Guides/Setup" id="setup-guide" />`.

### Accessible Docs actions

Source batch: `10.5.0`.

Set `ariaLabel` on a Docs `ActionItem` to give the action an accessible name, for example `ariaLabel: 'Open component source'`.

### Experimental React docgen service

Source batch: `10.5.0`.

Set `features.experimentalDocgenServer` to `true` in `.storybook/main.ts` to share React component metadata across MCP, Docs, and Controls. In this mode, arg types inferred from initial args yield to docgen and explicit `argTypes`.
