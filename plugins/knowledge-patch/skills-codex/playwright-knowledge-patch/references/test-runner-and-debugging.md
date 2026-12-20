# Test Runner and Debugging

## Codegen and interactive debugging

### Reuse a browser profile from the CLI
Version boundary: Added in 1.54.0

Multiple CLI commands accept `--user-data-dir`. Pass the same directory across sessions to reuse browsing state such as authentication.

```sh
playwright codegen --user-data-dir=./user-data
```

Source: <https://github.com/microsoft/playwright-python/releases/tag/v1.54.0>

### Test recorder startup
Version boundary: Changed in 1.54.0

`playwright open` no longer starts the test recorder. Use `playwright codegen` to record a test.

Source: <https://github.com/microsoft/playwright-python/releases/tag/v1.54.0>

### Automatic visibility assertions in Codegen
Version boundary: Added in 1.55.0

Enable automatic visibility assertions in the Codegen settings UI to generate `to_be_visible()` assertions for common UI interactions.

Source: <https://github.com/microsoft/playwright-python/releases/tag/v1.55.0>

### Windows UI command regression
Version boundary: Changed in 1.59.1

On Windows, Playwright reverted hiding the console window when it spawns browser processes. This restores commands affected by the regression, including `codegen`, `--ui`, and `show`.

Source: <https://github.com/microsoft/playwright/releases>

### Debug a Playwright test from the CLI
Version boundary: Added in 1.59.0

Start the test with `npx playwright test --debug=cli`. Attach to the session printed by the runner, then send debugger commands to it.

```sh
playwright-cli attach tw-87b59e
playwright-cli --session tw-87b59e step-over
```

Source: <https://github.com/microsoft/playwright/releases>

### Programmatic debugger control
Version boundary: Added in 1.59.0

In Python, access `context.debugger` to control the Playwright debugger programmatically for that browser context.

Source: <https://github.com/microsoft/playwright-python/releases/tag/v1.59.0>

### Codegen with HTTP authentication
Version boundary: Added in 1.63.0

The `playwright codegen` command accepts `--http-credentials` to record tests against pages behind HTTP authentication.

Source: <https://github.com/microsoft/playwright/releases/tag/v1.63.0>

## Tracing and HAR recording

### Trace Viewer system theme
Version boundary: Added in 1.58.0

Select the `system` theme in Trace Viewer to follow your operating system’s light or dark mode preference.

Source: <https://github.com/microsoft/playwright-python/releases/tag/v1.58.0>

### Trace Viewer code editor search
Version boundary: Added in 1.58.0

Press Cmd+F or Ctrl+F in a Trace Viewer code editor to search its contents.

Source: <https://github.com/microsoft/playwright-python/releases/tag/v1.58.0>

### Inspect a trace from the CLI
Version boundary: Added in 1.59.0

Open a saved trace, filter its action list, then use an action number from the list to inspect details or request its `before` or `after` snapshot.

```sh
npx playwright trace open trace.zip
npx playwright trace actions --grep="expect"
npx playwright trace action 9
npx playwright trace snapshot 9 --name after
npx playwright trace close
```

Source: <https://github.com/microsoft/playwright/releases>

### Live tracing
Version boundary: Added in 1.59

Use `context.tracing.start(live=True)` in Python to enable real-time trace updates.

Source: <https://playwright.dev/python/docs/release-notes>

### Keep traces from every attempt of a failing test
Version boundary: Added in 1.59.0

Set `use.trace` to `'retain-on-failure-and-retries'` in the Playwright Test config. It records each attempt and retains all traces when any attempt fails, so a failed run and a passing retry can be compared.

Source: <https://playwright.dev/docs/release-notes>

### Start and stop HAR recording
Version boundary: Added in 1.60.0

Use `context.tracing.start_har()` and `stop_har()` to delimit HAR recording. The start method takes the same `content`, `mode`, and `url_filter` options as `record_har`.

```python
context.tracing.start_har("session.har")
page.goto("https://example.com")
context.tracing.stop_har()
```

Source: <https://github.com/microsoft/playwright-python/releases/tag/v1.60.0>

