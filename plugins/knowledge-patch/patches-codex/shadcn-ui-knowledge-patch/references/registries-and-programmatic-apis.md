# Registries and Programmatic APIs

## API compatibility and package selection

### Programmatic registry API migration

Replace deprecated `fetchRegistry` with `getRegistry` and `resolveRegistryTree` with `resolveRegistryItems`. Import registry schemas from `shadcn/schema` instead of `shadcn/registry`. (Source: `3.0`.)

```ts
import { registryItemSchema } from "shadcn/schema"
```

### Zod 4 registry schemas

In 4.22.0, `shadcn/schema` and `@shadcn/registry/schema` export Zod 4 schemas, which are incompatible with Zod 3's `z.infer` and `z.array`. In projects still using Zod 3, import the exported types (`RegistryItem`, `RegistryItemFile`, `Config`) and compose schemas with their own methods. (Source: `2026-10-shadcn-release-notes`.)

```ts
import { registryItemSchema, type RegistryItem } from "shadcn/schema"

export function parseRegistryItems(input: unknown): RegistryItem[] {
  return registryItemSchema.array().parse(input)
}
```

Read validation errors from `error.issues` and expect Zod 4 message wording.

### Standalone registry package

Starting in 4.21.1, install `@shadcn/registry` to use the registry engine on its own. The CLI package depends on it and re-exports its APIs through `shadcn/registry` and `shadcn/schema`. (Source: `2026-10-shadcn-release-notes`.)

```sh
npm install @shadcn/registry
```

## Registry configuration and access

### Namespaced registry dependencies

Register a namespace in `components.json` as a URL template with `{name}` for the item name. Use `@registry/name` with `add` and in a registry item's `registryDependencies`, where the CLI can resolve dependencies from several registries in the same install, including the default `@shadcn` registry. (Source: `3.0`.)

```json
{
  "registries": {
    "@acme": "https://acme.com/r/{name}.json"
  }
}
```

```json
{
  "name": "dashboard",
  "type": "registry:block",
  "registryDependencies": ["@shadcn/card", "@acme/button"]
}
```

### Registry namespace names

Start and end the part after `@` with a letter or digit. Hyphens and underscores are allowed inside the name, as in `@acme-ui` and `@acme_ui`.

### Registries in package.json

The CLI merges registry definitions from `package.json` and `components.json`. `add`, `search`, `view`, and `init` resolve package-defined registries in memory without copying them into `components.json`, and the CLI can add registry entries to `package.json` when `components.json` is absent. (Source: `4.16.1-4.18.0`.)

### Private registry authentication

Use an object with `url` and `headers` for an authenticated entry in `components.json`. Registries support basic auth, bearer tokens, API keys in query parameters, and custom headers. The CLI reports missing variables referenced by the configuration and accepts values from `.env` or `.env.local`. (Source: `3.0`.)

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

### Style-aware URLs and query parameters

Use `{style}` in the registry URL to select the project's configured style, and set `params` to send query parameters such as a version your registry server understands. The CLI expands `${VAR_NAME}` references in both `url` and `params`, so setting `REGISTRY_VERSION=v2` below sends `?version=v2`.

```json
{
  "registries": {
    "@acme_ui": {
      "url": "https://registry.example.com/{style}/{name}.json",
      "params": {
        "version": "${REGISTRY_VERSION}"
      }
    }
  }
}
```

### Private GitHub registries

Use `owner/repo/item` with `add` or `view` and `owner/repo` with `list`, `search`, or `registry validate`. The CLI tries anonymous access first, then can use the credentials from `gh auth login` for a private repository.

```sh
gh auth login
pnpm dlx shadcn@latest add acme/internal-toolkit/auth-kit
```

In CI without `gh`, set `GH_TOKEN` or `GITHUB_TOKEN` to a token with read access to the repository. A fine-grained token needs read-only Contents permission.

### SOCKS proxies for registry requests

Set `ALL_PROXY` or `all_proxy` to a `socks4://` or `socks5://` URL to proxy registry requests. The CLI ignores other schemes in those variables and falls back to the existing `HTTP_PROXY`, `HTTPS_PROXY`, and `NO_PROXY` settings when no SOCKS URL is configured. (Source: `4.16.1-4.18.0`.)

```sh
ALL_PROXY=socks5://127.0.0.1:1080 pnpm dlx shadcn@4.18.0 search @acme -q button
```

### Custom errors and authentication recovery

Registry authors can return a custom error message in a failed response. The CLI displays it alongside the request error, so the registry can explain how to recover from problems such as an expired API key. (Source: `3.0`.)

Return a JSON `message` with a `401` or `403` response to tell the user how to recover from an authentication failure in the CLI.

```ts
return Response.json(
  { error: "Forbidden", message: "Request access to this registry item." },
  { status: 403 }
)
```

## Source registries, validation, and publication

### Compose source registries with `include`

The root `registry.json` supplies `name` and `homepage`, and each included manifest can omit that metadata and declare item file paths relative to its own directory. `shadcn build` flattens the manifests, drops `include`, and writes paths relative to the root, so the example builds the file path as `components/ui/button.tsx`.

`registry.json`

```json
{
  "name": "acme",
  "homepage": "https://acme.com",
  "include": ["components/ui/registry.json"]
}
```

