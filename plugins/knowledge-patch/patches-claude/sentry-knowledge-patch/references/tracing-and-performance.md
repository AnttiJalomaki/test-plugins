# Tracing and Performance

## Sampling and profiling

### Sampling context

Source batch: `9.0.0`.

`tracesSampler` receives `normalizedRequest` and `parentSampleRate`. Read the span `name` and `attributes` directly from the sampler context because `transactionContext` was removed.

### Profiling sampler context

Source batch: `9.0.0-guide`.

In `profilesSampler`, read `normalizedRequest` in place of `request` and use top-level fields like `name` in place of `transactionContext.name`. Update request field access for the normalized request type.

### Undefined trace sample rates

Source batch: `9.0.0-guide`.

`tracesSampleRate: undefined` now behaves like an omitted option, allowing downstream SDKs to make a sampling decision.

### Node.js trace profiling sample rate

Source batch: `10.69.0-10.70.0`.

`profileSessionSampleRate` applies to the trace profile lifecycle, so a sampled trace can lack a profile when the profiling session is sampled out.

## Propagation contexts and trace continuation

### Propagation context

Source batch: `9.0.0`.

The propagation context no longer carries `spanId`. Code that needs the active span ID can read it from `Sentry.getActiveSpan()?.spanContext().spanId`.

### Custom propagation contexts

Source batch: `9.0.0-guide`.

When calling `scope.setPropagationContext(...)`, include the required `sampleRand` field. Set the optional `propagationSpanId` when the unit of execution needs to be associated with a specific span ID.

### Strict trace continuation

Source batch: `10.0.0`.

Enable `strictTraceContinuation` to apply stricter checks before continuing a trace from incoming headers.

```js
Sentry.init({ strictTraceContinuation: true });
```

## Span processing and streaming

### Span processing before send

Source batch: `9.0.0-guide`.

`beforeSendSpan` receives root and child spans and must return a span. Configure instrumentation integrations to control which spans are recorded.

### Enable stream mode

Source batch: `streamed-spans`.

With tracing configured, SDK 10.x versions from 10.66.0 support opting in with `traceLifecycle: "stream"` on server and serverless SDKs or `Sentry.spanStreamingIntegration()` in the browser integration list. Stream mode is the default from 11.0.0. Cordova and Electron are excluded.

Finished spans are sent in batches, allowing traces with more than 1,000 spans. A service span marks each service's entry point. SDKs using stream mode and transaction mode can participate in the same distributed trace.

### Flush and verify streamed spans

Source batch: `streamed-spans`.

Automatic flushes run every five seconds by default and also occur when a trace has 1,000 buffered spans or hits the batch size limit. Use `Sentry.flush()` or `Sentry.close()` to flush buffered spans explicitly. In browser DevTools, look for span envelopes with content type `application/vnd.sentry.items.span.v2+json`.

### Migrate `beforeSendSpan`

Source batch: `streamed-spans`.

Wrap the hook in `Sentry.withStreamedSpan()` to apply it when spans are flushed. An unwrapped hook forces a fallback to transaction mode. The hook receives `StreamedSpanJSON`: use `name` for `description`, raw `attributes` for processed `data`, `end_timestamp` for `timestamp`, and `attributes["sentry.op"]` for `op`. The `status` is `"ok"` or `"error"`.

```js
Sentry.init({
  dsn,
  tracesSampleRate: 1.0,
  traceLifecycle: "stream",
  beforeSendSpan: Sentry.withStreamedSpan((span) => {
    if (span.attributes?.["sentry.op"] === "db.query") {
      span.name = "[filtered]";
    }
    return span;
  }),
});
```

### Drop spans at creation

Source batch: `streamed-spans`.

Move `beforeSendTransaction` drop rules to `ignoreSpans`. Stream mode evaluates rules against the span's initial name and attributes. A match on a service span drops its descendants as well. A match on a child span drops that span and reparents its children to the nearest retained ancestor. Use `debug: true` during development to find the initial names of auto-instrumented spans.

```js
Sentry.init({
  dsn,
  tracesSampleRate: 1.0,
  traceLifecycle: "stream",
  ignoreSpans: [
    "healthcheck", // Substring match
    /^GET \/api\/internal/,
    { name: /^GET \//, attributes: { "http.route": "/api/status" } },
  ],
});
```

## Span origin filters

