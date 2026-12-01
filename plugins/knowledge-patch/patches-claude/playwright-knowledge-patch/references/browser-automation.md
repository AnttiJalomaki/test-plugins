# Browser Automation

## Browser installation and platform support

### List installed browsers (1.53.0)

The Playwright CLI can list installed browsers with their versions and installation paths.

```bash
python -m playwright install --list
```

### Keep browser installs for other Playwright versions (2026-09-playwright-test-release-notes)

Run `npx playwright install --no-remove` to keep browser binaries from other Playwright installations.

### Chromium Manifest V2 support removed (1.55.0)

Playwright no longer supports Chromium extensions that use Manifest V2. Use Manifest V3 for extensions you load in Chromium.

### Chrome for Testing browser builds (1.57.0)

Playwright now uses Chrome for Testing builds for its bundled Chromium browser in both headed and headless modes. On Arm64 Linux, it still uses Chromium builds.

### Chrome for Testing on Linux Arm64 (2026-09-playwright-test-release-notes)

Playwright downloads Chrome for Testing for its bundled Chromium browser on Linux Arm64.

### Debian 13 support (1.55.0)

Playwright supports Debian 13 (Trixie).

### Ubuntu 26.04 support (1.61.0)

Playwright now supports Ubuntu 26.04.

### WebKit support on macOS 13 removed (1.58.0)

Upgrade macOS to run WebKit with this release, or keep using an older Playwright version on macOS 13.

### WebKit support on macOS 14 removed (1.59.1)

Upgrade macOS to run WebKit with this release, or keep using an older Playwright version on macOS 14.

### Debian 11 support removed (1.62.0-update-2)

Playwright 1.62 drops Debian 11 support. Upgrade Debian 11 hosts and CI images before moving to this release.

### Ubuntu 20.04 support removed (2026-09-playwright-test-release-notes)

Playwright 1.63 drops support for Ubuntu 20.04 hosts and CI images.

## Browser sessions, CDP and lifetimes

### DevTools launch option removed (1.58.0)

Pass `--auto-open-devtools-for-tabs` as a Chromium launch argument to open DevTools automatically.

```python
browser = playwright.chromium.launch(args=["--auto-open-devtools-for-tabs"])
```

### Local CDP connections (1.58.0)

Pass `is_local=True` to `connect_over_cdp()` when Playwright and the CDP server run on the same host. This enables optimizations that rely on a shared filesystem.

```python
browser = playwright.chromium.connect_over_cdp(
    "http://localhost:9222", is_local=True
)
```

### Preserve default-context settings on CDP attach (1.60.0)

Pass `no_defaults=True` to `chromium.connect_over_cdp()` to leave the attached browser's default context download behavior, focus emulation, and media emulation settings in place.

### Artifact directory on CDP attach (1.61.0)

Pass `artifacts_dir` to `connect_over_cdp()` to choose where Playwright stores traces and downloads when it attaches to an existing Chromium browser.

```python
browser = playwright.chromium.connect_over_cdp(
    "http://localhost:9222", artifacts_dir="./artifacts"
)
```

### Configure the browser artifacts directory (1.59.1)

Set `artifactsDir` on browser launch (`artifacts_dir` in Python), for example `await chromium.launch({ artifactsDir: './artifacts' })`.

### Attach clients to a running browser (1.59.1)

`browser.bind()` exposes a launched browser to multiple clients and returns an `endpoint` for `chromium.connect(endpoint)`. The default transport is a named pipe. Pass `host` and `port` for a WebSocket endpoint, or call `browser.unbind()` to stop accepting new connections.

```js
const { endpoint } = await browser.bind('my-session', { workspaceDir: '/my/project' })
const client = await chromium.connect(endpoint)
```

Attach the CLI with `playwright-cli attach my-session` and address it with `playwright-cli -s my-session snapshot`. Start an MCP server with `--endpoint=my-session` to use the same browser.

### CDP session events (1.59.1)

A CDP session now emits the generic `'event'` event for protocol events and `'close'` when the session closes.

### CDP command timeouts and cancellation (2026-11-playwright-test-release-notes)

