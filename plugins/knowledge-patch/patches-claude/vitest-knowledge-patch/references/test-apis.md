# Test APIs

## Assertions and matchers

### Unawaited assertions and polling deadlines

(2026-09-vitest-release-notes)

Vitest fails a test if an asynchronous assertion is left unawaited. An `expect.poll` timeout now also fails when the callback is still pending at the deadline.

### Type custom matchers in one interface

(3.2.0)

Augment `Matchers<T>` in `vitest` to type instance assertions, asymmetric matchers on `expect`, and implementations passed to `expect.extend` in one place.

```ts
import { expect } from 'vitest'

declare module 'vitest' {
  interface Matchers<T = any> {
    toBeFoo(expected: string): T
  }
}

expect.extend({
  toBeFoo(actual, expected) {
    return { pass: actual === expected, message: () => `Compared with ${expected}` }
  },
})
```

### Standard Schema asymmetric matching

(4.0.0)

Pass a Standard Schema v1 schema to `expect.schemaMatching()` to validate a value anywhere an equality assertion accepts an asymmetric matcher.

```ts
import { expect, test } from 'vitest'
import { z } from 'zod'

test('returns a valid email address', () => {
  expect({ email: 'john@example.com' }).toEqual({
    email: expect.schemaMatching(z.string().email()),
  })
})
```

### Chai-style mock assertions

(4.1.0)

Mocks work with Chai's `called`, `calledWith`, `returned`, and `callCount` assertions. For the Jest-style spelling, migrate the deprecated `toBeCalled*` spy aliases to `toHaveBeenCalled*`.

```ts
import { expect, vi } from 'vitest'

const fn = vi.fn((value: string) => value)
fn('example')
expect(fn).to.have.been.calledWith('example')
expect(fn).to.have.callCount(1)
```

### Assertion helper stack traces

(4.1.0)

`vi.defineHelper` also trims the helper's frames from assertion failures so the error points to the helper's call site.

### Wait timeout messages

(2026-11-vitest-release-notes)

Pass `message` in the options object for `vi.waitFor()` or `vi.waitUntil()` to label a timeout, as in `await vi.waitUntil(() => service.ready, { timeout: 1_000, message: 'Service did not become ready' })`.

## Fixtures, hooks, and cancellation

### Scoped fixtures

(3.2.0)

In `test.extend`, use `[fixture, { scope: 'file' }]` to initialize a fixture once per file that uses it, or `{ scope: 'worker' }` to initialize it once per worker. Disable isolation to reuse a worker-scoped fixture across test files.

```ts
import { randomUUID } from 'node:crypto'
import { test as baseTest } from 'vitest'

const test = baseTest.extend<{ workerId: string }>({
  workerId: [async ({}, use) => { await use(randomUUID()) }, { scope: 'worker' }],
})
```

### Inferred fixture builders

(4.1.0)

Use `test.extend(name, value)` for a constant or `test.extend(name, options, factory)` for a scoped fixture. Vitest infers the type from the factory's return value and runs callbacks registered with `onCleanup` when the fixture's scope ends. Omit the options for a test-scoped factory.

```ts
import { expect, test as baseTest } from 'vitest'

const test = baseTest
  .extend('items', { scope: 'file' }, ({}, { onCleanup }) => {
    const items = new Set(['widget'])
    onCleanup(() => items.clear())
    return items
  })
  .extend('count', ({ items }) => items.size)

test('loads the initial item', ({ count }) => expect(count).toBe(1))
```

### Fixture-aware test hooks

(4.0.0)

Register `beforeEach` and `afterEach` on the test object returned by `test.extend()` to access its typed fixtures in the hook callbacks.

```ts
import { expect, test as baseTest } from 'vitest'

const test = baseTest.extend<{ todos: number[] }>({
  todos: async ({}, use) => { await use([]) },
})

test.beforeEach(({ todos }) => { todos.push(1) })

test('starts with one item', ({ todos }) => { expect(todos).toHaveLength(1) })
```

### Fixture context in suite hooks

(4.1.0)

`beforeAll`, `afterAll`, and `aroundAll` can access file- and worker-scoped fixtures. The context replaces the former undocumented `Suite` argument to `beforeAll` and `afterAll`. For example, `test.beforeAll(({ items }) => { items.add('ready') })` uses the scoped fixture above.

### Around hooks

(4.1.0)

Use `aroundEach` to run a test inside a context such as a transaction or `AsyncLocalStorage`. The hook must invoke its first argument to run the test. `aroundAll` uses the same callback pattern for a suite.

