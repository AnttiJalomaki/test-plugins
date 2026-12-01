# Playwright MCP Server

## Server startup, profiles and connections

### Bundled MCP server and browser CLI (1.62.0)

Playwright now bundles the MCP server and `playwright-cli`. Run them with `npx playwright mcp` and `npx playwright cli`, respectively.

### MCP profiles and the browser bridge (mcp-and-test-agents)

The default persistent MCP profile is keyed by browser channel and the client's workspace root. To use the tabs and state of a running Chrome or Edge instance, install the Playwright MCP Bridge and pass `--extension`, which takes precedence over the `browser` configuration.

### MCP connection options (mcp-and-test-agents)

For a Chromium CDP connection, supply `--cdp-endpoint` and repeat `--cdp-header` to pass multiple headers, or configure `browser.cdpEndpoint` and `browser.cdpHeaders` in JSON. Set `browser.cdpTimeout` to `0` to disable the default 30-second connection timeout, or use `browser.remoteEndpoint` to connect to a Playwright server.

### Shared and embedded MCP servers (mcp-and-test-agents)

Pass `--shared-browser-context` when connected HTTP clients should use the same context. To embed the server in a Node HTTP handler, import `createConnection` from `@playwright/mcp` and connect it to an SDK transport, for example `await connection.connect(new SSEServerTransport('/messages', response))` with an SSE message handler at `/messages`.

## Initialization and effective configuration

### MCP page initialization hooks (mcp-and-test-agents)

Pass `--init-page` for a TypeScript module whose default export receives `{ page }`, so it can configure the Playwright page or context. Use `--init-script` for JavaScript that runs inside each page before the site's scripts, and repeat the flag to load multiple scripts.

```ts
// init-page.ts, loaded with --init-page=./init-page.ts
export default async ({ page }) => {
  await page.context().grantPermissions(['geolocation']);
  await page.context().setGeolocation({ latitude: 60.17, longitude: 24.94 });
};
```

### Resolved MCP configuration (mcp-and-test-agents)

Enable `--caps=config` to call `browser_get_config` and see the effective settings after the server merges CLI flags, environment variables, and its JSON configuration file.

## Origins, hosts, files and secrets

### MCP origin filters and HTTP hosts (mcp-and-test-agents)

Pass semicolon-separated lists to `--allowed-origins` and `--blocked-origins`, or set `network.allowedOrigins` and `network.blockedOrigins` in JSON. A block entry takes precedence, a wildcard port such as `http://localhost:*` matches any port on that origin's scheme and host, and origin filters apply to direct requests only.

For HTTP transport, `--allowed-hosts` takes a comma-separated list and defaults to the bind host. This check provides DNS rebinding protection.

### MCP file access and response redaction (mcp-and-test-agents)

File tools default to the workspace roots, or the working directory when roots are absent, and the server blocks `file://` navigation by default. `--secrets=./mcp.env` loads dotenv values and redacts literal matches in tool output, while client permissions enforce access boundaries.

## Snapshots, diagnostics and code execution

### MCP snapshots and diagnostic output (mcp-and-test-agents)

Use `browser_snapshot` with `{"selector":"main","depth":2}` for a shallow snapshot scoped to one element. Set `--snapshot-mode=none` to suppress automatic snapshots in responses, or combine `--output-mode=file` with `--output-dir=./mcp-output` to write snapshots, console messages, and network logs to files.

### MCP code from a file (mcp-and-test-agents)

`browser_run_code` accepts an inline `code` function as a string, invoked with the active Playwright `page`. To load the function from disk, pass `{"filename":"./browser-check.js"}`, which takes precedence over inline `code`.

## Network, storage and optional capabilities

### MCP network simulation (mcp-and-test-agents)

Enable `--caps=network` for `browser_route`, `browser_unroute`, and `browser_network_state_set` (`state: "offline"` or `"online"`). Request inspection is available as a core tool through `browser_network_requests`, which accepts a URL regex in `filter` and can optionally include headers and bodies from requests.

For example, call `browser_route` with these arguments to mock the status API.

```json
{"pattern":"**/api/status","contentType":"application/json","body":"{\"ready\":true}"}
```

### MCP state tools (mcp-and-test-agents)

Enable `--caps=storage` to manage cookies, local storage, and session storage through MCP. Call `browser_storage_state` with `{"filename":"session.json"}` to save cookies and local storage, then pass the same argument to `browser_set_storage_state` to clear and replace those stores in the running context.

### MCP debugging and assertion tools (mcp-and-test-agents)

Enable `--caps=devtools` for trace and video recording, chapter cards, and `browser_resume`, which accepts `{"step":true}` to pause before the next action or a `location` such as `example.spec.ts:42`. Enable `--caps=testing` for assertions and `browser_generate_locator`, `--caps=vision` for coordinate-based input, or `--caps=pdf` for PDF output, and use comma-separated names to enable multiple groups.

## Page-defined WebMCP tools

### Test page-defined WebMCP tools (2026-10-playwright-test-release-notes)

Launch Chromium with `--enable-features=WebMCP` to list and call tools registered by the app through `page.webmcp` or `frame.webmcp`. Playwright MCP exposes these tools as `webmcp_<tool>` by default and accepts `--no-webmcp` to disable them.

```js
import { chromium } from '@playwright/test';

const browser = await chromium.launch({ args: ['--enable-features=WebMCP'] });
const page = await browser.newPage();
await page.goto('http://localhost:3000'); // App registers an add tool.
console.log(await page.webmcp.tools());
console.log((await page.webmcp.callTool('add', { a: 2, b: 40 })).content);
await browser.close();
```

```sh
playwright-cli webmcp-list
playwright-cli webmcp-call add --params '{"a":2,"b":40}'
```
