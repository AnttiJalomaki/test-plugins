# Test Runner and Debugging

## CLI recording and interactive debugging

### Reuse a browser profile from the CLI (1.54.0)

Pass the same `--user-data-dir` path across CLI sessions to reuse browsing state such as sign-in.

```bash
playwright codegen --user-data-dir=./user-data
```

### Opening a browser no longer starts the recorder (1.54.0)

`playwright open` opens the browser without starting the test recorder. Run `playwright codegen` to record interactions.

### Automatic visibility assertions in Codegen (1.55.0)

Enable automatic `to_be_visible()` assertions in the Codegen settings UI to generate visibility checks for common UI interactions.

### Inspect a locator’s ARIA snapshot in Codegen (playwright-aria-snapshots-docs-current)

The **Aria snapshot** tab shows the accessibility tree for the selected locator, including roles, names, and attributes.

### Codegen with HTTP authentication (2026-09-playwright-test-release-notes)

Use the `--http-credentials` flag with `npx playwright codegen` to record tests against pages behind HTTP authentication.

### Windows browser launch regression (1.59.1)

On Windows, update from 1.59.0 to 1.59.1 if `codegen`, `test --ui`, or `playwright-cli show` fails. The patch reverts the browser-launch change that broke those commands.

### Dashboard for bound browsers (1.59.1)

`playwright-cli show` lists bound browsers and lets you interact with sessions or open DevTools. CLI-launched browsers appear automatically. Set `PLAYWRIGHT_DASHBOARD=1` when running Playwright Test to include its browsers.

### CLI test debugger (1.59.1)

Start the test with `npx playwright test --debug=cli` and attach using the session name printed by the runner. `browserContext.debugger` provides programmatic access to the debugger.

```sh
playwright-cli attach tw-87b59e
playwright-cli --session tw-87b59e step-over
```

### Inspect traces from the CLI (1.59.1)

Open a trace archive, find an action by text, and use its action number to inspect details or view a before/after snapshot.

```sh
npx playwright trace open test-results/example/trace.zip
npx playwright trace actions --grep="expect"
npx playwright trace action 9
npx playwright trace snapshot 9 --name after
npx playwright trace close
```

## Assertions and screenshot baselines

### Soft assertions in pytest (1.60.0)

`expect.soft()` records failures and lets the test continue to later checks. It requires an up-to-date Playwright pytest integration.

```python
from playwright.sync_api import expect

expect.soft(page.get_by_text("Order received")).to_be_visible()
expect.soft(page.get_by_role("button", name="Track order")).to_be_enabled()
```

### Soft polling assertions (1.61.0)

Use `expect.soft.poll()` to poll a condition and record an assertion failure without stopping the test when the condition times out.

```js
await expect.soft.poll(() => page.getByRole('status').textContent()).toBe('Ready')
```

### Assert pseudo-element styles (1.60.0)

Pass `pseudo="::before"` or `pseudo="::after"` to `expect(locator).to_have_css()` to read a pseudo-element's computed style. For example, `expect(locator).to_have_css("content", '"Required"', pseudo="::before")`.

### WebP baselines for visual comparisons (1.62.0)

Give `expect(page).toHaveScreenshot()` or `expect(locator).toHaveScreenshot()` a `.webp` snapshot name to store the baseline as lossless WebP.

```js
await expect(page).toHaveScreenshot('homepage.webp');
```

### WebP baselines for unnamed screenshots (2026-10-playwright-test-release-notes)

Set `expect.toHaveScreenshot.type` to `'webp'` in the Playwright configuration to save unnamed screenshot baselines as WebP.

```ts
export default { expect: { toHaveScreenshot: { type: 'webp' } } };
```

### Missing snapshot updates can pass CI (2026-10-playwright-test-release-notes)

With `--update-snapshots=missing` or `updateSnapshots: 'missing'`, tests that only create missing snapshots now pass. When the setting is omitted, the mode is `'default'`, which writes missing snapshots and fails the affected tests.

## Scheduling, projects and retries

### Test locks (2026-09-playwright-test-release-notes)

Tests that share a named `lock` never run concurrently within the test run, even across files, workers, and projects. A test can hold multiple locks, and `test.describe()` accepts a lock for the whole group.

```ts
test('update user settings', { lock: 'user-settings' }, async ({ page }) => {
  await page.getByRole('button', { name: 'Save settings' }).click()
})
```

### Apply a lock to a file or group (2026-10-playwright-test-release-notes)

Use `test.describe.configure({ lock: 'user-settings' })` to apply the lock to every test in the enclosing file or group.

### Exclusive test lock (2026-11-playwright-test-release-notes)

