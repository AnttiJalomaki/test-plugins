# Identity and placement

## Object names and serialized IDs

### Named IDs expose the name inside the object

Attribution: `2026`.

`this.ctx.id.name` exposes the name passed to `idFromName()` or `getByName()`, including when the alarm handler runs. It is `undefined` for IDs created with `newUniqueId()`, for access through `idFromString()`, or for names longer than 1,024 bytes.

### Restore serialized IDs through their original namespace

`idFromString()` throws synchronously if the string is invalid or the ID came from another namespace. Parse the stored ID with a binding to the namespace that generated it before calling `get()`.

```js
function roomStubFromStoredId(env, storedId) {
  return env.ROOMS.get(env.ROOMS.idFromString(storedId));
}
```

### Look up a named stub in Python

Call the camel-case `getByName()` method on the namespace binding in `self.env` from a `WorkerEntrypoint` handler.

```python
stub = self.env.ROOMS.getByName("general")
```

## Jurisdictions and placement hints

### US jurisdiction for compute and storage

Attribution: `2026`.

The `us` jurisdiction keeps the object's execution and persisted data in the United States. Calling Workers can access the object from anywhere.

```js
const stub = env.ROOMS.jurisdiction("us").getByName("general");
```

### Jurisdiction-scoped IDs

The same name produces distinct IDs in different jurisdictions and in the unscoped namespace. An unscoped namespace can open a scoped ID, while a namespace scoped to a different jurisdiction raises an error.

```js
const euRooms = env.ROOMS.jurisdiction("eu");
const euId = euRooms.idFromName("general");
const stub = env.ROOMS.get(euId);
```

### Read the jurisdiction inside a Durable Object

Inside the object, read `this.ctx.id.jurisdiction`. The value survives a `toString()` and `idFromString()` round trip and is available in `alarm()` for alarms scheduled on or after 2026-03-15.

### Scope a randomly generated ID to a jurisdiction

Pass `{ jurisdiction }` to `newUniqueId()` to scope a single random ID. Prefer calling `newUniqueId()` on a namespace scoped with `jurisdiction()`. The `fedramp` jurisdiction selects FedRAMP-Moderate data centers.

```js
const id = env.ROOMS.newUniqueId({ jurisdiction: "fedramp" });
```

### Object ID logging outside the jurisdiction

A Durable Object ID can appear in billing and debugging logs outside the object's configured jurisdiction.

### Pass a placement hint when looking up a name

`getByName(name, { locationHint })` accepts a best-effort hint for the named object's initial placement.

```js
const stub = env.ROOMS.getByName("regional-room", { locationHint: "weur" });
```

### Narrower Asia-Pacific placement hints

Pass `apac-ne` for Northeast Asia-Pacific or `apac-se` for Southeast Asia-Pacific as the `locationHint` on the first `get()` for an object. Use `apac` for general Asia-Pacific placement.

```js
const id = env.ROOMS.idFromName("regional-room");
const stub = env.ROOMS.get(id, { locationHint: "apac-ne" });
```

### Fallback regions for placement hints

The `sam`, `afr`, and `me` hints currently place new objects in nearby supported regions. For example, `sam` places objects in Eastern North America.

## Route requests and configure calls

### Loopback bindings inside Durable Objects

`this.ctx.exports` provides loopback bindings to the Worker's own top-level exports, just like `ExecutionContext.exports`. For example, an object can call the Worker's default fetch handler through the default export binding.

```js
return this.ctx.exports.default.fetch(request);
```

### Request routing with the Actors SDK

Use `handler(MyActor)` as the Worker module's default export to route requests to an object named `"default"`. Override the actor's static `nameFromRequest()` to choose a name from each request and read the selected name through `this.identifier`.

```ts
export class RoomActor extends Actor<Env> {
  static nameFromRequest(request: Request): string {
    return new URL(request.url).searchParams.get("room") ?? "default";
  }

  async fetch(): Promise<Response> {
    return new Response(this.identifier);
  }
}

export default handler(RoomActor);
```

### Automatic retries for Durable Object calls

Attribution: `2026-11-cloudflare-durable-objects-release-notes`.

The runtime automatically retries eligible delivery failures for `fetch()` and RPC calls from Workers or other Durable Objects. By default it starts up to four retries within 10 seconds of the initial attempt, and skips exceptions thrown by the object and errors with `.overloaded` set to `true`.

If delivery is uncertain, the runtime retries and the object rejects the retry if the first attempt arrived. Mark an idempotent method with `retryable()` to let it execute again in that case.

```js
import { DurableObject } from "cloudflare:workers";
import { retryable } from "cloudflare:durable-objects";

export class Cart extends DurableObject {
  static {
    retryable(this.prototype.setQuantity);
  }

  async setQuantity(itemId, quantity) {
    await this.ctx.storage.put(itemId, quantity);
  }
}
```

With Wrangler 4.158.0 or later, use `retryable()` and pass `retry` to `get()` or `getByName()` to configure a stub. Set `maxRetries` from 0 to 10 and `timeoutMs` from 500 to 60,000. Set `maxRetries: 0` to disable runtime retries when your caller handles them.

```js
const cart = env.CART.getByName("user-123", {
  retry: { maxRetries: 1, timeoutMs: 2000 },
});
```

## Forward TCP to a Container

### Forward inbound TCP to a Container

Attribution: `2026-11-cloudflare-durable-objects-release-notes`.

In public beta, Spectrum delivers TCP connections to a Worker's `connect(socket, env)` handler. Worker-origin applications are available on Pro and Business zones and on Enterprise zones with Spectrum Enterprise. Without Spectrum Enterprise, Pro and Business zones get one Worker-origin application on one TCP port per zone.

Call `connect()` on the Durable Object stub to reach its socket handler, then open a socket to the running Container. `allowHalfOpen: true` preserves TCP half-closes, and the Container terminates TLS and handles bidirectional gRPC.

```js
import { DurableObject } from "cloudflare:workers";

const options = { allowHalfOpen: true, secureTransport: "off" };

async function relay(incoming, outgoing) {
  try {
    await outgoing.opened;
    await Promise.all([
      incoming.readable.pipeTo(outgoing.writable),
      outgoing.readable.pipeTo(incoming.writable),
    ]);
  } finally {
    await Promise.allSettled([incoming.close(), outgoing.close()]);
  }
}

export default {
  async connect(socket, env) {
    const stub = env.GRPC_CONTAINER.getByName("grpc-demo");
    await relay(socket, stub.connect("grpc-container:50051", options));
  },
};

export class GrpcContainer extends DurableObject {
  async connect(socket) {
    const port = this.ctx.container.getTcpPort(50051);
    await relay(socket, port.connect("10.0.0.1:50051", options));
  }
}
```
