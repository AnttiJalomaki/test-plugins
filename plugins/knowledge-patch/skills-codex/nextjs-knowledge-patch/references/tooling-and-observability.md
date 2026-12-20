# Tooling and Observability

## Development server and logs

### Canary preview flags
Version boundary: unversioned, documented as of 2025-07-14

On the `canary` channel, use these experimental settings in `next.config.ts` to try browser log forwarding, client-side router improvements, route inspection, and Turbopack persistent caching.

```ts
export default {
  experimental: {
    browserDebugInfoInTerminal: true, // Forward browser logs to the terminal.
    clientSegmentCache: true, // Enable client-side router improvements.
    devtoolSegmentExplorer: true, // Inspect route composition and segment overrides in DevTools.
    turbopackPersistentCaching: true, // Persist the cache for Turbopack development and builds.
  },
}
```

Source: <https://nextjs.org/blog/next-15-4>

### Restart controls in development
Version boundary: Added in 15.4.0

You can restart the development server from the error overlay or the development indicator preferences.

Source: <https://nextjs.org/blog/next-15-4>

### CPU profiling in development
Version boundary: Changed in 15.4.0

The development server now honors `NEXT_CPU_PROF` for capturing CPU traces.

Source: <https://nextjs.org/blog/next-15-4>

### Removed development indicator options
Version boundary: Removed in 16.0.0

The `devIndicators` config no longer accepts `appIsrStatus`, `buildActivity`, or `buildActivityPosition`.

Source: <https://nextjs.org/blog/next-16>

### Browser errors forwarded to the terminal by default
Version boundary: Changed in 16.2

Set `logging.browserToTerminal` in `next.config.ts` to `'error'` (the development default), `'warn'` (warnings and errors), `true` (all console output), or `false` (disable forwarding).

Source: <https://nextjs.org/blog/next-16-2-ai>

### Development server lockfile metadata
Version boundary: Changed in 16.2

`.next/dev/lock` now records the running server’s PID, port, and URL. A second `next dev` in the same project reports the URL, PID, project directory, and log file path so you can find the existing server.

Source: <https://nextjs.org/blog/next-16-2-ai>

### Server Function logs during development
Version boundary: Added in 16.2.0

The development terminal logs each Server Function execution with the function name, arguments, execution time, and the file where the function is defined.

Source: <https://nextjs.org/blog/next-16-2>

### Hydration mismatch diff legend
Version boundary: Changed in 16.2.0

The development error overlay labels hydration mismatch diffs with `+ Client` for client content and `- Server` for server content.

Source: <https://nextjs.org/blog/next-16-2>

### Error causes in the development overlay
Version boundary: Added in 16.2.0

The development error overlay shows `Error.cause` chains as a flat list below the top-level error, up to five levels deep.

Source: <https://nextjs.org/blog/next-16-2>

## Debugging and testing

### Node.js inspector for application code
Version boundary: Added in 16.1.0

Pass `--inspect` to `next dev` to enable the Node.js inspector only in the process that runs your application code.

```sh
next dev --inspect
```

Source: <https://nextjs.org/blog/next-16-1>

### Relative server source map paths
Version boundary: Changed in 16.1.0

Turbopack emits relative file paths in source maps for server-side code, improving compatibility with Node.js tooling.

Source: <https://nextjs.org/blog/next-16-1>

### Turbopack issue filters
Version boundary: Added in 16.2

Configure `turbopack.ignoreIssue` to suppress matching warnings in streaming logs and hide expected errors from the development overlay. Filters can match paths, titles, or descriptions.

```ts
// next.config.ts
export default {
  turbopack: {
    ignoreIssue: [{ path: 'app/**', title: 'Module not found' }],
  },
}
```

Source: <https://nextjs.org/blog/next-16-2-turbopack>

### Node.js inspection with `next start`
Version boundary: Added in 16.2.0

Run `next start --inspect` to attach the Node.js debugger to the production server.

Source: <https://nextjs.org/blog/next-16-2>

### Passthrough fetch in testmode
Version boundary: Changed in 16.3.4

Passthrough `fetch` requests in testmode now proceed without infinite recursion.

Source: <https://github.com/vercel/next.js/releases/tag/v16.3.4>

## Build analysis and Web Vitals

### Experimental Turbopack bundle analyzer
Version boundary: Added in 16.1.0

Run the experimental analyzer to inspect Turbopack production bundles by route and switch between client and server views. It shows asset sizes and full import chains, including dynamic imports and imports that cross Server-to-Client Component boundaries.

```sh
next experimental-analyze
```

