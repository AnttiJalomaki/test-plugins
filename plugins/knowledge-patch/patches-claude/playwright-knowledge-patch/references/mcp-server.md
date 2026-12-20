# Playwright MCP Server

- [Server startup and connections](#server-startup-and-connections)
- [Profiles and configuration](#profiles-and-configuration)
- [Access controls and trusted clients](#access-controls-and-trusted-clients)
- [Browser tools](#browser-tools)

## Server startup and connections

### Bundled MCP server and browser CLI
Version boundary: Added in 1.62.0

Run the MCP server with `npx playwright mcp` and the browser CLI with `npx playwright cli`. Both ship with Playwright.

Source: <https://github.com/microsoft/playwright/releases/tag/v1.62.0>

### Attach the Playwright MCP server to a bound browser
Version boundary: Added in 1.59.0

Pass the bound browser’s session name to the MCP server with `--endpoint` to connect to the running browser.

```sh
npx @playwright/mcp --endpoint=my-session
```

Source: <https://github.com/microsoft/playwright-python/releases/tag/v1.59.0>

### MCP over HTTP
Version boundary: unversioned, documented as of 2026-12-20

`npx @playwright/mcp@latest --port 8931` starts the standalone server, for example when the MCP client runs in an IDE worker process. Set the client's server entry to `{"url":"http://localhost:8931/mcp"}`.

Source: <https://playwright.dev/docs/getting-started-mcp>

### MCP HTTP context sharing and host checks
Version boundary: unversioned, documented as of 2026-12-20

Pass `--shared-browser-context` to reuse one browser context across connected HTTP clients. The server binds to localhost by default (`server.host`), and the HTTP host allowlist (`server.allowedHosts`) defaults to the bind host.

Source: <https://github.com/microsoft/playwright-mcp/blob/main/README.md>

### Embed MCP with SSE
Version boundary: unversioned, documented as of 2026-12-20

Import `createConnection` from `@playwright/mcp` to create a connection with the server configuration. In an HTTP handler, connect it to `SSEServerTransport` from `@modelcontextprotocol/sdk/server/sse.js`.

```js
const connection = await createConnection({ browser: { launchOptions: { headless: true } } });
await connection.connect(new SSEServerTransport('/messages', res));
```

Source: <https://github.com/microsoft/playwright-mcp/blob/main/README.md>

### MCP browser idle timeout
Version boundary: unversioned, documented as of 2026-12-21

A server-launched headless browser closes after an hour of inactivity by default. Headed and attached browsers have no default timeout. Set `--idle-timeout=300000` for five minutes or `--idle-timeout=0` to disable it. The timer measures from the last completed tool call and never fires during a call. After an idle close, the next call launches a new browser.

With `--isolated`, idle cleanup closes just that client's context, discards its in-memory state, and closes the browser once no clients have contexts. With `--shared-browser-context`, all clients must be idle before cleanup occurs. For `--cdp-endpoint` or `--extension`, an explicit timeout only disconnects and leaves the browser's pages open. Extension clients repeat the connect flow on their next call.

Source: <https://playwright.dev/docs/getting-started-mcp>

### MCP HTTP heartbeat
Version boundary: unversioned, documented as of 2026-12-21

MCP HTTP sessions have a five-second heartbeat timeout. If a client or proxy does not answer server pings, set `PLAYWRIGHT_MCP_PING_TIMEOUT_MS` to a longer duration in milliseconds, or set it to `0` to disable the heartbeat.

Source: <https://playwright.dev/docs/getting-started-mcp>

## Profiles and configuration

### MCP profile lifetime and initial state
Version boundary: unversioned, documented as of 2026-12-20

The default profile preserves login state across sessions, and `--user-data-dir` sets its location. `--isolated` keeps state in memory until the browser closes and can start with `--storage-state=state.json` or `browser.contextOptions.storageState`. To reuse existing tabs and login state with `--extension`, install the Playwright MCP Bridge in Chrome or Edge. Setting `extension: true` in the configuration file takes precedence over the entire `browser` configuration.

Source: <https://github.com/microsoft/playwright-mcp/blob/main/README.md>

### Run MCP clients in the same workspace
Version boundary: unversioned, documented as of 2026-12-21

The default persistent profile is stored under `ms-playwright/mcp-{channel}-{workspace-hash}` in the platform's cache, and only one browser at a time can use it. Give additional clients a distinct `--user-data-dir` or pass `--isolated` to run them concurrently.

Source: <https://playwright.dev/docs/getting-started-mcp>

### MCP extension tab and profile selection
Version boundary: unversioned, documented as of 2026-12-21

With the Playwright Extension, the first tool call prompts for approval and tab selection. MCP can control the approved tabs and tabs it opens. Use `--profile-dir-name="Profile 2"` for a non-default profile and `--session-name` and `--session-color` to label its tab group. A running browser with remote debugging enabled can also be attached using `--cdp-endpoint=remote-debugging://chrome`.

Source: <https://playwright.dev/docs/getting-started-mcp>

### MCP page initialization hooks
Version boundary: unversioned, documented as of 2026-12-20

Pass `--init-page=init-page.ts` to run a TypeScript setup function with the Playwright `page` object. Use `--init-script=init-script.js` for JavaScript that runs in every page before its own scripts. The JSON configuration equivalents are `browser.initPage` and `browser.initScript`, both arrays of paths.

```ts
// init-page.ts
export default async ({ page }) => {
  await page.setViewportSize({ width: 1280, height: 720 });
};
```

Source: <https://github.com/microsoft/playwright-mcp/blob/main/README.md>

### Inspect MCP's resolved configuration
Version boundary: unversioned, documented as of 2026-12-20

The file passed with `--config` is server JSON with Playwright options under `browser.launchOptions` and `browser.contextOptions`. Enable `--caps=config` to call `browser_get_config` and see the result of merging command-line options, environment variables, and the file.

Source: <https://github.com/microsoft/playwright-mcp/blob/main/README.md>

## Access controls and trusted clients

### MCP origin filtering
Version boundary: unversioned, documented as of 2026-12-20

Pass origins as semicolon-separated lists to `--allowed-origins` and `--blocked-origins`, or use the `network.allowedOrigins` and `network.blockedOrigins` arrays in JSON. A blocklist match takes precedence, and unmatched origins are allowed when only a blocklist is set. Use `http://localhost:*` to match any HTTP port on localhost. These filters leave redirects unaffected and provide convenience filtering only.

Source: <https://github.com/microsoft/playwright-mcp/blob/main/README.md>

### MCP workspace access and response redaction
Version boundary: unversioned, documented as of 2026-12-20

By default, file access is limited to workspace roots, falling back to the working directory when roots are absent, and `file://` navigation is blocked. `--allow-unrestricted-file-access` lifts both restrictions. The `--secrets` dotenv file or JSON `secrets` map replaces matching plain text in tool responses. Use client permissions to enforce file access and review information sent to and from the tools.

Source: <https://github.com/microsoft/playwright-mcp/blob/main/README.md>

### Trust boundary for MCP script execution
Version boundary: unversioned, documented as of 2026-12-21

`browser_run_code_unsafe` runs arbitrary JavaScript in the MCP server process. Enable it only for trusted MCP clients.

Source: <https://playwright.dev/docs/getting-started-mcp>

## Browser tools

### MCP snapshot and diagnostic output
Version boundary: unversioned, documented as of 2026-12-20

`--snapshot-mode=none` suppresses automatic response snapshots. Call `browser_snapshot` with `selector` to capture a subtree, `depth` to limit the tree, and `filename` to write Markdown. `--output-mode=file` sends snapshots, console messages, and network logs to files. `browser_console_messages` accepts `all: true` to include entries before the last navigation.

Source: <https://github.com/microsoft/playwright-mcp/blob/main/README.md>

### Search MCP accessibility snapshots
Version boundary: unversioned, documented as of 2026-12-21

MCP snapshots carry revision IDs such as `r1`, and responses list changes since the previous revision when an action changes the page only a little. Call `browser_find` with text or a regular expression to get the matching nodes and their refs.

Source: <https://playwright.dev/docs/getting-started-mcp>

### Run Playwright code from a file
Version boundary: unversioned, documented as of 2026-12-20

`browser_run_code` invokes a JavaScript function with the current `page` as its sole argument. Pass `{"filename":"inspect.js"}` to load the function from a file. If both `filename` and inline `code` are supplied, the tool uses the file.

Source: <https://github.com/microsoft/playwright-mcp/blob/main/README.md>

### MCP network inspection and routing
Version boundary: unversioned, documented as of 2026-12-20

The core `browser_network_requests` tool excludes successful static resources, request headers, and request bodies by default. Enable them with `static`, `requestHeaders`, or `requestBody`, and use `filter` to match request URLs with a regular expression. Enable `--caps=network` for `browser_route`, `browser_route_list`, `browser_unroute`, and `browser_network_state_set`. Omitting `pattern` from `browser_unroute` removes all routes, and `browser_network_state_set` accepts `offline` or `online`.

Example arguments for `browser_route`

```json
{"pattern":"**/api/users","status":200,"contentType":"application/json","body":"[]"}
```

Source: <https://github.com/microsoft/playwright-mcp/blob/main/README.md>

### MCP storage tools
Version boundary: unversioned, documented as of 2026-12-20

Enable `--caps=storage` for cookie, local storage, and session storage tools. `browser_storage_state` saves cookies and local storage to `storage-state-{timestamp}.json` by default. `browser_set_storage_state` with `{"filename":"state.json"}` clears existing cookies and local storage before restoring the file.

Source: <https://github.com/microsoft/playwright-mcp/blob/main/README.md>

### MCP debugger stepping and video chapters
Version boundary: unversioned, documented as of 2026-12-20

With `--caps=devtools`, call `browser_resume` with `{"step":true}` to pause again before the next action, or pass `location` such as `example.spec.ts:42` to pause at a specific line. While recording with `browser_start_video`, call `browser_video_chapter` with a title and optional description and `duration` in milliseconds to insert a chapter card.

Source: <https://github.com/microsoft/playwright-mcp/blob/main/README.md>

### Test page-defined WebMCP tools
Version boundary: Added in 1.64.0

Launch Chromium with `--enable-features=WebMCP` to list and call tools registered through the experimental browser API using `page.webmcp` or `frame.webmcp`. Playwright MCP exposes registered tools by default as `webmcp_<tool>` and accepts `--no-webmcp` to opt out.

```js
const browser = await chromium.launch({ args: ['--enable-features=WebMCP'] });
const page = await browser.newPage();
await page.goto('http://localhost:3000'); // The test app registers an add tool.
console.log(await page.webmcp.tools());
const result = await page.webmcp.callTool('add', { a: 2, b: 40 });
```

```bash
playwright-cli webmcp-list
playwright-cli webmcp-call add --params '{"a":2,"b":40}'
```

Source: <https://github.com/microsoft/playwright/releases/tag/v1.64.0>