### Span origin migrations

Source batch: `2026-10-sentry-javascript-sdks-release-notes-2`.

Update origin-based filters, queries, and alerts for these changes in 11.9.0:

- `auto.graphql.diagnostic_channel` becomes `auto.graphql.graphql`. For `auto.db.redis`, `auto.db.mysql2`, and `auto.db.mongoose`, the `.diagnostic_channel` suffix becomes `.native_channel`.
- `auto.http.wintercg_fetch` becomes `auto.http.fetch`, and `auto.grpc.serverless` becomes `auto.grpc.google_cloud`.
- Bun and Deno `node:http` server spans switch from `auto.http.server` to `auto.http.http_server`.

11.10.0 also changes these origins:

- `auto.amqplib.*` and `auto.kafkajs.*` become `auto.queue.amqplib.*` and `auto.queue.kafkajs.*`.
- `auto.vercelai.channel` becomes `auto.ai.vercelai`.
- `auto.firebase.firestore` becomes `auto.db.firebase.firestore`, and `auto.firebase.functions` becomes `auto.function.firebase`.
- `auto.aws.aws_sdk` becomes `auto.{rpc,db,queue,ai}.aws_sdk`, with the category selected from the span op. `auto.aws_lambda` becomes `auto.function.aws_serverless`.
- `auto.mcp.notification` becomes `auto.function.mcp_server.notification`.
- `auto.db.cloudflare.durable_object.sql` becomes `auto.db.cloudflare.durable_object_sql`.
- `auto.http.browser.{lcp,cls,inp}` becomes `auto.ui.browser.{lcp,cls,inp}`.

## Browser performance and page-load tracing

### FID removal and INP migration

Source batch: `10.0.0`.

The browser SDK stops collecting First Input Delay (FID) measurements.

Source batch: `10.0.0-guide`.

Update `beforeSend` and other event processing that relies on First Input Delay (FID) to use Interaction to Next Paint (INP). FID alerts can trigger after upgrading due to missing values, so migrate those alerts and dashboards to INP.

### Browser span user agents

Source batch: `2026-09-sentry-javascript-sdks-release-notes`.

From 10.74.0, `user_agent.original` is available on all browser spans for filtering.

### Modular browser tracing

Source batch: `2026-11-sentry-javascript-sdks-release-notes-1`.

In 11.14.0, `browserTracingCoreIntegration()` provides pageload and navigation spans. Add any of `fetchTracingIntegration()`, `xhrTracingIntegration()`, `linkedTracesIntegration()`, `longTasksIntegration()`, and `resourcesIntegration()` to select the other instrumentation individually. These exports are also available in the CDN bundles.

```js
Sentry.init({
  dsn,
  tracesSampleRate: 0.1,
  integrations: [Sentry.browserTracingCoreIntegration(), Sentry.fetchTracingIntegration()],
});
```

### LCP and INP subparts

Source batch: `2026-11-sentry-javascript-sdks-release-notes-2`.

From 11.17.0, LCP spans include `browser.web_vital.lcp.resource_load_delay`, `browser.web_vital.lcp.resource_load_duration`, and `browser.web_vital.lcp.element_render_delay`. INP spans include `browser.web_vital.inp.input_delay`, `browser.web_vital.inp.processing_duration`, and `browser.web_vital.inp.presentation_delay`.

### Cached page-load traces

Source batch: `2026-11-sentry-javascript-sdks-release-notes-1`.

From 11.11.0, Next.js marks cached pageloads with `page.server_rendering.type` set to `static` for fully cached pages or `partially_static` when some content renders for the current request. The pageload retains its connection to the current request and also links to the sampled request that filled the cache, when available. In 11.13.0, Next.js sends trace context in the document response's `Server-Timing` header.

From 11.13.0, Nuxt cached or prerendered pages, including `swr` and `isr` routes, and SvelteKit prerendered or Vercel ISR pages start new pageload traces with `page.server_rendering.type: static`. They link to the request that rendered the page if it was sampled. SvelteKit omits the attribute on `ssr = false` routes. Astro adds prerendered pageload marking in 11.15.0.

## HTTP server and client spans

### HTTP span attributes

Source batch: `10.68.0`.

`http.server` spans include `url.full` and `url.path`. When a parameterized route is available, `http.route` contains its route pattern. The core fetch instrumentation also records `url.full`.

