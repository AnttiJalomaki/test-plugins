# Frameworks and Migrations

## Angular builders and dependencies

### Angular on Vite (Preview)

Source batch: `10.5.0`.

Set `framework: '@storybook/angular-vite'` in `.storybook/main.ts` to use Vite for Angular stories, docs, and component tests. The Angular-to-Vite automigration installs `@analogjs/vite-plugin-angular`, preserves `zone.js`, and configures the Vitest addon when applicable.

### Angular 22 on Webpack

Source batch: `10.5.0`.

The Webpack-based `@storybook/angular` framework supports Angular 22.

### Angular Vite peer dependencies

Source batch: `10.5.1`.

In 10.5.1, `@storybook/angular-vite` adds TypeScript 6 peer support and drops its peer dependency on `@angular/platform-browser-dynamic`.

### Angular Vite plugin minimum

Source batch: `2026-10-storybookjs-storybook-release-notes`.

Starting in Storybook 10.6.2, `@storybook/angular-vite` requires `@analogjs/vite-plugin-angular` 2.7.3 or later.

### Angular Vitest browser mode in workspaces

Source batch: `10.5.1`.

Starting in 10.5.7, the Vitest addon for Angular serves dependencies from ancestor `node_modules` directories in browser mode, including dependencies hoisted to the workspace root.

## Svelte and SvelteKit

### Svelte 5 snippets in Svelte CSF

Source batch: `9.0-10.0`.

Svelte CSF supports Svelte 5 runes and snippets. Use a `template` snippet to render a story with its supplied args.

```svelte
<Story name="Default" args={{ exampleProp: true }}>
  {#snippet template(args)}
    <MyComponent {...args} />
  {/snippet}
</Story>
```

### Svelte async components and SvelteKit state mocks

Source batch: `9.0-10.0`.

Storybook 10 supports Svelte async components and can mock SvelteKit’s `$app/state` module.

## React Native and web

### Shared React Native and web stories

Source batch: `9.0-10.0`.

Storybook 9 lets React Native and React Native Web run side by side in one mobile project. Use the same stories on devices or simulators and with the web Docs and Test addons.

## Next.js mocks

### Next.js link mocks

Source batch: `10.5.0`.

`@storybook/nextjs-vite` mocks `next/link` and supports `useLinkStatus`. The Next.js link mock supports `as` and calls the supplied `onClick` before preventing default navigation.

### Next.js 16.4 App Router mock

Source batch: `2026-10-storybookjs-storybook-release-notes`.

Storybook 10.6.3 updates its App Router mock to work with Next.js 16.4.

## TanStack previews and routing

### TanStack preview typing

Source batch: `10.5.0`.

Import `TanStackPreview` from `@storybook/tanstack-react` to type a CSF factory preview.

### TanStack Router mocks

Source batch: `10.5.0`.

The integration uses TanStack Router’s real `Outlet` for nested routes. The `createRoute` mock normalizes route groups, and a route mock defined with `RouteOptions` takes either `id` or `path`.

### TanStack pathless layout routes

Source batch: `10.5.1`.

Starting in 10.5.2, story routing supports pathless layout routes defined with an `id` and no `path`.

### TanStack route IDs

Source batch: `10.5.1`.

In 10.5.5, Storybook preserves explicit IDs when it clones TanStack routes that have a path. In 10.5.9, it also preserves the layout ID when it clones a standalone index file route.

### TanStack route component overrides

Source batch: `10.5.1`.

Starting in 10.5.5, stories render the replacement route component specified in `routeOverrides`.

### TanStack Hydrate support

Source batch: `10.5.1`.

Stories can use `Hydrate` with the TanStack React integration starting in 10.5.2.

### TanStack router loading

Source batch: `10.5.1`.

Starting in 10.5.8, the TanStack integration waits for the router to load before rendering the story.

### TanStack Link mock hrefs

Source batch: `10.5.1`.

Starting in 10.5.9, the TanStack `Link` mock renders real hrefs. Interaction tests can assert the destination on the rendered anchor.

### TanStack Router path interpolation

Source batch: `2026-09-storybookjs-storybook-release-notes`.

Starting in Storybook 10.6.1, the TanStack integration supports both signatures of TanStack Router's `interpolatePath`.

### Cloudflare Vite plugin in TanStack projects

Source batch: `10.5.1`.

Starting in 10.5.8, Storybook’s TanStack React framework strips `@cloudflare/vite-plugin` from the Vite config it inherits from the app.

## Preact compatibility

### Preact 11 support

Source batch: `2026-10-storybookjs-storybook-release-notes`.

Storybook 10.6.2 adds support for Preact 11.
