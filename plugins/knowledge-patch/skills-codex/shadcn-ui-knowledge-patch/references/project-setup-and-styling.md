# Project Setup and Styling

## Project templates and component primitives

### Full project templates

`init` can scaffold Next.js, Vite, TanStack Start, React Router, Astro, and Laravel projects. Next.js and Vite include dark mode. Pass `--monorepo` to scaffold a monorepo. (Source: `4`.)

```sh
pnpm dlx shadcn@latest init --template next --monorepo
```

### Default project template and preset

`init --defaults` selects the `next` template and the `nova` preset. Supply `--name` to scaffold a named project.

```sh
pnpm dlx shadcn@latest init --name my-app --defaults
```

### Primitive defaults and selection

New projects initialize with Base UI by default, including registry-based setup when a `registry:base` item does not pin the library. Pass `-b radix` in non-interactive `init` scripts that expect Radix.

Use `init --base` when starting a project to choose between Radix and Base UI primitives. (Source: `4`.)

```sh
pnpm dlx shadcn@latest init --base radix
```

Pass `aria` to `init --base` to select React Aria primitives.

```sh
pnpm dlx shadcn@latest init --base aria
```

## Design presets and styles

### Portable design presets

A preset code bundles the theme, colors, icon library, fonts, and radius. Pass it to `init --preset` when scaffolding, or run the same command in an existing app to reconfigure its design system and installed components. Generate and preview codes in [shadcn/create](https://ui.shadcn.com/create). (Source: `4`.)

```sh
pnpm dlx shadcn@latest init --preset a1Dg5eFl
```

### Component reinstallation during init

Pass `--no-reinstall` when switching presets through `init` to skip reinstalling existing UI components.

```sh
pnpm dlx shadcn@latest init --preset a2r6bw --no-reinstall
```

### Applying part of a preset

Use `apply --only theme` or `apply --only font` to limit a preset change in an existing project to that part.

```sh
pnpm dlx shadcn@latest apply a2r6bw --only theme
```

### Inspecting preset codes and project settings

`preset decode` reads a supplied preset code, and `preset resolve` derives a preset from the current project. Both support `--json`.

```sh
pnpm dlx shadcn@latest preset decode a2r6bw --json
pnpm dlx shadcn@latest preset resolve --json
```

### Visual styles in `create`

Choose Vega for the classic layout, Nova for reduced padding and margins, Maia for rounded components with generous spacing, Lyra for sharp corners, or Mira for dense interfaces. The selected style changes the generated component code, including spacing and structure.

```sh
npx shadcn create
```

### React Aria styles and presets

React Aria is selectable in presets and `create` and supports Vega, Nova, Maia, Lyra, Mira, Luma, Rhea, and Sera. React Aria components get their state selectors and dependencies from the Aria registry.

### Programmatic preset codes

Import `encodePreset` and `decodePreset` from `shadcn/preset`. Encoding fills omitted `PresetConfig` fields from `DEFAULT_PRESET_CONFIG`, and decoding returns a full config or `null` for a missing or invalid code.

```ts
import { decodePreset, encodePreset } from "shadcn/preset"

const code = encodePreset({ style: "vega", baseColor: "stone", theme: "blue" })
const preset = decodePreset(code)
```

## Tailwind transition and theme maintenance

### Default style deprecation

The transition deprecates the `default` style and switches new projects at that point to `new-york`.

### Component installs on Tailwind v3

At this transition, new projects start on Tailwind v4 and React 19. Adding components to an existing Tailwind v3 and React 18 project installs versions for that stack until you upgrade the project.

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