### WebSocket requests in recordings
Version boundary: Changed in 1.61.0

HAR and trace recordings now include WebSocket requests.

Source: <https://github.com/microsoft/playwright/releases/tag/v1.61.0>

### ARIA and screen snapshots in traces
Version boundary: Added in 1.63.0

`tracing.start()` and `use.trace` accept a `snapshots` object that selects what to capture on each action. With ARIA and screen snapshots enabled, Trace Viewer’s **Display Aria** mode shows them side by side and highlights the corresponding region of the screenshot when you hover over an ARIA node.

```ts
import { defineConfig } from '@playwright/test';

export default defineConfig({
  use: {
    trace: { mode: 'on', snapshots: { dom: true, aria: true, screen: true } },
  },
});
```

Source: <https://github.com/microsoft/playwright/releases/tag/v1.63.0>

## Video and screencasts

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

### Annotate Playwright Test videos
Version boundary: Added in 1.59.0

Use `video.show.actions` and `video.show.test` to position annotations in fixture videos.

```ts
import { defineConfig } from '@playwright/test';

export default defineConfig({
  use: {
    video: {
      mode: 'on',
      show: { actions: { position: 'top-left' }, test: { position: 'top-right' } },
    },
  },
});
```

Source: <https://github.com/microsoft/playwright/releases>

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

### Test video retry modes
Version boundary: Added in 1.61.0

Playwright Test’s `use.video` now supports the same modes as `use.trace`, adding `'on-all-retries'`, `'retain-on-first-failure'`, and `'retain-on-failure-and-retries'`.

Source: <https://github.com/microsoft/playwright/releases/tag/v1.61.0>

### Custom video frame rate
Version boundary: Added in 1.64.0

Set `use.video` to `{ mode: 'on', fps: 60 }`, set `recordVideo.fps` when creating a browser context, or pass `fps` to `page.screencast.start()`. Firefox and WebKit currently capture up to 25 frames per second.

Source: <https://github.com/microsoft/playwright/releases/tag/v1.64.0>

### CSS styling for video action annotations
Version boundary: Added in 1.64.0

Set `use.video.show.actions.style` or pass `style` to `page.screencast.showActions()` with CSS declarations for `point` (the marker), `highlight` (the target), and `title` (the action label), as in `style: { title: 'font-size: 16px' }`. This replaces the deprecated `fontSize` option, and the video options are also available in Playwright MCP and `playwright-cli`.

Source: <https://github.com/microsoft/playwright/releases/tag/v1.64.0>

### VP9 video encoding
Version boundary: Changed in 1.64.0

Playwright's video encoder switches from VP8 to VP9.

Source: <https://github.com/microsoft/playwright/releases/tag/v1.64.0>

## Assertions and snapshot baselines

### Soft assertions with pytest
Version boundary: Added in 1.60.0

Use `expect.soft(locator).to_be_visible()` to collect multiple assertion failures in a test. Soft assertions require an up-to-date pytest integration.

Source: <https://github.com/microsoft/playwright-python/releases/tag/v1.60.0>

### Soft polling assertions
Version boundary: Added in 1.61.0

Use `expect.soft.poll()` to record a polling assertion failure without stopping the test.

```js
await expect.soft.poll(() => page.getByRole('status').textContent()).toBe('Ready');
```

Source: <https://github.com/microsoft/playwright/releases/tag/v1.61.0>

### WebP baselines for visual assertions
Version boundary: Added in 1.62.0

Name a page or locator `toHaveScreenshot()` snapshot with a `.webp` extension to store its baseline as lossless WebP. For example, `await expect(page).toHaveScreenshot('homepage.webp')`.

Source: <https://github.com/microsoft/playwright/releases/tag/v1.62.0>

### WebP baselines for unnamed screenshots
Version boundary: Added in 1.64.0

Use `defineConfig({ expect: { toHaveScreenshot: { type: 'webp' } } })` to store unnamed screenshot assertion baselines as WebP.

Source: <https://github.com/microsoft/playwright/releases/tag/v1.64.0>

### Missing snapshot updates can pass
Version boundary: Changed in 1.64.0

