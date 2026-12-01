# Projects, CLI, and Presets

## Initialize projects and choose primitives

### Component bases and the default

New projects initialize with Base UI by default, including registry-based setup when a `registry:base` item does not pin the library. Pass `-b radix` in non-interactive `init` scripts that expect Radix.

Use `init --base` when starting a project to choose between Radix and Base UI primitives. (Since 4.)

```sh
pnpm dlx shadcn@latest init --base radix
```

Pass `aria` to `init --base` to select React Aria primitives.

```sh
pnpm dlx shadcn@latest init --base aria
```

### Full project templates

`init` can scaffold Next.js, Vite, TanStack Start, React Router, Astro, and Laravel projects. Next.js and Vite include dark mode. Pass `--monorepo` to scaffold a monorepo. (Since 4.)

```sh
pnpm dlx shadcn@latest init --template next --monorepo
```

### Default project template and preset

`init --defaults` selects the `next` template and the `nova` preset. Supply `--name` to scaffold a named project.

```sh
pnpm dlx shadcn@latest init --name my-app --defaults
```

## Design styles and presets

### Visual styles in `create`

Choose Vega for the classic layout, Nova for reduced padding and margins, Maia for rounded components with generous spacing, Lyra for sharp corners, or Mira for dense interfaces. The selected style changes the generated component code, including spacing and structure.

```sh
npx shadcn create
```

### Portable design presets and component reinstallation

A preset code bundles the theme, colors, icon library, fonts, and radius. Pass it to `init --preset` when scaffolding, or run the same command in an existing app to reconfigure its design system and installed components. Generate and preview codes in [shadcn/create](https://ui.shadcn.com/create). (Since 4.)

```sh
pnpm dlx shadcn@latest init --preset a1Dg5eFl
```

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

## Project inspection and documentation

### Inspect project configuration

`info` reports framework and version, CSS variables, installed components, and links to their documentation and examples. (Since 4.)

```sh
pnpm dlx shadcn@latest info
```

### Component documentation and primitive selection

`docs` prints links to a component's documentation, example source, and primitive API reference. (Since 4.)

```sh
pnpm dlx shadcn@latest docs combobox
```

`docs --base` overrides the project base for the lookup and accepts `base`, `radix`, or `aria`. Pass `--json` for machine-readable output.

```sh
pnpm dlx shadcn@latest docs combobox --base aria --json
```

Starting in 4.21.1, `shadcn docs` limits link rewriting to the `ui.shadcn.com` host. (Release notes: `2026-10-shadcn-release-notes`.)

## Agent tooling

### CLI skill for coding agents

Install the shadcn skill to give coding agents component APIs and CLI and registry workflows for both Radix and Base UI projects. (Since 4.)

```sh
pnpm dlx skills add shadcn/ui
```

### MCP server setup

Run `mcp init` to set up the server for a project. It works with all of the project's registries, including projects configured with multiple registries. (Since 3.0.)

```sh
pnpm dlx shadcn@latest mcp init
```

## CLI project handling

### Unreadable directories during project discovery

File scans and monorepo target resolution skip unreadable directories and continue through accessible paths. (Since 4.16.1-4.18.0.)

### UTF-8 byte order marks in project configuration

Starting in 4.21.2, the CLI accepts a leading UTF-8 byte order mark in `components.json` and `package.json`. (Release notes: `2026-10-shadcn-release-notes`.)

### npm audit and funding checks

Starting in 4.21.2, the CLI skips npm audit and funding checks when using npm to install or remove dependencies or to create a project. (Release notes: `2026-10-shadcn-release-notes`.)