Source: <https://nextjs.org/blog/next-16-1>

### Stable bundle analyzer command
Version boundary: Changed in 16.4.0

Run `next analyze` to open the Turbopack bundle analyzer. It records snapshots across runs and can compare builds in a treemap or table.

Source: <https://github.com/vercel/next.js/releases/tag/v16.4.0>

### Build path exclusions
Version boundary: unversioned, documented as of 2026-10-23

`--debug-build-paths` accepts `!` exclusions and a `src/` prefix, as in `next build --debug-build-paths 'src/app/**,!src/app/admin/**'`.

Source: <https://github.com/vercel/next.js/releases/tag/v16.4.0>

### Web Vitals for soft navigations
Version boundary: Added in 16.4.0

Next.js uses `web-vitals` v6 and reports metrics for soft navigations.

Source: <https://github.com/vercel/next.js/releases/tag/v16.4.0>

## Agent tools and documentation

### Route discovery in DevTools MCP
Version boundary: Added in 16.1.0

Call the Next.js DevTools MCP tool `get_routes` to retrieve the full list of routes in the application.

Source: <https://nextjs.org/blog/next-16-1>

### Agent instructions and bundled documentation
Version boundary: Added in 16.2

`create-next-app` generates `AGENTS.md` by default, directing agents to the version-matched Markdown docs bundled at `node_modules/next/dist/docs/`. For existing projects on 16.2 or later, put that directive in root `AGENTS.md` between `<!-- BEGIN:nextjs-agent-rules -->` and `<!-- END:nextjs-agent-rules -->`, keep custom instructions outside those markers, and add `@AGENTS.md` to root `CLAUDE.md`. On earlier versions, run `npx @next/codemod@latest agents-md` to generate the files.

Source: <https://nextjs.org/blog/next-16-2-ai>

### Experimental `next-browser` CLI
Version boundary: unversioned, documented as of 2026-03-18

Install with `npx skills add vercel-labs/next-browser` and invoke `/next-browser` in an agent that supports skills. Commands share a persistent browser session. Use `next-browser tree` to inspect React components or run `next-browser ppr lock`, navigate with `next-browser goto /blog/hello`, and run `next-browser ppr unlock` to report what blocks the static shell.

Source: <https://nextjs.org/blog/next-16-2-ai>

### Managed agent rules in existing projects
Version boundary: Changed in 16.3.0

When `next dev` detects a coding agent and the Next.js markers are absent, it writes the bundled-docs pointer to `AGENTS.md` and preserves instructions outside the managed block. Set `agentRules: false` in `next.config.ts` to opt out.

Source: <https://nextjs.org/blog/next-16-3-ai-improvements>

### First-party workflow skills
Version boundary: Added in 16.3.0

Install a workflow with `npx skills add vercel/next.js --skill next-dev-loop`, or substitute `next-cache-components-adoption` for incremental or direct adoption, or `next-cache-components-optimizer` for page-render or navigation work. The development loop requires `agent-browser` 0.27 or later, and `npx skills update` removes the retired Next.js knowledge skills.

Source: <https://nextjs.org/blog/next-16-3-ai-improvements>

### React inspection through `agent-browser`
Version boundary: Changed in 16.3.0

The experimental `next-browser` CLI has merged into `agent-browser`. Install with `npm install -g agent-browser@^0.27` and launch with `--enable react-devtools` to use `react tree`, `react inspect <fiberId>`, and `react suspense --only-dynamic --json`.

Source: <https://nextjs.org/blog/next-16-3-ai-improvements>

### DevTools MCP compilation diagnostics
Version boundary: Changed in 16.3.0

On the running development server, `get_compilation_issues` reports project-wide issues and `compile_route` checks a single route. Configure `next-devtools-mcp` in the client's `.mcp.json` or use the underlying `/_next/mcp` endpoints directly. The former knowledge-base, upgrade, and Cache Components MCP tools have been removed.

Source: <https://nextjs.org/blog/next-16-3-ai-improvements>

### Markdown documentation endpoints
Version boundary: Added in 16.3.0

Append `.md` to a Next.js docs URL or send `Accept: text/markdown` to retrieve Markdown, including for `/docs/messages` error pages. The docs index is at `/docs/llms.txt` and the combined Markdown is at `/docs/llms-full.txt`.

Source: <https://nextjs.org/blog/next-16-3-ai-improvements>

### Public availability of `@next/mcp`
Version boundary: Changed in 16.5.3 and 16.6.0-canary.23

The `@next/mcp` package is public again on both the stable and canary lines.

Source: <https://github.com/vercel/next.js/releases>
