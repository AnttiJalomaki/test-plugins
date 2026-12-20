# Programmatic APIs

## Registry functions and schemas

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

### Standalone registry package
Version boundary: Added in 4.21.1

`@shadcn/registry` is available as a standalone dependency for programmatic registry access. The `shadcn` CLI depends on it, and `shadcn/registry` and `shadcn/schema` re-export its APIs.

Source: <https://github.com/shadcn-ui/ui/releases/tag/shadcn%404.21.1>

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

## Registry access and installation

### Registry API configuration and caching
Version boundary: unversioned, documented as of 2026-12-20

Registry requests accept a partial project `config` and default to built-in registries. `getRegistriesConfig(cwd)` reads `components.json` when present and otherwise reads top-level `registries` from `package.json`.

Responses are cached in memory by resolved URL for the lifetime of the process. Use `getRegistry("@shadcn", { useCache: false })` when a long-running process needs fresh data on each request.

Source: <https://ui.shadcn.com/docs/registry/api-reference>

### Fetching items and resolving an install tree
Version boundary: unversioned, documented as of 2026-12-20

`getRegistryItems(names, { config })` returns the requested items as an array. Use `resolveRegistryItems(names, { config })` to walk their `registryDependencies` and return one merged install tree containing files, package dependencies, and CSS variables.

Source: <https://ui.shadcn.com/docs/registry/api-reference>

### Remote catalogs and includes
Version boundary: unversioned, documented as of 2026-12-20

`getRegistry` accepts a namespace, URL, or GitHub address and rejects served catalogs that still contain `include`. To read a local source manifest and resolve its includes, use `loadRegistry({ cwd: process.cwd(), registryFile: "registry.json" })`. The catalog it returns omits file contents.

Source: <https://ui.shadcn.com/docs/registry/api-reference>

### Non-interactive registry installation
Version boundary: unversioned, documented as of 2026-12-20

Supply `config` when calling `addRegistryItems`. A config with just `registries` is enough when every item and dependency is a `registry:item` or `registry:file` with explicit targets for all its files. Other installs require a full resolved project config with aliases and `resolvedPaths`. The config must contain every custom namespace the items or their dependencies reference.

The call throws on failure and runs without prompting. It skips existing files unless `overwrite` is enabled and passes `--force` to npm for React 19 peer dependency conflicts.

```ts
import { addRegistryItems, getRegistriesConfig } from "shadcn/registry"

const cwd = process.cwd()
const config = await getRegistriesConfig(cwd)
await addRegistryItems(["@acme/agent"], { cwd, config, overwrite: false, silent: true })
```

Source: <https://ui.shadcn.com/docs/registry/api-reference>

## Registry search and errors

### Programmatic registry search
Version boundary: unversioned, documented as of 2026-12-20

`searchRegistries` accepts registry names and options including `query`, `types`, `limit`, and `offset`. Set `continueOnError: true` to skip registries that fail to load. The result contains `pagination` and `items`, and each match includes an `addCommandArgument` for installing it.

```ts
import { searchRegistries } from "shadcn/registry"

const { items } = await searchRegistries(["@shadcn"], {
  query: "button",
  types: ["registry:ui"],
  continueOnError: true,
})
```

Source: <https://ui.shadcn.com/docs/registry/api-reference>

### Registry item titles in search
Version boundary: Changed in 4.16.2

`searchRegistries` includes item titles in its results and uses them in fuzzy matching.

Source: <https://github.com/shadcn-ui/ui/releases/tag/shadcn%404.16.2>

### Typed registry errors
Version boundary: unversioned, documented as of 2026-12-20

Registry functions throw subclasses of `RegistryError`. Handle them using `RegistryErrorCode` or `instanceof` checks against exports from `shadcn/registry`, such as `RegistryNotConfiguredError`, `RegistryMissingEnvironmentVariablesError`, or `RegistryItemNotFoundError`.

Source: <https://ui.shadcn.com/docs/registry/api-reference>

## MCP server

### MCP support for multiple registries
Version boundary: Changed in 3.0

The MCP server automatically works with all registries in a project, including when the project uses multiple registries. Run this command to add the server to your project.

```sh
pnpm dlx shadcn@latest mcp init
```

Source: <https://ui.shadcn.com/docs/changelog/2025-08-cli-3-mcp>

### MCP protocol and server API
Version boundary: Changed in 4.23.0

With MCP TypeScript SDK v2 (`@modelcontextprotocol/server`), `shadcn mcp` serves protocol `2026-07-28` alongside earlier versions, and the `shadcn/mcp` server export is now an `McpServer`. Use `createServer()` for a fresh instance per connection and replace calls to `server.setRequestHandler(...)` with `server.registerTool(...)` or `server.server.setRequestHandler(...)`.

```ts
import { createServer } from "shadcn/mcp"

const server = createServer()
```

Source: <https://github.com/shadcn-ui/ui/releases/tag/shadcn%404.23.0>

## Preset codes

### Programmatic preset codes
Version boundary: unversioned, documented as of 2026-12-20

`encodePreset` accepts a partial preset config and fills omitted fields from `DEFAULT_PRESET_CONFIG` before producing a version-prefixed, URL-safe code. `decodePreset` returns the full config or `null` for a missing or invalid code.

```ts
import { decodePreset, encodePreset } from "shadcn/preset"

const preset = decodePreset(encodePreset({ style: "vega", theme: "blue" }))
```

Source: <https://ui.shadcn.com/docs/registry/api-reference>
