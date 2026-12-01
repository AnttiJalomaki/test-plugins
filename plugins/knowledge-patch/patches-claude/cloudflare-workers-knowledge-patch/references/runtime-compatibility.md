# Runtime compatibility

## Requests, redirects, routing, and cancellation

### Incoming request cancellation (batch `2025`, `2026-11-cloudflare-workers-release-notes`)

`enable_request_signal` (2025-05-22) exposes client cancellation as an `abort` event on the incoming `request.signal`. Starting at compatibility date `2026-11-17`, incoming signals receive client disconnection events by default. Use `disable_request_signal` to opt out.

`request_signal_passthrough` (2025-05-05) separately propagates that signal when forwarding with `fetch(request)`, and `no_request_signal_passthrough` disables propagation. Pass `{ signal: request.signal }` to an outbound `fetch()` to explicitly cancel it when the client disconnects.

### Iterable request and response bodies (batch `2026`)

`fetch_iterable_type_support` (2026-02-19) streams synchronous and asynchronous iterables passed as `Request` or `Response` bodies, so explicitly stringify arrays if callers relied on their comma-separated text. The companion flag `fetch_iterable_type_support_override_adjustment` applies when iterable support is enabled with a compatibility date after 2026-01-15 and stringifies synchronous iterables with a custom `toString` or `Symbol.toPrimitive`. The opt-outs are `no_fetch_iterable_type_support` and `no_fetch_iterable_type_support_override_adjustment`, respectively.

### Rejecting Fetch redirects (batch `2026-11-cloudflare-workers-release-notes`)

Workers support `redirect: "error"` in `fetch()` and `new Request()` at compatibility date `2026-12-22` or later. Add `fetch_redirect_error` to opt in earlier or `no_fetch_redirect_error` to opt out. With this mode, 301, 302, 303, 307, and 308 responses raise a `TypeError` even without a `Location` header, while other 3xx responses resolve normally. A URL input defaults to `follow`, an existing Request preserves its redirect mode unless overridden, and incoming requests use `manual`.

```js
await fetch("https://api.example.com/data", { redirect: "error" });
```

### Authorization on cross-origin redirects (batch `2025`)

`strip_authorization_on_cross_origin_redirect` (2025-09-01) strips `Authorization` when Fetch follows a redirect to another origin. `retain_authorization_on_cross_origin_redirect` preserves the old forwarding behavior.

### HTTP method normalization

`upper_case_all_http_methods` (2024-10-14) uppercases method names before parsing, so `patch` is accepted as `PATCH`. Set `no_upper_case_all_http_methods` to restore the standard normalization rules.

### Standard URL parsing in Fetch

`fetch_standard_url` defaults on from compatibility date `2024-06-03`. It applies the WHATWG URL parser to URLs passed to `fetch()` and `new Request()` and to URLs followed during redirects.

### Custom subrequest ports

`allow_custom_ports` (2024-09-02) honors explicit ports in subrequest URLs for `fetch()` and `new WebSocket()`. For proxied destinations, unsupported ports are ignored. Use `ignore_custom_ports` to restore legacy behavior.

### Same-zone Fetch routing

Opt in with `global_fetch_strictly_public` to send global `fetch()` subrequests through public routing, where a same-zone URL can invoke a Worker again. `global_fetch_private_origin` sends same-zone subrequests directly to the zone's origin.

### Workers subrequest context on BYOIP (batch `2026-10-cloudflare-workers-release-notes`)

Subrequests to proxied Bring Your Own IP (BYOIP) hostnames preserve the `CF-Worker` header and the `cf.worker.upstream_zone` rules field. Destination-zone Bot Management fields, including bot scores and JA3/JA4 fingerprints, reflect the original client connection. Cross-zone subrequests set `CF-Connecting-IP` to `2a06:98c0:3600::103`. Same-zone subrequests continue to expose the client IP in that header.

### Client disconnects during response streaming

Writes to an HTTP response body fail with an exception when the client has disconnected. Catch the failure around awaited writes if the producer needs to clean up.

### TLS client metadata

`request.cf` can expose the TLS client hello length as `tlsClientHelloLength` and the client random value as `tlsClientRandom`.

## Caching and origin variants

### Fetch cache precedence

`request_cf_overrides_cache_rules` (2025-04-02) gives Fetch subrequest settings such as `cf.cacheEverything` and `cf.cacheTtl` precedence over Cache Rules. Set `no_request_cf_overrides_cache_rules` to retain the earlier precedence.

### Cache API precedence (batch `2025`)

