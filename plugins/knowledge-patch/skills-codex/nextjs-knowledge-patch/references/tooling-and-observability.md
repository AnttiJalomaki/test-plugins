# Tooling and Observability

## Development diagnostics

### Browser logs in the terminal

**16.2-guide:** Browser errors now appear in the terminal by default during `next dev`. In `next.config.ts`, set `logging.browserToTerminal` to `'warn'` for warnings and errors, `true` for all console output, or `false` to disable forwarding.

```ts
export default { logging: { browserToTerminal: 'warn' } }
```

### Server Function logs

**16.2.0:** The development terminal now logs each Server Function execution with the function name, arguments, execution time, and source file.

### Hydration diffs and error causes

**16.2.0:** Read `+ Client` as client-rendered content and `- Server` as server-rendered content in the development overlay’s hydration diff.

**16.2.0:** The development overlay lists up to five levels of `Error.cause` below the top-level error.

### Development restart controls

**15.4.0:** Restart the development server from the error overlay or the development indicator’s preferences.

### Finding the running development server

**16.2-guide:** Read `.next/dev/lock` for the running server’s PID, port, and URL. If a second `next dev` finds that server, its error includes the existing URL, PID, and development log path.

### Turbopack issue filters

**16.2-guide:** Use `turbopack.ignoreIssue` to suppress matching diagnostics from logs and the development error overlay. Filters can match the issue path, title, or description.

```ts
export default {
  turbopack: {
    ignoreIssue: [{ path: '**/generated/**', description: /expected warning/i }],
  },
}
```

## Profiling, debugging, and build analysis

### Turbopack bundle analyzer

**2026-10-next-release-notes:** Run `next analyze` to open the Turbopack bundle analyzer. Each run records a snapshot that you can compare with an earlier build. The analyzer can also export a versioned bundle graph as JSON Lines. [Analyzer export](https://github.com/vercel/next.js/pull/99735)

**16.1.0:** Launch the interactive production bundle analyzer to filter by route, switch between server and client bundles, and follow import chains across Server and Client Components and dynamic imports. The analyzer also shows sizes for CSS and other imported assets.

```sh
next experimental-analyze
```

### Prerender debugging

**15.4.0:** Use `--debug-prerender` to diagnose prerendering failures during a production build.

```sh
next build --debug-prerender
```

### CPU profiling in development

**15.4.0:** Set `NEXT_CPU_PROF` when starting the development server to capture CPU traces.

```sh
NEXT_CPU_PROF=1 next dev
```

### Node.js inspection

**16.1.0:** Pass `--inspect` to `next dev` to enable the Node.js inspector only in the process running your application code.

```sh
next dev --inspect
```

**16.2.0:** Run `next start --inspect` to attach the Node.js debugger to the production server.

### Cache diagnostics

**16.0-guide:** Set `NEXT_PRIVATE_DEBUG_CACHE=1` when starting the development or production server for verbose cache logs, including ISR logs.

### Web Vitals for soft navigations

**release-catalogs:** Next.js `16.4.0-canary.16` upgrades to `web-vitals` v6 and reports Web Vitals for soft navigations, such as client-side route changes. [Soft-navigation reporting](https://github.com/vercel/next.js/pull/97232)

## Browser and navigation verification

### Playwright instant navigation assertions

**16.3.0:** Wrap the link click and shell assertions in `instant()` from `@next/playwright` to check what appears without waiting for the network. Assert streamed content after the callback returns.

```ts
import { expect, test } from '@playwright/test'
import { instant } from '@next/playwright'

test('product shell appears immediately', async ({ page }) => {
  await page.goto('/products/shoes')
  await instant(page, async () => {
    await page.locator('a[href="/products/hats"]').click()
    await expect(page.getByText('Checking inventory...')).toBeVisible()
  })
  await expect(page.getByText('12 in stock')).toBeVisible()
})
```

### React inspection and browser diagnostics CLI

**16.3.0:** The experimental `next-browser` CLI has merged into `agent-browser`. Install it with `npm install -g agent-browser@^0.27` and launch with `--enable react-devtools`, then use `react tree` and `react inspect <fiberId>` to inspect components, `react renders start` and `react renders stop` to profile rerenders, or `react suspense --only-dynamic --json` to find what holds up rendering.

**16.2-guide:** The experimental `next-browser` CLI keeps a Chromium session between commands and exposes React props, hooks, and state through `next-browser tree`. Run `next-browser ppr lock` before navigating to inspect a route’s static shell, then `next-browser ppr unlock` to see which work blocked prerendering.

```sh
npx skills add vercel-labs/next-browser
```

## Agent instructions, workflows, and documentation

### Bundled documentation and managed rules

**16.2-guide:** `create-next-app` now generates an `AGENTS.md` that points to the Markdown docs bundled at `node_modules/next/dist/docs/`. In an existing 16.2 project, add the directive between `<!-- BEGIN:nextjs-agent-rules -->` and `<!-- END:nextjs-agent-rules -->`, keep custom rules outside those markers, and use `@AGENTS.md` in `CLAUDE.md` to load the same instructions.

```sh
# Generate the instruction files on earlier Next.js versions
npx @next/codemod@latest agents-md
```

**16.3.0:** When `next dev` detects a coding agent and the managed markers are absent, it adds the bundled-docs pointer to `AGENTS.md`. Set top-level `agentRules: false` to disable generation.

### Workflow skills

**16.3.0:** Run `npx skills update` to remove the retired knowledge skills. Install the runtime verification workflow with `npx skills add vercel/next.js --skill next-dev-loop`, or select `next-cache-components-adoption` to migrate routes or `next-cache-components-optimizer` to grow a static shell and check instant navigation.

### DevTools MCP route and compilation diagnostics

**16.1.0:** Call `get_routes` on the Next.js DevTools MCP server to list all routes in the application.

**16.3.0:** Call `get_compilation_issues` for project-wide diagnostics or `compile_route` for a single route through the running dev server’s `/_next/mcp` endpoint, or connect an agent client by adding `next-devtools-mcp` to `.mcp.json`. The MCP server retires its knowledge-base, upgrade, and Cache Components helpers.

### Markdown documentation endpoints

**16.3.0:** Append `.md` to a `nextjs.org/docs` URL, including `/docs/messages/` pages, or send `Accept: text/markdown` to receive plain Markdown. Use `/docs/llms.txt` as the page index and `/docs/llms-full.txt` for the combined documentation.