With `--update-snapshots=missing` or `updateSnapshots: 'missing'`, tests that only create missing snapshots now pass. Omitting the option selects the newly named `'default'` mode, which still writes missing snapshots and fails the test.

Source: <https://github.com/microsoft/playwright/releases/tag/v1.64.0>

## Scheduling, projects, and retries

### Isolated retries
Version boundary: Added in 1.62.0

Set `defineConfig({ retries: 2, retryStrategy: 'isolated' })` to run retries at the end, one at a time in a single worker. The default `'immediate'` retries failed tests as soon as a worker is free.

Source: <https://github.com/microsoft/playwright/releases/tag/v1.62.0>

### Named test locks
Version boundary: Added in 1.63.0

Tests sharing a named lock never run concurrently, even across files, workers, and projects. A test can hold multiple locks, and `test.describe()` can take a lock for the whole group.

```js
test('update user settings', { lock: 'user-settings' }, async ({ page }) => {
  // Exercise the shared setting.
});
```

Source: <https://github.com/microsoft/playwright/releases/tag/v1.63.0>

### Opt projects out of default runs
Version boundary: Added in 1.64.0

Set `default: false` on a project, for example `{ name: 'firefox', default: false }`, to keep it configured and skip it in a plain `npx playwright test` run. Use `--project=firefox` to select it or `--project="*"` to select every project.

Source: <https://github.com/microsoft/playwright/releases/tag/v1.64.0>

### Shuffle test scheduling
Version boundary: Added in 1.64.0

Run `npx playwright test --shuffle` to randomize test scheduling and print the seed. Pass that seed as in `npx playwright test --shuffle 271828182` to reproduce the order.

Source: <https://github.com/microsoft/playwright/releases/tag/v1.64.0>

### Apply a lock to all tests in a file or group
Version boundary: Added in 1.64.0

Call `test.describe.configure({ lock: 'user-settings' })` at file or group scope to apply the named lock to every test in that scope.

Source: <https://github.com/microsoft/playwright/releases/tag/v1.64.0>

### Selected projects in global setup and reporters
Version boundary: Added in 1.64.0

Read `fullConfig.filteredProjects` in global setup or a reporter to get the projects selected after applying the `--project` filter.

Source: <https://github.com/microsoft/playwright/releases/tag/v1.64.0>

### Exclusive test lock
Version boundary: Added in 1.65.0

Use the built-in `-exclusive-` lock to run a test on its own. Other tests can still run in parallel with each other.

```js
test('restart the server', { lock: '-exclusive-' }, async () => {
  // Restart the shared server here.
});
```

Source: <https://github.com/microsoft/playwright/releases/tag/v1.65.0>

### Description-only test annotations
Version boundary: Added in 1.65.0

`test.skip()`, `test.fixme()`, `test.fail()`, and `test.slow()` accept a description as the sole argument and record it in the test annotation.

```js
test('upload a file', () => {
  test.skip('Upload is not implemented yet');
});
```

Source: <https://github.com/microsoft/playwright/releases/tag/v1.65.0>

### Sharding with zero matching tests
Version boundary: Changed in 1.65.0

A sharded run fails with “No tests found” when no tests match across all shards, unless you pass `--pass-with-no-tests`. An empty shard still passes if any other shard has tests.

Source: <https://github.com/microsoft/playwright/releases/tag/v1.65.0>

## Configuration, compilation, and runtimes

### TypeScript configuration resolution
Version boundary: Changed in 1.62.1

Playwright again resolves bare `tsconfig.json` `extends` specifiers by walking up through `node_modules` and resolves directory-form project references such as `{ "path": "../pkg" }`. Both regressions could cause fatal errors in 1.62.0.

Source: <https://github.com/microsoft/playwright/releases/tag/v1.62.1>

### Media preferences in test configuration
Version boundary: Added in 1.63.0

The Playwright Test configuration now accepts `use.reducedMotion`, `use.forcedColors`, and `use.contrast` as standalone media emulation options.

Source: <https://github.com/microsoft/playwright/releases/tag/v1.63.0>

### JSX transform follows tsconfig
Version boundary: Changed in 1.64.0