`components/ui/registry.json`

```json
{
  "items": [
    {
      "name": "button",
      "type": "registry:ui",
      "files": [{ "path": "button.tsx", "type": "registry:ui" }]
    }
  ]
}
```

### Validate source registries

Run `registry validate` before building or publishing. It checks the root and included manifests, item schemas, duplicate names, include rules, and local file paths, and reports the errors it finds in one run.

```sh
pnpm dlx shadcn registry validate
```

### Slash-separated registry item names

`shadcn build` creates nested output directories for registry item names such as `extension/foo`. (Source: `4.16.1-4.18.0`.)

### Publish a source registry on GitHub

Commit `registry.json` at the root of a public repository along with its included manifests and item files. The CLI resolves `include` and reads the declared files directly from GitHub, so the committed source is sufficient for publication.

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

### Dynamic server-side search

Registry search forwards search parameters to the registry, so dynamic registries can filter results on the server. (Source: `4.16.1-4.18.0`.)

Return matching registry `items` alongside `pagination` with `total`, `offset`, `limit`, and `hasMore` to opt in to server-side results. The CLI uses the returned matches as-is.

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

## Item composition, targets, and installed configuration

### Resolve anywhere

A registry can install files anywhere in the app and include files from outside its own directory. The CLI resolves imports and aliases during installation, so references still work when the app's file layout differs from the registry's. (Source: `2.5.0`.)

### GitHub and local registry dependencies

In `registryDependencies`, use the full `owner/repo/item` address even for a dependency in the same GitHub repository, because a bare name resolves to a built-in item. Pin each GitHub dependency independently with a tag or full commit SHA, and use a file path for a local item JSON file.

```json
{
  "registryDependencies": ["acme/toolkit/button#v1.2.0", "./editor.json"]
}
```

### Override files from registry dependencies

Dependencies resolve before the items that use them, and the last file for each resolved target path wins, including across items passed to the same `add` command. The CLI also deep-merges `tailwind`, `cssVars`, `css`, and `envVars` across the resolved items.

```json
{
  "name": "custom-button",
  "type": "registry:ui",
  "registryDependencies": ["@vendor/button"],
  "files": [
    {
      "path": "components/ui/button.tsx",
      "type": "registry:ui",
      "content": "export function Button() { return <button>Continue</button> }"
    }
  ]
}
```

### Bundle project files in a registry item

Use `registry:item` to bundle project files, declare each entry as `registry:file`, and set its `target` with `~/` to place it relative to the installing project's root.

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

### Alias-relative file targets

Begin `files[].target` with `@components/`, `@ui/`, `@lib/`, or `@hooks/` to resolve the corresponding `components.json` alias and preserve the path suffix regardless of the project's import prefix. File entries of type `registry:page` or `registry:file` require a target, and an explicit target can select a directory independently of the file type.

```json
{
  "files": [
    { "path": "format-date.ts", "type": "registry:ui", "target": "@lib/format-date.ts" }
  ]
}
```

### Distribute a design system as a registry item

Publish components, dependencies, CSS variables, fonts, and configuration together with `registry:base` so a single install sets up the design system. (Source: `4`.)

### Fonts and installation options

Use `registry:font` to distribute a font and configure its CSS variable when installed with `add`. (Source: `4`.)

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

On a `registry:font` item, set `font.dependency` to install a package such as `@fontsource-variable/inter` in projects outside Next.js. Set `font.weight` to an array of weight strings and `font.selector` to apply the font to a selector other than the default `html`.

### Tailwind v4 theme tokens and CSS rules

Define Tailwind v4 theme tokens in `cssVars.theme`, using keys such as `font-heading`. Use the nested `css` object to add rules to the project's stylesheet, including `@layer`, `@utility`, `@keyframes`, and `@plugin`.

```json
{
  "cssVars": { "theme": { "font-heading": "Poppins, sans-serif" } },
  "css": {
    "@utility heading-text": { "font-family": "var(--font-heading)" }
  }
}
```

### Environment defaults on install

Use `envVars` to supply development or example settings, such as `"envVars": { "NEXT_PUBLIC_APP_URL": "http://localhost:4000" }`. Installation adds these to `.env.local` or `.env` and preserves existing values.

### Post-install messages

Set the item's `docs` string to show setup instructions when the CLI installs it, for example `"docs": "Set DATABASE_URL before starting the app."`

## Programmatic fetching, installation, and search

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

### Programmatic search and title matching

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

`searchRegistries()` returns item titles and includes them in fuzzy matching. A query can match an item's title even when its registry name differs. (Source: `4.16.1-4.18.0`.)

### Typed registry errors

Registry failures extend `RegistryError` from `shadcn/registry` and can be handled with `RegistryErrorCode` or `instanceof` checks. Use subclasses such as `RegistryNotConfiguredError`, `RegistryMissingEnvironmentVariablesError`, and `RegistryItemNotFoundError` to give callers a recovery path specific to the failure.

### Validation schemas for project config and item files

Use `configSchema.safeParse(json)` from `shadcn/schema` to validate `components.json`, or `registryItemFileSchema.safeParse(json)` to validate an individual `files` entry. The package also exports `registryItemTypeSchema` for item types and `ConfigJson` for the project config type.