```ts
import { AsyncLocalStorage } from 'node:async_hooks'
import { aroundEach, expect, test } from 'vitest'

const context = new AsyncLocalStorage<string>()
aroundEach(async runTest => { await context.run('active', runTest) })
test('runs in context', () => expect(context.getStore()).toBe('active'))
```

### Failed fixture setup can run again

(2026-10-vitest-release-notes)

Vitest no longer caches failed fixture setups. A later request for the fixture can attempt setup again.

### Hook cleanup after a later failure

(2026-10-vitest-release-notes)

If a hook returns a cleanup and a later hook fails, Vitest still runs the registered cleanup.

### Test context `signal`

(3.2.0; 2026-10-vitest-release-notes)

Pass the test context's `AbortSignal` to cancellable work. Vitest aborts it on timeout, when a failure triggers `--bail`, or when the user presses Ctrl+C.

```ts
test('loads the resource', async ({ signal }) => {
  await fetch('/heavy-resource', { signal })
}, 2_000)
```

Cancelling a run aborts the context signals of all running tests, including concurrent tests.

### Conditional skipping and undefined options

(2026-10-vitest-release-notes)

`test.skipIf(true)` sets the `skip` option explicitly. Vitest ignores option entries whose value is `undefined` when merging test options.

## Mocks and fake timers

### Mock history clears by default

(2026-09-vitest-release-notes)

Vitest clears mock call history before each test. Set `test.clearMocks: false` in the config if existing tests depend on calls recorded during suite setup or earlier tests.

### Hoisted mocking calls outside module scope

(4.1.0; 2026-09-vitest-release-notes)

Place `vi.mock` and `vi.hoisted` directly at module top level. Vitest 4.1.0 warns about calls nested inside tests, hooks, and other blocks. Vitest 5 turns that warning into an error for hoistable calls in tests, hooks, or other nested scopes; move them to module scope (`2026-09-vitest-release-notes`).

### Filesystem allowlist for redirect mocks

(4.1.11)

Vitest now requires redirect mock targets to be in Vite's filesystem allowlist. If a target is outside the allowed directories, move it into one or add its directory to `server.fs.allow` in the Vite config.

### Manual mocks for linked packages

(2026-11-vitest-release-notes)

Put manual mocks for linked packages in the root `__mocks__` directory.

### Block-scoped mock restoration

(3.2.0)

With explicit resource management support, `using mock = vi.fn()` calls `mockRestore()` on the mock when the enclosing block exits. The same disposal works with `vi.spyOn`.

### Disposable dynamic mocks

(4.1.0)

`vi.doMock` returns a disposable that unregisters the mock for subsequent imports when a `using` declaration goes out of scope.

```ts
import { expect, test, vi } from 'vitest'

test('uses a fixed hostname', async () => {
  using mock = vi.doMock('node:os', () => ({ hostname: () => 'test-host' }))
  expect((await import('node:os')).hostname()).toBe('test-host')
})
```

### Conditional mock behavior

(2026-09-vitest-release-notes)

Vitest 5 adds `vi.when()` to configure conditional mock results. For promise-returning mocks, pass the resolved value to `thenResolve(value)`.

### Fake-timer tick modes

(4.1.0)

After `vi.useFakeTimers()`, call `vi.setTimerTickMode('nextTimer')` to advance automatically to scheduled timers. Switch back to explicit clock advancement with `vi.setTimerTickMode('manual')`.

### Temporal and fake-timer exclusions

(2026-09-vitest-release-notes)

Vitest 5 can mock `Temporal` with fake timers and can control its clock with `vi.setSystemTime()` without first enabling fake timers. Use `vi.useFakeTimers({ toNotFake: ['Date'] })` to leave a specific API real when enabling fake timers.

### Temporal values for `vi.setSystemTime()`

(2026-11-vitest-release-notes)

`vi.setSystemTime()` accepts `Temporal.Instant` and `Temporal.ZonedDateTime` directly, as in `vi.setSystemTime(Temporal.Instant.from('2026-11-25T00:00:00Z'))`.

### Fake timers for Node timer imports

(2026-11-vitest-release-notes)

`vi.useFakeTimers()` covers timers imported from `node:timers` and `node:timers/promises` as well as global timers.

### Fake timer cleanup in VM pools

(2026-11-vitest-release-notes)

VM pools reset fake timers after each test file.

## Snapshots, retries, and benchmarks

### Snapshot update modes

(4.1.0)

Use `vitest --update=new` to write missing snapshots or `vitest --update=all` to refresh snapshots and remove obsolete ones. Set `test.update: 'none'` to disable snapshot writes.

