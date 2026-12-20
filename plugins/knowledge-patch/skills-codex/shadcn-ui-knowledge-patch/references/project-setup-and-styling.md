# Project Setup and Styling

## Project initialization and presets

### Scaffold a full project with `init`
Version boundary: Changed in 4

`init` can scaffold Next.js, Vite, TanStack Start, React Router, Astro, and Laravel projects. Next.js and Vite templates include dark mode. Pass `--monorepo` to scaffold a monorepo.

```sh
pnpm dlx shadcn@latest init -t next --monorepo
```

Source: <https://ui.shadcn.com/docs/changelog/2026-03-cli-v4>

### Default configuration for new projects
Version boundary: unversioned, documented as of 2026-12-20

`init --defaults` selects the `next` template and `nova` preset. The `create` alias accepts the same options, as in `pnpm dlx shadcn@latest create --name my-app --defaults`.

Source: <https://ui.shadcn.com/docs/cli>

### Choosing a component base
Version boundary: unversioned, documented as of 2026-12-20

Start a React Aria project with `pnpm dlx shadcn@latest init --base aria`. Use `base` for Base UI or `radix` for Radix.

Source: <https://ui.shadcn.com/docs/cli>

### Apply and switch design presets
Version boundary: Added in 4

Create a preset code in `shadcn/create` to carry colors, theme, icon library, fonts, and radius into a new project. Running `init --preset` inside an existing app reconfigures the app, including its components.

```sh
pnpm dlx shadcn@latest init --preset a1Dg5eFl
```

Source: <https://ui.shadcn.com/docs/changelog/2026-03-cli-v4>

### Component reinstallation during init
Version boundary: unversioned, documented as of 2026-12-20

Use `pnpm dlx shadcn@latest init --preset a2r6bw --no-reinstall` to skip reinstalling existing UI components, or pass `--reinstall` to reinstall them.

Source: <https://ui.shadcn.com/docs/cli>

### Applying part of a preset
Version boundary: unversioned, documented as of 2026-12-20

Use `pnpm dlx shadcn@latest apply a2r6bw --only theme` to apply the theme and skip component reinstallation. Use `--only font` to apply just the fonts.

Source: <https://ui.shadcn.com/docs/cli>

### Inspecting presets
Version boundary: unversioned, documented as of 2026-12-20

Use `shadcn preset decode a2r6bw` to inspect a code and `shadcn preset resolve` (alias `preset info`) to resolve the current project's preset. Both accept `--json`, and `preset url <code>` prints the create URL that `preset open <code>` opens in a browser.

Source: <https://ui.shadcn.com/docs/cli>

### Visual styles in `create`
Version boundary: unversioned, documented as of 2026-12-20

The initial styles in `create` change the generated component code, including spacing and structure.

- Vega keeps the classic shadcn/ui look.
- Nova reduces padding and margins for compact layouts.
- Maia uses rounded shapes and generous spacing.
- Lyra uses sharp, boxy shapes and pairs well with monospace fonts.
- Mira is compact for dense interfaces.

Source: <https://ui.shadcn.com/docs/changelog/2025-12-shadcn-create>

## Tailwind v4 upgrade

### Component installs in existing Tailwind v3 projects
Version boundary: unversioned, documented as of 2026-12-20

During the rollout, `shadcn add` continues to install Tailwind v3 and React 18 component versions in existing apps on that stack until they upgrade.

Source: <https://ui.shadcn.com/docs/tailwind-v4>

### Theme variables after the Tailwind upgrade codemod
Version boundary: unversioned, documented as of 2026-12-20

The codemod puts color references such as `hsl(var(--background))` under `@theme`. Move `:root` and `.dark` outside `@layer base`, put the `hsl()` wrappers on the color values, and reference those variables directly under `@theme inline` so the same values work in utilities and elsewhere.

```css
:root {
  --background: hsl(0 0% 100%);
}

.dark {
  --background: hsl(0 0% 3.9%);
}

@theme inline {
  --color-background: var(--background);
}
```

Source: <https://ui.shadcn.com/docs/tailwind-v4>

### Chart colors after theme variable migration
Version boundary: unversioned, documented as of 2026-12-20

Once the chart variables hold complete `hsl()` colors, remove the outer `hsl()` wrapper from their references in `chartConfig`.

```ts
const chartConfig = {
  desktop: { label: "Desktop", color: "var(--chart-1)" },
} satisfies ChartConfig
```

Source: <https://ui.shadcn.com/docs/tailwind-v4>

### Component dependencies during the upgrade
Version boundary: unversioned, documented as of 2026-12-20

The transition guide updates the existing component dependencies together with this command.

```sh
pnpm up "@radix-ui/*" cmdk lucide-react recharts tailwind-merge clsx --latest
```

Source: <https://ui.shadcn.com/docs/tailwind-v4>

### Dark palette refresh for projects created on Tailwind v4
Version boundary: unversioned, documented as of 2026-12-20

Existing projects created on Tailwind v4 can adopt the refreshed palette by re-adding their components and updating dark-mode colors in `globals.css` to the new OKLCH values. Projects upgraded to Tailwind v4 can continue using their old colors.

```sh
pnpm dlx shadcn@latest add --all --overwrite
```

The command overwrites existing components, so the guide recommends committing component edits first and reviewing and reapplying them afterward.

Source: <https://ui.shadcn.com/docs/tailwind-v4>

## Typography

### Typeset
Version boundary: unversioned, documented as of 2026-12-20

Generate a CSS file in the Typeset builder and wrap HTML or rendered Markdown in `.typeset` to style it using your theme and the container size. Adjust text size, line height, and block spacing per context, and append streamed blocks without restyling earlier blocks.

```css
.typeset-docs {
  --typeset-size: 15px;
  --typeset-leading: 1.75;
  --typeset-flow: 1.5em;
}
```

```tsx
<article className="typeset typeset-docs">{page}</article>
```

Source: <https://ui.shadcn.com/docs/changelog>