Pass `timeout` in milliseconds and an optional `AbortSignal` through the third argument to `cdpSession.send()`.

```ts
const session = await context.newCDPSession(page);
const controller = new AbortController();
await session.send('Runtime.enable', {}, { timeout: 1_000, signal: controller.signal });
```

### Scope page, route, and init-script lifetimes (1.59.1)

JavaScript pages, route registrations, and init-script registrations support `await using`. The route and script are removed at the end of their block, and the page closes at the end of its enclosing scope.

```js
await using page = await context.newPage()
{
  await using route = await page.route('**/*', route => route.continue())
  await using script = await page.addInitScript('console.log("init")')
  await page.goto('https://example.com')
}
```

### Binding handle option removed (1.60.0)

Remove the `handle` keyword from calls to `browser_context.expose_binding()` and `page.expose_binding()` when upgrading.

### Browser and context lifecycle events (1.60.0)

Use `browser.on("context", handler)` to observe new browser contexts. A context now emits `"download"`, `"frameattached"`, `"framedetached"`, `"framenavigated"`, `"pageclose"`, and `"pageload"` events from its pages.

### Page event payload types (1.60.0)

`page.expect_event()` and `page.wait_for_event()` now have typed overloads that infer the payload type from the event name.

### Dialog closure events (2026-09-playwright-test-release-notes)

Listen for `'dialogclosed'` on a page or browser context to detect when a JavaScript dialog is accepted, dismissed, or closed by the user.

## Locators, actions and page scripts

### React and Vue selectors removed (1.58.0)

Replace `_react` and `_vue` selectors with supported locators.

### `:light` selector suffix removed (1.58.0)

Replace the `:light` selector engine suffix with standard CSS selectors.

### Page accessibility API removed (1.57.0)

`page.accessibility` was removed. Use an accessibility testing library such as Axe for page audits.

### Interactive locator selection and normalization (1.59.1)

`await page.pickLocator()` highlights elements on hover and resolves to the clicked element's locator. Call `page.cancelPickLocator()` to cancel, or use `await locator.normalize()` to rewrite an existing locator using preferred strategies such as roles or test IDs.

### Match accessible descriptions (1.60.0)

`get_by_role()` accepts `description` on pages, locators, frames, and frame locators. For example, `page.get_by_role("button", name="Delete", description="Permanently removes this item")` matches the accessible description as well as the name.

### Search across frames (2026-09-playwright-test-release-notes)

Call `page.frameLocator()` or `frame.frameLocator()` without a selector to search the frame subtree. The rest of the locator resolves within a single frame and throws if elements match in multiple frames.

```ts
await page.frameLocator().getByRole('button', { name: 'Pay' }).click()
```

### Scope an existing locator with `within()` (2026-10-playwright-test-release-notes)

Call `child.within(parent)` to resolve the child locator inside the parent. Relative operations such as `nth()` and `first()` are evaluated separately for each matched parent.

```ts
const thirdColumn = page.getByRole('cell').nth(2).within(page.getByRole('row'));
await expect(thirdColumn).toHaveText(['Apple', 'Banana', 'Cherry']);
```

### Resolve ARIA snapshot references (2026-10-playwright-test-release-notes)

Use `page.getByRef('e2')` to create a locator from a reference emitted by `await page.ariaSnapshot({ mode: 'ai' })`.

### Pointer movement steps for locator actions (1.57.0)

Pass `steps` to `locator.click()` or `locator.drag_to()` to set the number of `mousemove` events emitted as the pointer moves to the target.

```python
page.get_by_role("button", name="Save").click(steps=5)
page.locator("#item").drag_to(page.locator("#drop-zone"), steps=5)
```

### Automatic scrolling during actions (1.62.0-update-2)

Pass `scroll="none"` to skip automatic scrolling into view for an action. The default, `scroll="auto"`, scrolls the target into view when needed.

```python
page.get_by_role("button", name="Save").click(scroll="none")
```

### Wait for a locator predicate (1.62.0-update-2)

`locator.wait_for_function()` passes the matched element to a JavaScript predicate and waits for a truthy result.

```python
page.locator("#status").wait_for_function("element => element.dataset.state === 'ready'")
```

