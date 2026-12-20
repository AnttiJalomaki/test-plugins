---
name: shadcn-ui-knowledge-patch
description: Use for shadcn/ui project setup, presets, component bases, registry workflows, programmatic APIs, and migrations.
---

# shadcn/ui Knowledge Patch

## References

- [Projects, CLI, and Presets](references/projects-cli-and-presets.md)
- [Registry Consumption](references/registry-consumption.md)
- [Registry Authoring](references/registry-authoring.md)
- [Programmatic APIs](references/programmatic-apis.md)
- [Component Bases and Content](references/component-bases-and-content.md)
- [Upgrade and Styling](references/upgrade-and-styling.md)

## Compatibility changes and deprecations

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

### MCP protocol and server API
Version boundary: Changed in 4.23.0

With MCP TypeScript SDK v2 (`@modelcontextprotocol/server`), `shadcn mcp` serves protocol `2026-07-28` alongside earlier versions, and the `shadcn/mcp` server export is now an `McpServer`. Use `createServer()` for a fresh instance per connection and replace calls to `server.setRequestHandler(...)` with `server.registerTool(...)` or `server.server.setRequestHandler(...)`.

```ts
import { createServer } from "shadcn/mcp"

const server = createServer()
```

Source: <https://github.com/shadcn-ui/ui/releases/tag/shadcn%404.23.0>

### Base UI default
Version boundary: unversioned, documented as of 2026-12-20

Base UI is the default for new `init` projects and component docs, appears first in `shadcn/create`, and is the fallback for registry-backed initialization unless the registry ships a `registry:base` config that pins a library. Existing projects keep their current base, and non-interactive `init` scripts that expect Radix should pass `-b radix`.

Source: <https://ui.shadcn.com/docs/changelog>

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

### Migrating from AI SDK Elements
Version boundary: unversioned, documented as of 2026-12-21

AI Elements replaces AI SDK Elements, which is slated for deprecation. Existing copied components keep working, so you can migrate when ready. Each pattern page has a prompt for your coding agent to rebuild the wrapper in `components/ai-elements` on shadcn/ui components such as Trace and Code Block, preserving export names and props. The migration guide maps replacement files and lists elements that were not rebuilt.

Source: <https://ui.shadcn.com/docs/changelog>

## Common workflows

- [Scaffold a project and choose its component base](references/projects-cli-and-presets.md#project-initialization)
- [Apply or inspect a design preset](references/projects-cli-and-presets.md#design-presets)
- [Find a registry item](references/registry-consumption.md#discovery)
- [Preview a registry install or update](references/registry-consumption.md#install-previews-and-style-filtering)
- [Compose, build, or publish a source registry](references/registry-authoring.md#source-registries)
- [Upgrade an existing Tailwind project](references/upgrade-and-styling.md#tailwind-css-v4)
