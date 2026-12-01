# Tracing, sampling, and spans

## Sampling, profiling, and propagation

### Sampling context

(`9.0.0`)

`tracesSampler` receives `normalizedRequest` and `parentSampleRate`. Read the span `name` and `attributes` directly from the sampler context because `transactionContext` was removed.

### Undefined trace sample rates

(`9.0.0-guide`)

`tracesSampleRate: undefined` now behaves like an omitted option, allowing downstream SDKs to make a sampling decision.

### Profiling sampler context

(`9.0.0-guide`)

In `profilesSampler`, read `normalizedRequest` in place of `request` and use top-level fields like `name` in place of `transactionContext.name`. Update request field access for the normalized request type.

### Node.js trace profiling sample rate

(`10.69.0-10.70.0`)

`profileSessionSampleRate` applies to the trace profile lifecycle, so a sampled trace can lack a profile when the profiling session is sampled out.

### Custom OpenTelemetry setup

(`9.0.0`)

Only root spans go through the OpenTelemetry sampling pipeline. With a custom OpenTelemetry setup, the Node SDK's HTTP instrumentation skips span creation by default.

### Propagation context

(`9.0.0`)

The propagation context no longer carries `spanId`. Code that needs the active span ID can read it from `Sentry.getActiveSpan()?.spanContext().spanId`.

### Custom propagation contexts

(`9.0.0-guide`)

When calling `scope.setPropagationContext(...)`, include the required `sampleRand` field. Set the optional `propagationSpanId` when the unit of execution needs to be associated with a specific span ID.

### Strict trace continuation

(`10.0.0`)

Enable `strictTraceContinuation` to apply stricter checks before continuing a trace from incoming headers.

```js
Sentry.init({ strictTraceContinuation: true });
```

## Span processing and streamed traces

### Span processing before send

(`9.0.0-guide`)

`beforeSendSpan` receives root and child spans and must return a span. Configure instrumentation integrations to control which spans are recorded.

### Enable stream mode

(`streamed-spans`)

With tracing configured, SDK 10.x versions from 10.66.0 support opting in with `traceLifecycle: "stream"` on server and serverless SDKs or `Sentry.spanStreamingIntegration()` in the browser integration list. Stream mode is the default from 11.0.0. Cordova and Electron are excluded.

Finished spans are sent in batches, allowing traces with more than 1,000 spans. A service span marks each service's entry point. SDKs using stream mode and transaction mode can participate in the same distributed trace.

### Flush and verify streamed spans

(`streamed-spans`)

Automatic flushes run every five seconds by default and also occur when a trace has 1,000 buffered spans or hits the batch size limit. Use `Sentry.flush()` or `Sentry.close()` to flush buffered spans explicitly. In browser DevTools, look for span envelopes with content type `application/vnd.sentry.items.span.v2+json`.

### Migrate `beforeSendSpan`

(`streamed-spans`)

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

(`streamed-spans`)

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

### Shared attributes for streamed spans

(`streamed-spans`)

Use `Sentry.setAttribute()` or `Sentry.setAttributes()` to attach shared metadata to streamed spans, logs, and metrics. Keep tags for error events. Use the same attribute methods on `getGlobalScope()` for app-wide values or on the current scope for values local to an operation.

```js
Sentry.getGlobalScope().setAttribute("service", "checkout");

Sentry.withScope((scope) => {
  scope.setAttributes({ request_id: requestId, priority: true });
  return Sentry.startSpan({ name: "process-order" }, processOrder);
});
```

## Span attributes, origins, and browser instrumentation

### Span origin migrations

(`2026-10-sentry-javascript-sdks-release-notes-2`)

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

### HTTP span attributes

(`10.68.0`)

`http.server` spans include `url.full` and `url.path`. When a parameterized route is available, `http.route` contains its route pattern. The core fetch instrumentation also records `url.full`.

### HTTP span attributes

(`2026-11-sentry-javascript-sdks-release-notes-2`)

Web request server spans gain `sentry.kind` in 11.16.0. Fetch and XHR spans gain `sentry.kind`, `url.path`, and `url.scheme` in 11.17.0.

### HTTP span URL attributes

(`2026-11-sentry-javascript-sdks-release-notes-1`)

From 11.13.0, use values such as `url.scheme:"https"` and numeric ports in queries and alerts. Incoming spans from Cloudflare, Bun, Deno, and Nitro and outgoing `node:http` spans now report schemes without a trailing colon and `url.port` as a number.

