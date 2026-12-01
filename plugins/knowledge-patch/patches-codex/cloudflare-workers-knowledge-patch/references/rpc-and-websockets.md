# RPC and WebSockets

## Bindings and RPC ownership

### Loopback bindings

(2025)

`enable_ctx_exports` (2025-11-17) adds automatically configured loopback bindings through `ctx.exports` for top-level `WorkerEntrypoint` exports and Durable Object namespaces defined in the same Worker. Opt out with `disable_ctx_exports`.

### RPC binding method detection

(compatibility-flags)

With `rpc` (2024-04-03), service bindings and Durable Object stubs appear to implement arbitrary method names. Checking for a method's presence can therefore misclassify a binding. Opt out with `no_rpc`.

### Legacy fetcher helpers

(compatibility-flags)

`fetcher_no_get_put_delete` (2024-03-26) removes the built-in `get()`, `put()`, and `delete()` wrappers from service bindings and Durable Object stubs, freeing those names for RPC methods. Set `fetcher_has_get_put_delete` if legacy code calls the wrappers.

### RPC parameter stub ownership

(2026)

`rpc_params_dup_stubs` (2026-01-20) duplicates stubs passed as RPC parameters and leaves the sender's stub usable. The callee's parameter copy is disposed when the call returns, so call `stub.dup()` in the callee to keep it for later. Use `rpc_params_transfer_stubs` to restore ownership transfer.

### Remote class instances and properties

(rpc)

RPC accepts instances of custom classes that extend `RpcTarget` and gives the recipient a stub to the original instance. Await a stub's property to trigger a remote read of its current value.

```js
using counter = await env.COUNTER_SERVICE.getCounter();
const count = await counter.value;
```

### Nested promise pipelining

(rpc)

An RPC call returns a thenable that lets you call a method on a nested result before the initial call resolves. If the initial call throws, the pipelined call fails with the same exception.

```js
// foo() returns an object shaped like { bar: { baz: () => "qux" } }.
using result = env.MY_SERVICE.foo();
const value = await result.bar.baz();
```

### Byte-stream transfer

(rpc)

Use byte-oriented `ReadableStream` or `WritableStream` values, or send a `Request` or `Response`, to stream data beyond the serialized RPC message limit. Sending transfers ownership of the stream, so use `stream.tee()` for a readable stream or `.clone()` for a request or response if the sender also needs to read it.

```js
const stream = new ReadableStream({
  type: "bytes",
  start(controller) {
    controller.enqueue(new Uint8Array([1, 2, 3]));
    controller.close();
  },
});
await env.SINK.write(stream);
```

### Forwarding stubs between Workers

(rpc)

Pass a stub received from one Worker to another Worker as an RPC argument. Calls on the forwarded stub go through the introducing Worker back to the original target, and the proxy lasts only until the Workers' execution contexts end.

```js
using counter = env.COUNTER_SERVICE.getCounter();
await env.ANOTHER_SERVICE.useCounter(counter);
```

### Smart Placement for service binding RPC

(rpc)

An RPC call through a service binding runs the target Worker on the caller's machine even when the target has Smart Placement enabled.

### RPC and WebSocket limits

(2025)

JavaScript RPC messages can be up to 32 MiB from 2025-04-14. The WebSocket message limit rose from 1 MiB to 32 MiB on 2025-10-25.

## Python interoperability and callable values

### RPC between Python and JavaScript Workers

(2026-07-30-2026-08-14)

Service bindings support calls in both directions. Pyodide converts structured-cloneable arguments and results, and exceptions propagate to the caller. A Python Worker can call a named JavaScript entrypoint through `self.env`, and a JavaScript Worker can call methods on a Python `Default(WorkerEntrypoint)` through `env` with the binding's `entrypoint` omitted.

```js
// JavaScript Worker named ts-rpc-server
import { WorkerEntrypoint } from "cloudflare:workers";

export class RpcService extends WorkerEntrypoint {
  async add(a, b) { return a + b; }
}
```

```jsonc
// Python Worker's wrangler.jsonc
{ "services": [{ "binding": "RPC", "service": "ts-rpc-server", "entrypoint": "RpcService" }] }
```

```python
from workers import Response, WorkerEntrypoint

class Default(WorkerEntrypoint):
    async def fetch(self, request):
        result = await self.env.RPC.add(42, 144)
        return Response.json({"result": result})
```

### Callable RPC values

(rpc-update-2)

RPC methods can take functions as arguments or return them as callable stubs. Awaiting a call on the stub runs the function in the Worker that supplied it, so a returned Python closure can keep state across calls.

```python
# Counter service
from workers import WorkerEntrypoint

class Default(WorkerEntrypoint):
    async def new_counter(self):
        value = 0

        def increment(amount):
            nonlocal value
            value += amount
            return value

        return increment
```

