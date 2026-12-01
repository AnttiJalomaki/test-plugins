# Browser Mode

## Providers, instances, and server configuration

### Browser provider packages

(4.0.0)

In Vitest 4.0.0, use the provider packages as below. Vitest 5 removes the WebdriverIO provider; see the migration immediately below.

Use the provider factory from its own package, such as `webdriverio()` from `@vitest/browser-webdriverio` or `preview()` from `@vitest/browser-preview`. Provider packages supply `@vitest/browser` transitively, and the legacy `@vitest/browser/context` import remains available through 4.x as tests migrate to `vitest/browser`.

```ts
import { webdriverio } from '@vitest/browser-webdriverio'
import { defineConfig } from 'vitest/config'

export default defineConfig({
  test: {
    browser: {
      enabled: true,
      provider: webdriverio(),
      instances: [{ browser: 'chrome', capabilities: { browserVersion: '82' } }],
    },
  },
})
```

### Removed WebdriverIO provider

(2026-09-vitest-release-notes)

Vitest 5 removes `@vitest/browser-webdriverio`. For headless Browser Mode tests, migrate the browser project to the Playwright provider.

### Preview provider limits

(browser-mode)

The Preview provider simulates browser interactions. Use Playwright for CI and headless runs. The guide also recommends WebdriverIO, but Vitest 5 removes `@vitest/browser-webdriverio`; the release notes direct headless Browser Mode projects to Playwright.

### Per-instance Browser Mode settings

(3.0.0)

The following is the 3.0.0 configuration syntax; provider factory packages are described above.

Set `test.browser.instances` to run a project's browser tests in multiple setups. Set `provider` on `test.browser`, and put Playwright `launch` options, `setupFiles`, and `provide` directly on the instances that need them.

```ts
import { defineConfig } from 'vitest/config'

export default defineConfig({
  test: {
    browser: {
      provider: 'playwright',
      instances: [
        { browser: 'chromium', launch: { devtools: true } },
        {
          browser: 'firefox',
          setupFiles: ['./setup.firefox.ts'],
          provide: { profile: 'firefox' },
        },
      ],
    },
  },
})
```

### Browser CLI configuration

(browser-mode)

Since Vitest 3.2, `--browser` requires a `test.browser` block in the config. Use the configured browser name when selecting an instance, for example `npx vitest --browser=chromium` with a Playwright Chromium instance.

### Playwright provider contexts

(4.1.0)

The Playwright provider supports persistent browser contexts and accepts `launchOptions` alongside `connectOptions`.

### Browser compatibility

(browser-mode)

Browser Mode requires native ES modules, dynamic imports, `import.meta`, and `BroadcastChannel`. The guide lists Chrome 87+, Firefox 78+, Safari 15.4+, and Edge 88+.

### Browser server port

(browser-mode; 2026-11-vitest-release-notes)

As of Vitest 5.1.0, the Browser Mode server defaults to port `23315`. The `browser-mode` guide instead gives `63315`; use the explicit release-note default. Set `test.browser.api` to change the port, or press `b` in watch mode to print the server URL.

### UI for headless tests

(browser-mode)

With a headless-capable provider configured, install `@vitest/ui` and run `npx vitest --browser.headless --ui` to open the UI while the tests run headlessly.

### Browser UI layout

(4.1.0)

Set `test.browser.detailsPanelPosition` to `'bottom'` or `'right'` to choose where the Browser UI shows test details. The layout toggle also switches the panel position during a run.

### Browser instances count toward `maxWorkers`

(2026-10-vitest-release-notes)

Vitest runs browser instances as workers and applies `maxWorkers` to them. Upgrading can reduce how many browsers run at once, including with default settings.

### Global setup across browser instances

(2026-10-vitest-release-notes)

With multiple browser instances configured, Vitest runs global setup once for the browser project.

### Browser server plugin startup

(2026-10-vitest-release-notes)

Browser Mode runs Vite plugin `buildStart` hooks when it creates the browser server.

## Locators, assertions, and interactions

### Exact Browser Mode text matching

(2026-09-vitest-release-notes)

Browser Mode enables `test.browser.locators.exact` by default. Use an explicit `{ exact: false }` for a text locator that depends on a substring match, as in `page.getByText('Save', { exact: false })`. For assertions, use `toHaveTextContent('Saved')` for exact text and `toMatchTextContent('Saved')` for a substring.

### Browser locator objects

(2026-09-vitest-release-notes)

Browser Mode represents locators as structured objects. Update custom integrations that accept locators to handle the object representation instead of treating locators as selector strings.

### Custom Browser Mode locators

(3.2.0)

The selector-string extension example below is from 3.2.0. Vitest 5 represents locators as structured objects, as described above.

Register methods with `locators.extend` to call them on `page` or any locator. A returned Playwright selector string becomes a chainable locator scoped to its parent. Methods can also compose existing locator methods through `this`, which refers to the receiver.

