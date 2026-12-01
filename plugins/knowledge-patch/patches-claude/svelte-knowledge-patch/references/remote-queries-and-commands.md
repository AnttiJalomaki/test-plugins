# Remote queries and commands

## Optional inputs and template rendering

### Optional inputs for remote functions

Remote `query`, `command`, and `prerender` accept schemas with optional input in SvelteKit 2.53.2. The handler can use a default value when the validated input is `undefined`. [Release change](https://github.com/sveltejs/kit/pull/15293)

```ts
import { query } from '$app/server';
import * as v from 'valibot';

export const greet = query(v.optional(v.string()), (name) => {
  return `Hello, ${name ?? 'world'}!`;
});
```

_Source batch: `sveltekit-2.53.0`._

### Awaiting remote functions in templates

A remote function call in a template no longer delays server rendering unless the template awaits it. Use `await` in the template when rendering needs the result. [Release change](https://github.com/sveltejs/kit/pull/15280)

_Source batch: `sveltekit-2.54.0`._

## Refreshing queries and reconnecting live queries

### Cross-query refreshes

A remote query can trigger a refresh of another remote query while it runs. Use this when running one query should also update another query's result. [Release change](https://github.com/sveltejs/kit/pull/16012)

_Source batch: `sveltekit-2.65.0`._

### Query resets before navigation

As of 2.65.1, navigation with `invalidateAll: true` resets remote queries before navigating. [Release change](https://github.com/sveltejs/kit/pull/16014)

_Source batch: `sveltekit-2.65.0`._

### Live-query reconnects

Existing `for await...of` loops stay subscribed across `query.live` reconnects, and a reconnected stream that finishes without yielding preserves the last value. The reconnect promise also settles on offline or interrupted attempts, allowing `invalidateAll()` to finish. [Release change](https://github.com/sveltejs/kit/pull/16022)

_Source batch: `sveltekit-2.66.0`._

## Response caching and failures

### Remote response caching

SvelteKit 2.65.2 sends `Cache-Control: private, no-store` on remote function responses, preventing shared caches from storing personalized query results. [Release change](https://github.com/sveltejs/kit/pull/16020)

_Source batch: `sveltekit-2.65.0`._

### Remote transport errors

SvelteKit 2.65.2 preserves the HTTP status and error body when a remote function request fails in transport. For example, callers can distinguish a `401` or `403` returned by a `handle` hook. [Release change](https://github.com/sveltejs/kit/pull/16021)

_Source batch: `sveltekit-2.65.0`._

### Remote failures read through properties

In 2.65.2, consuming a remote function failure through its `current` and `error` properties avoids an unhandled promise rejection. [Release change](https://github.com/sveltejs/kit/pull/16018)

_Source batch: `sveltekit-2.65.0`._
