# CLI Workflows and Migrations

## Compatibility and migrations

### Class utility package migration

New registry components import `{ cn }` from `cn`, and `add` installs the package when an item needs it. `init` generates `lib/utils.ts` with `export { cn } from "cn"`, so existing imports from that module still work.

```sh
pnpm dlx shadcn@latest migrate cn
```

The migration rewrites imports and `twMerge(clsx(...))` calls, then removes `clsx` and `tailwind-merge` once they have no remaining references.

Starting in 4.20.0, the `cn` migration can also replace `cnfast` with `cn` in Tailwind CSS v4 projects. (Source: `2026-09-shadcn-release-notes`.)

Starting in 4.20.1, the `cn` migration preserves leading comments in source files it rewrites. (Source: `2026-09-shadcn-release-notes`.)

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

### Inlining shared Tailwind utilities

`eject` replaces `@import "shadcn/tailwind.css"` with the stylesheet contents in global CSS and removes the `shadcn` dependency. In a monorepo, target the workspace containing `components.json` and the global stylesheet.

```sh
pnpm dlx shadcn@latest eject -c packages/ui
```

## Inspection and installation previews

### Read-only registry installation previews

`add` has three read-only flags. `--dry-run` previews the install, `--diff` compares registry files with local copies to check for updates, and `--view` displays the registry payload. (Source: `4`.)

```sh
pnpm dlx shadcn@latest add button --dry-run
pnpm dlx shadcn@latest add button --diff
pnpm dlx shadcn@latest add button --view
```

Give `add --diff` or `add --view` a path to restrict the preview to a single file.

```sh
pnpm dlx shadcn@latest add button --diff button.tsx
```

### Inspect project configuration

`info` reports framework and version, CSS variables, installed components, and links to their documentation and examples. (Source: `4`.)

```sh
pnpm dlx shadcn@latest info
```

### Component documentation lookup

`docs` prints links to a component's documentation, example source, and primitive API reference. (Source: `4`.)

```sh
pnpm dlx shadcn@latest docs combobox
```

`docs --base` overrides the project base for the lookup and accepts `base`, `radix`, or `aria`. Pass `--json` for machine-readable output.

```sh
pnpm dlx shadcn@latest docs combobox --base aria --json
```

Starting in 4.21.1, `shadcn docs` limits link rewriting to the `ui.shadcn.com` host. (Source: `2026-10-shadcn-release-notes`.)

### Registry discovery and pagination

Use `view` to inspect an item's code and dependencies before installing it, `search` to query one or more registries, and `list` to see all items from a registry. (Source: `3.0`.)

```sh
pnpm dlx shadcn view @acme/auth-system
pnpm dlx shadcn search @acme @tweakcn -q dark
pnpm dlx shadcn list @acme
```

`search` and `list` display up to 100 items per registry by default. Page through results with `--limit` and `--offset`.

```sh
pnpm dlx shadcn@latest list @acme --limit 25 --offset 25
```

### Style filtering in bulk adds and the picker

Starting in 4.22.1, `shadcn add --all` and the component picker include only components available for the project's style. (Source: `2026-10-shadcn-release-notes`.)

## Project discovery and dependency operations

### Unreadable directories during project discovery

File scans and monorepo target resolution skip unreadable directories and continue through accessible paths. (Source: `4.16.1-4.18.0`.)

### UTF-8 byte order marks in project configuration

Starting in 4.21.2, the CLI accepts a leading UTF-8 byte order mark in `components.json` and `package.json`. (Source: `2026-10-shadcn-release-notes`.)

### npm audit and funding checks

Starting in 4.21.2, the CLI skips npm audit and funding checks when using npm to install or remove dependencies or to create a project. (Source: `2026-10-shadcn-release-notes`.)

## Agent integration and MCP

### CLI skill for coding agents

Install the shadcn skill to give coding agents component APIs and CLI and registry workflows for both Radix and Base UI projects. (Source: `4`.)

```sh
pnpm dlx skills add shadcn/ui
```

### MCP server setup

Run `mcp init` to set up the server for a project. It works with all of the project's registries, including projects configured with multiple registries. (Source: `3.0`.)

```sh
pnpm dlx shadcn@latest mcp init
```

### MCP protocol and server API

In 4.23.0, `shadcn mcp` uses MCP TypeScript SDK v2 (`@modelcontextprotocol/server`) and supports protocol `2026-07-28` alongside earlier versions. The server exported by `shadcn/mcp` is now an `McpServer`, with `server.registerTool(...)` for tools and `server.server.setRequestHandler(...)` for low-level request handlers. (Source: `2026-10-shadcn-release-notes`.)

```ts
import { createServer } from "shadcn/mcp"

const server = createServer() // Create a fresh instance per connection.
```