### Bun HTTP span attributes

Source batch: `2026-09-sentry-javascript-sdks-release-notes`.

In 11.1.0, `Bun.serve` spans include the client address, client port, and protocol.

### Bun streaming response spans

Source batch: `2026-10-sentry-javascript-sdks-release-notes-1`.

From 11.5.0, Bun server spans stay open until streaming responses finish.

### Incoming request span options

Source batch: `2026-10-sentry-javascript-sdks-release-notes-2`.

From 11.9.0 for `denoServeIntegration()` and 11.10.0 for `bunServerIntegration()` and Cloudflare's `httpServerIntegration()`, use `ignoreIncomingRequests`, `ignoreStaticAssets`, `spans`, `onSpanCreated`, and `onSpanEnd` to configure incoming spans. Callbacks receive the web `Request`. Deno and Bun also accept `ignoreRequestBody`. In Cloudflare, an exception from `ignoreRequestBody` now skips body collection and lets the request proceed.

These integrations follow the client's tracing settings by default and skip spans for common static asset `GET` requests. Set `ignoreStaticAssets: false` on the integration to trace those requests.

### Node.js request span end hook

Source batch: `2026-10-sentry-javascript-sdks-release-notes-2`.

In 11.10.0, `httpIntegration()` and `httpServerSpansIntegration()` accept `onSpanEnd`. The hook runs after the response finishes, before the incoming span ends, so it can add response-derived attributes.

### Bun request span attributes

Source batch: `2026-10-sentry-javascript-sdks-release-notes-2`.

In 11.10.0, `Bun.serve` spans replace `url.template` with `http.route` and `url.domain` with `server.address`. Fixed routes also receive `http.route` and the `route` transaction name source, including `GET /`. The spans add `user_agent.original` and `http.request.body.size`.

### HTTP span URL attributes

Source batch: `2026-11-sentry-javascript-sdks-release-notes-1`.

From 11.13.0, use values such as `url.scheme:"https"` and numeric ports in queries and alerts. Incoming spans from Cloudflare, Bun, Deno, and Nitro and outgoing `node:http` spans now report schemes without a trailing colon and `url.port` as a number.

### Runtime-specific HTTP instrumentation

Source batch: `2026-11-sentry-javascript-sdks-release-notes-1`.

In 11.13.0, the Node SDK supports HTTP/2 servers that use the compatibility API. Next.js uses Bun integrations on Bun and the Deno fetch integration on Deno.

### Bun node:http options

Source batch: `2026-11-sentry-javascript-sdks-release-notes-2`.

From 11.16.0, `httpIntegration()` applies its incoming-request options to `node:http` servers running on Bun.

### HTTP span attributes

Source batch: `2026-11-sentry-javascript-sdks-release-notes-2`.

Web request server spans gain `sentry.kind` in 11.16.0. Fetch and XHR spans gain `sentry.kind`, `url.path`, and `url.scheme` in 11.17.0.

## Database, cache, and queue instrumentation

### Prisma instrumentation

Source batch: `9.0.0-guide`.

`prismaIntegration()` targets Prisma 6 by default, where tracing works without `previewFeatures = ["tracing"]`. For another Prisma version, install the matching `@prisma/instrumentation` version and pass its instrumentation instance. Enable the generator's `tracing` preview feature if your Prisma version requires it.

```js
import * as Sentry from '@sentry/node';
import { PrismaInstrumentation } from '@prisma/instrumentation';

Sentry.init({
  integrations: [Sentry.prismaIntegration({ prismaInstrumentation: new PrismaInstrumentation() })],
});
```

### Cache spans

Source batch: `10.68.0`.

DataLoader spans include `cache.key`. Use `cache.remove` to find Redis delete operations in traces.

### Prisma 8 operation spans

Source batch: `2026-09-sentry-javascript-sdks-release-notes`.

In 11.1.0, `prismaIntegration` automatically creates a `prisma:client:operation` span for each Prisma 8 ORM call and nests its database query spans underneath.

### AMQP and SQL Server client support

Source batch: `2026-09-sentry-javascript-sdks-release-notes`.

In 11.1.0, server instrumentation supports `amqplib` v2 and `tedious` v20.

### Neon serverless database spans

Source batch: `2026-10-sentry-javascript-sdks-release-notes-1`.