```python
# Calling Worker with a COUNTER_SERVICE binding
counter = await self.env.COUNTER_SERVICE.new_counter()
await counter(2)  # 2
await counter(3)  # 5
```

### Pipelining and forwarding from Python

(rpc-update-2)

A Python service binding lets you call methods on a pending RPC result by awaiting only the final call. You can also pass the pending result directly to another binding when it needs the eventual stub.

```python
pending_counter = self.env.COUNTER_SERVICE.get_counter()
await pending_counter.increment(2)

pending_counter = self.env.COUNTER_SERVICE.get_counter()
await self.env.ANOTHER_SERVICE.use_counter(pending_counter)
```

## WebSocket close, payload, and compression behavior

### WebSocket close reason length

(2026)

`websocket_close_reason_byte_limit` (2026-03-03) makes `close()` throw a `SyntaxError` DOMException for reasons longer than 123 UTF-8 bytes. Opt out with `no_websocket_close_reason_byte_limit`.

### WebSocket close handshake

(2026)

`web_socket_auto_reply_to_close` (2026-03-10) replies to a peer's Close frame and sets `readyState` to `CLOSED` before the `close` event. Use `web_socket_manual_reply_to_close` for the previous default, or call `accept({ allowHalfOpen: true })` on a socket that needs to coordinate closing both sides of a proxy. For outbound half-open sockets, use a Fetch upgrade and accept the returned socket.

```js
const response = await fetch("https://example.com", {
  headers: { Upgrade: "websocket" },
});
const ws = response.webSocket;
if (!ws) throw new Error("WebSocket upgrade failed");
ws.accept({ allowHalfOpen: true });
```

### WebSocket binary message type

(2026)

`websocket_standard_binary_type` (2026-03-17) defaults `binaryType` to `"blob"`. Set `ws.binaryType = "arraybuffer"` before accepting a socket, or set `no_websocket_standard_binary_type` to keep the previous default across the Worker. Hibernatable Durable Object `webSocketMessage` handlers still receive binary messages as `ArrayBuffer`.

### WebSocket compression

(compatibility-flags)

`web_socket_compression` (2023-08-15) enables inbound and outbound compression, with `new WebSocket(url)` offering `permessage-deflate` automatically. For a Fetch upgrade, pass the request header `Sec-WebSocket-Extensions: permessage-deflate`. Opt out with `no_web_socket_compression`.

### WebSocket client exceptions

(runtime-changelog)

Since 2025-04-03, WebSocket client failures surface as JavaScript exceptions that Worker code can handle.

## TCP connections and Container relays

### TCP socket connection readiness

(runtime-changelog)

Await `socket.opened` to wait for the TCP connection to open. Closing a TCP socket's writable stream also waits for the connection to open before the close promise resolves.

### Inbound TCP and bidirectional gRPC

(2026-11-cloudflare-workers-release-notes)

In the public beta, a Worker-origin Spectrum application delivers inbound TCP sockets to the Worker's `connect(socket, env)` handler. A Worker can relay the socket to a bound Durable Object's `connect(socket)` handler through `stub.connect(address, options)`, and the object can connect to its running Container through `this.ctx.container.getTcpPort(port).connect(address, options)`. For bidirectional gRPC, preserve half-closes with `allowHalfOpen: true`, await `opened` before piping traffic both ways, and pass encrypted bytes through with `secureTransport: "off"` so the Container terminates TLS and serves HTTP/2. Pro and Business zones without Spectrum Enterprise can configure one Worker-origin application on one TCP port per zone. Enterprise zones need Spectrum Enterprise.

## Durable Objects, Workflows, Queues, and Containers

### Durable Object namespaces and deployment behavior

#### SQLite required for new Durable Object namespaces

(product-changelog)

Accounts without an existing KV-backed namespace must use `new_sqlite_classes` for new namespaces. A `new_classes` migration fails on those accounts, and SQLite-backed objects also support the key-value storage API.

```toml
[[migrations]]
tag = "v1"
new_sqlite_classes = ["MyDurableObject"]
```

#### Durable Object code updates during deploys

(2026-10-cloudflare-workers-release-notes; runtime-changelog)

WebSockets handled directly by Workers survive Worker updates.

Since October 30, 2026, an active Durable Object can keep running its previous code for up to 300 seconds by default while it waits to hibernate. Deferral is best effort. Hibernation API WebSockets can stay connected when the object hibernates before adopting the update. A code update that resets the object can disconnect its attached WebSockets.

```toml
[durable_objects.code_update_strategy]
mode = "deferred"
max_delay = 60
```

