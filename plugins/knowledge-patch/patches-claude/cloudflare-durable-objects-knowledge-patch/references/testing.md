# Testing Durable Objects

## Workers test integration dependencies and bindings

### Vitest dependency for Durable Object tests

Install Vitest 4.1 or a compatible 4.x version with the Workers test integration.

```sh
npm i -D vitest@^4.1.0 @cloudflare/vitest-pool-workers
```

### Type the test environment bindings

Set `moduleResolution` to `bundler` and include `@cloudflare/vitest-pool-workers/types` in the test TypeScript configuration's `compilerOptions.types`. Include the generated Worker declarations and augment `ProvidedEnv` in `cloudflare:workers` with the Worker's binding interface.

```ts
// test/env.d.ts
import type { Env } from "../src/index";

declare module "cloudflare:workers" {
  interface ProvidedEnv extends Env {}
}
```

## Workers Vitest plugin setup

### Workers Vitest plugin dependency and types

Install `@cloudflare/vitest-plugin` for the `cloudflareTest()` setup. In `test/tsconfig.json`, include `@cloudflare/vitest-plugin/types` in `compilerOptions.types`.

```sh
npm i -D @cloudflare/vitest-plugin
```

### Workers Vitest plugin configuration

Register `cloudflareTest()` from `@cloudflare/vitest-plugin` in `vitest.config.ts` and point it at the Wrangler configuration. In test files, import `env` from `cloudflare:workers` and Durable Object test helpers from `cloudflare:test`.

```ts
import { cloudflareTest } from "@cloudflare/vitest-plugin";
import { defineConfig } from "vitest/config";

export default defineConfig({
  plugins: [cloudflareTest({ wrangler: { configPath: "./wrangler.jsonc" } })],
});
```

## Requests, storage, and object IDs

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

## Eviction and alarms

### Evict objects and reset instance state

Attribution: `2026`.

Starting with `@cloudflare/vitest-pool-workers` 0.16.20, `cloudflare:test` can evict an object by stub or evict all running objects in evictable namespaces. WebSockets hibernate by default during eviction, and `webSockets: "close"` closes them.

```ts
import { evictDurableObject, evictAllDurableObjects } from "cloudflare:test";

await evictDurableObject(stub, { webSockets: "close" });
await evictAllDurableObjects();
```

Test-triggered eviction waits up to 30 seconds for in-flight requests to drain. The next call through the same stub uses a fresh instance with its persisted storage intact.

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

### Restart local Wrangler after alarm code changes

Durable Object alarm methods may fail after hot reload under `wrangler dev`. Restart the dev process after editing code when testing alarms.