From 11.7.0, the default `neonIntegration` creates `db` spans when tracing is enabled for `@neondatabase/serverless` queries through WebSocket `Client` and `Pool` or HTTP `neon()`, including both corresponding Drizzle adapters.

### BullMQ job errors

Source batch: `2026-11-sentry-javascript-sdks-release-notes-1`.

11.11.0 adds BullMQ instrumentation to the Node SDK, and 11.13.0 captures the original job error on failure. In 11.15.0, the Deno SDK exports BullMQ, cron, Pino, and Winston instrumentation.

### Nitro database span filters

Source batch: `2026-11-sentry-javascript-sdks-release-notes-1`.

From 11.14.0, filter db0 spans by database dialect in `db.system.name`. The possible values are `mysql`, `postgresql`, `sqlite`, and `libsql`. For example, `mysql2` and `planetscale` map to `mysql`, and `better-sqlite3` and `cloudflare-d1` map to `sqlite`.

### ClickHouse tracing

Source batch: `2026-11-sentry-javascript-sdks-release-notes-2`.

In 11.17.0, `clickhouseIntegration()` adds database spans for `@clickhouse/client` and `@clickhouse/client-web`. It is available from `@sentry/node` and `@sentry/cloudflare`, among other server SDKs.

## AI client instrumentation and content recording

### OpenAI streaming and span attributes

Source batch: `10.0.0`.

OpenAI instrumentation covers streamed responses and records tool-call span attributes. Update telemetry queries to use `gen_ai.response.object` in place of `ai.response.object`.

### State graph instrumentation

Source batch: `10.68.0`.

`@sentry/core` adds `instrumentStateGraph` for tracing state graph execution.

### `@anthropic-ai/sdk` client instrumentation

Source batch: `10.68.0`.

Instrumentation modifies the supplied `@anthropic-ai/sdk` client in place, so existing references to that client use the instrumented methods.

### Gemini reasoning token usage

Source batch: `2026-09-sentry-javascript-sdks-release-notes`.

From 10.74.0, Vercel AI token usage includes Gemini reasoning tokens.

### TypeSafe evaluations

Source batch: `2026-09-sentry-javascript-sdks-release-notes`.

In 11.1.0, the default `typesafeIntegration` creates a `gen_ai.evaluate` span for each Jev call through `TypeSafeClient.systemOne` in `@typesafe-ai/sdk`. Use `instrumentTypeSafeClient()` in runtimes without automatic instrumentation.

### Vercel AI evaluations

Source batch: `2026-09-sentry-javascript-sdks-release-notes`.

In 11.1.0, `experimental_evaluate` produces a `gen_ai.evaluate` span. The state and questions are recorded as input messages and the answers as output messages.

### Mistral instrumentation in SvelteKit and Remix

Source batch: `2026-09-sentry-javascript-sdks-release-notes`.

In 11.1.0, both framework SDKs export the manual Mistral client wrapper.

### pi-durable instrumentation

Source batch: `2026-10-sentry-javascript-sdks-release-notes-1`.

From 11.6.0, `piDurableIntegration` traces pi-durable runs and their model requests and tool calls.

### Decision span operations

Source batch: `2026-10-sentry-javascript-sdks-release-notes-1`.

In 11.7.0, Vercel AI `experimental_decide`, Mastra classifiers, TypeSafe and LangChain Jev calls, and Workers AI Jev and Clef calls use `decide <model>` spans with op `gen_ai.decide`. Migrate `gen_ai.evaluate` filters for those calls, and look for the same `gen_ai.decide` op on OpenAI `decisions.create` calls from 11.8.0.

### AI conversation correlation

Source batch: `2026-10-sentry-javascript-sdks-release-notes-1`.

In 11.5.0, LangChain derives `gen_ai.conversation.id` from the invoke config, and Vercel AI derives the conversation ID from the OpenAI conversation option. From 11.7.0, OpenAI's `previous_response_id` is excluded as a source of conversation IDs.

### AI instrumentation coverage

Source batch: `2026-10-sentry-javascript-sdks-release-notes-2`.

The `@anthropic-ai/sdk` instrumentation emits `execute_tool` spans for `beta.messages.toolRunner()` in 11.9.0 and `beta.sessions.events.toolRunner()` in 11.10.0. The latter release also records Workers AI Clairic calls as `gen_ai.extract` and instruments `together-ai` 1.x.

