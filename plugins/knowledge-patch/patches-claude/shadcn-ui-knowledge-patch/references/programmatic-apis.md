# Programmatic APIs

## Package and configuration

### Standalone registry package
Version boundary: Added in 4.21.1

`@shadcn/registry` is available as a standalone dependency for programmatic registry access. The `shadcn` CLI depends on it, and `shadcn/registry` and `shadcn/schema` re-export its APIs.

Source: <https://github.com/shadcn-ui/ui/releases/tag/shadcn%404.21.1>

### Registry API configuration and caching
Version boundary: unversioned, documented as of 2026-12-20

Registry requests accept a partial project `config` and default to built-in registries. `getRegistriesConfig(cwd)` reads `components.json` when present and otherwise reads top-level `registries` from `package.json`.

Responses are cached in memory by resolved URL for the lifetime of the process. Use `getRegistry("@shadcn", { useCache: false })` when a long-running process needs fresh data on each request.

Source: <https://ui.shadcn.com/docs/registry/api-reference>

## Catalogs, item resolution, and installation

### Remote catalogs and includes
Version boundary: unversioned, documented as of 2026-12-20

`getRegistry` accepts a namespace, URL, or GitHub address and rejects served catalogs that still contain `include`. To read a local source manifest and resolve its includes, use `loadRegistry({ cwd: process.cwd(), registryFile: "registry.json" })`. The catalog it returns omits file contents.

Source: <https://ui.shadcn.com/docs/registry/api-reference>

### Fetching items and resolving an install tree
Version boundary: unversioned, documented as of 2026-12-20

`getRegistryItems(names, { config })` returns the requested items as an array. Use `resolveRegistryItems(names, { config })` to walk their `registryDependencies` and return one merged install tree containing files, package dependencies, and CSS variables.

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

## Search and errors

### Registry item titles in search
Version boundary: Changed in 4.16.2

`searchRegistries` includes item titles in its results and uses them in fuzzy matching.

Source: <https://github.com/shadcn-ui/ui/releases/tag/shadcn%404.16.2>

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

### Typed registry errors
Version boundary: unversioned, documented as of 2026-12-20

Registry functions throw subclasses of `RegistryError`. Handle them using `RegistryErrorCode` or `instanceof` checks against exports from `shadcn/registry`, such as `RegistryNotConfiguredError`, `RegistryMissingEnvironmentVariablesError`, or `RegistryItemNotFoundError`.

Source: <https://ui.shadcn.com/docs/registry/api-reference>

## Preset codes

### Programmatic preset codes
Version boundary: unversioned, documented as of 2026-12-20

`encodePreset` accepts a partial preset config and fills omitted fields from `DEFAULT_PRESET_CONFIG` before producing a version-prefixed, URL-safe code. `decodePreset` returns the full config or `null` for a missing or invalid code.

```ts
import { decodePreset, encodePreset } from "shadcn/preset"

const preset = decodePreset(encodePreset({ style: "vega", theme: "blue" }))
```

Source: <https://ui.shadcn.com/docs/registry/api-reference>