### Simulate an external drop (1.60.0)

`locator.drop()` simulates dropping files or transfers keyed by MIME type onto an element. Pass in-memory files as `files` payloads or strings as a `data` mapping.

```python
zone = page.locator("#dropzone")
zone.drop(files={"name": "note.txt", "mime_type": "text/plain", "buffer": b"hello"})
zone.drop(data={"text/plain": "hello"})
```

### Highlight overlay styling (1.60.0)

Use `locator.highlight(style="outline: 2px solid red")` to apply inline CSS to the overlay. Call `page.hide_highlight()` to clear all highlights on the page.

### Cancel Playwright operations with `AbortSignal` (1.62.0)

Pass `signal` to cancel most actions, navigations, waits, and web-first assertions. The normal timeout still applies alongside cancellation, and `timeout: 0` disables that timeout.

```js
const controller = new AbortController();
setTimeout(() => controller.abort(), 1000);
await page.getByRole('button', { name: 'Submit' }).click({ signal: controller.signal });
```

### Timedelta timeouts (1.60.0)

All Playwright `timeout` parameters accept `datetime.timedelta`, including navigation, actions, and assertions. For example, use `page.goto(url, timeout=datetime.timedelta(seconds=5))`.

### Hidden iframe descendants count as hidden (2026-10-playwright-test-release-notes)

Locator actions, `locator.isVisible()`, and `expect(locator).toBeVisible()` now treat elements inside a hidden iframe as hidden, including when the iframe has `visibility: hidden`.

### Inert elements block locator actions (2026-11-playwright-test-release-notes)

An `inert` attribute on the target or an ancestor now blocks actions such as `locator.click()`, `check()`, `tap()`, `fill()`, `clear()`, and `selectOption()` until the target stops being inert or the action times out.

### Function arguments for browser scripts (1.62.0)

`page.evaluate()` and related methods now accept a function as an argument to the evaluated callback. `page.addInitScript()` and `browserContext.addInitScript()` also accept function arguments.

```js
const title = await page.evaluate(getTitle => getTitle(), () => document.title);
await page.addInitScript(random => {
  Math.random = random;
}, () => 0.5);
```

### Serialize open shadow roots (2026-10-playwright-test-release-notes)

Call `await page.content({ includeShadow: true })` to include open shadow roots as declarative shadow DOM in the serialized HTML. `frame.content()` accepts the same option.

### Clock installation order (playwright-clock-docs-current)

Call `page.clock.install()` before any clock-related calls, including timers started during page load, so a call like `clearInterval()` uses the same clock that registered the interval. The installed clock also controls `requestIdleCallback()`, `cancelIdleCallback()`, and `Event.timeStamp`.

```ts
await page.clock.install();
await page.goto('http://localhost:3333');
```

### Headless clipboard isolation (1.62.0-update-2)

In headless mode, `navigator.clipboard` reads and writes now use a clipboard isolated from the host operating system.

## Cookies, storage, passkeys and authentication

### Save and restore partitioned cookies (1.54.0)

`BrowserContext.cookies()` returns `partition_key` for partitioned cookies, and `BrowserContext.add_cookies()` accepts it when restoring those cookies. Cookie partitioning support and defaults vary by browser.

```python
saved_cookies = source_context.cookies()
target_context.add_cookies(saved_cookies)
```

### Cookie domain and path matching (2026-11-playwright-test-release-notes)

When given a URL, `browserContext.cookies()` and `apiRequestContext.cookies()` now match host-only cookies on the exact host and use slash-delimited path matching (`Path=/api` matches `/api` and `/api/v2`, and `Path=/foo/` requires the trailing slash). `APIRequestContext` stores `Set-Cookie: token` as a nameless cookie and sends it as `Cookie: token`.

### Replace storage in an existing context (1.59.1)

`browserContext.setStorageState()` (`context.set_storage_state()` in Python) clears cookies, local storage, and IndexedDB across all origins before applying the supplied state.

### Direct Web Storage access (1.61.0)

`page.local_storage` and `page.session_storage` expose the current origin's storage directly.