### Browser span user agents

(`2026-09-sentry-javascript-sdks-release-notes`)

From 10.74.0, `user_agent.original` is available on all browser spans for filtering.

### First Input Delay removal and INP migration

(`10.0.0`; `10.0.0-guide`)

The browser SDK stops collecting First Input Delay (FID) measurements.

Update `beforeSend` and other event processing that relies on First Input Delay (FID) to use Interaction to Next Paint (INP). FID alerts can trigger after upgrading due to missing values, so migrate those alerts and dashboards to INP.

### LCP and INP subparts

(`2026-11-sentry-javascript-sdks-release-notes-2`)

From 11.17.0, LCP spans include `browser.web_vital.lcp.resource_load_delay`, `browser.web_vital.lcp.resource_load_duration`, and `browser.web_vital.lcp.element_render_delay`. INP spans include `browser.web_vital.inp.input_delay`, `browser.web_vital.inp.processing_duration`, and `browser.web_vital.inp.presentation_delay`.

### Modular browser tracing

(`2026-11-sentry-javascript-sdks-release-notes-1`)

In 11.14.0, `browserTracingCoreIntegration()` provides pageload and navigation spans. Add any of `fetchTracingIntegration()`, `xhrTracingIntegration()`, `linkedTracesIntegration()`, `longTasksIntegration()`, and `resourcesIntegration()` to select the other instrumentation individually. These exports are also available in the CDN bundles.

```js
Sentry.init({
  dsn,
  tracesSampleRate: 0.1,
  integrations: [Sentry.browserTracingCoreIntegration(), Sentry.fetchTracingIntegration()],
});
```

## Incoming HTTP spans and runtime behavior

### Incoming request span options

(`2026-10-sentry-javascript-sdks-release-notes-2`)

From 11.9.0 for `denoServeIntegration()` and 11.10.0 for `bunServerIntegration()` and Cloudflare's `httpServerIntegration()`, use `ignoreIncomingRequests`, `ignoreStaticAssets`, `spans`, `onSpanCreated`, and `onSpanEnd` to configure incoming spans. Callbacks receive the web `Request`. Deno and Bun also accept `ignoreRequestBody`. In Cloudflare, an exception from `ignoreRequestBody` now skips body collection and lets the request proceed.

These integrations follow the client's tracing settings by default and skip spans for common static asset `GET` requests. Set `ignoreStaticAssets: false` on the integration to trace those requests.

### Node.js request span end hook

(`2026-10-sentry-javascript-sdks-release-notes-2`)

In 11.10.0, `httpIntegration()` and `httpServerSpansIntegration()` accept `onSpanEnd`. The hook runs after the response finishes, before the incoming span ends, so it can add response-derived attributes.

### Runtime-specific HTTP instrumentation

(`2026-11-sentry-javascript-sdks-release-notes-1`)

In 11.13.0, the Node SDK supports HTTP/2 servers that use the compatibility API. Next.js uses Bun integrations on Bun and the Deno fetch integration on Deno.

### Bun HTTP span attributes

(`2026-09-sentry-javascript-sdks-release-notes`)

In 11.1.0, `Bun.serve` spans include the client address, client port, and protocol.

### Bun request span attributes

(`2026-10-sentry-javascript-sdks-release-notes-2`)

In 11.10.0, `Bun.serve` spans replace `url.template` with `http.route` and `url.domain` with `server.address`. Fixed routes also receive `http.route` and the `route` transaction name source, including `GET /`. The spans add `user_agent.original` and `http.request.body.size`.

### Bun streaming response spans

(`2026-10-sentry-javascript-sdks-release-notes-1`)

From 11.5.0, Bun server spans stay open until streaming responses finish.

### Deno and Bun request error data

(`2026-10-sentry-javascript-sdks-release-notes-2`)

From 11.10.0, errors on `HEAD` and `OPTIONS` requests include request data, and both SDKs preserve every response `Set-Cookie` header. Deno captures failures from streaming response sources and marks those request spans as failed.

### Bun node:http options

(`2026-11-sentry-javascript-sdks-release-notes-2`)

From 11.16.0, `httpIntegration()` applies its incoming-request options to `node:http` servers running on Bun.

## Database, cache, and queue client spans

### Prisma instrumentation

(`9.0.0-guide`)

