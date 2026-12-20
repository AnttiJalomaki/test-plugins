# Browser Automation

## Browser compatibility and installation

### List installed browsers
Version boundary: Added in 1.53.0

The Python CLI lists all installed browsers with their versions and installation locations.

```sh
python -m playwright install --list
```

Source: <https://github.com/microsoft/playwright-python/releases/tag/v1.53.0>

### Chromium Manifest V2 extension support
Version boundary: Removed in 1.55.0

Playwright dropped support for Chromium extensions that use Manifest V2.

Source: <https://github.com/microsoft/playwright-python/releases/tag/v1.55.0>

### Debian 13 support
Version boundary: Added in 1.55.0

Playwright supports Debian 13 (Trixie).

Source: <https://github.com/microsoft/playwright-python/releases/tag/v1.55.0>

### Chrome for Testing browser builds
Version boundary: Changed in 1.57.0

Playwright switches its bundled Chromium builds to Chrome for Testing for both headed and headless runs. On Arm64 Linux, Playwright uses Chromium.

Source: <https://github.com/microsoft/playwright-python/releases/tag/v1.57.0>

### WebKit support on macOS 13
Version boundary: Removed in 1.58.0

Playwright removed WebKit support on macOS 13. The release notes recommend upgrading macOS or staying on an older Playwright version.

Source: <https://github.com/microsoft/playwright-python/releases/tag/v1.58.0>

### WebKit support on macOS 14
Version boundary: Removed in 1.59

WebKit dropped support for macOS 14. The release notes recommend upgrading macOS or keeping an older Playwright version.

Source: <https://playwright.dev/python/docs/release-notes>

### Ubuntu 26.04 support
Version boundary: Added in 1.61.0

Playwright supports Ubuntu 26.04.

Source: <https://github.com/microsoft/playwright/releases/tag/v1.61.0>

### Debian 11 support
Version boundary: Removed in 1.62.0

Playwright no longer supports Debian 11.

Source: <https://github.com/microsoft/playwright-python/releases/tag/v1.62.0>

### Keep other Playwright browser installations
Version boundary: Added in 1.63.0

Run `npx playwright install --no-remove` to keep browsers used by other Playwright installations.

Source: <https://github.com/microsoft/playwright/releases/tag/v1.63.0>

### Ubuntu 20.04 support
Version boundary: Removed in 1.63.0

Playwright no longer supports Ubuntu 20.04.

Source: <https://github.com/microsoft/playwright/releases/tag/v1.63.0>

### Chrome for Testing on Linux Arm64
Version boundary: Changed in 1.63.0

On Linux Arm64, Playwright now downloads the Chrome for Testing build of Chromium, matching the build used on all other platforms.

Source: <https://github.com/microsoft/playwright/releases/tag/v1.63.0>

### Install Google Chrome on Linux arm64
Version boundary: Added in 1.66.0

`npx playwright install chrome` can now install the Google Chrome channel on Linux arm64.

Source: <https://playwright.dev/docs/release-notes>

### Install Playwright for Python from source
Version boundary: Added in 1.65.1

The Python package publishes a source distribution, so `pip install --no-binary :all: playwright` and Poetry's `installer.no-binary` are supported. The source distribution needs a pre-installed Node.js executable supplied through `PLAYWRIGHT_NODEJS_PATH`.

Source: <https://github.com/microsoft/playwright-python/releases>

### Python package drops the pyee dependency
Version boundary: Removed in 1.65.1

Playwright for Python no longer depends on `pyee`, so it can be installed alongside packages that require other versions of `pyee`.

Source: <https://github.com/microsoft/playwright-python/releases>

### Python driver's Linux runtime dependency
Version boundary: Changed in 1.65

Playwright for Python bundles Node.js 26, which requires `libatomic.so.1` on Linux. Minimal images such as `python:*-slim` may need `libatomic1` before running Playwright, including before `playwright install --with-deps`.

Source: <https://playwright.dev/python/docs/release-notes>

## Browser launch, connections, and emulation

### Local CDP connections
Version boundary: Added in 1.58.0

Pass `is_local=True` to `browser_type.connect_over_cdp()` when Playwright runs on the same host as the CDP server. This enables file system optimizations.

```python
browser = playwright.chromium.connect_over_cdp("http://localhost:9222", is_local=True)
```

Source: <https://github.com/microsoft/playwright-python/releases/tag/v1.58.0>

### DevTools launch option
Version boundary: Removed in 1.58.0

Playwright removed the `devtools` option from `browser_type.launch()`. Pass `--auto-open-devtools-for-tabs` in `args` to open Chromium DevTools automatically.

```python
browser = playwright.chromium.launch(
    headless=False, args=["--auto-open-devtools-for-tabs"]
)
```

Source: <https://github.com/microsoft/playwright-python/releases/tag/v1.58.0>

### Share a running browser and inspect it in the dashboard
Version boundary: Added in 1.59