```python
page.local_storage.set_item("token", "abc")
token = page.local_storage.get_item("token")
session_items = page.session_storage.items()
```

### Virtual WebAuthn passkeys (1.61.0)

`context.credentials` provides a virtual authenticator across Playwright's browsers. After `install()`, it handles the page's `navigator.credentials.create()` and `navigator.credentials.get()` calls. Use `credentials.get()` to retrieve a passkey registered during setup for reuse in later tests, or seed a backend-provisioned passkey before opening the login page.

```python
context.credentials.create(
    "example.com",
    id=credential_id,
    user_handle=user_handle,
    private_key=private_key,
    public_key=public_key,
)
context.credentials.install()
page = context.new_page()
page.goto("https://example.com/login")
```

### Save virtual passkeys in storage state (1.62.0)

Pass `credentials: true` when saving a context's storage state to include virtual WebAuthn passkeys. Supply the saved state when creating another context to seed those passkeys.

```js
const storageState = await context.storageState({ credentials: true });
const restoredContext = await browser.newContext({ storageState });
```

### Virtual credential signature counters (2026-10-playwright-test-release-notes)

Set the initial signature counter with the `signCount` option to `context.credentials.create()`. Both `create()` and `get()` return the current `signCount`, and saving and restoring virtual credentials through storage state preserves it.

### Origin private file system in storage state (2026-09-playwright-test-release-notes)

Pass `opfs: true` to `context.storageState()` to include the origin private file system. Supply the returned state as `storageState` when creating a context to restore those files.

### Proxy and website credentials (2026-11-playwright-test-release-notes)

Credentials in `proxy` now answer proxy authentication challenges only. Use `httpCredentials` for authentication on the destination website.

### HTTP credentials by origin (2026-09-playwright-test-release-notes)

`browser.newContext()` accepts an array in `httpCredentials`. The first entry that matches the request origin wins, and an entry without `origin` matches any request.

## Network requests and responses

### Service Worker network routing (1.57.0)

In Chromium, requests issued by Service Workers are now reported on the browser context and can be intercepted with `context.route()`. Set the `PLAYWRIGHT_DISABLE_SERVICE_WORKER_NETWORK` environment variable to opt out.

### Async network predicates (1.60.0)

In the async API, `page.expect_request()` and `page.expect_response()` await async predicates, so a response matcher can inspect the body.

```python
async def is_ready(response):
    if response.ok and response.url.endswith("/api/status"):
        return (await response.json()).get("ready") is True
    return False

async with page.expect_response(is_ready) as pending:
    await page.get_by_role("button", name="Refresh status").click()
response = await pending.value
```

### Look up a response without waiting (1.59.1)

Use `request.existingResponse()` to look up a response that has already arrived without waiting for one.

### Response HTTP version (1.59.0)

Use `response.http_version()` to check which HTTP version the browser used for a page response.

```python
response = page.goto("https://example.com")
if response is not None:
    print(response.http_version())
```

### Multipart requests with FormData (1.60.0)

Pass a `FormData` instance as `form` to send a `multipart/form-data` request, for example `api_request_context.post("/upload", form=form_data)`.

### API response connection metadata (1.61.0)

`APIResponse.security_details()` and `APIResponse.server_addr()` expose TLS details and the remote address for responses from an API request context.

```python
response = page.request.get("https://example.com")
print(response.security_details(), response.server_addr())
```

### API response timing (1.62.0-update-2)

Use `APIResponse.timing()` to retrieve resource timing for a response from an API request context.

```python
response = page.request.get("https://example.com")
print(response.timing())
```

### Requested WebSocket subprotocols (1.60.0)

Use `web_socket_route.protocols()` to read the subprotocols requested by the page during the WebSocket handshake.

### Typed JSON responses (2026-09-playwright-test-release-notes)

Pass a type argument to `APIRequestContext` request methods to type the result of `response.json()`, as in `const user = await (await request.get<User>('/api/users/42')).json()`.

### Manage cookies in an API request context (2026-10-playwright-test-release-notes)

`APIRequestContext` exposes cookie methods for seeding, inspecting, and clearing its cookie jar directly.