Playwright compiles JSX in test files using `jsx`, `jsxFactory`, `jsxFragmentFactory`, and `jsxImportSource` from `tsconfig.json`. The default is the automatic runtime from `react/jsx-runtime`.

Source: <https://github.com/microsoft/playwright/releases/tag/v1.64.0>

### Run Playwright Test under Bun
Version boundary: Added in 1.65.0

Pass `--bun` to run Playwright Test with Bun, which loads and transpiles test modules itself, bypassing Playwright’s compilation cache and ignoring `--tsconfig` and JSX settings in `tsconfig.json`. Bun runs lack custom ESM loader support and watch mode, `--only-changed` ignores imports, test console output is absent from traces and UI mode, and the omission of async stack frames and class names from API names can change step locations, titles, and error messages.

```sh
# Without --bun, bunx playwright test runs on Node.js.
bunx --bun playwright test
```

Source: <https://github.com/microsoft/playwright/releases/tag/v1.65.0>

### Test transform cache directory
Version boundary: Added in 1.65.0

Set `PLAYWRIGHT_TRANSFORM_CACHE_DIR` to choose where Playwright caches transpiled test files.

```sh
PLAYWRIGHT_TRANSFORM_CACHE_DIR=/tmp/my-playwright-cache npx playwright test
```

Source: <https://github.com/microsoft/playwright/releases/tag/v1.65.0>

### TypeScript class field initialization
Version boundary: Changed in 1.65.0

Playwright Test honors `useDefineForClassFields` from `tsconfig.json`, with the option enabled by default for `ES2022` and later targets and when `target` is omitted. Field initializers that read constructor parameter properties can fail because they run before those properties are assigned, so move the initialization into the constructor or set `"useDefineForClassFields": false` under `compilerOptions`.

Source: <https://github.com/microsoft/playwright/releases/tag/v1.65.0>

### Stylesheet imports in tests
Version boundary: Changed in 1.65.0

Test files load `.css`, `.less`, and `.scss` imports as empty modules, so the imported files must exist.

Source: <https://github.com/microsoft/playwright/releases/tag/v1.65.0>

### Test locations in CommonJS output
Version boundary: Changed in 1.65.0

Test locations for imported calls such as `test()` in CommonJS output now point to the start of the callee, matching ESM. A location previously reported as `a.spec.ts:3:11` may now appear as `a.spec.ts:3:7`.

Source: <https://github.com/microsoft/playwright/releases/tag/v1.65.0>

### Node.js testing and Docker images
Version boundary: Changed in 1.65.0

Playwright no longer tests on Node.js 20 and lists Node.js 22, 24, and 26 in its system requirements. The Docker images replace Node.js 24 with Node.js 26 and include the latest Chromium patch on the same branch.

Source: <https://github.com/microsoft/playwright/releases/tag/v1.65.0>

## Reports and reporter hooks

### Runner settings in reporters
Version boundary: Added in 1.61.0

`FullConfig.argv` is a snapshot of the runner process’s `process.argv` and includes custom arguments passed after `--`. `FullConfig.failOnFlakyTests` exposes the configured setting to reporters so they can explain why a flaky run failed.

Source: <https://github.com/microsoft/playwright/releases/tag/v1.61.0>

### Aggregate errors in test results
Version boundary: Changed in 1.61.0

`testInfo.errors` lists each sub-error of an `AggregateError` as a separate entry.

Source: <https://github.com/microsoft/playwright/releases/tag/v1.61.0>

### Filter tests in a reporter’s preprocess hook
Version boundary: Added in 1.62.0

`Reporter.preprocess({ config, suite, testRun })` runs after configuration is resolved and before `onBegin()`. Use `testRun` to mark individual tests as skipped, excluded, fixed, or failing.

```js
export default class {
  async preprocess({ suite, testRun }) {
    for (const test of suite.allTests()) {
      if (test.title === 'requires staging') testRun.skip(test);
    }
  }
}
```

Source: <https://github.com/microsoft/playwright/releases/tag/v1.62.0>

### Configure Merge files in HTML reports
Version boundary: Added in 1.62.0

