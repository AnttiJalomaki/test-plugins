# Concurrency, eviction, and alarms

## Concurrency and initialization

### Concurrency block timeout and initialization errors

A `ctx.blockConcurrencyWhile()` callback that exceeds 30 seconds resets the Durable Object. While the callback runs, the runtime can still deliver events it explicitly initiates and holds unrelated events until it completes.

An exception escaping a `ctx.blockConcurrencyWhile()` callback resets the Durable Object. Handle recoverable initialization errors inside the callback if the instance can continue safely.

### Dynamic Worker concurrency is scoped to the Durable Object

A Durable Object can have requests in flight to up to ten distinct Dynamic Workers at once, shared across all concurrent requests to that object. Multiple in-flight requests to the same Dynamic Worker count once.

## Hibernation, eviction, and shutdown

### Hibernation and idle eviction have different conditions

The runtime can hibernate an eligible object after 10 seconds of inactivity and normally evicts a non-hibernatable idle object after 70–140 seconds. Scheduled `setTimeout()` or `setInterval()` callbacks, an awaited `fetch()`, an unfinished event, a standard WebSocket, or an active outbound TCP or WebSocket connection prevents hibernation.

### Outbound sockets defer idle eviction

Attribution: `2026`.

Active outbound TCP sockets opened with `connect()` and outbound WebSockets prevent idle eviction for up to 15 minutes per connection. The usual 70–140 second inactivity window applies after all outbound connections close, and a connection that reaches the 15-minute cap stops preventing eviction while remaining open.

### Pending I/O prevents idle eviction without a client

Attribution: `2026-10-cloudflare-durable-objects-release-notes`.

Pending service binding requests, RPC or `fetch()` calls to another Durable Object, `this.ctx.container.monitor()`, promises passed to `this.ctx.waitUntil()`, and pending `setTimeout()` or `setInterval()` timers each prevent idle eviction for up to 15 minutes per operation. This is the default from compatibility date `2026-10-01`, with `durable_object_io_tasks_prevent_eviction` to enable it on older dates or `durable_object_io_tasks_do_not_prevent_eviction` to opt out.

### Eviction can occur while a subrequest body streams

A plain `fetch()` subrequest can still be streaming its response body when the Durable Object becomes eligible for eviction.

### In-flight requests and shutdown ownership

Ownership is checked when an event starts and when it accesses storage, so an in-flight HTTP or RPC handler on a superseded instance can finish if it avoids storage and throws on storage access. Runtime updates allow such requests up to 30 seconds to finish, and a shutdown closes WebSockets.

In-flight email and cron invocations follow the HTTP shutdown rules. They can finish during Durable Object shutdown if they avoid accessing the object’s storage.

## Resetting objects and handling alarms

### Immediate reset with `ctx.abort()`

`ctx.abort("Reset requested")` immediately resets the object and logs a JavaScript `Error` with that message. The error bypasses application `catch` blocks.

### Suppress alarm retries with `ctx.abort()`

Attribution: `4.126.0`.

By default, an in-progress alarm interrupted by `ctx.abort()` retries after the Durable Object resets. Pass `{ retryAlarm: false }` as the second argument on each abort path that should suppress the retry, including calls from other requests running concurrently with the alarm.

```js
import { DurableObject } from "cloudflare:workers";

export class CleanupTask extends DurableObject {
  async alarm() {
    await this.ctx.storage.deleteAll();
    this.ctx.abort("Cleanup complete", { retryAlarm: false });
  }
}
```

Local development with `retryAlarm` requires Wrangler 4.126.0 or later.

### Pending alarms and running handlers

`getAlarm()` returns `null` while a handler is running unless a new alarm has been scheduled. A failed alarm awaiting retry still counts as scheduled, and `deleteAlarm()` clears a pending alarm while any running handler continues.

### Alarm handlers can read the retry count

The `alarm()` handler can take an `AlarmInvocationInfo` argument whose `retryCount` lets it detect when automatic retries are nearly exhausted. If work is still pending, schedule a fresh alarm with `setAlarm()` and return. Throw earlier failures to use automatic retries.

```ts
import { DurableObject } from "cloudflare:workers";

export class CacheRefresh extends DurableObject<{ SOURCE_URL: string }> {
  async alarm(info?: AlarmInvocationInfo) {
    try {
      const response = await fetch(this.env.SOURCE_URL);
      if (!response.ok) throw new Error(`Refresh failed: ${response.status}`);
      await this.ctx.storage.put("cachedBody", await response.text());
    } catch (error) {
      if (info && info.retryCount >= 5) {
        await this.ctx.storage.setAlarm(Date.now() + 30_000);
        return;
      }
      throw error;
    }
  }
}
```

### Multiple scheduled alarms with the Actors SDK

The SDK's alarm helpers can schedule multiple alarms for one object using an absolute date, a delay in seconds, or a cron expression. They also work with classes that extend `DurableObject` directly.
