# Upgrade and Styling

## Component and utility migrations

### The cn package and migration

New registry components import `{ cn }` from `cn`, and `add` installs the package when an item needs it. `init` generates `lib/utils.ts` with `export { cn } from "cn"`, so existing imports from that module still work.

```sh
pnpm dlx shadcn@latest migrate cn
```

The migration rewrites imports and `twMerge(clsx(...))` calls, then removes `clsx` and `tailwind-merge` once they have no remaining references.

Starting in 4.20.0, the `cn` migration can also replace `cnfast` with `cn` in Tailwind CSS v4 projects. (Release notes: `2026-09-shadcn-release-notes`.)

Starting in 4.20.1, the `cn` migration preserves leading comments in source files it rewrites. (Release notes: `2026-09-shadcn-release-notes`.)

### Icon library migration

`migrate icons` rewrites imports and JSX usage in the configured UI directory, reports unmapped icons, installs the target package, and updates `iconLibrary` on unscoped runs. Supply a file or glob after `icons` to scope the rewrite, and choose from `lucide`, `tabler`, `hugeicons`, `phosphor`, `remixicon`, and legacy `radix`.

```sh
pnpm dlx shadcn@latest migrate icons --from lucide --to phosphor --yes
```

### Right-to-left migration

`migrate rtl` sets `rtl: true` in `components.json` and converts physical classes such as `ml-4` to logical classes such as `ms-4`, adding `rtl:` variants where needed. It scans the configured UI directory by default and accepts a file or glob for a scoped run.

```sh
pnpm dlx shadcn@latest migrate rtl "src/components/ui/**"
```

### Unified Radix package migration

`migrate radix` replaces imports from individual `@radix-ui/react-*` packages with imports from `radix-ui` and adds that package to `package.json`. It scans the configured UI directory by default and accepts a file or glob.

```sh
pnpm dlx shadcn@latest migrate radix src/components/ui/dialog.tsx
```

### Progressive migration from Radix to Base UI

Ask the installed skill to migrate one component and its usages at a time while both libraries coexist, or request a whole-project migration. It updates APIs such as `asChild` to `render`, flags behavior changes for manual review, typechecks and builds, and leaves a report in `.migration/<component>.md` and a branch commit per component.

```text
migrate accordion to base-ui
```

### Inlining shared Tailwind utilities

`eject` replaces `@import "shadcn/tailwind.css"` with the stylesheet contents in global CSS and removes the `shadcn` dependency. In a monorepo, target the workspace containing `components.json` and the global stylesheet.

```sh
pnpm dlx shadcn@latest eject -c packages/ui
```

## Tailwind and React transition

### Component installs on Tailwind v3

At this transition, new projects start on Tailwind v4 and React 19. Adding components to an existing Tailwind v3 and React 18 project installs versions for that stack until you upgrade the project.

### Default style deprecation

The transition deprecates the `default` style and switches new projects at that point to `new-york`.

### Theme variables after the upgrade codemod

Move `:root` and `.dark` out of `@layer base` and turn bare HSL channels into complete `hsl()` values there. Reference those values directly from `@theme inline` so the same tokens work in Tailwind utilities and in code that reads the CSS variables.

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

### Chart colors after token migration

Once the chart tokens hold complete colors, use `var(--chart-1)` directly in `chartConfig`. Remove the old `hsl()` wrapper from each series color.

```ts
const chartConfig = {
  desktop: { label: "Desktop", color: "var(--chart-1)" },
} satisfies ChartConfig
```

### Component dependencies during the upgrade

For a project with the component dependencies from this transition, update the installed Radix packages and companion libraries alongside Tailwind and React.

```sh
pnpm up "@radix-ui/*" cmdk lucide-react recharts tailwind-merge clsx --latest
```

### Button cursor

The updated buttons use the default cursor. Add `cursor-pointer` to the button classes if your UI needs the previous pointer behavior.

### Dark palette refresh for projects created on v4

To adopt the refreshed dark palette in a project created on Tailwind v4, commit local component edits, re-add the components with the command below, and update the `.dark` colors in `globals.css` to the new OKLCH base colors. The command overwrites component files, so review the diff and reapply customizations.

```sh
pnpm dlx shadcn@latest add --all --overwrite
```