From 2025-05-19, `cache_api_request_cf_overrides_cache_rules` gives a Cache API request's `cf` settings precedence over Cache Rules for user-owned or grey-clouded sites. Opt out with `no_cache_api_request_cf_overrides_cache_rules`.

### Fetch revalidation (batch `2025`)

With `cache_no_cache_enabled` (2025-08-07), `fetch(url, { cache: "no-cache" })` sends `Pragma: no-cache` and `Cache-Control: no-cache` and forces cache revalidation even for fresh hits on origins outside the platform. This mode throws a `TypeError` if `cache_no_cache_disabled` or `cache_option_disabled` applies.

### Per-request Vary cache policy (batch `2026`)

Use `cf.vary` on a Fetch subrequest to control caching for origin responses with a `Vary` header. This example normalizes `Accept` and `Accept-Language` variants and bypasses caching for other `Vary` headers by default.

```js
export default {
  fetch(request) {
    return fetch(request, {
      cf: {
        vary: {
          default: { action: "bypass" },
          headers: {
            accept: { action: "normalize", media_types: ["text/html", "application/json"] },
            "accept-language": { action: "normalize", languages: ["en", "fr"] },
          },
        },
      },
    });
  },
};
```

### Cache API aggregate upload limit

Cache API `put()` can upload beyond the former aggregate data cap per request. Size uploads according to the other Cache API limits.

## Streams, encodings, and body conversions

### UTF-8 BOM in stream text (batch `2026`)

`strip_bom_in_read_all_text` (2026-01-13) strips a leading UTF-8 BOM from stream `readAllText()`. Opt out with `do_not_strip_bom_in_read_all_text`.

### UTF-16LE surrogate replacement (batch `2026`)

`text_decoder_replace_surrogates` (2026-02-24) makes UTF-16LE `TextDecoder` replace lone surrogates with U+FFFD. Opt out with `disable_text_decoder_replace_surrogates`.

### CJK text decoding

`text_decoder_cjk_decoder` (2026-03-03) changes CJK encoding mappings and Big5 lead-byte handling in `TextDecoder`. Use `disable_text_decoder_cjk_decoder` to retain the earlier decoding behavior.

### Encoding stream backpressure (batch `2026`)

`encoder_stream_spec_compliant_backpressure` (2026-03-24) gives `TextEncoderStream` and `TextDecoderStream` a readable high water mark of zero, so a write waits for a reader to pull. Opt out with `no_encoder_stream_spec_compliant_backpressure`.

### WritableStream writer locks (batch `2026`)

`writable_stream_spec_compliant_writer` (2026-03-24) brings `WritableStream` writer locking and release into line with the Streams Standard. Opt out with `no_writable_stream_spec_compliant_writer`.

### TransformStream backpressure

`fixup-transform-stream-backpressure` (2024-12-16) keeps backpressure working after the first write. Set `original-transform-stream-backpressure` if existing code depends on the earlier behavior.

### WritableStream abort and pending writes

For the original `WritableStream` implementation, `internal_writable_stream_abort_clears_queue` (2024-09-02) makes `abort()` immediately clear pending writes even after the consumer stops reading. Opt out with `internal_writable_stream_abort_does_not_clear_queue`.

### Final BYOB read

`internal_stream_byob_return_view` (2024-05-13) makes the final BYOB `read()` return `done: true` and an empty view backed by the supplied buffer's memory. Set `internal_stream_byob_return_undefined` to keep receiving `undefined` as the final value.

### Backpressure in pass-through streams

Pass a writable queuing strategy, for example `new IdentityTransformStream({ highWaterMark: 1024 })`, to set the backpressure threshold. `FixedLengthStream` also supports `highWaterMark`, and writers can use `desiredSize` and `ready` to respond to backpressure.

### Brotli request bodies

Enable `brotli_content_encoding` for runtime compression and decompression of Brotli-encoded request bodies.

### Strict decompression checks

`strict_compression_checks` enables additional error checking in `DecompressionStream`.

### DigestStream byte counts

Read `digestStream.bytesWritten` to get the number of bytes written into a `DigestStream`.

### MIME types for Fetch body blobs

`blob_standard_mime_type` makes conversion of a Fetch body to a `Blob` extract its MIME type correctly from the `Content-Type` header.

## Events, contexts, and language APIs

### URLPattern conformance (batch `2025`)

`urlpattern_standard` introduces the standard implementation from 2025-05-01. Use `urlpattern_original` if an existing pattern depends on the earlier behavior.

### URLSearchParams value filters

With `urlsearchparams_delete_has_value_arg` and `url_standard` enabled, a second argument to `URLSearchParams.delete()` or `.has()` limits the operation to entries with that value. For example, `params.delete("tag", "old")` removes only matching name-value pairs.