Set `max_delay` in seconds from `0` to `86400` with millisecond precision, or set `mode = "immediate"`. For a single deployment, use `wrangler versions deploy <VERSION_ID>@100% --durable-objects-code-update-mode immediate`. The same flag accepts `deferred <duration>`.

#### Durable Object deployment traffic

(product-changelog)

Open **Workers & Pages > Durable Objects**, select a namespace, and open **Deployments** to see live versions and their observed and configured traffic shares. The configured split assigns versions to individual objects, so version pinning and uneven request volumes can make the observed share differ. Promote, roll back, or change the split from the backing Worker's **Deployments** tab.

#### Durable Object namespace storage chart

(product-changelog)

The **Total storage** chart for a SQLite-backed namespace reports the maximum total storage recorded in each hour. It aggregates all objects in the namespace.

#### Dynamic Worker concurrency in Durable Objects

(product-changelog)

A Durable Object can have requests in flight to ten distinct Dynamic Workers across all concurrent requests to that object. The limit for other Workers is four per request, and multiple in-flight calls to the same Dynamic Worker count as one.

### Durable Object errors and retries

#### Durable Object RPC errors

(runtime-changelog)

Exceptions propagated from JavaScript RPC calls to Durable Objects include the `.remote` property. A propagated internal Durable Object error may have `retryable: true` for a likely transient failure or `overloaded: true` for overload.

#### Automatic retries for Durable Object calls

(2026-11-cloudflare-workers-release-notes)

The runtime retries transient failures on Durable Object `fetch()` and RPC calls up to four times, starting retries within 10 seconds of the initial call. Exceptions from the object's code and errors marked `.overloaded` are excluded. If delivery is uncertain, retries are deduplicated unless you opt an idempotent method into possible repeat execution with `retryable()`.

With Wrangler 4.158.0 or later, mark the method in the class's static block with `retryable(this.prototype.setQuantity)`, importing `retryable` from `cloudflare:durable-objects`. Set per-stub limits with `get()` or `getByName()`, for example `env.CART.getByName("user-123", { retry: { maxRetries: 1, timeoutMs: 2000 } })`. Valid ranges are 0–10 retries and 500–60,000 ms. Set `maxRetries: 0` if an existing caller-side retry loop should handle all attempts.

### Workflow validation, errors, location, and concurrency

#### Workflow entrypoint validation

(compatibility-flags)

`enable_validate_workflow_entrypoint` (2025-09-20) validates Workflow entrypoints at upload time. Opt out with `disable_validate_workflow_entrypoint`.

#### Workflow non-retryable errors

(compatibility-flags)

`workflows_preserve_non_retryable_error_message` (2026-05-14) preserves the `message` and `name` of a `NonRetryableError` thrown by a Workflow step. Use `workflows_replace_non_retryable_error_message` to restore the generic termination message.

#### Workflow jurisdictions

(2026-10-cloudflare-workers-release-notes)

With Wrangler 4.152.0 or later, set `jurisdiction` on a `workflows` binding or a Workflow declared in `exports` to restrict where its instances run and store data. Supported values are `eu`, `us`, and `fedramp`. The jurisdiction is fixed at creation. Both `wrangler deploy` and `wrangler versions upload` stop before upload if the configured jurisdiction differs from the existing Workflow's.

```toml
[[workflows]]
name = "my-workflow"
binding = "MY_WORKFLOW"
class_name = "MyWorkflow"
jurisdiction = "eu"
```

#### Per-Workflow concurrency

(2026-11-cloudflare-workers-release-notes)

In Wrangler 4.127.0 or later, set a positive `concurrency.limit` at or below your account limit on a `workflows` binding or a Workflow declared in `exports`, then redeploy. Excess instances queue until a running instance finishes or enters the waiting state, and lowering the limit lets already running instances continue.

```toml
[[workflows]]
name = "my-workflow"
binding = "MY_WORKFLOW"
class_name = "MyWorkflow"
concurrency = { limit = 10 }
```

### Queues and Container processes

#### Queue operation errors

(compatibility-flags)

`queue_expose_error_codes` (2026-03-12) includes error codes and causes in Queue operation errors for programmatic handling. Opt out with `no_queue_expose_error_codes`.

#### Queue acknowledgment timing

(compatibility-flags)

Set `compatibility_flags = ["queue_consumer_no_wait_for_wait_until"]` in `wrangler.toml` to acknowledge a batch when the consumer handler finishes. Promises passed to `ctx.waitUntil()` can continue running after acknowledgment and still extend the consumer Worker's lifetime.

#### Container PID namespaces

(compatibility-flags)

`containers_pid_namespace` (2026-04-01) gives each container an isolated PID namespace and runs its `ENTRYPOINT` as PID 1. Set `no_containers_pid_namespace` to share the VM's PID namespace.