Use the built-in `-exclusive-` lock for a test that must run alone. Other tests can still run in parallel with each other.

```ts
test('rebuilds the shared search index', { lock: '-exclusive-' }, async ({ request }) => {
  await expect(await request.post('/admin/search/rebuild')).toBeOK();
});
```

### Opt projects out of default runs (2026-10-playwright-test-release-notes)

Set `default: false` on a project to omit it from a plain `npx playwright test` run. Select it with `npx playwright test --project=firefox`, or use `npx playwright test --project="*"` to run every project.

```ts
import { devices } from '@playwright/test';

export default {
  projects: [
    { name: 'chromium', use: devices['Desktop Chrome'] },
    { name: 'firefox', use: devices['Desktop Firefox'], default: false },
  ],
};
```

### Shuffle test scheduling (2026-10-playwright-test-release-notes)

Run `npx playwright test --shuffle` to randomize scheduling and expose order dependencies. Pass the seed printed by the run to reproduce the order, as in `npx playwright test --shuffle 271828182`.

### Isolated retries (1.62.0)

Set `retryStrategy: 'isolated'` to run retries at the end of the run, one at a time in a single worker. The default, `'immediate'`, retries as soon as a worker is free.

```ts
export default { retries: 2, retryStrategy: 'isolated' };
```

### Inverted grep shorthand (1.61.0)

Use `-G` as shorthand for `--grep-invert`, for example `npx playwright test -G '@slow'`.

### Sharding with zero matching tests (2026-11-playwright-test-release-notes)

A sharded run now fails with `No tests found` when zero tests match across all shards, unless you pass `--pass-with-no-tests`. An empty shard still passes when another shard has tests.

### Description-only test annotations (2026-11-playwright-test-release-notes)

Inside a test, pass a description as the sole argument to `test.skip()`, `test.fixme()`, `test.fail()`, or `test.slow()`, as in `test.skip('Upload service is unavailable')`. Playwright records the description in the annotation.

## Trace, HAR and video recording

### Live trace updates (1.59.1)

Use `await context.tracing.start({ live: true })` to update the trace as execution proceeds.

### Start and stop HAR recording (1.60.0)

Record a HAR over part of an existing context's lifetime with `context.tracing.start_har()` and `context.tracing.stop_har()`. The start method takes `content`, `mode`, and `url_filter` options with the same meanings as in context-level HAR recording.

```python
context.tracing.start_har("checkout.har", url_filter="**/api/**")
page.get_by_role("button", name="Place order").click()
context.tracing.stop_har()
```

### WebSocket requests in recordings (1.61.0)

HAR and trace recordings now include WebSocket requests.

### ARIA and screen snapshots in traces (2026-09-playwright-test-release-notes)

Set `use.trace.snapshots` or `tracing.start({ snapshots })` to an object with `dom`, `aria`, and `screen` switches for per-action capture. With both `aria` and `screen` enabled, the Trace Viewer's **Display Aria** mode shows the snapshot beside the action screenshot and highlights nodes on hover.

```ts
export default {
  use: { trace: { mode: 'on', snapshots: { dom: true, aria: true, screen: true } } },
}
```

### Retain all attempts when a test fails (1.59.1)

Set `use: { trace: 'retain-on-failure-and-retries' }` in Playwright Test to record every attempt and keep all traces if any attempt fails, including a passing retry.

### Annotations in Playwright Test videos (1.59.1)

Configure `use.video.show` to display action annotations and the test title in fixture videos.

```ts
export default {
  use: {
    video: {
      mode: 'on',
      show: { actions: { position: 'top-left' }, test: { position: 'top-right' } },
    },
  },
}
```

### Test video retry modes (1.61.0)

Playwright Test extends `use.video` with three modes from trace recording. The new values are `'on-all-retries'`, `'retain-on-first-failure'`, and `'retain-on-failure-and-retries'`.

```js
export default {
  use: { video: 'retain-on-failure-and-retries' },
}
```

## Reporters and result data

### Merge files in HTML reports (1.62.0)

Enable the HTML report's Merge files grouping from configuration with the HTML reporter's `mergeFiles` option.

```ts
export default { reporter: [['html', { mergeFiles: true }]] };
```

### Append reporters from the CLI (2026-09-playwright-test-release-notes)

Use `npx playwright test --add-reporter=perfetto` to run an additional reporter alongside the reporters configured for the project.

### Hide tags in reporter titles (2026-09-playwright-test-release-notes)

Set `omitTags: true` on the `list`, `line`, `dot`, `github`, or `junit` reporter to suppress tags appended to test titles.

### Perfetto reporter (2026-09-playwright-test-release-notes)

