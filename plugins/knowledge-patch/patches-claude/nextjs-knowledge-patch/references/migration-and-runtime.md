# Migration and Runtime

## Runtime compatibility

### Browser minimums
Version boundary: Changed in 16.0.0

The minimum supported browser versions are Chrome 111, Edge 111, Firefox 111, and Safari 16.4.

Source: <https://nextjs.org/blog/next-16>

### React 18 in the Pages Router
Version boundary: Deprecated in 16.4.0

React 18 support is deprecated for the Pages Router.

Source: <https://github.com/vercel/next.js/releases/tag/v16.4.0>

## Linting and formatting

### Migration from `next lint` to ESLint CLI
Version boundary: Deprecated in 15.5.0

`next lint` now emits a deprecation warning ahead of its removal in Next.js 16. The migration codemod rewrites `package.json` scripts to call ESLint directly, maps `--strict` to `--max-warnings 0`, and installs the required dependencies.

```bash
npx @next/codemod@latest next-lint-to-eslint-cli .
```

Source: <https://nextjs.org/blog/next-15-5>

### Biome in `create-next-app`
Version boundary: Added in 15.5.0

Select Biome when scaffolding a project to get Next.js and React lint rules and a formatter. The generated `lint` and `format` scripts run `biome check` and `biome format --write`, respectively.

Source: <https://nextjs.org/blog/next-15-5>

### ESLint 10 support
Version boundary: Added in 16.4.0

`eslint-config-next` supports ESLint 10.

Source: <https://github.com/vercel/next.js/releases/tag/v16.4.0>

## Security updates

### July security upgrade targets
Version boundary: Changed in 15.5.21

Upgrade 15.5 Maintenance LTS to `15.5.21` and 16.2 Active LTS to `16.2.11`. The fixes are also available in `16.3.0-canary.92` and `16.3.0-preview.7` and will be included in stable `16.3.0`.

```bash
npm install next@15.5.21
```

Source: <https://nextjs.org/blog/july-2026-security-release>

### Edge Server Action request size
Version boundary: Changed in 15.5.21

The update addresses unbounded Server Action request bodies in App Router applications using the Edge runtime.

Source: <https://nextjs.org/blog/july-2026-security-release>

### August security upgrade targets
Version boundary: Changed in 15.5.24

Upgrade 15.5 Maintenance LTS to `15.5.24` or 16.3 Active LTS to `16.3.3`, using the command for your release line.

```bash
npm install next@15.5.24  # 15.5 Maintenance LTS
npm install next@16.3.3   # 16.3 Active LTS
```

Source: <https://nextjs.org/blog/august-2026-security-release>

### Security fix for Windows-hosted servers
Version boundary: Changed in 15.5.24

The fix addresses a critical vulnerability in applications that use both the Pages Router and App Router without Cache Components and whose Next.js server uses a Windows filesystem. There is no known workaround for affected applications.

Source: <https://nextjs.org/blog/august-2026-security-release>

### September security upgrade targets
Version boundary: Changed in 15.5.27 and 16.3.8

The September security fixes ship in `15.5.27` for 15.5 and `16.3.8` for 16.3, both with fixes for App Router metadata image routes and SSG/ISR caching. `16.3.8` also fixes a high-severity Image Optimization SSRF issue, `use cache` leaks involving Draft Mode and root parameter values, and information disclosure in the development server's MCP endpoint.

Source: <https://github.com/vercel/next.js/releases/tag/v15.5.27>, <https://github.com/vercel/next.js/releases/tag/v16.3.8>

### October security upgrade targets
Version boundary: Changed in 15.5.28 and 16.4.1

The October security fixes ship in `15.5.28` for the 15.5 line and `16.4.1` for the 16.4 line. Install the matching patch with `npm install next@15.5.28` or `npm install next@16.4.1`.

Source: <https://github.com/vercel/next.js/releases/tag/v15.5.28>, <https://github.com/vercel/next.js/releases/tag/v16.4.1>

### November security upgrade targets
Version boundary: Changed in 15.5.29 and 16.4.5

The November security fixes ship in `15.5.29` for the 15.5 release line and `16.4.5` for the 16.4 release line. The fixes cover forwarded responses on self-hosted deployments, Image Optimization, and Edge runtime routes on both lines, plus Cache Components and `use cache` on 16.4.

Source: <https://github.com/vercel/next.js/releases/tag/v15.5.29>, <https://github.com/vercel/next.js/releases/tag/v16.4.5>

## Upgrade commands and codemods

### Built-in upgrade command
Version boundary: Added in 16.1.0

Run `next upgrade` from a 16.1.0 or later installation to upgrade Next.js. The release announcement lists `npx @next/codemod@canary upgrade latest` as the automated upgrade command for earlier installations.

Source: <https://nextjs.org/blog/next-16-1>

### Agent-assisted upgrades
Version boundary: Added in 16.4.0

Run `next upgrade --ai` for agent-assisted security upgrades, upgrades to the latest release, or adoption of future defaults. The workflow can run without Git, and agent upgrade reminders are enabled by default.

Source: <https://github.com/vercel/next.js/releases/tag/v16.4.0>

### Non-interactive upgrade codemod
Version boundary: Changed in 16.4.0-canary.12

The upgrade codemod skips prompts when it runs in non-interactive mode.

Source: <https://github.com/vercel/next.js/releases>

### Codemod support for `.mjs` files
Version boundary: Added in 16.4.0-canary.12

Next.js codemods can transform `.mjs` files.

Source: <https://github.com/vercel/next.js/releases>