```ts
await request.addCookies([{ name: 'session-id', value: '42', url: 'https://example.com' }]);
console.log(await request.cookies('https://example.com'));
await request.clearCookies({ name: 'session-id' });
```

### Preserve URL queries when adding request parameters (2026-11-playwright-test-release-notes)

When `params` is a string or `URLSearchParams`, `APIRequestContext` now appends it to the existing query. For example, `request.get('/search?tag=a', { params: 'tag=b' })` sends both `tag` values.

## Page diagnostics

### Recent console messages and page errors (1.56.0)

Use `page.console_messages()` and `page.page_errors()` to retrieve recent console messages and page errors after they occur.

```python
messages = page.console_messages()
errors = page.page_errors()
```

### Recent network requests (1.56.0)

Use `page.requests()` to retrieve recent network requests made by the page.

```python
requests = page.requests()
```

### Filter and reset retained page diagnostics (1.59.1)

`page.consoleMessages()` and `page.pageErrors()` now accept a `filter` option. Use `page.clearConsoleMessages()` and `page.clearPageErrors()` to reset their respective buffers before the next test phase.

### Console message timestamps (1.59.0)

Use `message.timestamp()` to correlate a captured console message with other events in the test.

```python
for message in page.console_messages():
    print(message.timestamp(), message.text)
```

### Console and web error locations (1.60.0)

`ConsoleMessage` locations expose `line` and `column`, with `line_number` and `column_number` deprecated. `WebError` now exposes a location in the same format.

### Worker console events (1.57.0)

Use `worker.on("console")` to receive the worker's console messages or `worker.expect_event("console")` to wait for one. This includes Service Worker console messages, which you can disable with `PLAYWRIGHT_DISABLE_SERVICE_WORKER_CONSOLE`.

```python
worker.on("console", lambda message: print(message.text))
```

## ARIA snapshots and accessible names

### ARIA snapshot options (1.59.1)

`locator.ariaSnapshot()` accepts `depth` to limit the tree and `mode` to select the output mode. For example, `await page.getByRole('main').ariaSnapshot({ depth: 2 })` takes a shallow snapshot scoped to the main region.

### ARIA snapshot bounding boxes (1.60.0)

Pass `boxes=True` to `page.aria_snapshot()` or `locator.aria_snapshot()` to append each element's bounding box as `[box=x,y,width,height]`.

### ARIA snapshots as JSON (2026-09-playwright-test-release-notes)

`page.ariaSnapshotJSON()` and `locator.ariaSnapshotJSON()` return JSON values and accept `mode`, `depth`, and `boxes`.

### Input placeholders in ARIA snapshots (1.56.0)

ARIA snapshots now render and compare input placeholders. Update expected snapshots for inputs with placeholders when the rendered snapshot changes.

### Unrendered text in accessible names and ARIA snapshots (2026-11-playwright-test-release-notes)

Accessible names and ARIA snapshots now omit unrendered text, including text unassigned to a slot and text directly inside a closed `<details>`. This can change `getByRole()` name matches and `toMatchAriaSnapshot()` baselines.

### Control child matching in ARIA snapshots (playwright-aria-snapshots-docs-current)

The `/children` directive accepts `contain` (the default, an ordered subset), `equal` (the exact ordered list of immediate children), or `deep-equal` (the exact ordered child tree). Set `expect.toMatchAriaSnapshot.children` in the Playwright configuration to change the default for all assertions, and use `/children` in a template to override it.

```yaml
- list:
  - /children: equal
  - listitem: Feature A
  - listitem: Feature B
```

### Match link destinations (playwright-aria-snapshots-docs-current)

Nest `/url` under a `link` entry to assert its destination. It accepts a literal URL or a slash-delimited regular expression such as `/^#section-[0-9]+$/`.

```yaml
- link "More info":
  - /url: "#more-info"
```

### Assert invalid input states (playwright-aria-snapshots-docs-current)

`aria-invalid="true"` renders as `[invalid]`, while `grammar` and `spelling` render as `[invalid=grammar]` and `[invalid=spelling]`. A `false` value is omitted.

```yaml
- textbox "Bio" [invalid=spelling]
```

### Generate a baseline from an empty template (playwright-aria-snapshots-docs-current)

