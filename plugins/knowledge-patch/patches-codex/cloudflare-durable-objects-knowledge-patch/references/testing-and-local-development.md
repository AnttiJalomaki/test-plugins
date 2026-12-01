# Testing and local development

## Workers test dependencies and configuration

### Workers Vitest plugin dependency, types, and configuration

Install `@cloudflare/vitest-plugin` for the `cloudflareTest()` setup. In `test/tsconfig.json`, include `@cloudflare/vitest-plugin/types` in `compilerOptions.types`.

```sh
npm i -D @cloudflare/vitest-plugin
```

Register `cloudflareTest()` from `@cloudflare/vitest-plugin` in `vitest.config.ts` and point it at the Wrangler configuration. In test files, import `env` from `cloudflare:workers` and Durable Object test helpers from `cloudflare:test`.

```ts
import { cloudflareTest } from "@cloudflare/vitest-plugin";
import { defineConfig } from "vitest/config";

export default defineConfig({
  plugins: [cloudflareTest({ wrangler: { configPath: "./wrangler.jsonc" } })],
});
```

### Workers test integration dependency and environment types

Install Vitest 4.1 or a compatible 4.x version with the Workers test integration.

```sh
npm i -D vitest@^4.1.0 @cloudflare/vitest-pool-workers
```

Set `moduleResolution` to `bundler` and include `@cloudflare/vitest-pool-workers/types` in the test TypeScript configuration's `compilerOptions.types`. Include the generated Worker declarations and augment `ProvidedEnv` in `cloudflare:workers` with the Worker's binding interface.

```ts
// test/env.d.ts
import type { Env } from "../src/index";

declare module "cloudflare:workers" {
  interface ProvidedEnv extends Env {}
}
```

## Exercise handlers, storage, alarms, and eviction

### Exercise the Worker's HTTP handler from a test

Import `exports` from `cloudflare:workers` to send requests through the Worker's default handler and exercise its routing to Durable Objects.

```ts
import { exports } from "cloudflare:workers";

const response = await exports.default.fetch("http://example.com?id=http-test", {
  method: "POST",
});
```

### Durable Object storage is shared within a test file

Tests in the same file that use the same object ID see each other's persisted writes. Use a fresh ID for each test that needs empty storage.

### List Durable Object IDs in a test namespace

Call `listDurableObjectIds()` from `cloudflare:test` with the namespace binding to inspect the IDs of objects created during tests. Compare returned IDs with `id.equals()`.

```ts
import { listDurableObjectIds } from "cloudflare:test";
import { env } from "cloudflare:workers";

const ids = await listDurableObjectIds(env.COUNTER);
```

### Run a scheduled alarm on demand

`runDurableObjectAlarm(stub)` fires a pending alarm immediately. It resolves to `true` if an alarm ran or `false` if none was scheduled.

```ts
import { runDurableObjectAlarm, runInDurableObject } from "cloudflare:test";
import { expect } from "vitest";

await runInDurableObject(stub, async (_, state) => {
  await state.storage.setAlarm(Date.now() + 60_000);
});
expect(await runDurableObjectAlarm(stub)).toBe(true);
```

### Evict objects in tests and preserve their storage

*Attribution: `2026`.*

Starting with `@cloudflare/vitest-pool-workers` 0.16.20, `cloudflare:test` can evict an object by stub or evict all running objects in evictable namespaces. WebSockets hibernate by default during eviction, and `webSockets: "close"` closes them.

```ts
import { evictDurableObject, evictAllDurableObjects } from "cloudflare:test";

await evictDurableObject(stub, { webSockets: "close" });
await evictAllDurableObjects();
```

Test-triggered eviction waits up to 30 seconds for in-flight requests to drain. The next call through the same stub uses a fresh instance with its persisted storage intact.

## Local development and startup measurement

### Explicit script names can make development writes persistent

By default, `wrangler dev` reads Durable Object storage and keeps writes in memory. An explicit `script_name` in the binding makes writes affect persistent data and triggers a Wrangler warning.

### Restart local Wrangler after alarm code changes

Durable Object alarm methods may fail after hot reload under `wrangler dev`. Restart the dev process after editing code when testing alarms.

### Dashboard preview requires a class export and a binding

The dashboard editor preview can call a Durable Object only when the Worker being previewed both exports the class and binds to it.

### Wrangler reports bundle sizes and local startup CPU

*Attribution: `2026-07-09-2026-07-31`.*

Starting in Wrangler 4.116.0, `wrangler check startup` reports raw and gzip-compressed Worker bundle sizes and prints a local CPU summary with sampled, active, garbage collection, and idle time. For authoritative startup timing, deploy the Worker or upload a version.

## Tracing, logs, and Preview profiles

### Enabling logs and WebSocket request log delivery

Enabling `wrangler tail` or dashboard logs requires a software update that can replace a running Durable Object.

`wrangler tail` emits logs for requests upgraded to WebSockets when the connection closes.

### JavaScript RPC traces span Durable Object calls

*Attribution: `2026-09-cloudflare-durable-objects-release-notes`.*

Workers traces follow JavaScript RPC calls into Durable Objects, with caller-side session spans grouping calls that reuse a session and individual spans showing method calls, callee invocations, nested calls, and callbacks. Enable tracing in `wrangler.toml` to collect these spans automatically.

```toml
[observability.traces]
enabled = true
```

### CPU and heap profiles for Worker Previews

*Attribution: `2026-11-cloudflare-durable-objects-release-notes`.*

Send traffic to a Preview and capture a CPU or heap profile for one of its deployments. Each Preview has its own Durable Object namespaces, so use an object ID from that Preview when profiling a single object.

```sh
cf previews deployments profile latest \
  --worker my-worker --preview my-preview \
  --duration-ms 5000 --profile-type cpu > preview-cpu.pprof
```

For API access, send `{"duration_ms": 5000, "profile_type": "cpu"}` in a `POST` to `/client/v4/accounts/{account_id}/workers/workers/{worker_id}/previews/{preview_id}/deployments/latest/profile`. In the dashboard, open the Preview's **Observability** tab, switch to **Flamegraph**, select the profile type and deployment, and choose **Capture profile**.