Select the built-in `perfetto` reporter to write a Trace Event Format file. Open it in Perfetto or `chrome://tracing` to inspect the test timeline by worker.

### Report only failures (2026-11-playwright-test-release-notes)

The `failures` reporter prints failures and successful retries as they happen, followed by a summary. Set `onlyFailures: true` on the HTML, JSON, or JUnit reporter to keep unexpected outcomes, flaky tests, and interrupted tests.

```ts
export default {
  reporter: [['failures'], ['html', { onlyFailures: true }]],
};
```

### Blob reporter output cleanup (2026-11-playwright-test-release-notes)

The blob reporter clears its output directory before writing the report, including earlier reports with different filenames.

### Reporter preprocessing (1.62.0)

Playwright calls `preprocess({ config, suite, testRun })` after resolving the configuration and before the reporter's `onBegin()`. Use `testRun` to mark individual tests as skipped, excluded, fixed, or failing.

```js
export default class Reporter {
  async preprocess({ suite, testRun }) {
    for (const test of suite.allTests()) {
      if (test.title.startsWith('[manual]'))
        testRun.skip(test);
    }
  }
}
```

### Execution mode during reporter preprocessing (2026-11-playwright-test-release-notes)

Read `testRun.mode()` inside `reporter.preprocess()` to get the suite's execution mode.

### Runner settings available to reporters (1.61.0)

`FullConfig.argv` is a snapshot of the runner's `process.argv`, including custom arguments after the `--` separator. Reporters can read `FullConfig.failOnFlakyTests` to explain why a run with flaky tests failed.

### Selected projects in global setup and reporters (2026-10-playwright-test-release-notes)

Read `fullConfig.filteredProjects` in global setup or a reporter to get the projects selected after the `--project` filter is applied.

### Aggregate errors in test results (1.61.0)

`testInfo.errors` now lists each sub-error of an `AggregateError` as a separate entry.

### Step subtitles and parameters (2026-09-playwright-test-release-notes)

Pass `subtitle` and `params` as the third argument to `test.step()`. Reporters read `testStep.subtitle` and `testStep.params`, and the HTML report and Trace Viewer display both alongside the step title. Playwright API steps supply call arguments and use the target locator or navigation URL as the subtitle.

```ts
await test.step('Login', async () => loginAs('admin'), {
  subtitle: 'as admin',
  params: { user: 'admin' },
})
```

## Configuration, transforms and runtimes

### Media preferences in test configuration (2026-09-playwright-test-release-notes)

Set `reducedMotion`, `forcedColors`, and `contrast` directly under `use` in Playwright Test configuration.

### Device descriptors apply screen dimensions (2026-10-playwright-test-release-notes)

Device descriptors now forward `screen`, so `window.screen` and media queries see the emulated screen size. To opt out, set `screen: undefined` after spreading the device descriptor.

```ts
import { devices } from '@playwright/test';

export default { use: { ...devices['Desktop Chrome'], screen: undefined } };
```

### JSX transform follows `tsconfig.json` (2026-10-playwright-test-release-notes)

Test files honor `jsx`, `jsxFactory`, `jsxFragmentFactory`, and `jsxImportSource` from `tsconfig.json`. The default is the automatic runtime from `react/jsx-runtime`.

### TypeScript class field initialization (2026-11-playwright-test-release-notes)

Playwright now honors `compilerOptions.useDefineForClassFields`, enabled by default for `ES2022` and later and when `target` is omitted. Field initializers can run before constructor parameter properties are assigned, so initialize dependent fields in the constructor or set `"useDefineForClassFields": false` in `tsconfig.json`.

### Stylesheet imports in tests (2026-11-playwright-test-release-notes)

Imports of `.css`, `.less`, and `.scss` in test files now resolve to empty modules. Each imported file must exist.

### Test transform cache directory (2026-11-playwright-test-release-notes)

Set `PLAYWRIGHT_TRANSFORM_CACHE_DIR` to choose where Playwright caches transpiled test files.

```sh
PLAYWRIGHT_TRANSFORM_CACHE_DIR="$PWD/.playwright-cache" npx playwright test
```

### Run Playwright Test under Bun (2026-11-playwright-test-release-notes)

Use `bunx --bun playwright test` to run the test runner on Bun, which loads modules and transpiles TypeScript itself. Bun runs lack custom ESM loaders, ignore `--tsconfig` and JSX options in `tsconfig.json`, skip UI watch reruns and import tracking for `--only-changed`, and omit test console output from traces and UI mode.

### Node.js versions and Docker images (2026-11-playwright-test-release-notes)

Use Node.js 22, 24, or 26 because Playwright dropped Node.js 20 from its test matrix. Playwright's Docker images now ship Node.js 26.
