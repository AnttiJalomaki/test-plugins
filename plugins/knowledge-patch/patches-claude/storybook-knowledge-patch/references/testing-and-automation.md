# Testing and Automation

## Running and authoring component tests

### Storybook 9 Test widget

Source batch: `9.0-10.0`.

Run selected test types across all stories from the Test widget, then filter the sidebar to stories with warnings or errors. Watch mode reruns affected tests when you save a file.

### Module automocking across builders

Source batch: `9.0-10.0`.

Storybook 10’s `sb.mock` works with Vite and Webpack. Mocks are available both in development and in static production builds.

### Experimental tests attached to stories

Source batch: `9.0-10.0`.

CSF factory stories can attach named tests through `.test()`. The callback receives the story’s play context, and tag filters can hide test entries from the sidebar.

```ts
Primary.test('renders a button', async ({ canvas }) => {
  await canvas.findByRole('button');
});
```

### Skip tags on story tests

Source batch: `10.5.0`.

Tags that mark a CSF factory story to be skipped also apply to its `.test()` children.

### Experimental React Server Component tests

Source batch: `9.0-10.0`.

Storybook 10 offers experimental component testing for React Server Components through its early access program. RSC component testing is also available directly in Vitest.

## Vitest projects and browser tests

### Vitest project globals

Source batch: `10.5.0`.

Pass `initialGlobals` to `storybookTest()` to pin globals for a Vitest project. For a Storybook with a `theme` global, `storybookTest({ initialGlobals: { theme: 'dark' } })` lets that project run under the dark theme.

### Vitest 5 browser tests

Source batch: `2026-09-storybookjs-storybook-release-notes`.

Starting in Storybook 10.6.1, the Vitest addon supports running browser tests with Vitest 5.

### Vitest addon browser permissions

Source batch: `2026-10-storybookjs-storybook-release-notes`.

Storybook 8.6.19 and 9.1.21 disable file writes and command execution from the browser in the Vitest addon.

## CLI initialization and tooling

### Browser launch and agent-run upgrades

Source batch: `10.5.0`.

The CLI honors `BROWSER` and `BROWSER_ARGS` when opening a browser. Under an agent, `storybook dev` skips automatic browser launch and `storybook upgrade` installs the MCP integration.

### pnpm catalogs during initialization

Source batch: `10.5.0`.

`storybook init` supports pnpm catalogs when adding Vitest addon dependencies.

### Prerelease community frameworks in init

Source batch: `2026-11-storybookjs-storybook-release-notes`.

Starting in Storybook 10.6.7, `storybook init` supports prerelease versions of community frameworks.

### CLI setup for Mock Service Worker

Source batch: `10.5.1`.

Starting in 10.5.5, the CLI’s AI setup instructions use `msw-storybook-addon` v3.

### Oxlint support

Source batch: `10.5.1`.

Starting in 10.5.6, `eslint-plugin-storybook` supports use as a JavaScript plugin in Oxlint.

## Review and MCP integration

### Experimental Agentic Review

Source batch: `10.5.0`.

Enable AI-curated visual changesets and story search results with `features.experimentalReview: true` in `.storybook/main.ts`. The flag is unset by default so the CLI plugins can enable it.

### Experimental MCP CLI

Source batch: `10.5.0`.

Enable the `STORYBOOK_FEATURE_AI_CLI` environment flag to use `storybook ai` as an MCP passthrough. Instance discovery considers the working directory and Storybook config directory. Use `--port` or `-p` to select an instance by port.

### MCP request validation

Source batch: `2026-10-storybookjs-storybook-release-notes`.

Storybook 8.6.19 and 9.1.21 validate MCP request origins and add a host validation warning.

### MCP composition schema

Source batch: `2026-11-storybookjs-storybook-release-notes`.

Starting in Storybook 10.6.7, the published MCP composition schema matches the schema served by a hosted Storybook.
