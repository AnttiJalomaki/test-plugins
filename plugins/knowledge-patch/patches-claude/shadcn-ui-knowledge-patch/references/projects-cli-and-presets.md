# Projects, CLI, and Presets

## Project initialization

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

### Component reinstallation during init
Version boundary: unversioned, documented as of 2026-12-20

Use `pnpm dlx shadcn@latest init --preset a2r6bw --no-reinstall` to skip reinstalling existing UI components, or pass `--reinstall` to reinstall them.

Source: <https://ui.shadcn.com/docs/cli>

## Design presets

### Apply and switch design presets
Version boundary: Added in 4

Create a preset code in `shadcn/create` to carry colors, theme, icon library, fonts, and radius into a new project. Running `init --preset` inside an existing app reconfigures the app, including its components.

```sh
pnpm dlx shadcn@latest init --preset a1Dg5eFl
```

Source: <https://ui.shadcn.com/docs/changelog/2026-03-cli-v4>

### Applying part of a preset
Version boundary: unversioned, documented as of 2026-12-20

Use `pnpm dlx shadcn@latest apply a2r6bw --only theme` to apply the theme and skip component reinstallation. Use `--only font` to apply just the fonts.

Source: <https://ui.shadcn.com/docs/cli>

### Inspecting presets
Version boundary: unversioned, documented as of 2026-12-20

Use `shadcn preset decode a2r6bw` to inspect a code and `shadcn preset resolve` (alias `preset info`) to resolve the current project's preset. Both accept `--json`, and `preset url <code>` prints the create URL that `preset open <code>` opens in a browser.

Source: <https://ui.shadcn.com/docs/cli>

## Project and component documentation

### Inspect the current project with `info`
Version boundary: Changed in 4

`shadcn info` reports the project's framework, version, CSS variables, and installed components. It also shows where to find component docs and examples.

Source: <https://ui.shadcn.com/docs/changelog/2026-03-cli-v4>

### Find component documentation links
Version boundary: Added in 4

`pnpm dlx shadcn@latest docs combobox` returns links to the component's documentation, example source, and primitive API reference.

Source: <https://ui.shadcn.com/docs/changelog/2026-03-cli-v4>

### Documentation for a chosen component base
Version boundary: unversioned, documented as of 2026-12-20

`docs` defaults to the current project's base. Override it with `--base base`, `--base radix`, or `--base aria`, as in `pnpm dlx shadcn@latest docs combobox --base aria`.

Source: <https://ui.shadcn.com/docs/cli>

### Documentation link rewriting
Version boundary: Changed in 4.21.1

`shadcn docs` rewrites links only when the link host is `ui.shadcn.com`.

Source: <https://github.com/shadcn-ui/ui/releases/tag/shadcn%404.21.1>

## Project discovery and dependency management

### Unreadable directories during project discovery
Version boundary: Changed in 4.18.0

The CLI skips unreadable directories during file scans and monorepo target resolution, so a file scan can continue past a directory that would have caused `EACCES`.

Source: <https://github.com/shadcn-ui/ui/releases/tag/shadcn%404.18.0>

### UTF-8 byte order marks in project configuration
Version boundary: Changed in 4.21.2

The CLI accepts a leading UTF-8 byte order mark in `components.json` and `package.json`.

Source: <https://github.com/shadcn-ui/ui/releases/tag/shadcn%404.21.2>

### npm audit and funding checks
Version boundary: Changed in 4.21.2

When the CLI uses npm to install or remove dependencies or to create a project, it skips `npm audit` and the funding check.

Source: <https://github.com/shadcn-ui/ui/releases/tag/shadcn%404.21.2>

## CLI skill and MCP setup

### CLI skill for coding agents
Version boundary: Added in 4.0

Install the shadcn skill with `pnpm dlx skills add shadcn/ui` to give coding agents CLI and registry workflows and component patterns for both Radix and Base UI.

Source: <https://ui.shadcn.com/docs/changelog/2026-03-cli-v4>

### MCP support for multiple registries
Version boundary: Changed in 3.0

The MCP server automatically works with all registries in a project, including when the project uses multiple registries. Run this command to add the server to your project.

```sh
pnpm dlx shadcn@latest mcp init
```

Source: <https://ui.shadcn.com/docs/changelog/2025-08-cli-3-mcp>