`browser.bind()` exposes a launched browser to multiple clients at once. The endpoint uses a named pipe by default. Pass `host` and `port` to use WebSocket, and call `browser.unbind()` to stop accepting new connections.

```python
server_info = await browser.bind("my-session", workspace_dir="/my/project")
attached = await chromium.connect(server_info["endpoint"])
```

A CLI client can attach with `playwright-cli attach my-session`. Run `playwright-cli show` to inspect bound sessions. The CLI binds its own browsers automatically, and `PLAYWRIGHT_DASHBOARD=1` makes Playwright Test browsers appear in the dashboard.

Source: <https://playwright.dev/python/docs/release-notes>

### Browser artifact directory
Version boundary: Added in 1.59

Use `playwright.chromium.launch(artifacts_dir="artifacts")` in Python to configure the browser's artifact directory at launch.

Source: <https://playwright.dev/python/docs/release-notes>

### Preserve default-context settings on CDP attach
Version boundary: Added in 1.60.0

Pass `no_defaults=True` to `browser_type.connect_over_cdp()` to attach without applying Playwright's download behavior, focus emulation, or media emulation overrides to the default context.

Source: <https://github.com/microsoft/playwright-python/releases/tag/v1.60.0>

### Artifact directory on CDP attach
Version boundary: Added in 1.61.0

Pass `artifacts_dir="artifacts"` to `browser_type.connect_over_cdp()` to choose where artifacts such as traces and downloads are stored when attaching to an existing browser.

Source: <https://github.com/microsoft/playwright-python/releases>

### Headless clipboard isolation
Version boundary: Changed in 1.62.0

In headless mode, `navigator.clipboard` reads and writes use a clipboard isolated from the host operating system.

Source: <https://github.com/microsoft/playwright-python/releases/tag/v1.62.0>

### Device descriptors apply screen dimensions
Version boundary: Changed in 1.64.0

Playwright now applies the `screen` size from device descriptors, so `window.screen` and media queries see the emulated dimensions. To opt out, override it after spreading the device descriptor with `use: { ...devices['Desktop Chrome'], screen: undefined }`.

Source: <https://github.com/microsoft/playwright/releases/tag/v1.64.0>

### CDP command timeouts and cancellation
Version boundary: Added in 1.65.0

`CDPSession.send()` accepts `timeout` and `signal` options to limit or cancel an individual command.

Source: <https://github.com/microsoft/playwright/releases/tag/v1.65.0>

### Connect to a browser profile over CDP
Version boundary: Added in 1.66.0

Use `chromium.connectOverCDP('extension://chrome', { timeout: 120_000 })` with the Playwright Extension to choose which tabs to share on the extension's connect page. Append a profile as in `extension://chrome/Profile 1`, or use `remote-debugging://msedge` for a browser with remote debugging enabled. Both URL forms accept a URL-encoded `userDataDir` query parameter.

Source: <https://playwright.dev/docs/release-notes>

### Browser server connection options
Version boundary: Added in 1.66.0

Pass `launchOptions` to `browserType.connect()` when the server launches a browser for each connection. The server ignores options outside its allowlist. On the server side, `browserType.launchServer()` now accepts `allowedHosts` for the HTTP `Host` header values it should accept, including through a reverse proxy.

Source: <https://playwright.dev/docs/release-notes>

### Removed legacy browser and locator options
Version boundary: Removed in 1.60

Use tracing in place of the `logger` option on `browserType.connect()` and `connectOverCDP()`, `recordVideo` in place of the context options `videosPath` and `videoSize`, and the `locator.ariaSnapshot()` pipeline in place of `locator.ariaRef()`.

Source: <https://playwright.dev/docs/release-notes>

## Locators, actions, and evaluation

### Pointer movement steps for locator actions
Version boundary: Added in 1.57.0

Pass `steps` to `locator.click()` or `locator.drag_to()` to set the number of `mousemove` events emitted as the pointer moves to the target.

```python
page.get_by_role("button", name="Preview").click(steps=5)
page.get_by_text("Card", exact=True).drag_to(page.get_by_text("Done", exact=True), steps=10)
```

Source: <https://github.com/microsoft/playwright-python/releases/tag/v1.57.0>

### React and Vue selectors
Version boundary: Removed in 1.58.0