### Finalization callbacks (batch `2025`)

`enable_weak_ref` (2025-05-05) enables `WeakRef` and `FinalizationRegistry`. A finalizer can run after its handler completes or be skipped altogether, and it has no request context for I/O or tail events.

### Fresh handler contexts (batch `2025`)

Since 2025-05-27, each event gets a fresh `ctx` at every compatibility date. `nonclass_entrypoint_reuses_ctx_across_invocations` restores the previous behavior for non-class entrypoints.

### Request-bound AsyncLocalStorage snapshots (batch `2025`)

From 2025-06-16, `bind_asynclocalstorage_snapshot_to_request` causes snapshot-bound functions to throw if called outside the request that created them. The opt-out is `do_not_bind_asynclocalstorage_snapshot_to`.

### Cross-request promise resolution

`handle_cross_request_promise_resolution` (2024-10-14) schedules promise continuations in their original request context. If that context has already ended, Workers drop the continuation and log a warning.

### Evaluation during startup (batch `2025`)

`allow_eval_during_startup` (2025-06-01) allows `eval()` and `new Function()` during Worker startup. `disallow_eval_during_startup` makes these calls throw at startup.

### Import attributes (batch `2025`)

From 2025-06-16, `throw_on_unrecognized_import_assertion` rejects unknown import attributes. Use `ignore_unrecognized_import_assertion` to retain the earlier behavior.

### Event listener receiver (batch `2025`)

From 2025-08-01, `set_event_target_this` gives ordinary event listeners the dispatching `EventTarget` as `this`. With `no_set_event_target_this`, the receiver is `undefined`.

### Unhandled rejections and microtasks (batch `2026`)

`unhandled_rejection_after_microtask_checkpoint` (2026-03-03) runs `unhandledrejection` processing after the microtask checkpoint, giving later microtasks in the checkpoint time to attach a rejection handler. Opt out with `no_unhandled_rejection_after_microtask_checkpoint`.

### Error serialization (batch `2026`)

`enhanced_error_serialization` (2026-04-21) extends `structuredClone()` and V8 serialization to more error types and preserves own error properties. Deserialization drops the original stack by default. Opt out with `legacy_error_serialization`.

### Optional runtime object fields (batch `2025`)

With `enable_fast_jsg_struct` (2025-12-03), some runtime API objects include optional fields with the value `undefined`. Use `obj.key !== undefined` when checking for a value, because `Object.hasOwn(obj, "key")` can now return true for those fields.

### Global message channels

`expose_global_message_channel` (2025-08-15) exposes the `MessageChannel` and `MessagePort` constructors globally. Use `no_expose_global_message_channel` to hide them.

### Navigator language

`enable_navigator_language` (2025-05-19) exposes `navigator.language` with a fixed value of `en`. Set `disable_navigator_language` to hide the property.

### Strict event conformance

Opt in with `pedantic_wpt` to apply stricter Web Platform Tests behavior to `Event` and `EventTarget`. There is no default enable date.

### Typed array support

Workers supports `Float16Array` since 2025-05-22 and base64 and hex operations on `Uint8Array` since 2025-08-21. For example, `Uint8Array.fromBase64("AQI=").toHex()` returns `"0102"`.

### Custom thenables in runtime APIs

Enable `unwrap_custom_thenables` to pass custom thenables to runtime APIs such as `ctx.waitUntil()` that expect a promise.

### Native sendBeacon

Workers exposes `navigator.sendBeacon(url, data)` for sending a beacon from a Worker.

### Temporal compatibility gate (batch `2026-11-cloudflare-workers-release-notes`)

Enable the global `Temporal` API with the `temporal` compatibility flag or compatibility date `2026-12-01` or later.

### Web File System availability

Workers added the Web File System APIs on 2025-09-11, alongside the introduction of the Node.js filesystem API.

### Strict Web Crypto checks

`strict_crypto_checks` enables additional error and security checks in the Web Crypto API.

### RSA public exponent type

Enable `crypto_preserve_public_exponent` to preserve the standard `Uint8Array` type for an RSA key's `algorithm.publicExponent`.

### Edge Side Includes in HTMLRewriter

Set `compatibility_flags = ["html_rewriter_treats_esi_include_as_void_tag"]` in `wrangler.toml` to make `HTMLRewriter` parse `<esi:include>` and `<esi:comment>` as void elements.

### Native EventSource

Workers supports the standard `EventSource` API for opening an outbound server-sent events connection.

## Python startup and handlers

### Python package startup files

`python_process_pth_files` (2026-05-26) processes `.pth` files in `python_modules/` at startup so packages can extend `sys.path` or register import hooks. This requires `workers-py` 1.1.3 or later. Opt out with `disable_python_process_pth_files`.

