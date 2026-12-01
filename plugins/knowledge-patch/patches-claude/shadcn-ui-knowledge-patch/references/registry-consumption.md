# Registry Consumption

## Registry configuration

### Namespaced registries and dependencies

Register a namespace in `components.json` as a URL template with `{name}` for the item name. Use `@registry/name` with `add` and in a registry item's `registryDependencies`, where the CLI can resolve dependencies from several registries in the same install, including the default `@shadcn` registry. (Since 3.0.)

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

Start and end the part after `@` with a letter or digit. Hyphens and underscores are allowed inside the name, as in `@acme-ui` and `@acme_ui`.

### Private registry authentication

Use an object with `url` and `headers` for an authenticated entry in `components.json`. Registries support basic auth, bearer tokens, API keys in query parameters, and custom headers. The CLI reports missing variables referenced by the configuration and accepts values from `.env` or `.env.local`. (Since 3.0.)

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

### Registries in package.json

The CLI merges registry definitions from `package.json` and `components.json`. `add`, `search`, `view`, and `init` resolve package-defined registries in memory without copying them into `components.json`, and the CLI can add registry entries to `package.json` when `components.json` is absent. (Since 4.16.1-4.18.0.)

## Discover, preview, and install

### Discovery commands and pagination

Use `view` to inspect an item's code and dependencies before installing it, `search` to query one or more registries, and `list` to see all items from a registry. (Since 3.0.)

```sh
pnpm dlx shadcn view @acme/auth-system
pnpm dlx shadcn search @acme @tweakcn -q dark
pnpm dlx shadcn list @acme
```

`search` and `list` display up to 100 items per registry by default. Page through results with `--limit` and `--offset`.

```sh
pnpm dlx shadcn@latest list @acme --limit 25 --offset 25
```

### Read-only installation previews

`add` has three read-only flags. `--dry-run` previews the install, `--diff` compares registry files with local copies to check for updates, and `--view` displays the registry payload. (Since 4.)

```sh
pnpm dlx shadcn@latest add button --dry-run
pnpm dlx shadcn@latest add button --diff
pnpm dlx shadcn@latest add button --view
```

Give `add --diff` or `add --view` a path to restrict the preview to a single file.

```sh
pnpm dlx shadcn@latest add button --diff button.tsx
```

### Private GitHub registries

Use `owner/repo/item` with `add` or `view` and `owner/repo` with `list`, `search`, or `registry validate`. The CLI tries anonymous access first, then can use the credentials from `gh auth login` for a private repository.

```sh
gh auth login
pnpm dlx shadcn@latest add acme/internal-toolkit/auth-kit
```

In CI without `gh`, set `GH_TOKEN` or `GITHUB_TOKEN` to a token with read access to the repository. A fine-grained token needs read-only Contents permission.

### Style filtering in bulk adds and the picker

Starting in 4.22.1, `shadcn add --all` and the component picker include only components available for the project's style. (Release notes: `2026-10-shadcn-release-notes`.)

## Network configuration

### SOCKS proxies for registry requests

Set `ALL_PROXY` or `all_proxy` to a `socks4://` or `socks5://` URL to proxy registry requests. The CLI ignores other schemes in those variables and falls back to the existing `HTTP_PROXY`, `HTTPS_PROXY`, and `NO_PROXY` settings when no SOCKS URL is configured. (Since 4.16.1-4.18.0.)

```sh
ALL_PROXY=socks5://127.0.0.1:1080 pnpm dlx shadcn@4.18.0 search @acme -q button
```