`prismaIntegration()` targets Prisma 6 by default, where tracing works without `previewFeatures = ["tracing"]`. For another Prisma version, install the matching `@prisma/instrumentation` version and pass its instrumentation instance. Enable the generator's `tracing` preview feature if your Prisma version requires it.

```js
import * as Sentry from '@sentry/node';
import { PrismaInstrumentation } from '@prisma/instrumentation';

Sentry.init({
  integrations: [Sentry.prismaIntegration({ prismaInstrumentation: new PrismaInstrumentation() })],
});
```

### Prisma 8 operation spans

(`2026-09-sentry-javascript-sdks-release-notes`)

In 11.1.0, `prismaIntegration` automatically creates a `prisma:client:operation` span for each Prisma 8 ORM call and nests its database query spans underneath.

### Cache spans

(`10.68.0`)

DataLoader spans include `cache.key`. Use `cache.remove` to find Redis delete operations in traces.

### Neon serverless database spans

(`2026-10-sentry-javascript-sdks-release-notes-1`)

From 11.7.0, the default `neonIntegration` creates `db` spans when tracing is enabled for `@neondatabase/serverless` queries through WebSocket `Client` and `Pool` or HTTP `neon()`, including both corresponding Drizzle adapters.

### ClickHouse tracing

(`2026-11-sentry-javascript-sdks-release-notes-2`)

In 11.17.0, `clickhouseIntegration()` adds database spans for `@clickhouse/client` and `@clickhouse/client-web`. It is available from `@sentry/node` and `@sentry/cloudflare`, among other server SDKs.

### AMQP and SQL Server client support

(`2026-09-sentry-javascript-sdks-release-notes`)

In 11.1.0, server instrumentation supports `amqplib` v2 and `tedious` v20.

## AI clients, agents, and content recording

### `@anthropic-ai/sdk` client instrumentation

(`10.68.0`)

Instrumentation modifies the supplied `@anthropic-ai/sdk` client in place, so existing references to that client use the instrumented methods.

### `@anthropic-ai/sdk` SDK OpenTelemetry spans

(`2026-11-sentry-javascript-sdks-release-notes-1`)

From 11.11.0, the `@anthropic-ai/sdk` integration supports `@anthropic-ai/sdk` 1.x and suppresses the package's built-in OpenTelemetry spans, introduced in 0.134, to prevent duplicate spans. Set `ANTHROPIC_OPEN_TELEMETRY=true` or pass the `@anthropic-ai/sdk` client's `openTelemetry` option to keep them.

### OpenAI streaming and span attributes

(`10.0.0`)

OpenAI instrumentation covers streamed responses and records tool-call span attributes. Update telemetry queries to use `gen_ai.response.object` in place of `ai.response.object`.

### State graph instrumentation

(`10.68.0`)

`@sentry/core` adds `instrumentStateGraph` for tracing state graph execution.

### Gemini reasoning token usage

(`2026-09-sentry-javascript-sdks-release-notes`)

From 10.74.0, Vercel AI token usage includes Gemini reasoning tokens.

### TypeSafe evaluations

(`2026-09-sentry-javascript-sdks-release-notes`)

In 11.1.0, the default `typesafeIntegration` creates a `gen_ai.evaluate` span for each Jev call through `TypeSafeClient.systemOne` in `@typesafe-ai/sdk`. Use `instrumentTypeSafeClient()` in runtimes without automatic instrumentation.

### Vercel AI evaluations

(`2026-09-sentry-javascript-sdks-release-notes`)

In 11.1.0, `experimental_evaluate` produces a `gen_ai.evaluate` span. The state and questions are recorded as input messages and the answers as output messages.

### Decision span operations

(`2026-10-sentry-javascript-sdks-release-notes-1`)

In 11.7.0, Vercel AI `experimental_decide`, Mastra classifiers, TypeSafe and LangChain Jev calls, and Workers AI Jev and Clef calls use `decide <model>` spans with op `gen_ai.decide`. Migrate `gen_ai.evaluate` filters for those calls, and look for the same `gen_ai.decide` op on OpenAI `decisions.create` calls from 11.8.0.

### AI conversation correlation

(`2026-10-sentry-javascript-sdks-release-notes-1`)

In 11.5.0, LangChain derives `gen_ai.conversation.id` from the invoke config, and Vercel AI derives the conversation ID from the OpenAI conversation option. From 11.7.0, OpenAI's `previous_response_id` is excluded as a source of conversation IDs.

### pi-durable instrumentation