Playwright removed the `_react` and `_vue` selectors. [See the locators guide for alternatives.](https://playwright.dev/python/docs/locators)

Source: <https://github.com/microsoft/playwright-python/releases/tag/v1.58.0>

### `:light` selector suffix
Version boundary: Removed in 1.58.0

Playwright removed the `:light` selector-engine suffix. Use standard CSS selectors instead.

Source: <https://github.com/microsoft/playwright-python/releases/tag/v1.58.0>

### Pick and normalize locators
Version boundary: Added in 1.59

`page.pick_locator()` highlights elements as you hover and returns the chosen `Locator` after a click. Use `page.cancel_pick_locator()` to cancel. `locator.normalize()` can rewrite an existing locator to use preferred forms such as test IDs and ARIA roles.

Source: <https://playwright.dev/python/docs/release-notes>

### Timedelta timeouts
Version boundary: Added in 1.60.0

Every Python `timeout` parameter accepts a `datetime.timedelta`, including navigation, locator actions, and assertions. For example, with `from datetime import timedelta`, use `locator.click(timeout=timedelta(seconds=5))`.

Source: <https://github.com/microsoft/playwright-python/releases/tag/v1.60.0>

### Simulate an external drop
Version boundary: Added in 1.60.0

`locator.drop()` simulates an external file or data drop across browsers. It dispatches `dragenter`, `dragover`, and `drop` with a synthetic `DataTransfer`.

```python
dropzone = page.locator("#dropzone")
dropzone.drop(files={"name": "note.txt", "mime_type": "text/plain", "buffer": b"hello"})
dropzone.drop(data={"text/plain": "hello", "text/uri-list": "https://example.com"})
```

Source: <https://github.com/microsoft/playwright-python/releases/tag/v1.60.0>

### Match accessible descriptions
Version boundary: Added in 1.60.0

Use `get_by_role("button", description="Saves changes to this draft")` to match an accessible description. The `description` option works on pages, locators, frames, and frame locators.

Source: <https://github.com/microsoft/playwright-python/releases/tag/v1.60.0>

### Control automatic scrolling on actions
Version boundary: Added in 1.62.0

Actions with a `scroll` option accept `"auto"` or `"none"`. Set `scroll="none"` to skip automatic scrolling into view.

```python
page.get_by_role("button", name="Save").click(scroll="none")
```

Source: <https://github.com/microsoft/playwright-python/releases/tag/v1.62.0>

### Wait for a condition on a locator
Version boundary: Added in 1.62.0

`locator.wait_for_function()` passes the matching element to a function and waits for a truthy result.

```python
page.get_by_role("status").wait_for_function("element => element.textContent.includes('Ready')")
```

Source: <https://github.com/microsoft/playwright-python/releases/tag/v1.62.0>

### Cancel operations with AbortSignal
Version boundary: Added in 1.62.0

Most operations and web-first assertions accept an `AbortSignal` via the `signal` option, including actions, navigations, and waits. The default timeout still applies when a signal is supplied unless you pass `timeout: 0`.

```js
const controller = new AbortController();
setTimeout(() => controller.abort(), 1000);
await page.getByRole('button', { name: 'Submit' }).click({ signal: controller.signal });
```

Source: <https://github.com/microsoft/playwright/releases/tag/v1.62.0>

### Function arguments for evaluation and init scripts
Version boundary: Added in 1.62.0

`page.evaluate()` and related methods accept functions as arguments to the evaluated code, as in `await page.evaluate(double => double(21), n => n * 2)`. `page.addInitScript()` and `browserContext.addInitScript()` also accept functions as arguments to the init script.

Source: <https://github.com/microsoft/playwright/releases/tag/v1.62.0>

### Branded primitive evaluation arguments
Version boundary: Changed in 1.62.1

A branded primitive such as `string & { brand: 'UserId' }` type-checks again as a `page.evaluate()` argument after the 1.62.0 regression.

Source: <https://github.com/microsoft/playwright/releases/tag/v1.62.1>

### Search across frames with a selectorless frame locator
Version boundary: Added in 1.63.0

Call `page.frameLocator()` or `frame.frameLocator()` with no selector to search the frame subtree. The rest of the locator resolves inside a single frame and throws if it matches elements in several frames.

```js
await page.frameLocator().getByRole('button', { name: 'Save' }).click();
```

Source: <https://github.com/microsoft/playwright/releases/tag/v1.63.0>

### Scope an existing locator with `within()`
Version boundary: Added in 1.64.0

Call `child.within(parent)` to scope an existing locator to another locator. Locators created with `nth()` or `first()` resolve separately within each matching parent.

```js
const thirdCell = page.getByRole('cell').nth(2);
const thirdColumn = thirdCell.within(page.getByRole('row'));
await expect(thirdColumn).toHaveText(['Apple', 'Banana', 'Cherry']);
```

Source: <https://github.com/microsoft/playwright/releases/tag/v1.64.0>

### Serialize open shadow roots
Version boundary: Added in 1.64.0

Call `page.content({ includeShadow: true })` or `frame.content({ includeShadow: true })` to serialize open shadow roots as declarative shadow DOM.

Source: <https://github.com/microsoft/playwright/releases/tag/v1.64.0>

### Visibility inside hidden iframes
Version boundary: Changed in 1.64.0

Actions, `locator.isVisible()`, and `expect(locator).toBeVisible()` now treat elements inside a hidden iframe as hidden, including when the iframe has `visibility: hidden`.

Source: <https://github.com/microsoft/playwright/releases/tag/v1.64.0>

### Actionability of inert elements
Version boundary: Changed in 1.65.0

Locator actions such as `click()`, `check()`, `tap()`, `fill()`, `clear()`, and `selectOption()` wait while the target has an `inert` attribute or is inside an element with that attribute. The action times out if the target stays inert.

Source: <https://github.com/microsoft/playwright/releases/tag/v1.65.0>

### Default to visible locator matches
Version boundary: Added in 1.66.0

Set `test.use({ locateOnlyVisible: true })` or pass `locateOnlyVisible: true` to `browser.newContext()` or `browserType.launchPersistentContext()`. The option defaults to `false`. When enabled, `first()`, `last()` and `nth()` index only visible matches, and explicit visibility filters take precedence.

Source: <https://playwright.dev/docs/release-notes>

### Labels on form-associated custom elements
Version boundary: Changed in 1.66.0

`getByLabel()` on pages, frames, and locators now matches labels associated with form-associated custom elements.

Source: <https://playwright.dev/docs/release-notes>

### Await asynchronous locator predicates
Version boundary: Changed in 1.66.0

`locator.waitForFunction()` now awaits promises returned by the browser-side predicate. An async predicate that resolves to `false` keeps waiting, and a rejection fails the call. Python's `locator.wait_for_function()` follows the same rule for its JavaScript predicate.

Source: <https://playwright.dev/docs/release-notes>

### Python regex syntax must be JavaScript-compatible
Version boundary: Changed in 1.66

Playwright rejects Python-only forms such as `\A`, `\Z`, `\z`, `(?P<name>...)`, inline `(?i)`, and `{,3}`. Pass flags to `re.compile()`, as in `page.get_by_text(re.compile(r"^submit$", re.IGNORECASE))`.

Source: <https://playwright.dev/python/docs/release-notes>

### Normalized locators render as Python code
Version boundary: Changed in 1.65.1

`str(page.get_by_ref("e2").normalize())` renders locator code such as `get_by_role("button", name="Submit")` for an element reference from an AI-mode ARIA snapshot.

Source: <https://github.com/microsoft/playwright-python/releases>

## Inspect and match ARIA snapshots

### Input placeholders in ARIA snapshots
Version boundary: Changed in 1.56.0

ARIA snapshots now include `<input>` placeholders when rendering and comparing snapshots.

Source: <https://github.com/microsoft/playwright-python/releases/tag/v1.56.0>

### Page accessibility API
Version boundary: Removed in 1.57.0

Playwright removed `page.accessibility`. Use a library such as Axe to test page accessibility.

Source: <https://github.com/microsoft/playwright-python/releases/tag/v1.57.0>

### ARIA snapshot options
Version boundary: Added in 1.59

Pass `depth` or `mode` to `locator.aria_snapshot()` to control the snapshot. For the entire page, `page.aria_snapshot()` is equivalent to `page.locator("body").aria_snapshot()`.

Source: <https://playwright.dev/python/docs/release-notes>

### Bounding boxes in ARIA snapshots
Version boundary: Added in 1.60.0

Pass `boxes=True` to `locator.aria_snapshot()` or `page.aria_snapshot()` to append each element's bounding box as `[box=x,y,width,height]`.

Source: <https://github.com/microsoft/playwright-python/releases/tag/v1.60.0>

### ARIA snapshots as JSON values
Version boundary: Added in 1.63.0

`locator.ariaSnapshotJSON()` and `page.ariaSnapshotJSON()` return a JSON value and accept `mode`, `depth`, and `boxes`.

Source: <https://github.com/microsoft/playwright/releases/tag/v1.63.0>

### Resolve ARIA snapshot references
Version boundary: Added in 1.64.0

Use `page.getByRef('e2')` to locate an element by a reference from `page.ariaSnapshot({ mode: 'ai' })`.

Source: <https://github.com/microsoft/playwright/releases/tag/v1.64.0>

### Unrendered text in accessible names and ARIA snapshots
Version boundary: Changed in 1.65.0

Accessible names and ARIA snapshots omit unrendered text, such as text unassigned to a slot or text directly inside a closed `<details>`. This can change name matching in `getByRole()` and results from `ariaSnapshot()` and `toMatchAriaSnapshot()`.

Source: <https://github.com/microsoft/playwright/releases/tag/v1.65.0>

### Page-wide ARIA snapshot assertions
Version boundary: unversioned, documented as of 2026-12-20

Use `expect(page).toMatchAriaSnapshot()` to compare the page’s accessible structure with a snapshot template.

```ts
await expect(page).toMatchAriaSnapshot(`- heading "Checkout"`);
```

Source: <https://playwright.dev/docs/aria-snapshots>

### Default child matching for ARIA snapshot assertions
Version boundary: unversioned, documented as of 2026-12-20

Set `expect.toMatchAriaSnapshot.children` in the test config to change the default for all ARIA snapshot assertions. `contain` is the default and matches an ordered subset, `equal` matches the exact ordered child list, and `deep-equal` applies exact child matching through nested levels. A template can override the configured default with `/children`.

```ts
import { defineConfig } from '@playwright/test';

export default defineConfig({
  expect: { toMatchAriaSnapshot: { children: 'equal' } },
});
```

Source: <https://playwright.dev/docs/aria-snapshots>

### Generate a snapshot from an empty template
Version boundary: unversioned, documented as of 2026-12-20

Pass an empty string to generate a snapshot. Playwright waits for the full configured `expect` timeout before capturing it, including when updating a mismatched snapshot. If generation hits the test timeout, you may need to increase `--timeout`.

```ts
await expect(locator).toMatchAriaSnapshot('');
```

Source: <https://playwright.dev/docs/aria-snapshots>

### Apply inline snapshot updates
Version boundary: unversioned, documented as of 2026-12-20

With `--update-snapshots`, the default `--update-source-method=patch` writes a unified diff that you can apply with `git apply`. The `3way` mode inserts merge conflict markers in the source, and `overwrite` replaces the snapshot values directly.

```sh
npx playwright test --update-snapshots --update-source-method=3way
```

Source: <https://playwright.dev/docs/aria-snapshots>

### File-backed ARIA snapshots
Version boundary: unversioned, documented as of 2026-12-20

Use a `.aria.yml` name to save a separate baseline. By default, `example.spec.ts` stores its baselines in `example.spec.ts-snapshots`, with one snapshot shared across browsers. Set `expect.toMatchAriaSnapshot.pathTemplate` to customize the path, for example to `__snapshots__/{testFilePath}/{arg}{ext}`.

```ts
await expect(page.getByRole('main')).toMatchAriaSnapshot({ name: 'main.aria.yml' });
```

Source: <https://playwright.dev/docs/aria-snapshots>

### Match link destinations with a regular expression
Version boundary: unversioned, documented as of 2026-12-20

A link’s `/url` property accepts a regular expression as well as a literal destination.

```yaml
- link:
  - /url: /https://www.youtube.com/channel/.*/
```

Source: <https://playwright.dev/docs/aria-snapshots>

### Match invalid input states
Version boundary: unversioned, documented as of 2026-12-20

`aria-invalid="true"` renders as `[invalid]`. The `grammar` and `spelling` values render as `[invalid=grammar]` and `[invalid=spelling]`, and `false` is omitted.

```yaml
- textbox "Bio" [invalid=spelling]
```

Source: <https://playwright.dev/docs/aria-snapshots>

### Required controls in ARIA snapshots
Version boundary: Changed in 1.66.0

On roles that support `aria-required`, native `required` or `aria-required="true"` renders as `[required]`. Native `required` takes precedence over `aria-required="false"`. Snapshots omit false values, but a template can assert one with `[required=false]`.

Source: <https://playwright.dev/docs/aria-snapshots>

### Relative links in AI-mode ARIA snapshots
Version boundary: Changed in 1.66.0

AI-mode snapshots shorten link URLs relative to the document's base URI where possible and include `/baseURI` on iframe nodes. Resolve each printed link against its own document's `document.baseURI`.

Source: <https://playwright.dev/docs/release-notes>

### Match ARIA templates within a subtree
Version boundary: unversioned, documented as of 2026-12-21

One top-level template node can match at any depth inside the selected page or locator. Multiple top-level nodes must match in order under the same parent.

Source: <https://playwright.dev/docs/aria-snapshots>

### Override inherited strict matching in ARIA snapshots
Version boundary: unversioned, documented as of 2026-12-21

Add `/children: contain` to a nested node to allow extra children there under inherited `deep-equal` matching. Without expected child entries, `equal` and `deep-equal` require an empty child list.

Source: <https://playwright.dev/docs/aria-snapshots>

## Cookies, storage, and authentication

### Save and restore partitioned cookies
Version boundary: Added in 1.54.0

`BrowserContext.cookies()` returns `partition_key` for partitioned cookies, and `BrowserContext.add_cookies()` accepts it when restoring them. Cookie partitioning support and defaults vary by browser.

```python
partitioned_cookies = [cookie for cookie in source_context.cookies() if cookie.get("partition_key")]
target_context.add_cookies(partitioned_cookies)
```

Source: <https://github.com/microsoft/playwright-python/releases/tag/v1.54.0>

### Replace storage state in a running context
Version boundary: Added in 1.59

`browser_context.set_storage_state()` clears existing cookies, local storage, and IndexedDB for all origins before applying the new state. The browser context can stay open.

Source: <https://playwright.dev/python/docs/release-notes>

### Virtual WebAuthn passkeys
Version boundary: Added in 1.61.0

The virtual authenticator at `context.credentials` can answer a page’s `navigator.credentials.create()` and `navigator.credentials.get()` calls in all browsers without a hardware key. Install it to use a passkey provisioned for a test user, or let the app register one in a setup test and retrieve it with `credentials.get()` for reuse.

```python
context = browser.new_context()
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

Source: <https://github.com/microsoft/playwright-python/releases>

### Direct Web Storage access
Version boundary: Added in 1.61.0

Use `page.local_storage` and `page.session_storage` to work with Web Storage for the page’s current origin.

```python
page.local_storage.set_item("theme", "dark")
theme = page.local_storage.get_item("theme")
items = page.session_storage.items()
```

Source: <https://github.com/microsoft/playwright-python/releases>

### Persist virtual passkeys in storage state
Version boundary: Added in 1.62.0

Use `await context.storageState({ path: 'state.json', credentials: true })` to save virtual WebAuthn passkeys in the storage state so they can be seeded into later contexts.

Source: <https://github.com/microsoft/playwright/releases/tag/v1.62.0>

### HTTP credentials by origin
Version boundary: Added in 1.63.0

The `httpCredentials` option in `browser.newContext()` also accepts an array, such as `[{ origin: 'https://app.example', username: 'test', password: 'secret' }]`. Playwright uses the first entry that matches the request origin. An entry without an `origin` matches any request.

Source: <https://github.com/microsoft/playwright/releases/tag/v1.63.0>

### Origin private file system in storage state
Version boundary: Added in 1.63.0

Call `await context.storageState({ path: 'state.json', opfs: true })` to include the origin private file system in saved state that can be restored into a later context.

Source: <https://github.com/microsoft/playwright/releases/tag/v1.63.0>

### Virtual credential signature counters
Version boundary: Added in 1.64.0

Pass `signCount` to `credentials.create()` to set the initial signature counter. Both `credentials.create()` and `credentials.get()` return the current `signCount`, which is saved and restored with the credential in storage state.

Source: <https://github.com/microsoft/playwright/releases/tag/v1.64.0>

### Manage cookies in an API request context
Version boundary: Added in 1.64.0

`APIRequestContext` can add cookies, read cookies for a URL, and clear matching cookies with the same methods as `BrowserContext`.

```js
await request.addCookies([{ name: 'session-id', value: '42', url: 'https://example.com' }]);
const cookies = await request.cookies('https://example.com');
await request.clearCookies({ name: 'session-id' });
```

Source: <https://github.com/microsoft/playwright/releases/tag/v1.64.0>

### Cookie matching and nameless cookies
Version boundary: Changed in 1.65.0

When called with a URL, `browserContext.cookies()` and `apiRequestContext.cookies()` follow RFC 6265 matching, so host-only cookies are excluded for subdomains, `Path=/api` does not match `/apiv2`, and `Path=/foo/` does not match `/foo`. `APIRequestContext` sends a nameless cookie as `Cookie: x` and stores `Set-Cookie: token` as a nameless cookie.

Source: <https://github.com/microsoft/playwright/releases/tag/v1.65.0>

### Proxy and website credentials
Version boundary: Changed in 1.65.0

Credentials set in `proxy` answer proxy authentication challenges only. Use `httpCredentials` for website authentication.

Source: <https://github.com/microsoft/playwright/releases/tag/v1.65.0>

### Default cookie path when adding by URL
Version boundary: Changed in 1.66.0

Cookies added with `url: 'https://example.com/api/login'` now get path `/api` under RFC 6265. Set `domain` and `path` explicitly when you need a specific scope.

Source: <https://playwright.dev/docs/release-notes>

## API requests and responses

### Multipart requests with FormData
Version boundary: Added in 1.60.0

Build multipart request bodies with Python's `FormData` class and pass the instance as `form=` to `APIRequestContext.post()`.

Source: <https://github.com/microsoft/playwright-python/releases/tag/v1.60.0>

### API response connection metadata
Version boundary: Added in 1.61.0

`APIResponse.security_details()` and `APIResponse.server_addr()` expose the same connection details on API request responses as the corresponding methods on browser `Response` objects.

Source: <https://github.com/microsoft/playwright-python/releases>

### API response resource timing
Version boundary: Added in 1.62.0

`APIResponse.timing()` returns resource timing information for the API response.

Source: <https://github.com/microsoft/playwright-python/releases/tag/v1.62.0>

### Typed API response JSON
Version boundary: Added in 1.63.0

`APIRequestContext` request methods accept a type argument for the response’s `json()` result.

```ts
const response = await request.get<User>('/api/users/42');
const user = await response.json();
```

Source: <https://github.com/microsoft/playwright/releases/tag/v1.63.0>

### Preserve existing API request query parameters
Version boundary: Changed in 1.65.0

`APIRequestContext` appends string and `URLSearchParams` values passed as `params` to the URL’s existing query.

Source: <https://github.com/microsoft/playwright/releases/tag/v1.65.0>

### Send exact string bytes in JSON requests
Version boundary: Changed in 1.65.0

`APIRequestContext` recognizes `application/json` case-insensitively and with parameters such as `charset=UTF-8`. Under those content types, a string `data` value that fails to parse as JSON is now JSON-encoded. Pass `data: Buffer.from(body, 'utf8')` to send the exact bytes.

Source: <https://playwright.dev/docs/release-notes>

## Routing and page diagnostics

### Recent console messages and page errors
Version boundary: Added in 1.56.0

In Python, use `page.console_messages()` and `page.page_errors()` to retrieve the page's most recent console messages and errors, respectively.

```python
messages = page.console_messages()
errors = page.page_errors()
```

Source: <https://github.com/microsoft/playwright-python/releases/tag/v1.56.0>

### Recent network requests
Version boundary: Added in 1.56.0

In Python, use `page.requests()` to retrieve the page's most recent network requests.

```python
requests = page.requests()
```

Source: <https://github.com/microsoft/playwright-python/releases/tag/v1.56.0>

### Background pages
Version boundary: Deprecated in 1.56.0

The browser context's `"backgroundpage"` event is deprecated and will no longer be emitted. In Python, `context.background_pages` returns an empty list.

Source: <https://github.com/microsoft/playwright-python/releases/tag/v1.56.0>

### Worker console events
Version boundary: Added in 1.57.0

Use `worker.on("console")` or `worker.expect_event("console")` to receive console messages from a worker, including a service worker. Set `PLAYWRIGHT_DISABLE_SERVICE_WORKER_CONSOLE` to opt out of service worker console events.

```python
worker.on("console", lambda message: print(message.text))
```

Source: <https://github.com/microsoft/playwright-python/releases/tag/v1.57.0>

### Service worker network reporting and routing
Version boundary: Added in 1.57.0

In Chromium only, Playwright reports network requests issued by service workers and can route them through `BrowserContext`. Set `PLAYWRIGHT_DISABLE_SERVICE_WORKER_NETWORK` to opt out.

Source: <https://github.com/microsoft/playwright-python/releases/tag/v1.57.0>

### Scope routes and init scripts with `await using`
Version boundary: Added in 1.59.0

In JavaScript and TypeScript, `page.route()` and `page.addInitScript()` return async disposables. Using them with `await using` removes the route and script when their scope ends. The page returned by `context.newPage()` also supports async disposal.

```ts
{
  await using route = await page.route('**/*', route => route.continue());
  await using script = await page.addInitScript('console.log("ready")');
  await page.goto('https://example.com');
}
```

Source: <https://github.com/microsoft/playwright/releases>

### Filter and clear retained page diagnostics
Version boundary: Added in 1.59

In Python, `page.console_messages()` and `page.page_errors()` now accept a `filter` option. Use `page.clear_console_messages()` or `page.clear_page_errors()` to reset the corresponding retained entries.

Source: <https://playwright.dev/python/docs/release-notes>

### Non-waiting response lookup
Version boundary: Added in 1.59

Python's `request.existing_response` returns the response without waiting for one to arrive.

Source: <https://playwright.dev/python/docs/release-notes>

### Async network predicates
Version boundary: Added in 1.60.0

`page.expect_request()` and `page.expect_response()` accept async predicates, so a response matcher can await the body.

```python
async def matches(response):
    return response.url.endswith("/status") and (await response.json())["ready"]

async with page.expect_response(matches) as response_info:
    await page.get_by_role("button", name="Refresh").click()
response = await response_info.value
```

Source: <https://github.com/microsoft/playwright-python/releases/tag/v1.60.0>

### Event payload type inference
Version boundary: Added in 1.60.0

Typed overloads for `page.expect_event()` and `page.wait_for_event()` infer the payload type from the event name.

Source: <https://github.com/microsoft/playwright-python/releases/tag/v1.60.0>

### Start and stop HAR recording
Version boundary: Added in 1.60.0

Use `context.tracing.start_har()` and `stop_har()` to delimit HAR recording. The start method takes the same `content`, `mode`, and `url_filter` options as `record_har`.

```python
context.tracing.start_har("session.har")
page.goto("https://example.com")
context.tracing.stop_har()
```

Source: <https://github.com/microsoft/playwright-python/releases/tag/v1.60.0>

### Browser and context lifecycle events
Version boundary: Added in 1.60.0

`browser.on("context", handler)` fires when a context is created. A browser context forwards the `download`, `frameattached`, `framedetached`, `framenavigated`, `pageclose`, and `pageload` events from its pages.

Source: <https://github.com/microsoft/playwright-python/releases/tag/v1.60.0>

### Read requested WebSocket subprotocols
Version boundary: Added in 1.60.0

`WebSocketRoute.protocols` exposes the WebSocket subprotocols requested by the page.

Source: <https://github.com/microsoft/playwright-python/releases/tag/v1.60.0>

### Console message location fields
Version boundary: Changed in 1.60.0

`ConsoleMessage.location` exposes `line` and `column`. The `line_number` and `column_number` fields are deprecated.

Source: <https://github.com/microsoft/playwright-python/releases/tag/v1.60.0>

### Exposed binding handle option
Version boundary: Removed in 1.60.0

`browser_context.expose_binding()` and `page.expose_binding()` no longer accept the deprecated `handle` option.

Source: <https://github.com/microsoft/playwright-python/releases/tag/v1.60.0>

### WebSocket requests in recordings
Version boundary: Changed in 1.61.0

HAR and trace recordings now include WebSocket requests.

Source: <https://github.com/microsoft/playwright/releases/tag/v1.61.0>

### Dialog closure events
Version boundary: Added in 1.63.0

Listen for `'dialogclosed'` on a page or browser context to detect when a JavaScript dialog is accepted, dismissed, or closed by the user.

Source: <https://github.com/microsoft/playwright/releases/tag/v1.63.0>

## Screenshots and screencasts

### Record video and stream screencast frames
Version boundary: Added in 1.59

`page.screencast.start()` can take both a WebM output `path` and an `onFrame` callback that receives JPEG data. `stop()` saves the recording. Frame `size` sets aspect-ratio-preserving bounds and defaults to the viewport scaled down to fit within 800×800. An active screencast started by tracing or video recording can override those bounds. Image `quality` accepts 0–100.

```js
await page.screencast.start({
  path: 'video.webm',
  onFrame: async ({ data }) => console.log(data.length),
});
await page.goto('https://example.com');
await page.screencast.stop();
```

Source: playwright-screencast-api.md

### Screencast annotations and overlays
Version boundary: Added in 1.59

`showActions({ position, duration, fontSize })` highlights interactions and returns a disposable that stops the annotations. `showChapter(title, { description, duration })` defaults to 2,000 ms, while `showOverlay(html, { duration })` stays until dismissed if no duration is supplied. `showOverlay()` returns a disposable that removes its overlay, and `hideOverlays()` and `showOverlays()` toggle visibility without removing overlays.

Source: playwright-screencast-api.md

### Python screencast frame callbacks
Version boundary: Added in 1.59.0

Pass the callback as `on_frame` and read the JPEG data from `frame["data"]`.

```python
page.screencast.start(on_frame=lambda frame: print(len(frame["data"])))
page.goto("https://example.com")
page.screencast.stop()
```

Source: <https://github.com/microsoft/playwright-python/releases/tag/v1.59.0>

### Center screencast action annotations
Version boundary: Added in 1.59.0

Use the `top` or `bottom` position to center action annotations along that edge.

```python
page.screencast.show_actions(position="top")
```

Source: <https://github.com/microsoft/playwright-python/releases/tag/v1.59.0>

### Async screencast context managers
Version boundary: Added in 1.60.0

The objects returned by `screencast.show_actions()` and `screencast.show_overlays()` support `async with` in the async API.

Source: <https://github.com/microsoft/playwright-python/releases/tag/v1.60.0>

### Screencast cursor decoration
Version boundary: Added in 1.61.0

The `cursor` option on `screencast.show_actions()` controls the cursor decoration drawn for pointer actions.

Source: <https://github.com/microsoft/playwright-python/releases>

### Screencast frame timestamps
Version boundary: Added in 1.61.0

The `on_frame` callback passed to `screencast.start()` now receives `frame["timestamp"]`, the time the browser presented the frame.

Source: <https://github.com/microsoft/playwright-python/releases>

### WebP screenshots
Version boundary: Added in 1.62.0

`page.screenshot()` and `locator.screenshot()` support WebP. Use a `.webp` path or set `type="webp"` explicitly. The default `quality=100` is lossless, and lower values use lossy compression.

```python
page.screenshot(path="homepage.webp", quality=50)
```

Source: <https://github.com/microsoft/playwright-python/releases/tag/v1.62.0>

### Record Chromium screencasts as MP4
Version boundary: Added in 1.66.0

`page.screencast.start({ path: 'video.mp4' })` selects Chromium-only AV1 recording, and `await page.screencast.stop()` finishes it. The `quality` option has no effect on MP4 recordings. Use a `.webm` path for VP9 recording in any browser.

Source: <https://playwright.dev/docs/release-notes>

## Clock

### Clock installation order
Version boundary: unversioned, documented as of 2026-12-20

If you use `page.clock.install()`, it must precede all other clock-related calls. For example, scheduling an interval before installation and clearing it afterward results in undefined behavior. The installed clock also controls `Event.timeStamp`, `requestIdleCallback`, and `cancelIdleCallback`.

```ts
// Start the clock before navigation so time advances while the page loads.
await page.clock.install({ time: new Date('2024-02-02T08:00:00Z') });
await page.goto('http://localhost:3333');
await page.clock.pauseAt(new Date('2024-02-02T10:00:00Z'));
```

Source: <https://playwright.dev/docs/clock>

### Clock coverage for Temporal
Version boundary: unversioned, documented as of 2026-12-21

The Clock documentation lists `Temporal.Now` among the time APIs covered by `page.clock`.

Source: <https://playwright.dev/docs/clock>
