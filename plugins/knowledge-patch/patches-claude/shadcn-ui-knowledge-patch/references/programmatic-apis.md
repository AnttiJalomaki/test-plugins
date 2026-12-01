# Programmatic APIs

## Package and schema compatibility

### Programmatic registry API migration

Replace deprecated `fetchRegistry` with `getRegistry` and `resolveRegistryTree` with `resolveRegistryItems`. Import registry schemas from `shadcn/schema` instead of `shadcn/registry`. (Since 3.0.)

```ts
import { registryItemSchema } from "shadcn/schema"
```

### Standalone registry package

Starting in 4.21.1, install `@shadcn/registry` to use the registry engine on its own. The CLI package depends on it and re-exports its APIs through `shadcn/registry` and `shadcn/schema`. (Release notes: `2026-10-shadcn-release-notes`.)

```sh
npm install @shadcn/registry
```

### Zod 4 registry schemas

In 4.22.0, `shadcn/schema` and `@shadcn/registry/schema` export Zod 4 schemas, which are incompatible with Zod 3's `z.infer` and `z.array`. In projects still using Zod 3, import the exported types (`RegistryItem`, `RegistryItemFile`, `Config`) and compose schemas with their own methods. (Release notes: `2026-10-shadcn-release-notes`.)

```ts
import { registryItemSchema, type RegistryItem } from "shadcn/schema"

export function parseRegistryItems(input: unknown): RegistryItem[] {
  return registryItemSchema.array().parse(input)
}
```

Read validation errors from `error.issues` and expect Zod 4 message wording.

### Validation schemas for project config and item files

Use `configSchema.safeParse(json)` from `shadcn/schema` to validate `components.json`, or `registryItemFileSchema.safeParse(json)` to validate an individual `files` entry. The package also exports `registryItemTypeSchema` for item types and `ConfigJson` for the project config type.

## Fetch, resolve, install, and search

### Registry API configuration and caching

Pass `{ config }` to registry fetch and resolve calls to use custom namespaces, or omit it to use the built-in registries. Responses are cached by resolved URL for the life of the process by default, so pass `{ useCache: false }` for fresh reads in a long-running process.

### Fetching items and resolving an install tree

With the same list of qualified item names, `getRegistryItems(names, { config })` returns the requested items as an array, and `resolveRegistryItems(names, { config })` follows their registry dependencies and returns one merged object with fields such as `files`, `dependencies`, and `cssVars`.

### Catalogs with includes

`getRegistry` accepts a namespace, URL, or GitHub address and requires a flattened remote catalog. To resolve `include` from disk, call `loadRegistry({ cwd, registryFile: "registry.json" })` with the project directory and manifest filename.

### Non-interactive registry installation

Call `addRegistryItems` with an explicit config for non-interactive installation, and pass `overwrite: true` to replace existing files. A config with just `registries` works when all requested items and their dependencies are `registry:item` or `registry:file` entries whose files have explicit targets, while other installs require resolved project config with aliases and `resolvedPaths`.

```ts
import { addRegistryItems, getRegistriesConfig } from "shadcn/registry"

const cwd = process.cwd()
const config = await getRegistriesConfig(cwd)
await addRegistryItems(["@acme/agent"], { cwd, config, silent: true })
```

`getRegistriesConfig(cwd)` reads `components.json` when present and falls back to the top-level `registries` field in `package.json`.

### Search results and title matching

`searchRegistries` returns `{ items, pagination }`, with an `addCommandArgument` for each match. Pass `continueOnError: true` to skip registries that fail to load.

```ts
import { searchRegistries } from "shadcn/registry"

const { items, pagination } = await searchRegistries(["@shadcn"], {
  query: "button",
  types: ["registry:ui"],
  limit: 25,
  offset: 0,
  continueOnError: true,
})
```

`searchRegistries()` returns item titles and includes them in fuzzy matching. A query can match an item's title even when its registry name differs. (Since 4.16.1-4.18.0.)

### Typed registry errors

Registry failures extend `RegistryError` from `shadcn/registry` and can be handled with `RegistryErrorCode` or `instanceof` checks. Use subclasses such as `RegistryNotConfiguredError`, `RegistryMissingEnvironmentVariablesError`, and `RegistryItemNotFoundError` to give callers a recovery path specific to the failure.

## Source registry routes

### Serve dynamic registry routes

Import `loadRegistry()` and `loadRegistryItem(name)` from `shadcn/registry` to serve the registry index and individual items as JSON directly from the source registry.

```ts
import { loadRegistry } from "shadcn/registry"

export async function GET() {
  return Response.json(await loadRegistry())
}
```

```ts
import { loadRegistryItem } from "shadcn/registry"

export async function GET(
  _: Request,
  { params }: { params: Promise<{ name: string }> }
) {
  const { name } = await params
  return Response.json(await loadRegistryItem(name))
}
```

## Presets and MCP

### Programmatic preset codes

Import `encodePreset` and `decodePreset` from `shadcn/preset`. Encoding fills omitted `PresetConfig` fields from `DEFAULT_PRESET_CONFIG`, and decoding returns a full config or `null` for a missing or invalid code.

```ts
import { decodePreset, encodePreset } from "shadcn/preset"

const code = encodePreset({ style: "vega", baseColor: "stone", theme: "blue" })
const preset = decodePreset(code)
```

### MCP protocol and server API

In 4.23.0, `shadcn mcp` uses MCP TypeScript SDK v2 (`@modelcontextprotocol/server`) and supports protocol `2026-07-28` alongside earlier versions. The server exported by `shadcn/mcp` is now an `McpServer`, with `server.registerTool(...)` for tools and `server.server.setRequestHandler(...)` for low-level request handlers. (Release notes: `2026-10-shadcn-release-notes`.)

```ts
import { createServer } from "shadcn/mcp"

const server = createServer() // Create a fresh instance per connection.
```
