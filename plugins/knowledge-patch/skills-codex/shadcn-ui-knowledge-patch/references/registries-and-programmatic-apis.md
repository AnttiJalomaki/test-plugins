# Registries and Programmatic APIs

## Configure registry access

### Registry namespace names
Version boundary: unversioned, documented as of 2026-12-20

A namespace must start with `@`, followed by only alphanumeric characters, hyphens, or underscores, as in `@acme-ui` or `@my_company`.

Source: <https://ui.shadcn.com/docs/registry/namespace>

### Registries in package.json
Version boundary: Added in 4.18.0

The CLI merges registry definitions from `package.json` and `components.json` and can add registries to `package.json` when `components.json` is absent. The `add`, `search`, `view`, and `init` commands resolve registries from `package.json` in memory without persisting those entries to `components.json`.

Source: <https://github.com/shadcn-ui/ui/releases/tag/shadcn%404.18.0>

### Style-aware registry URLs and query parameters
Version boundary: unversioned, documented as of 2026-12-20

Registry URL templates require `{name}` for the item name and can use `{style}` for the project's configured style. In an object-form registry entry, `params` adds query parameters such as a registry's version selector, and the CLI expands `${VAR_NAME}` in both the URL and parameter values.

```json
{
  "registries": {
    "@acme-ui": {
      "url": "https://registry.example.com/{style}/{name}.json",
      "params": {
        "version": "${REGISTRY_VERSION}"
      }
    }
  }
}
```

With the project style set to `new-york` and `REGISTRY_VERSION=v2`, `@acme-ui/card` resolves to `https://registry.example.com/new-york/card.json?version=v2`.

Source: <https://ui.shadcn.com/docs/registry/namespace>

### Private registry authentication
Version boundary: Added in 3.0

Configure private registries in `components.json` with basic auth, bearer tokens, API keys in query parameters, or custom headers. For a bearer token, reference an environment variable in the header value. The CLI names any missing variables, which you can set in `.env` or `.env.local`.

```json
{
  "registries": {
    "@private": {
      "url": "https://registry.company.com/{name}.json",
      "headers": {
        "Authorization": "Bearer ${REGISTRY_TOKEN}"
      }
    }
  }
}
```

Source: <https://ui.shadcn.com/docs/changelog/2025-08-cli-3-mcp>

### Private GitHub registry authentication
Version boundary: unversioned, documented as of 2026-12-20

For `add`, `view`, `list`, `search`, and `registry validate`, the CLI tries anonymous GitHub access first and uses your existing `gh` login for private reads. Where `gh` is unavailable, set `GH_TOKEN` or `GITHUB_TOKEN` (the changelog recommends a fine-grained personal access token scoped to the repository with **Contents: Read-only** access).

```sh
gh auth login
pnpm dlx shadcn@latest add acme/internal-toolkit/auth-kit
```

Source: <https://ui.shadcn.com/docs/changelog>

### SOCKS proxies for registry requests
Version boundary: Added in 4.17.0

Registry requests support SOCKS4 and SOCKS5 URLs in `ALL_PROXY` or `all_proxy`. Proxy selection checks those variables for a SOCKS URL first and ignores their non-SOCKS values, with `HTTP_PROXY`, `HTTPS_PROXY`, and `NO_PROXY` still used for HTTP and HTTPS proxy configuration.

```sh
export ALL_PROXY=socks5://127.0.0.1:1080
```

Source: <https://github.com/shadcn-ui/ui/releases/tag/shadcn%404.17.0>

### Custom registry errors
Version boundary: Added in 3.0

Registry authors can include a custom error message in an error response. The CLI displays it alongside the request error, so the registry can explain how to recover from issues such as an expired API key.

Source: <https://ui.shadcn.com/docs/changelog/2025-08-cli-3-mcp>

### JSON payload for authentication errors
Version boundary: unversioned, documented as of 2026-12-20

Put the text the CLI should display in the `message` field of a JSON error response. For example, return HTTP 401 with this body.

```json
{
  "error": "Unauthorized",
  "message": "Token expired. Request a new token at company.com/tokens."
}
```

Source: <https://ui.shadcn.com/docs/registry/authentication>

## Compose and publish registries

### Compose a source registry with `include`
Version boundary: unversioned, documented as of 2026-12-20