### `@anthropic-ai/sdk` SDK OpenTelemetry spans

Source batch: `2026-11-sentry-javascript-sdks-release-notes-1`.

From 11.11.0, the `@anthropic-ai/sdk` integration supports `@anthropic-ai/sdk` 1.x and suppresses the package's built-in OpenTelemetry spans, introduced in 0.134, to prevent duplicate spans. Set `ANTHROPIC_OPEN_TELEMETRY=true` or pass the `@anthropic-ai/sdk` client's `openTelemetry` option to keep them.

### Bedrock prompt and response capture

Source batch: `2026-11-sentry-javascript-sdks-release-notes-1`.

In 11.13.0, `awsIntegration` records prompts, system instructions, tool definitions, and responses by default for Bedrock `Converse` and `InvokeModel`, including their streaming variants. Set `dataCollection: { genAI: { inputs: false, outputs: false } }` globally or override those settings for Bedrock alone.

```js
Sentry.init({
  integrations: [Sentry.awsIntegration({ recordInputs: false, recordOutputs: false })],
});
```

### Per-call AI recording and span hooks

Source batch: `2026-11-sentry-javascript-sdks-release-notes-1`.

11.15.0 adds per-call content recording decisions for `@anthropic-ai/sdk`, Google GenAI, Mistral, LangChain, LangGraph, Mastra, TypeSafe, Workers AI, Bedrock, OpenAI, pi-ai, Flue, pi-durable, and Vercel AI. Those integrations other than LangChain and LangGraph also gain `onSpanStart` and `onSpanEnd` hooks. Streamed `gen_ai` spans report time to first chunk.

### LangChain and LangGraph span hooks

Source batch: `2026-11-sentry-javascript-sdks-release-notes-2`.

Both integrations accept `onSpanStart` and `onSpanEnd` from 11.17.0.

### AI span data

Source batch: `2026-11-sentry-javascript-sdks-release-notes-2`.

From 11.16.0, multimodal decision inputs are recorded as `gen_ai` messages. Vercel AI `experimental_extract` emits `gen_ai.extract` spans from 11.18.0, and Vercel AI `invoke_agent` spans include summed reasoning tokens from 11.20.0.

### TanStack AI chat instrumentation

Source batch: `2026-11-sentry-javascript-sdks-release-notes-2`.

11.21.0 adds opt-in tracing for TanStack AI `chat()` calls, including tool call spans. The integration supports per-call control of input and output recording and per-call span hooks.

## MCP instrumentation and trace propagation

### MCP SDK v2 support

Source batch: `10.69.0-10.70.0`.

Core MCP instrumentation supports the stable MCP SDK v2.

### MCP capture policy

Source batch: `2026-09-sentry-javascript-sdks-release-notes`.

In 10.74.0, MCP instrumentation resolves the capture policy for each operation.

### Automatic MCP server instrumentation

Source batch: `2026-09-sentry-javascript-sdks-release-notes`.

In 11.1.0, the default `mcpServerIntegration` instruments `McpServer` instances from both `@modelcontextprotocol/server` and `@modelcontextprotocol/sdk` when they are created. To override options per server, call `Sentry.wrapMcpServerWithSentry(server, { recordInputs: false })`, for example to disable input recording.

### MCP data collection option

Source batch: `2026-10-sentry-javascript-sdks-release-notes-2`.

From 11.9.0, SDK initialization accepts `dataCollection.mcp` to configure MCP data collection.

### MCP trace propagation

Source batch: `2026-11-sentry-javascript-sdks-release-notes-1`.

In 11.15.0, MCP server instrumentation continues traces from `sentry-trace` and `baggage` in request or notification `params._meta`, including over stdio. Set `propagateTraceparent: true` to also accept W3C `traceparent`. On Streamable HTTP, accepted metadata makes the MCP span link to the transport's `http.server` span. Missing, invalid, or cross-org metadata keeps the MCP span in the transport trace. Outgoing MCP server messages also carry trace context.

### MCP SDK span enrichment

Source batch: `2026-11-sentry-javascript-sdks-release-notes-2`.

From 11.17.0, when an OpenTelemetry span created by `@modelcontextprotocol/server` reaches the SDK, MCP instrumentation adds its attributes to that span in place. The enriched span remains a child of the surrounding span, such as `http.server`.
