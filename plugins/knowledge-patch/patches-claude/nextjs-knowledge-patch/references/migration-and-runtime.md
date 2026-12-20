# Migration and Runtime

## Security upgrades

### July security upgrade targets
Version boundary: Changed in 15.5.21

Upgrade 15.5 Maintenance LTS to `15.5.21` and 16.2 Active LTS to `16.2.11`. The fixes are also available in `16.3.0-canary.92` and `16.3.0-preview.7` and will be included in stable `16.3.0`.

```bash
npm install next@15.5.21
```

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

## Upgrade codemods

### Non-interactive upgrade codemod
Version boundary: Changed in 16.4.0-canary.12

The upgrade codemod skips prompts when it runs in non-interactive mode.

Source: <https://github.com/vercel/next.js/releases>

### Codemod support for `.mjs` files
Version boundary: Added in 16.4.0-canary.12

Next.js codemods can transform `.mjs` files.

Source: <https://github.com/vercel/next.js/releases>

## Server requests and responses

### HTTP 404 for unknown Server Action IDs
Version boundary: Changed in 15.4.0

A request with an unknown Server Action ID now receives HTTP 404.

Source: <https://nextjs.org/blog/next-15-4>

### Edge Server Action request size
Version boundary: Changed in 15.5.21

The update addresses unbounded Server Action request bodies in App Router applications using the Edge runtime.

Source: <https://nextjs.org/blog/july-2026-security-release>

### Live request headers
Version boundary: Changed in 16.3.1

`headers()` again returns a live view of the incoming request's headers.

Source: <https://github.com/vercel/next.js/releases/tag/v16.3.1>

### Automatic Route Handler response compression
Version boundary: Changed in 16.4.6

Next.js automatically compresses uncompressed Route Handler responses.

Source: <https://github.com/vercel/next.js/releases/tag/v16.4.6>

## Content Security Policy and tainting

### Subresource Integrity in Turbopack
Version boundary: Added in 16.2

Set `experimental.sri.algorithm` to generate JavaScript integrity hashes at build time with Turbopack, allowing browsers to verify scripts for a hash-based Content Security Policy.

```js
// next.config.js
module.exports = { experimental: { sri: { algorithm: 'sha256' } } }
```

Source: <https://nextjs.org/blog/next-16-2-turbopack>

### CSP nonces for loading and template scripts
Version boundary: Changed in 16.3.5

When a CSP nonce is present, Next.js applies it to script tags for App Router `loading` and `template` files.

Source: <https://github.com/vercel/next.js/releases/tag/v16.3.5>

### CSP nonce on resumed Turbopack pages
Version boundary: Changed in 16.4.4

When Partial Prerendering resumes a page in a Turbopack build, the shared-runtime bootstrap receives the CSP nonce if one is present.

Source: <https://github.com/vercel/next.js/releases/tag/v16.4.4>

### Automatic tainting of environment variables
Version boundary: unversioned, documented as of 2026-10-23

Enabling `experimental.taint` also taints `process.env`.

Source: <https://github.com/vercel/next.js/releases/tag/v16.4.0>
