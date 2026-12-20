# CLI Workflows and Migrations

## Component installs and documentation

### Preview registry installs and updates
Version boundary: Added in 4

Use `add --dry-run`, `add --diff`, or `add --view` to inspect a registry install before it writes files. Use `--diff` to check for registry updates against your local files.

```sh
pnpm dlx shadcn@latest add button --dry-run
pnpm dlx shadcn@latest add button --diff
pnpm dlx shadcn@latest add button --view
```

Source: <https://ui.shadcn.com/docs/changelog/2026-03-cli-v4>

### File-level registry previews
Version boundary: unversioned, documented as of 2026-12-20

Pass a file path to `add --diff` to narrow the diff to that file, as in `pnpm dlx shadcn@latest add button --diff components/ui/button.tsx`. Pass the same path to `--view` to see the file contents.

Source: <https://ui.shadcn.com/docs/cli>

### Style filtering in bulk adds and the component picker
Version boundary: Changed in 4.22.1

`shadcn add --all` and the component picker include only components available for the project's style.

Source: <https://github.com/shadcn-ui/ui/releases/tag/shadcn%404.22.1>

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

## Registry discovery

### Registry discovery commands
Version boundary: Added in 3.0

Use `view` to inspect an item's code and dependencies before installing it, `search` to query one or more registries, and `list` to list all items from a registry.

```sh
pnpm dlx shadcn view @acme/auth-system
pnpm dlx shadcn search @tweakcn -q "dark"
pnpm dlx shadcn list @acme
```

Source: <https://ui.shadcn.com/docs/changelog/2025-08-cli-3-mcp>

### Registry result pagination
Version boundary: unversioned, documented as of 2026-12-20

`search` and its alias `list` accept `--limit` to cap the results per registry (default 100) and `--offset` to skip items (default 0). For example, `pnpm dlx shadcn@latest search @shadcn --limit 20 --offset 20` skips the first 20 items.

Source: <https://ui.shadcn.com/docs/cli>

## Component and utility migrations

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

### Inlining shared Tailwind utilities
Version boundary: unversioned, documented as of 2026-12-20

`eject` inlines `shadcn/tailwind.css` into the global stylesheet and removes the `shadcn` dependency, which irreversibly ends automatic updates to those utilities. In a monorepo, target the workspace containing `components.json` and the global stylesheet, as in `pnpm dlx shadcn@latest eject -c packages/ui`.

Source: <https://ui.shadcn.com/docs/cli>

## Agent skill and MCP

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

## Project discovery and package management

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