### Python handler entrypoints

`python_no_global_handlers` (2025-08-14) requires Python Worker handlers to be methods on the default entrypoint class. Use `disable_python_no_global_handlers` to retain module-level handlers.

## Email, queues, and scheduled work

### Forwarded email headers (batch `2025`)

`set_forwardable_email_full_headers` (2025-08-01) makes email Workers receive full values for headers such as `To` and `Cc`. Use `set_forwardable_email_single_headers` to retain single-value behavior.

### Multiple email recipients

The SendEmail builder accepts arrays of addresses in `to`, `cc`, and `bcc`. The 2026-05-13 fix resolved the `Invalid email address` errors that those arrays could trigger.

### Queue operation errors

`queue_expose_error_codes` (2026-03-12) includes error codes and causes in Queue operation errors for programmatic handling. Opt out with `no_queue_expose_error_codes`.

### Queue acknowledgment timing

Set `compatibility_flags = ["queue_consumer_no_wait_for_wait_until"]` in `wrangler.toml` to acknowledge a batch when the consumer handler finishes. Promises passed to `ctx.waitUntil()` can continue running after acknowledgment and still extend the consumer Worker's lifetime.

### Cron Trigger limits

A Worker can have more than three Cron Triggers. The limit applies to the account's total across all Workers.

## Dynamic Workers and placement

### Unnamed Dynamic Workers (batch `2025`)

From 2025-12-19, a Dynamic Worker can be created with `null` as its name.

### Dynamic Worker limits (batch `2026`)

From 2026-04-17, you can pass custom limits when creating a Dynamic Worker.

### Dynamic Worker concurrency in Durable Objects

A Durable Object can have requests in flight to ten distinct Dynamic Workers across all concurrent requests to that object. The limit for other Workers is four per request, and multiple in-flight calls to the same Dynamic Worker count as one.

### Dynamic dispatch exceptions

`dynamic_dispatch_tunnel_exceptions` (2023-03-01) makes a dispatcher’s `fetch()` reject with the exception thrown in the dispatched Worker. Set `dynamic_dispatch_treat_exceptions_as_500` to receive an HTTP 500 response for these failures.

### Smart Placement with D1 (batch `2025`)

Since 2025-02-13, Smart Placement applies its regular placement logic to Workers with D1 bindings, without automatically placing them with the database.

## Agents, MCP, and Computer Workspace

### MCP migrations and transports

#### Agents SDK MCP deprecations (batch `0.20.0`)

`McpAgent` is feature-frozen. Replace `createMcpHandler(v1Server, options)` before the next major version with `createMcpHandler(factory, options)` using an SDK v2 factory, or use `createLegacyMcpHandler` as a temporary bridge for sessionful features.

Replace `MCPClientManager.callTool(params, resultSchema, options)` and the equivalent `withX402Client` overload with `callTool(params, options)` or `callTool(confirm, params, options)`.

#### MCP draft protocol deprecations (batch `0.20.0`)

The MCP 2026-07-28 draft deprecates Roots, Sampling, Logging, the old HTTP+SSE transport, and Dynamic Client Registration.

#### Stateless MCP server factories (batch `0.20.0`)

Pass a factory for a v2 `McpServer` to `createMcpHandler` from `agents/mcp/server` to create an isolated server per request without a transport session or Durable Object. By default, the same handler serves MCP 2026-07-28 and legacy stateless clients with the same tool, prompt, and resource definitions.

```js
import { McpServer } from "@modelcontextprotocol/server";
import { createMcpHandler } from "agents/mcp/server";

const handler = createMcpHandler(() =>
  new McpServer({ name: "example", version: "1.0.0" })
);

export default {
  fetch(request, env, ctx) {
    return handler(request, env, ctx);
  },
};
```

The handler validates browser `Origin` headers when present and can explicitly delegate validation to trusted Origin middleware.

#### Migration for sessionful MCP servers (batch `0.20.0`)

During migration from `McpAgent`, keep its route for clients that rely on sessions, RPC, pushed server-to-client requests, standalone streams, or replay. Set `legacy: "reject"` on the stateless handler and use `isLegacyRequest()` to dispatch legacy traffic. Remove the legacy route after migrating those features and draining existing sessions.

```js
import { isLegacyRequest } from "@modelcontextprotocol/server";
import { createMcpHandler } from "agents/mcp/server";
import { MyMcpAgent } from "./legacy-server";
import { createServer } from "./server";

const stateless = createMcpHandler(createServer, { route: "/mcp", legacy: "reject" });
const legacy = MyMcpAgent.serve("/mcp");

export default {
  async fetch(request, env, ctx) {
    if (await isLegacyRequest(request)) {
      return legacy.fetch(request, env, ctx);
    }
    return stateless(request, env, ctx);
  },
};
```