```js
import { locators, page } from '@vitest/browser/context'

locators.extend({
  getByCommentsCount(count) {
    return `[data-comments-count="${count}"]`
  },
})

const comments = page.getByRole('article').getByCommentsCount(2)
```

### Strict WebdriverIO and Preview locators

(4.1.0)

This behavior is described for 4.1.0; Vitest 5 removes the WebdriverIO provider.

An action such as `locator.click()` now throws if multiple elements match in WebdriverIO or Preview. Pass `locator.click({ strict: false })` to act on the first match.

### Viewport visibility assertions

(4.0.0)

Use `toBeInViewport({ ratio })` to require a minimum visible fraction of an element. Omit `ratio` to check for intersection with the viewport.

```ts
await expect.element(page.getByText('Welcome')).toBeInViewport({ ratio: 0.5 })
```

### Iframe locators

(4.0.0)

With the Playwright provider, pass an iframe locator to `page.frameLocator()` and query inside the returned frame to get a locator for interactions.

```ts
const frame = page.frameLocator(page.getByTestId('checkout-frame'))
await frame.getByRole('button', { name: 'Pay' }).click()
```

### Locator match counts

(4.0.0)

Browser locators expose a `length` property, so you can assert how many elements match a locator.

```ts
await expect.element(page.getByText('Item')).toHaveLength(3)
```

### Locators for external renderers

(browser-mode)

Pass the renderer's DOM root to `page.elementLocator()` to scope Browser Mode locators to it. Use those locators for provider-backed interactions and retrying DOM assertions.

```ts
import { render } from '@marko/testing-library'
import { expect, test } from 'vitest'
import { page } from 'vitest/browser'
import Greeting from './greeting.marko'

test('renders a greeting', async () => {
  const { baseElement } = await render(Greeting, { name: 'Marko' })
  const screen = page.elementLocator(baseElement)
  await expect.element(screen.getByText('Hello, Marko!')).toBeInTheDocument()
})
```

### Browser text assertions without an argument

(2026-10-vitest-release-notes)

Browser Mode accepts an omitted expected-text argument in `await expect.element(locator).toHaveTextContent()`.

### Browser pointer API

(2026-11-vitest-release-notes)