Enable the HTML report’s **Merge files** grouping from the test configuration with `defineConfig({ reporter: [['html', { mergeFiles: true }]] })`.

Source: <https://github.com/microsoft/playwright/releases/tag/v1.62.0>

### Step subtitles and structured parameters
Version boundary: Added in 1.63.0

Pass `subtitle` and `params` as the third argument to `test.step()`. Reporters read `testStep.subtitle` and `testStep.params`, and Trace Viewer and the HTML report show both beside the step title. Playwright API steps provide call arguments and use the target locator or navigation URL as the subtitle.

```js
await test.step('Login', async () => {
  await login();
}, { subtitle: 'as admin', params: { user: 'admin' } });
```

Source: <https://github.com/microsoft/playwright/releases/tag/v1.63.0>

### Append reporters from the CLI
Version boundary: Added in 1.63.0

Use `npx playwright test --add-reporter perfetto` to append a reporter to the list configured in `playwright.config`.

Source: <https://github.com/microsoft/playwright/releases/tag/v1.63.0>

### Omit tags from reporter titles
Version boundary: Added in 1.63.0

Set `omitTags: true`, as in `reporter: [['list', { omitTags: true }]]`, to suppress tags appended to test titles by the `list`, `line`, `dot`, `github`, and `junit` reporters.

Source: <https://github.com/microsoft/playwright/releases/tag/v1.63.0>

### Perfetto reporter
Version boundary: Added in 1.63.0

Set `reporter: 'perfetto'` to write a Trace Event Format file for Perfetto UI or `chrome://tracing`. The timeline shows one lane per worker.

Source: <https://github.com/microsoft/playwright/releases/tag/v1.63.0>

### Failures reporter
Version boundary: Added in 1.65.0

Set `reporter: 'failures'` to print failures and successful retries as they happen, followed by a summary, without progress output.

Source: <https://github.com/microsoft/playwright/releases/tag/v1.65.0>

### Filter reports to failures
Version boundary: Added in 1.65.0

The HTML, JSON, and JUnit reporters accept `onlyFailures: true`, as in `reporter: [['html', { onlyFailures: true }]]`. The report keeps only tests with unexpected outcomes, flaky tests, and interrupted tests.

Source: <https://github.com/microsoft/playwright/releases/tag/v1.65.0>

### Execution mode during reporter preprocessing
Version boundary: Added in 1.65.0

Call `testRun.mode()` from `reporter.preprocess({ testRun })` to read the suite’s execution mode.

Source: <https://github.com/microsoft/playwright/releases/tag/v1.65.0>

### Blob reporter output cleanup
Version boundary: Changed in 1.65.0

The blob reporter again clears its output directory before writing the report, including reports with other names that 1.64 kept.

Source: <https://github.com/microsoft/playwright/releases/tag/v1.65.0>

## Component testing

### Svelte component testing package
Version boundary: Removed in 1.59.0

Playwright removed `@playwright/experimental-ct-svelte`.

Source: <https://playwright.dev/docs/release-notes>

### Component testing with stories and galleries
Version boundary: Changed in 1.62.0

Serve a gallery page that renders stories on demand, each wrapping a component in one scenario. The `mount` fixture navigates to the gallery and returns a locator scoped to the story root, as in `const component = await mount('components/Expandable/Stateful')`. Pass a story type as a type argument to check props and use the locator’s `update(props)` or `unmount()` to rerender or tear down the story.

Source: <https://github.com/microsoft/playwright/releases/tag/v1.62.0>

### Experimental component packages stop receiving updates
Version boundary: Changed in 1.63.0

The experimental `@playwright/experimental-ct-react`, `@playwright/experimental-ct-react17`, and `@playwright/experimental-ct-vue` packages will no longer receive updates. To move to the stories model, follow the [migration guide](https://playwright.dev/docs/test-components#migration-from-the-experimental-packages).

Source: <https://github.com/microsoft/playwright/releases/tag/v1.63.0>

### Typed component story IDs
Version boundary: Added in 1.63.0

The generated `Stories` registry can now type story IDs passed to the `mount()` fixture.

Source: <https://github.com/microsoft/playwright/releases/tag/v1.63.0>
