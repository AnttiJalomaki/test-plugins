# Upgrade and Styling

## Tailwind CSS v4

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

## `cn` migration and imports

### `cn` migration for Tailwind CSS v4 projects
Version boundary: Added in 4.20.0

Use the `cn` migration to replace `clsx`, `tailwind-merge`, and `cnfast` in Tailwind CSS v4 projects.

```sh
npx shadcn migrate cn
```

Source: <https://github.com/shadcn-ui/ui/releases/tag/shadcn%404.20.0>

### Leading comments during `cn` migration
Version boundary: Changed in 4.20.1

`shadcn migrate cn` preserves leading comments.

Source: <https://github.com/shadcn-ui/ui/releases/tag/shadcn%404.20.1>

### Direct `cn` imports and the utils re-export
Version boundary: unversioned, documented as of 2026-12-20

Registry components, blocks, and examples import `cn` directly from the `cn` package, and `shadcn add` installs the package when the registry item declares it. `shadcn init` installs the package and generates this re-export in `lib/utils.ts` so existing imports from that file still work.

```ts
export { cn } from "cn"
```

Source: <https://ui.shadcn.com/docs/changelog>

## Component and dependency migrations

### Progressive migration from Radix to Base UI
Version boundary: unversioned, documented as of 2026-12-20

Ask your coding agent with the shadcn skill to `migrate accordion to base-ui` to migrate a component and its usages while both libraries coexist, or request the whole project. The skill applies mechanical changes such as replacing `asChild` with `render` and flags behavior changes for review, then typechecks and builds the result, writes a report per component with manual checks in `.migration/` at the project root, and creates one commit per component on a branch.

Source: <https://ui.shadcn.com/docs/changelog>

### Icon library migration
Version boundary: unversioned, documented as of 2026-12-20

`migrate icons` rewrites imports and JSX in the UI directory, installs the target library, and updates `iconLibrary` in `components.json` on project-wide runs. It supports `lucide`, `tabler`, `hugeicons`, `phosphor`, `remixicon`, and legacy `radix`, and reports any icons it leaves in place for lack of an equivalent.

```sh
pnpm dlx shadcn@latest migrate icons --from lucide --to phosphor --yes
pnpm dlx shadcn@latest migrate icons "src/components/**" --from lucide --to tabler
```

Source: <https://ui.shadcn.com/docs/cli>

### Right-to-left migration
Version boundary: unversioned, documented as of 2026-12-20

`pnpm dlx shadcn@latest migrate rtl` sets `rtl: true` in `components.json`, converts physical utilities such as `ml-4` to logical ones such as `ms-4`, and adds `rtl:` variants where needed. It processes the configured UI directory by default and accepts a file or quoted glob after `rtl`.

Source: <https://ui.shadcn.com/docs/cli>

### Unified Radix package migration
Version boundary: unversioned, documented as of 2026-12-20

`pnpm dlx shadcn@latest migrate radix` rewrites individual `@radix-ui/react-*` imports to use `radix-ui` in the configured UI directory and adds that package to `package.json`. You can pass a file or quoted glob to scope the migration and remove unused individual Radix packages after it completes.

Source: <https://ui.shadcn.com/docs/cli>

## Shared Tailwind utilities

### Inlining shared Tailwind utilities
Version boundary: unversioned, documented as of 2026-12-20

`eject` inlines `shadcn/tailwind.css` into the global stylesheet and removes the `shadcn` dependency, which irreversibly ends automatic updates to those utilities. In a monorepo, target the workspace containing `components.json` and the global stylesheet, as in `pnpm dlx shadcn@latest eject -c packages/ui`.

Source: <https://ui.shadcn.com/docs/cli>