Browser Mode adds an experimental `pointer` API for pointer interactions. [Pointer API](https://github.com/vitest-dev/vitest/issues/10780)

### Undefined browser command arguments

(2026-10-vitest-release-notes)

Custom browser commands receive explicitly passed `undefined` arguments as `undefined`.

### Blocking browser dialogs

(browser-mode)

Browser Mode supplies default mocks for synchronous dialogs such as `alert` and `confirm` so they cannot stall the runner. Provide a test-specific mock when the code depends on a particular return value.

### Synthetic `pagehide` in Browser Mode

(2026-10-vitest-release-notes)

Browser Mode ignores synthetic `pagehide` events for its own lifecycle handling, so tests can dispatch the event without triggering Browser Mode teardown.

### Fake timers in Browser Mode actions and assertions

(2026-11-vitest-release-notes)

Browser actions and `expect.element()` advance the fake clock when fake timers are enabled.

## Screenshots and snapshots

### Visual regression baselines

(4.0-guides)

In Browser Mode, `toMatchScreenshot` captures the whole page when asserted on `page` and a single element when asserted on a locator. A missing baseline is created on the first run, which fails for review. Review and commit the PNG, then use `vitest --update` to refresh it after intentional changes.

```ts
import { expect } from 'vitest'
import { page } from 'vitest/browser'

await expect(page.getByTestId('hero')).toMatchScreenshot('hero')
```

Vitest stores references beside the test in `__screenshots__/<test-file>/<name>-<browser>-<platform>.png`. If the name is omitted, Vitest derives it from the test name.

### Screenshot reference location

(2026-09-vitest-release-notes)

Set `test.browser.expect.toMatchScreenshot.screenshotDirectory` to choose where reference images are stored. Custom screenshot path resolvers also receive a project reference in `ToMatchScreenshotResolvePath`.

### Screenshot comparison options

(4.0-guides)

Set defaults under `test.browser.expect.toMatchScreenshot` and override them in the assertion's options. With `pixelmatch`, `threshold` controls the color difference allowed per pixel on a 0–1 scale. If both `allowedMismatchedPixels` and `allowedMismatchedPixelRatio` are set, the stricter limit applies.

```ts
await expect(page.getByTestId('hero')).toMatchScreenshot('hero', {
  comparatorName: 'pixelmatch',
  comparatorOptions: { threshold: 0.2, allowedMismatchedPixelRatio: 0.01 },
})
```

### Screenshot stability and failure artifacts

(4.0-guides)

The attachment path below is from 4.0-guides. In Vitest 5, root-only `test.attachmentsDir` defaults to `.vitest/attachments/`, including Browser Mode failure screenshots.

Vitest compares captures against the reference or the previous capture until they match or time runs out. If a capture stabilizes after retries, Vitest compares it with the reference again. On a mismatch, look for the actual image and any generated diff in `.vitest-attachments/<test-file>/`.

### Browser screenshot comparisons and artifacts

(4.1.0)

Browser screenshot assertions use BlazeDiff for image comparisons. Failure screenshots are available as test artifacts, and an assertion's screenshot artifacts take precedence over a separate failure capture.

### Screenshot capture controls

(4.0-guides)

With the Playwright provider, screenshot assertions default to `screenshotOptions.animations: 'disabled'` and accept locators in `screenshotOptions.mask` to cover dynamic content. Set a consistent viewport with `await page.viewport(1280, 720)` or with `viewport: { width: 1280, height: 720 }` on a browser instance.

```ts
await expect(page.getByTestId('profile')).toMatchScreenshot({
  screenshotOptions: { mask: [page.getByTestId('last-seen')] },
})
```

### Browser failure screenshots

(2026-11-vitest-release-notes)

Browser Mode keeps failure screenshots for each attempt. As of 5.1.2, it also saves them separately for each browser instance.

### Snapshots with a strict browser CSP

(2026-09-vitest-release-notes)

Browser Mode evaluates snapshot files on the server, so snapshot assertions work with a Content Security Policy that disallows `'unsafe-eval'`.

## Tracing and debugging

### Playwright trace capture

(4.0-guides)

With the Playwright provider, set `test.browser.trace` to `'on'` to capture every test, or choose `'on-first-retry'`, `'on-all-retries'`, or `'retain-on-failure'` for selective capture. Use `vitest --browser.trace=on` to enable it from the CLI.

```ts
import { playwright } from '@vitest/browser-playwright'
import { defineConfig } from 'vitest/config'

export default defineConfig({
  test: {
    browser: {
      enabled: true,
      provider: playwright(),
      instances: [{ browser: 'chromium' }],
      trace: { mode: 'on', tracesDir: './playwright-traces' },
    },
  },
})
```

The default output is `__traces__/` beside the test file. Set `tracesDir` relative to the project root to collect the archives in one directory grouped by test file. Names include the project, test, repeat index, and retry index, as in `chromium-my-test-0-0.trace.zip`. Reporters receive traces as test annotations.

### Trace markers and helper attribution

(4.0-guides)

Use `page.mark(name)` or `locator.mark(name)` for a named marker, and `page.mark(name, callback)` to group actions. Wrap a reusable helper with `vi.defineHelper()` to associate its trace entries with the line where the test calls it.

```ts
import { vi } from 'vitest'
import { page } from 'vitest/browser'

const clickSave = vi.defineHelper(async () => {
  const save = page.getByRole('button', { name: 'Save' })
  await save.mark('save button')
  await page.mark('save changes', async () => {
    await save.click()
  })
})

await clickSave()
```

### Trace source locations

(4.0-guides)

Vitest links `expect.element(...)` assertions, browser interactions, and screenshots to the lines that triggered them. To see the linked source, run `npx playwright show-trace <trace.zip>` on the machine that recorded the trace.

### Browser trace viewer

(2026-11-vitest-release-notes)

The Browser Mode trace viewer is stable and defaults to showing failed tests. It captures ARIA snapshots, and on failure Vitest can print the trace step timeline for each attempt in the terminal.

### Trace viewer controls

(2026-10-vitest-release-notes)

The trace viewer highlights multiple elements matched by a selector and provides fit and zoom controls.

### Browser test debugging

(4.0.0)

The provider coverage below is from 4.0.0; Vitest 5 removes the WebdriverIO provider.

The VS Code extension's **Debug Test** action supports Browser Mode. With the Playwright or WebdriverIO provider, run `vitest --inspect` to attach DevTools manually through `chrome://inspect` and automatically disable `trackUnhandledErrors`.

## Browser module mocks and rendering

### Browser module mocks

(2026-11-vitest-release-notes)

Browser Mode uses an import map for module mocks. As of 5.1.2, it can mock assets and imports whose `import()` specifier is computed at runtime.

### Browser setup-file mocks

(2026-10-vitest-release-notes)

Browser Mode waits for setup-file mocks to finish registering before it imports the test file. Those mocks are available to the test file's imports.

### Qwik SSR tests

(browser-mode)

Register `testSSR()` from `vitest-browser-qwik/ssr-plugin` before `qwikVite()` to enable SSR testing. The `vitest-browser-qwik` package exposes `renderSSR` for SSR renders.

```ts
import { qwikVite } from '@builder.io/qwik/optimizer'
import { playwright } from '@vitest/browser-playwright'
import { testSSR } from 'vitest-browser-qwik/ssr-plugin'
import { defineConfig } from 'vitest/config'

export default defineConfig({
  plugins: [testSSR(), qwikVite()],
  test: {
    browser: {
      enabled: true,
      provider: playwright(),
      instances: [{ browser: 'chromium' }],
    },
  },
})
```
