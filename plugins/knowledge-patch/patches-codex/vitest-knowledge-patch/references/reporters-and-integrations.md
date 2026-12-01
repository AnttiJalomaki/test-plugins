# Reporters and Integrations

## Reporter migration and report destinations

### Reporter changes (4.0.0)

Replace the removed `basic` reporter with `default` and set `summary: false`. The default reporter shows a test tree in single-file runs, `tree` always shows the tree, and `verbose` prints each test as it finishes in both local and CI runs.

```ts
import { defineConfig } from 'vitest/config'

export default defineConfig({
  test: { reporters: [['default', { summary: false }]] },
})
```

### Reporter defaults and worker identifiers (2026-09-vitest-release-notes)

Import `configDefaults` from `vitest/config` and use `configDefaults.reporters` to reuse the built-in reporter list. Custom reporters can read `workerId` and `concurrencyId` from `TestModule` diagnostics and should treat the IDs as one-based.

### Report generation and merging (2026-09-vitest-release-notes)

Vitest 5 adds `createReport` and supports merging blob reports from non-sharded runs in different environments with `vitest --merge-reports`. The HTML reporter also supports single-file output.

### Attachment and report destinations (2026-09-vitest-release-notes)

The root-only `test.attachmentsDir` now defaults to `.vitest/attachments/`, including for Browser Mode failure screenshots. The blob reporter and `--merge-reports` default to `.vitest/blob/`, and JSON, JUnit, and HTML reporter output defaults under `.vitest/`.

### GitHub Actions job summaries (4.1.0)

The `github-actions` reporter writes a job summary to `$GITHUB_STEP_SUMMARY` by default in GitHub Actions. The summary includes tests that passed after retries and links to their source lines.

```ts
import { defineConfig } from 'vitest/config'

export default defineConfig({
  test: { reporters: [['github-actions', { jobSummary: { enabled: false } }]] },
})
```

Set `jobSummary.outputPath` to choose a different destination.

### Automatic agent reporter (4.1.0)

Vitest selects the `agent` reporter automatically in detected coding-agent environments or when `AI_AGENT` is set. It reports failed tests and their errors. Add `'agent'` explicitly when setting a custom reporter list.

## Annotations, metadata, and attempt results

### Test annotations, attachments, and display (3.2.0; test-annotations-and-tags)

Tests can attach a custom message and an attachment. Use `annotate(message, type)` for a typed message or `annotate(message, { body: file })` for an attachment. Await the promise when later work depends on completion, and otherwise Vitest waits for pending annotations before the test finishes. Custom reporters receive annotations through `onTestAnnotate`.

```ts
import { test } from 'vitest'

test('records the fallback', async ({ annotate }) => {
  await annotate('Used the cached response', 'warning')
})
```

Annotations appear in the UI and in the HTML, JUnit, TAP, and GitHub Actions reporters. The CLI prints annotations for failed tests. Use the `verbose` reporter to see annotations from passing tests in the terminal. The UI and HTML report show annotations at their call sites in the test file, so annotations called from other files are absent there.

JUnit writes the annotation type and message as a property of the test case, and `tap` and `tap-flat` print them as `#` diagnostics. Those formats omit attachments. The `github-actions` reporter uses the levels `notice`, `warning`, and `error` and falls back to `notice` for other types.

### Per-test metadata (4.1.0)

Set `meta` in test options to attach application-specific data to the test task for reporters. For example, `test('checks the invoice total', { meta: { area: 'billing' } }, checkInvoiceTotal)` supplies the `area` field.

### Per-attempt test results (2026-11-vitest-release-notes)

Vitest exposes a result for each retry and repeat. Test error logs identify the corresponding retry attempt. [Attempt results](https://github.com/vitest-dev/vitest/issues/11232)

### Worker crashes in reports (2026-10-vitest-release-notes; 2026-11-vitest-release-notes)

When a worker crashes, Vitest reports the run's end reason as `'failed'` to custom reporters.

The JSON reporter marks a test file as failed if its worker crashes.

## UI authentication and async diagnostics

### Authenticated UI and coverage requests (2026-09-vitest-release-notes)

The Vitest UI requires authentication for its entire URL subtree, including coverage reports. As of 5.0.2, its authentication cookie persists beyond the browser session.

### Async leak diagnostics (4.1.0)

Run `vitest --detect-async-leaks` or set `test.detectAsyncLeaks: true` to report leaked async resources such as timers and handles with their source locations.

## Programmatic runner integrations

### Experimental programmatic API (3.0.0)

Vitest redesigned the public API exported by `vitest/node` in 3.0. The entry point still carried an experimental designation in this release.

### Programmatic runner controls (4.0.0)

In 4.0.0, the parser is named `experimental_parseSpecifications`; in Vitest 5 it is named `parseSpecifications`.

Use `experimental_parseSpecifications` to parse test files without running them and `watcher` to integrate custom watching when the default watcher is disabled. Call `enableCoverage()` or `disableCoverage()` to toggle coverage dynamically, and await `waitForTestRunEnd()` to wait for all tests to finish.

### Programmatic test specifications (4.1.0)

Use `toTestSpecification()` on reported tasks to turn them into runnable specifications, optionally passing selected test cases. `createSpecification` also accepts filters, and `runTestFiles` offers file-based reruns.

### Programmatic typecheck reruns (2026-10-vitest-release-notes)

`toTestSpecification()` uses the TypeScript pool for typecheck tasks, so programmatic reruns of those specifications use the type checker.

## Editor integration

### VS Code continuous runs (4.1.0)

The extension starts a persistent test process only when continuous run is enabled manually or through `watchOnStartup`. Remove the retired `maximumConfigs` setting. The extension adds **Run Related Tests**, a gutter toggle for continuous run, and support for the Deno runtime.