### Interactive snapshot review

(2026-11-vitest-release-notes)

Vitest can review failed snapshots interactively, so individual failures can be inspected before accepting updates. [Snapshot review](https://github.com/vitest-dev/vitest/issues/11325)

### Expected failures and snapshots

(2026-09-vitest-release-notes)

Vitest 5 rejects snapshot assertions in `test.fails` tests. As of 5.0.3, a `test.fails` test that fails as expected skips retries.

### Retry state

(2026-11-vitest-release-notes)

In 5.1.1, each attempt gets a fresh test context `signal`. Assertion counts for the context's local `expect.assertions()` and `expect.hasAssertions()` start over on each retry.

### Snapshots from failed retries

(2026-11-vitest-release-notes)

As of 5.1.2, Vitest removes snapshots newly created by a failed retry attempt.

### Benchmark API

(2026-09-vitest-release-notes)

Vitest 5 rewrites the public benchmark API and adds support for pluggable benchmark providers.

## Annotation API

### Test-context annotation API

(test-annotations-and-tags)

Use `annotate(message, type)` for a typed message or `annotate(message, { body: file })` for an attachment. Await the promise when later work depends on completion, and otherwise Vitest waits for pending annotations before the test finishes. Custom reporters receive annotations through `onTestAnnotate`.

```ts
import { test } from 'vitest'

test('records the fallback', async ({ annotate }) => {
  await annotate('Used the cached response', 'warning')
})
```

## Tags and filters

### Test tags and filters

(4.1.0)

Declare tags under `test.tags` with a `name`, an optional `description`, and shared test options such as `timeout` or `retry`. A test can inherit options from several tags.

```ts
// vitest.config.ts
import { defineConfig } from 'vitest/config'

export default defineConfig({
  test: { tags: [{ name: 'db', timeout: 60_000 }, { name: 'flaky', retry: 3 }] },
})
```

Apply the tags with `test('queries the database', { tags: ['db', 'flaky'] }, async () => { /* assertions */ })`. Filter with `vitest run --tags-filter='db and !flaky'`. Expressions support `and`/`&&`, `or`/`||`, `not`/`!`, parentheses, and `*` wildcards.

### Strict tag validation

(test-annotations-and-tags)

Vitest throws when a test uses a tag missing from the configuration. Set `test.strictTags: false` to allow unregistered tags.

### Tag option precedence

(test-annotations-and-tags)

Vitest resolves conflicting tag options in the order the tags are specified, with unprioritized tags merging first and lower numeric `priority` values taking precedence over higher ones. Explicit test options override tag defaults.

### Type-checking tag names

(test-annotations-and-tags)

Augment `TestTags` with a `tags` string union in a file included by your `tsconfig`.

```ts
import 'vitest'

declare module 'vitest' {
  interface TestTags {
    tags: 'frontend' | 'db'
  }
}
```

### Listing configured tags

(test-annotations-and-tags)

Run `vitest --list-tags` to print the tag catalog or `vitest --list-tags=json` for JSON output with the configured options.

### Suite and file-wide tags

(test-annotations-and-tags)

Tests inherit tags from their enclosing `describe` blocks and add any tags set in their own options. Each JSDoc `@module-tag` applies to every test in the file, even inside a suite or directly above an individual test.

```ts
/** @module-tag acceptance */
import { describe, test } from 'vitest'

describe('Dashboard', { tags: ['frontend'] }, () => {
  test('loads records', { tags: 'db' }, () => { /* assertions */ })
})
```

### Tag filter names and repeated flags

(test-annotations-and-tags)

Tag names cannot contain spaces or any of `(`, `)`, `&`, `|`, `!`, and `*`. The words `and`, `or`, and `not` are reserved regardless of case, and repeated `--tags-filter` flags are combined with AND.

```sh
vitest run --tags-filter='unit or e2e' --tags-filter='!slow'
```

### UI and programmatic tag filters

(test-annotations-and-tags)

Prefix a tag expression with `tag:` in the UI filter field. Pass an array of expressions as `tagsFilter` to `startVitest` or `createVitest`, or as `testTagsFilter` in the options passed to a project's `createSpecification`.

```ts
import { startVitest } from 'vitest/node'

await startVitest('test', [], { tagsFilter: ['frontend and backend'] })
```

### Checking tag filters at runtime

(test-annotations-and-tags)

Since 4.1.1, call `TestRunner.matchesTags(['db'])` with `TestRunner` imported from `vitest` to check whether the active filter would include a test with those tags. It returns `true` when no tag filter is active.
