# Migration and Runtime

## Security upgrades

### Security patch targets

**2026-11-next-release-notes:** Upgrade to `next@15.5.29` on the 15.5 line or `next@16.4.5` on the 16.4 line for fixes affecting self-hosted response forwarding, SVG rejection in Image Optimization, and HttpOnly cookies on Edge routes. The 16.4.5 release also fixes cache disclosure or poisoning involving `unstable_cache`, shared fallback shells, and binary arguments, and includes a follow-up fix for nested `'use cache'` calls across root parameter values. [15.5.29 release notes](https://github.com/vercel/next.js/releases/tag/v15.5.29) [16.4.5 release notes](https://github.com/vercel/next.js/releases/tag/v16.4.5)

**2026-10-next-release-notes:** Upgrade to `next@15.5.28` or later on the 15.5 line, or `next@16.4.1` or later on the 16.4 line. Both patches address Image Optimization with SVGs and App Router Server Actions. The 16.4.1 release also addresses `'use cache'` functions that return typed arrays. [15.5.28 release notes](https://github.com/vercel/next.js/releases/tag/v15.5.28) [16.4.1 release notes](https://github.com/vercel/next.js/releases/tag/v16.4.1)

**2026-09-next-release-notes:** Upgrade to `next@15.5.27` on the 15.5 line or `next@16.3.8` on the 16.3 line for fixes to App Router metadata image disclosure and SSG/ISR cache poisoning. The 16.3.8 release also fixes Image Optimization SSRF, Draft Mode content leaking into regular responses or persisted pages, data leaking between root parameter values in nested `'use cache'` calls, and disclosure through the development server's MCP endpoint. [15.5.27 release notes](https://github.com/vercel/next.js/releases/tag/v15.5.27) [16.3.8 release notes](https://github.com/vercel/next.js/releases/tag/v16.3.8)

**15.5.24:** To apply the August security fixes, run `npm install next@15.5.24` on the 15.5 Maintenance LTS line or `npm install next@16.3.3` on the 16.3 Active LTS line. [August 2026 security release](https://nextjs.org/blog/august-2026-security-release)

**15.5.21:** Upgrade the 15.5 Maintenance LTS line to `15.5.21` for the July security fixes. The same fixes shipped in `16.2.11` on Active LTS and in `16.3.0-canary.92` and `16.3.0-preview.7` on the 16.3 prerelease channels.

```sh
npm install next@15.5.21
```

### Windows deployments using both routers

**15.5.24:** Upgrade deployments on a Windows filesystem that use both the Pages Router and App Router with Cache Components disabled. Upgrading is the only documented fix for this critical remote code execution vulnerability. [CVE-2026-75604](https://www.cve.org/CVERecord?id=CVE-2026-75604)

## Upgrade workflows and removed APIs

### Built-in and agent-assisted upgrades

**16.1.0:** Starting in 16.1, use `next upgrade` for subsequent Next.js upgrades. The 16.1 release instructions used `npx @next/codemod@canary upgrade latest` to upgrade from an older installation.

```sh
next upgrade
```

**2026-10-next-release-notes:** Run `next upgrade --ai` for an agent-assisted upgrade. The workflow defaults to a separate worktree when Git is available, can skip React and ESLint upgrades, and prefers the project's declared package manager.

### Upgrade codemod input and file support

**release-catalogs:** In `16.4.0-canary.12`, the upgrade codemod honors non-interactive mode when it would otherwise prompt for input. [Upgrade prompt behavior](https://github.com/vercel/next.js/pull/98030)

**release-catalogs:** Next.js codemods can transform `.mjs` files as of `16.4.0-canary.12`. [Codemod file support](https://github.com/vercel/next.js/pull/98029)

### Migrate next lint scripts

**15.5.0:** `next lint` warns in 15.5 and is removed in 16. The codemod updates `package.json` scripts to call ESLint directly and installs the required dependencies.

```sh
npx @next/codemod@latest next-lint-to-eslint-cli .
```

### Removed root parameter helper

**16.0.0:** Next.js 16.0 removes `unstable_rootParams()`.

**15.4.0:** Call `unstable_rootParams` in a Server Component and pass any values the Client Component needs as props.

### Removed development indicator settings

**16.0.0:** Remove `appIsrStatus`, `buildActivity`, and `buildActivityPosition` from `devIndicators` in your Next.js configuration.

### Removed View Transition flag

**release-catalogs:** Remove `experimental.viewTransition` from your Next.js configuration when upgrading to `16.4.0-canary.13`, where the flag has already been removed. [Flag removal reference](https://github.com/vercel/next.js/pull/98116)

### Pages Router React deprecation

**2026-10-next-release-notes:** React 18 support is deprecated for the Pages Router. Plan to upgrade Pages Router projects to React 19.

## Runtime request handling

### Unknown Server Action IDs

**15.4.0:** A request with an unknown Server Action ID now receives HTTP 404.

### Live request headers

**16.3.1:** The object returned by `await headers()` is again a live view of the incoming request's headers.

### Automatic Route Handler response compression

**2026-11-next-release-notes:** Next.js 16.4.6 automatically compresses eligible uncompressed Route Handler responses. [16.4.6 release notes](https://github.com/vercel/next.js/releases/tag/v16.4.6)

### Automatic tainting of process.env

**release-catalogs:** With `experimental.taint` enabled, Next.js taints the `process.env` object so a Server Component cannot pass the whole object to a Client Component. Pass only values intended for the browser. [Taint documentation change](https://github.com/vercel/next.js/pull/98145)

```ts
// next.config.ts
export default { experimental: { taint: true } }
```