List child manifests in the root `registry.json` with `include`. The root must define `name` and `homepage`, and included manifests may omit them and declare file paths relative to their own directory. `shadcn build` writes a flattened `registry.json` without `include` and records item file paths relative to the root, such as `components/ui/button.tsx`.

Root `registry.json`

```json
{
  "$schema": "https://ui.shadcn.com/schema/registry.json",
  "name": "acme",
  "homepage": "https://acme.com",
  "include": ["components/ui/registry.json"]
}
```

`components/ui/registry.json`

```json
{
  "$schema": "https://ui.shadcn.com/schema/registry.json",
  "items": [
    {
      "name": "button",
      "type": "registry:ui",
      "files": [{ "path": "button.tsx", "type": "registry:ui" }]
    }
  ]
}
```

Source: <https://ui.shadcn.com/docs/changelog/2026-05-registry-include>

### Validate a source registry
Version boundary: unversioned, documented as of 2026-12-20

`registry validate` checks the root and included manifests, item schemas, duplicate item names, include rules, and local item file paths. It operates directly on the source files and reports all actionable errors it finds in one run.

```sh
pnpm dlx shadcn registry validate
```

Source: <https://ui.shadcn.com/docs/changelog/2026-05-registry-include>

### Registry builds with slash-separated item names
Version boundary: Changed in 4.16.1

`shadcn build` accepts item names such as `extension/foo` and creates the nested output directories before writing the item.

Source: <https://github.com/shadcn-ui/ui/releases/tag/shadcn%404.16.1>

### Load source registries in dynamic routes
Version boundary: unversioned, documented as of 2026-12-20

Import `loadRegistry()` and `loadRegistryItem(name)` from `shadcn/registry` to serve the catalog and individual items as JSON. For the item route, pass the name from the route parameters.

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

Source: <https://ui.shadcn.com/docs/changelog/2026-05-registry-include>

### Publish a source registry on GitHub
Version boundary: unversioned, documented as of 2026-12-20

Define items in a public GitHub repository's root `registry.json`. The CLI resolves `include` and installs the declared files directly from the repository, so publishing requires no build, generated item JSON, or registry server. Pass `owner/repo` to `list` or `search` to browse the catalog.

```sh
pnpm dlx shadcn@latest search acme/toolkit --query conventions
```

Source: <https://ui.shadcn.com/docs/changelog/2026-06-github-registries>

## Define files and dependencies

### Resolve anywhere
Version boundary: Added in 2.5.0

Registries can place files anywhere in an app and can add files outside the registry itself. The CLI resolves imports and aliases for the files during installation.

Source: <https://ui.shadcn.com/docs/changelog/2025-04-shadcn-2-5>

### File targets relative to project aliases
Version boundary: unversioned, documented as of 2026-12-20

File entries of type `registry:page` or `registry:file` must specify a `target`. A leading `@components/`, `@ui/`, `@lib/`, or `@hooks/` resolves to the matching directory alias in `components.json`, regardless of the project's import prefix. The rest of the path is preserved, and the target may point to a different directory than the file type would select.

For example, `"target": "@ui/ai/prompt-input.tsx"` places the file at `ai/prompt-input.tsx` under the configured UI directory. Embedded placeholders are ordinary path text, an unknown prefix such as `@foo/bar.ts` becomes `foo/bar.ts`, and `@utils/` is unsupported because the alias points to a file.

Source: <https://ui.shadcn.com/docs/registry/registry-item-json>

### Bundle project files in a registry item
Version boundary: unversioned, documented as of 2026-12-20

A GitHub registry can define a `registry:item` that installs project files. Use `registry:file` for each entry and prefix its `target` with `~/` to place it relative to the installing project's root.

```json
{
  "name": "project-conventions",
  "type": "registry:item",
  "files": [
    {
      "path": "docs/conventions.md",
      "type": "registry:file",
      "target": "~/docs/conventions.md"
    }
  ]
}
```

Source: <https://ui.shadcn.com/docs/changelog/2026-06-github-registries>

### Cross-registry dependencies
Version boundary: Added in 3.0

A registry item can use `@registry/name` in `registryDependencies` to pull items from multiple registries in one install. The CLI resolves and installs each dependency from its own registry.

```json
{
  "name": "dashboard",
  "type": "registry:block",
  "registryDependencies": ["@shadcn/card", "@acme/data-table"]
}
```

Source: <https://ui.shadcn.com/docs/changelog/2025-08-cli-3-mcp>