(`2026-10-sentry-javascript-sdks-release-notes-1`)

From 11.6.0, `piDurableIntegration` traces pi-durable runs and their model requests and tool calls.

### AI instrumentation coverage

(`2026-10-sentry-javascript-sdks-release-notes-2`)

The `@anthropic-ai/sdk` instrumentation emits `execute_tool` spans for `beta.messages.toolRunner()` in 11.9.0 and `beta.sessions.events.toolRunner()` in 11.10.0. The latter release also records Workers AI Clairic calls as `gen_ai.extract` and instruments `together-ai` 1.x.

### Bedrock prompt and response capture

(`2026-11-sentry-javascript-sdks-release-notes-1`)

In 11.13.0, `awsIntegration` records prompts, system instructions, tool definitions, and responses by default for Bedrock `Converse` and `InvokeModel`, including their streaming variants. Set `dataCollection: { genAI: { inputs: false, outputs: false } }` globally or override those settings for Bedrock alone.

```js
Sentry.init({
  integrations: [Sentry.awsIntegration({ recordInputs: false, recordOutputs: false })],
});
```

### Per-call AI recording and span hooks

(`2026-11-sentry-javascript-sdks-release-notes-1`; `2026-11-sentry-javascript-sdks-release-notes-2`)

11.15.0 adds per-call content recording decisions for `@anthropic-ai/sdk`, Google GenAI, Mistral, LangChain, LangGraph, Mastra, TypeSafe, Workers AI, Bedrock, OpenAI, pi-ai, Flue, pi-durable, and Vercel AI. Those integrations other than LangChain and LangGraph also gain `onSpanStart` and `onSpanEnd` hooks. Streamed `gen_ai` spans report time to first chunk.

LangChain and LangGraph accept `onSpanStart` and `onSpanEnd` from 11.17.0.

### AI span data

(`2026-11-sentry-javascript-sdks-release-notes-2`)

From 11.16.0, multimodal decision inputs are recorded as `gen_ai` messages. Vercel AI `experimental_extract` emits `gen_ai.extract` spans from 11.18.0, and Vercel AI `invoke_agent` spans include summed reasoning tokens from 11.20.0.

### TanStack AI chat instrumentation

(`2026-11-sentry-javascript-sdks-release-notes-2`)

11.21.0 adds opt-in tracing for TanStack AI `chat()` calls, including tool call spans. The integration supports per-call control of input and output recording and per-call span hooks.

### Mistral instrumentation in SvelteKit and Remix

(`2026-09-sentry-javascript-sdks-release-notes`)

In 11.1.0, both framework SDKs export the manual Mistral client wrapper.

## MCP servers, capture, and trace propagation

### MCP SDK v2 support

(`10.69.0-10.70.0`)

Core MCP instrumentation supports the stable MCP SDK v2.

### MCP capture policy

(`2026-09-sentry-javascript-sdks-release-notes`)

In 10.74.0, MCP instrumentation resolves the capture policy for each operation.

### Automatic MCP server instrumentation

(`2026-09-sentry-javascript-sdks-release-notes`)

In 11.1.0, the default `mcpServerIntegration` instruments `McpServer` instances from both `@modelcontextprotocol/server` and `@modelcontextprotocol/sdk` when they are created. To override options per server, call `Sentry.wrapMcpServerWithSentry(server, { recordInputs: false })`, for example to disable input recording.

### MCP data collection option

(`2026-10-sentry-javascript-sdks-release-notes-2`)

From 11.9.0, SDK initialization accepts `dataCollection.mcp` to configure MCP data collection.

### MCP trace propagation

(`2026-11-sentry-javascript-sdks-release-notes-1`)

In 11.15.0, MCP server instrumentation continues traces from `sentry-trace` and `baggage` in request or notification `params._meta`, including over stdio. Set `propagateTraceparent: true` to also accept W3C `traceparent`. On Streamable HTTP, accepted metadata makes the MCP span link to the transport's `http.server` span. Missing, invalid, or cross-org metadata keeps the MCP span in the transport trace. Outgoing MCP server messages also carry trace context.

### MCP SDK span enrichment

(`2026-11-sentry-javascript-sdks-release-notes-2`)

From 11.17.0, when an OpenTelemetry span created by `@modelcontextprotocol/server` reaches the SDK, MCP instrumentation adds its attributes to that span in place. The enriched span remains a child of the surrounding span, such as `http.server`.