#### Product MCP server transport

Use `/mcp` for MCP 2026-07-28 and 2025 stateless Streamable HTTP clients. Historical `/sse` URLs now route to the same Streamable HTTP handler, so switch clients that force HTTP+SSE to Streamable HTTP or automatic transport detection.

### MCP clients, elicitation, and OAuth

#### MCP client protocol negotiation (batch `0.20.0`)

The MCP client manager uses `@modelcontextprotocol/client` and probes for MCP 2026-07-28 release candidate support with `server/discover`. It falls back to the legacy `initialize` handshake on the same connection, so existing `addMcpServer` calls work with either protocol.

#### MCP client elicitation (batch `0.20.0`)

Stateless servers request input through `input_required` in a multi-round-trip request. The SDK uses the same form and URL handlers for legacy pushed requests, collects the input, and retries the original operation so the original `callTool`, `getPrompt`, or `readResource` promise resolves with the final result.

#### MCP OAuth issuer validation (batch `0.20.0`)

OAuth callbacks validate issuer metadata through the v2 SDK. Discovery state and issuer-bound credentials persist across browser redirects and Durable Object hibernation.

#### MCP elicitation handler registration

Call `this.mcp.configureElicitationHandlers()` in the Agent's `onStart()` with the supported `form` and/or `url` callbacks, each receiving `(request, serverId)`. Only configured modes are advertised, and the callbacks are reattached when `onStart()` runs after hibernation.

### Think and durable Code Mode

#### Think MCP tool exposure

Set `includeMcpTools = false` on a Think subclass to suppress automatic exposure when you provide MCP tools through Code Mode. MCP registration, discovery, direct calls, and Code Mode connectors still work.

```js
import { Think } from "@cloudflare/think";

export class MyAgent extends Think {
  includeMcpTools = false;
}
```

#### Direct durable Code Mode calls

Hosts can call `search()`, `describe()`, and `execute()` directly on a durable Code Mode runtime handle. Search and description results identify protected methods with `requiresApproval: true`, and the host resolves paused executions with `approve()` or `reject()`.

```js
const { results } = await runtime.search("create issue");
if (results.length) await runtime.describe(results[0].path);
const outcome = await runtime.execute({ code: "async () => 1 + 1" });
```

### Computer Workspace preview and recovery

#### Computer Workspace preview

Install `@cloudflare/computer` to create a SQLite-backed agent filesystem in a Durable Object. Workspaces support an isolate backend for shell and file operations and a Linux container backend for native binaries.

```js
import { DurableObject } from "cloudflare:workers";
import { Workspace } from "@cloudflare/computer";

export class AgentWorkspace extends DurableObject {
  workspace = new Workspace({ storage: this.ctx.storage });
}
```

#### Computer workspace replay and approvals (batch `2026-10-cloudflare-workers-release-notes`)

From `@cloudflare/computer` v0.7.0, set `onInterrupt: "replay"` on the JavaScript backend or an individual run to recover from a deploy or crash. Recovery reruns the script from the beginning with recorded call results and suppresses previously recorded output. A call may run again if it finished before its result was recorded, so use `ctx.callId` as an idempotency key where supported or use `unsafeToRepeat()` for calls that cannot safely repeat.

Recovery starts on the next workspace runtime call. To recover without incoming traffic, call `workspace.runtime.recover()` from a Durable Object alarm. A custom module can pause a run with `ctx.interrupt(payload)`. The wait survives deploys and does not count toward the run's timeout.

```js
import { DurableObject } from "cloudflare:workers";
import { Workspace } from "@cloudflare/computer";
import { WorkerJavaScriptBackend } from "@cloudflare/computer/backends/worker-javascript";

export class ReviewWorkspace extends DurableObject {
  workspace = new Workspace({
    storage: this.ctx.storage,
    backends: [
      new WorkerJavaScriptBackend({
        loader: this.env.LOADER,
        onInterrupt: "replay",
        modules: {
          "ws:review": {
            review: async ([message], ctx) => {
              const { approved } = await ctx.interrupt({ message });
              if (!approved) throw new Error("Review rejected");
              return message;
            },
          },
        },
      }),
    ],
  });
}
```

Workspace code can import `review` from `"ws:review"`. The host lists pending calls with `workspace.runtime.pending()` and submits a decision with `workspace.runtime.respond(call.id, call.callId, { approved })`. The run continues once all pending calls are resolved.
