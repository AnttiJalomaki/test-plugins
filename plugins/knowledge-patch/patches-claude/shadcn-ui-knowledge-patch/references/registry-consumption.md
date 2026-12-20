# Registry Consumption

## Registry configuration

### Registry namespace names
Version boundary: unversioned, documented as of 2026-12-20

A namespace must start with `@`, followed by only alphanumeric characters, hyphens, or underscores, as in `@acme-ui` or `@my_company`.

Source: <https://ui.shadcn.com/docs/registry/namespace>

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

### Registries in package.json
Version boundary: Added in 4.18.0

The CLI merges registry definitions from `package.json` and `components.json` and can add registries to `package.json` when `components.json` is absent. The `add`, `search`, `view`, and `init` commands resolve registries from `package.json` in memory without persisting those entries to `components.json`.

Source: <https://github.com/shadcn-ui/ui/releases/tag/shadcn%404.18.0>

## Authentication and proxies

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

## Discovery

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

## Install previews and style filtering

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