### GitHub and local dependency addresses
Version boundary: unversioned, documented as of 2026-12-20

In `registryDependencies`, use the full `owner/repo/item` address even for a dependency in the same GitHub repository. A bare name such as `button` resolves to the built-in item. GitHub refs do not carry over to dependencies, so prefer a tag or full commit SHA on each published GitHub dependency you want to pin. A local item can be referenced by file path.

```json
{
  "registryDependencies": ["acme/ui/button#v1.2.0", "./editor.json"]
}
```

Source: <https://ui.shadcn.com/docs/registry/registry-item-json>

### Override files and configuration from registry dependencies
Version boundary: unversioned, documented as of 2026-12-20

To customize an upstream item, declare it in `registryDependencies` and use the same install target for each file you want to replace. Dependencies resolve before their dependents, the last file resolved for each target wins, and the CLI deep-merges `tailwind`, `cssVars`, `css`, and `envVars`.

```json
{
  "name": "custom-button",
  "type": "registry:ui",
  "registryDependencies": ["@vendor/button"],
  "cssVars": {
    "light": {
      "--button-bg": "purple"
    }
  }
}
```

Source: <https://ui.shadcn.com/docs/registry/namespace>

### Environment defaults on install
Version boundary: unversioned, documented as of 2026-12-20

The installer adds `envVars` entries to `.env.local` or `.env` and preserves existing values. Reserve this field for development or example values, such as `"envVars": { "NEXT_PUBLIC_APP_URL": "http://localhost:4000" }`.

Source: <https://ui.shadcn.com/docs/registry/registry-item-json>

## Distribute design systems and styling

### Distribute a design system as a registry item
Version boundary: Added in 4

Use `registry:base` to distribute components, dependencies, CSS variables, fonts, and project configuration in one install.

Source: <https://ui.shadcn.com/docs/changelog/2026-03-cli-v4>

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

### Install and configure fonts from a registry
Version boundary: Added in 4

Define a `registry:font` item with a top-level `font` object. Install it with `add` the same way you install a component.

```json
{
  "$schema": "https://ui.shadcn.com/schema/registry-item.json",
  "name": "font-inter",
  "type": "registry:font",
  "font": {
    "family": "'Inter Variable', sans-serif",
    "provider": "google",
    "import": "Inter",
    "variable": "--font-sans",
    "subsets": ["latin"]
  }
}
```

```sh
pnpm dlx shadcn@latest add font-inter
```

Source: <https://ui.shadcn.com/docs/changelog/2026-03-cli-v4>

### Font options for different frameworks
Version boundary: unversioned, documented as of 2026-12-20

In a `registry:font` item, the optional `font.dependency` names the npm package for non-Next.js projects, for example `"dependency": "@fontsource-variable/inter"`. The only provider currently supported is `google`. The optional `weight` field takes an array of strings, and `selector` defaults to `html`.

Source: <https://ui.shadcn.com/docs/registry/registry-item-json>

## Serve registry search results

### Server-side registry search
Version boundary: Added in 4.16.1

Search requests now forward search parameters to dynamic registries so they can perform the search server-side.

Source: <https://github.com/shadcn-ui/ui/releases/tag/shadcn%404.16.1>

### Dynamic search response format
Version boundary: unversioned, documented as of 2026-12-20

A registry can opt in to server-side search by handling requests such as `GET /r/registry.json?q=button&limit=1&offset=0` and returning matching items with a `pagination` object. The CLI uses those results as-is.

```json
{
  "name": "acme",
  "homepage": "https://acme.com",
  "items": [
    { "name": "button", "type": "registry:ui", "description": "A button component." }
  ],
  "pagination": { "total": 12, "offset": 0, "limit": 1, "hasMore": true }
}
```

Source: <https://ui.shadcn.com/docs/changelog>

## Use registry APIs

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

### Registry API configuration and caching
Version boundary: unversioned, documented as of 2026-12-20

Registry requests accept a partial project `config` and default to built-in registries. `getRegistriesConfig(cwd)` reads `components.json` when present and otherwise reads top-level `registries` from `package.json`.

Responses are cached in memory by resolved URL for the lifetime of the process. Use `getRegistry("@shadcn", { useCache: false })` when a long-running process needs fresh data on each request.

Source: <https://ui.shadcn.com/docs/registry/api-reference>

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
