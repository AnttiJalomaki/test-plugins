---
name: shadcn-ui-knowledge-patch
description: "shadcn/ui"
---

# shadcn/ui knowledge patch

## References

- [CLI workflows and migrations](references/cli-and-migrations.md)
- [Components and primitive bases](references/components-and-bases.md)
- [Project setup and styling](references/project-setup-and-styling.md)
- [Registries and programmatic APIs](references/registries-and-programmatic-apis.md)

## Compatibility changes and deprecations

### Base UI default
Version boundary: unversioned, documented as of 2026-12-20

Base UI is the default for new `init` projects and component docs, appears first in `shadcn/create`, and is the fallback for registry-backed initialization unless the registry ships a `registry:base` config that pins a library. Existing projects keep their current base, and non-interactive `init` scripts that expect Radix should pass `-b radix`.

Source: <https://ui.shadcn.com/docs/changelog>

### Programmatic registry functions
Version boundary: Deprecated in 3.0

Use `getRegistry` in place of `fetchRegistry` and `resolveRegistryItems` in place of `resolveRegistryTree`.

Source: <https://ui.shadcn.com/docs/changelog/2025-08-cli-3-mcp>

### Registry schema imports
Version boundary: Changed in 3.0

Import registry schemas from `shadcn/schema`.

```ts
import { registryItemSchema } from "shadcn/schema"
```

Source: <https://ui.shadcn.com/docs/changelog/2025-08-cli-3-mcp>

### Zod 4 registry schemas
Version boundary: Changed in 4.22.0

`shadcn/schema` and `@shadcn/registry/schema` export Zod 4 schemas, so Zod 3 projects should use the exported `RegistryItem`, `RegistryItemFile`, and `Config` types in place of `z.infer` and the schema's own methods in place of `z.array`. Read validation errors from `error.issues` in place of `error.errors` and expect Zod 4 message wording.

```ts
import { registryItemSchema, type RegistryItem } from "shadcn/schema"

export function parseRegistryItems(input: unknown): RegistryItem[] {
  return registryItemSchema.array().parse(input)
}
```

Source: <https://github.com/shadcn-ui/ui/releases/tag/shadcn%404.22.0>

### Tailwind v4 theme tokens and CSS rules
Version boundary: unversioned, documented as of 2026-12-20

For Tailwind v4 projects, the registry item's `tailwind` field is deprecated in favor of `cssVars.theme`. Use `css` to add rules to the project's stylesheet, with selectors and at-rules such as `@utility` as keys.

```json
{
  "cssVars": { "theme": { "font-heading": "Poppins, sans-serif" } },
  "css": {
    "@utility text-magic": { "font-size": "var(--text-base)" }
  }
}
```

Source: <https://ui.shadcn.com/docs/registry/registry-item-json>

### MCP protocol and server API
Version boundary: Changed in 4.23.0

With MCP TypeScript SDK v2 (`@modelcontextprotocol/server`), `shadcn mcp` serves protocol `2026-07-28` alongside earlier versions, and the `shadcn/mcp` server export is now an `McpServer`. Use `createServer()` for a fresh instance per connection and replace calls to `server.setRequestHandler(...)` with `server.registerTool(...)` or `server.server.setRequestHandler(...)`.

```ts
import { createServer } from "shadcn/mcp"

const server = createServer()
```

Source: <https://github.com/shadcn-ui/ui/releases/tag/shadcn%404.23.0>

## Common workflows

- [Scaffold a project, choose a component base, or apply a preset](references/project-setup-and-styling.md#project-initialization-and-presets)
- [Preview an install or find component documentation](references/cli-and-migrations.md#component-installs-and-documentation)
- [Search and paginate registry results](references/cli-and-migrations.md#registry-discovery)
- [Migrate a project to Tailwind v4](references/project-setup-and-styling.md#tailwind-v4-upgrade)
- [Migrate class utilities, icons, layout direction, or Radix imports](references/cli-and-migrations.md#component-and-utility-migrations)
- [Migrate progressively from Radix to Base UI](references/components-and-bases.md#progressive-migration-from-radix-to-base-ui)
- [Set up the shadcn skill or MCP server](references/cli-and-migrations.md#agent-skill-and-mcp)
- [Configure registry namespaces and authentication](references/registries-and-programmatic-apis.md#registry-configuration-and-authentication)
- [Compose, validate, and publish source registries](references/registries-and-programmatic-apis.md#source-registries-and-publishing)
- [Fetch or install registry items programmatically](references/registries-and-programmatic-apis.md#programmatic-registry-access)
