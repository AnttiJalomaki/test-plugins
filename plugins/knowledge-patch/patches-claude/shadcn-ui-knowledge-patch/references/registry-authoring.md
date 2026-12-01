# Registry Authoring

## Compose, validate, and publish source registries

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

### Publish a source registry on GitHub

Commit `registry.json` at the root of a public repository along with its included manifests and item files. The CLI resolves `include` and reads the declared files directly from GitHub, so the committed source is sufficient for publication.

### Slash-separated registry item names

`shadcn build` creates nested output directories for registry item names such as `extension/foo`. (Since 4.16.1-4.18.0.)

## Install layout and dependency composition

### Resolve anywhere

A registry can install files anywhere in the app and include files from outside its own directory. The CLI resolves imports and aliases during installation, so references still work when the app's file layout differs from the registry's. (Since 2.5.0.)

### Alias-relative file targets

Begin `files[].target` with `@components/`, `@ui/`, `@lib/`, or `@hooks/` to resolve the corresponding `components.json` alias and preserve the path suffix regardless of the project's import prefix. File entries of type `registry:page` or `registry:file` require a target, and an explicit target can select a directory independently of the file type.

```json
{
  "files": [
    { "path": "format-date.ts", "type": "registry:ui", "target": "@lib/format-date.ts" }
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

## Distribute design systems and installation settings

### Distribute a design system as a registry item

Publish components, dependencies, CSS variables, fonts, and configuration together with `registry:base` so a single install sets up the design system. (Since 4.)

### Font items and installation options

Use `registry:font` to distribute a font and configure its CSS variable when installed with `add`. (Since 4.)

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

## Dynamic registry responses

### Server-side search and pagination

Registry search forwards search parameters to the registry, so dynamic registries can filter results on the server. (Since 4.16.1-4.18.0.)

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

### Custom errors and authentication recovery

Registry authors can return a custom error message in a failed response. The CLI displays it alongside the request error, so the registry can explain how to recover from problems such as an expired API key. (Since 3.0.)

Return a JSON `message` with a `401` or `403` response to tell the user how to recover from an authentication failure in the CLI.

```ts
return Response.json(
  { error: "Forbidden", message: "Request access to this registry item." },
  { status: 403 }
)
```