Pass `''` to generate an inline baseline. When capturing a new baseline, Playwright waits for the configured expect timeout, so increase the test's `--timeout` if the test expires before capture.

```ts
await expect(page.getByRole('main')).toMatchAriaSnapshot('');
```

### Apply inline snapshot updates (playwright-aria-snapshots-docs-current)

When `--update-snapshots` updates inline assertions, `--update-source-method=patch` (the default) produces a unified diff for `git apply`. `3way` puts merge conflict markers in the source, and `overwrite` writes the new templates directly.

```sh
npx playwright test --update-snapshots --update-source-method=3way
```

### Store ARIA snapshots in separate files (playwright-aria-snapshots-docs-current)

Pass a `.aria.yml` filename as `name`. Playwright defaults to `<test-file>-snapshots` and shares one baseline across browsers. To customize the location, set `expect.toMatchAriaSnapshot.pathTemplate` to a pattern such as `'__snapshots__/{testFilePath}/{arg}{ext}'`.

```ts
await expect(page.getByRole('main')).toMatchAriaSnapshot({ name: 'main.aria.yml' });
```

## Screenshots

### WebP screenshots (1.62.0-update-2)

`page.screenshot()` and `locator.screenshot()` infer WebP from a `.webp` path or accept `type="webp"` explicitly. The default quality of `100` produces lossless WebP. Lower values use lossy compression.

```python
page.screenshot(path="homepage.webp", quality=50)
```

## Screencasts and video styling

### On-demand screencasts and JPEG frames (1.59.1)

Start capture on an existing page with `page.screencast.start()`. Combine `path` to save a WebM on `stop()` with `onFrame` to receive JPEG buffers during capture. The `size` option sets aspect-ratio-preserving bounds, defaulting to the viewport scaled to fit within 800×800. An already active capture, such as tracing, can override those bounds.

```js
await page.screencast.start({
  path: 'demo.webm',
  onFrame: ({ data }) => console.log(data.length),
  size: { width: 800, height: 600 },
})
await page.getByRole('button', { name: 'Save' }).click()
await page.screencast.stop()
```

### Screencast annotations and overlays (1.59.1)

`showActions()` labels and highlights interactions and accepts `position`, `duration` in milliseconds, and `fontSize` in pixels. `showChapter()` displays a timed title card with an optional description (2 seconds by default), while `showOverlay()` takes HTML and stays visible until disposed unless given a duration.

```js
await using actions = await page.screencast.showActions({ position: 'top-right' })
await page.screencast.showChapter('Checkout', { description: 'Apply the discount' })
await using overlay = await page.screencast.showOverlay('<strong>Staging</strong>')
```

### CSS styling for video actions (2026-10-playwright-test-release-notes)

Pass CSS declaration strings in `style.point`, `style.highlight`, and `style.title` through `page.screencast.showActions()` or `use.video.show.actions`. Set `font-size` in `style.title` to replace the deprecated `fontSize` option, and expect the action cursor to stay visible at its last position across navigations.

```js
await page.screencast.showActions({ style: { title: 'font-size: 16px' } });
```

### Async screencast context managers (1.60.0)

Use `async with` on the objects returned by `page.screencast.show_actions()` and `page.screencast.show_overlays()` to scope the annotations to a block.

### Screencast cursor decoration (1.61.0)

The `cursor` option on `page.screencast.show_actions()` controls the cursor decoration drawn for pointer actions.

### Screencast frame timestamps (1.61.0)

The `on_frame` callback passed to `page.screencast.start()` now receives a `timestamp` indicating when the browser presented the frame.

### Video frame rate and codec (2026-10-playwright-test-release-notes)

Set `fps` in `use.video`, in the `recordVideo` options for `browser.newContext()`, or in `page.screencast.start()`, for example `await page.screencast.start({ path: 'demo.webm', fps: 60 })`. Firefox and WebKit capture up to 25 frames per second, and recordings now use VP9.

## Background pages

### Background-page event and lookup (1.56.0)

`BrowserContext` no longer emits the deprecated `"backgroundpage"` event, and `context.background_pages()` always returns an empty list.
