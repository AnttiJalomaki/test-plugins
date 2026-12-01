# Edge Functions

## Authentication, CORS, and request bodies

### In-function JWT verification

With the legacy gateway check disabled, validate the bearer token inside the request handler with `auth.getClaims(token)` before using its claims. Use the injected `SUPABASE_URL` for the project URL inside the local runtime and set `SB_PUBLISHABLE_KEY` as a function secret to supply the opaque publishable key.

```ts
import { createClient } from 'npm:@supabase/supabase-js@2'

const client = createClient(Deno.env.get('SUPABASE_URL')!, Deno.env.get('SB_PUBLISHABLE_KEY')!)

Deno.serve(async (request) => {
  const token = request.headers.get('authorization')?.match(/^Bearer (\S+)$/i)?.[1]
  if (!token) return new Response('Unauthorized', { status: 401 })

  const { data, error } = await client.auth.getClaims(token)
  if (error || !data?.claims) return new Response('Unauthorized', { status: 401 })

  return Response.json({ userId: data.claims.sub })
})
```

### SDK CORS headers

Starting in `supabase-js` v2.95.0, import `corsHeaders` from the SDK's `/cors` export so the allowed request headers track the SDK. Include them in preflight, success, and error responses.

```ts
import { corsHeaders } from 'npm:@supabase/supabase-js@2.95.0/cors'

Deno.serve((request) =>
  request.method === 'OPTIONS'
    ? new Response('ok', { headers: corsHeaders })
    : Response.json({ ok: true }, { headers: corsHeaders })
)
```

### Browser WebSocket authentication

Edge Functions support both incoming upgrades via `Deno.upgradeWebSocket` and outbound WebSocket connections, subject to the worker's lifetime limits. For browser connections, carry the token in an offered `Sec-WebSocket-Protocol` value and verify it in the handler before upgrading, with the gateway JWT check disabled for that function.

### Edge Function MIME types for Blob and File bodies

Source attribution: `2026-10-supabase-supabase-js-release-notes`.

**JavaScript client.**

Starting in v2.117.3, `supabase.functions.invoke()` uses the MIME type declared by a `Blob` or `File` body as the request's `Content-Type`.

### Local gateway CORS

Source attribution: `2026-11-supabase-cli-release-notes`.

From v3.1, the experimental gateway returns 200 for its CORS preflights. For `/functions/v1`, the function must provide its own CORS headers because the gateway has stopped adding `Access-Control-Allow-Origin: *`.

## Authoring, dependencies, and deployment

### Dashboard deployment for Edge Functions

Source attribution: `launch-week-14`.

Create, test, edit, and deploy Edge Functions entirely in the Dashboard. The hosted runtime moved to Deno 2.1.

### Function-local dependencies

Keep `deno.json` and a private registry `.npmrc` in each deployed function's directory. `deno.json` takes precedence over a legacy `import_map.json`, and a legacy map can be selected with `[functions.<name>].import_map` in `supabase/config.toml` or `--import-map` on serve and deploy.

```bash
NPM_CONFIG_REGISTRY=https://registry.example.com/ supabase functions deploy reports
```

### Static files and API deployment

The CLI falls back to API-based deployment when Docker is unavailable, and `--use-api` forces that path. Bundling static files such as Wasm assets requires CLI v2.7.0 or later and a Docker-backed CLI deployment.

```toml
[functions.wasm-add]
static_files = ["./functions/wasm-add/add-wasm/pkg/*"]
```

### Dynamic imports in API-based Function deployment

Source attribution: `2026-10-supabase-cli-release-notes`.

CLI v2.122.0 packages multiline dynamic imports and dynamic imports with import attributes when deploying Edge Functions with `supabase functions deploy --use-api`.

### Edge Function bundles in Studio and the CLI

Local and self-hosted Studio can list, search, inspect, test, and download Edge Functions as ZIP files. To transfer a function, drop its ZIP bundle into the destination project's Dashboard. CLI downloads work without Docker.

### Legacy Node.js applications on Edge Functions

Existing Node.js applications can now be deployed as Edge Functions.

### Edge Function configuration and tests

Source attribution: `2026-09-supabase-cli-release-notes`.

CLI v2.119.0 loads function `deno.json` files as Deno configuration. Edge Function tests gain a new entry point and a Promise-based API.

## Worker lifecycle, quotas, and diagnostics

### Background tasks and local worker lifetime

`EdgeRuntime.waitUntil(promise)` keeps a worker eligible to run after it sends the response, subject to its wall-clock, CPU, and memory limits. Listen for `beforeunload` to log the shutdown reason in `event.detail?.reason`.

Set this in `supabase/config.toml` so local workers can finish background work and keep WebSocket connections open. Restart `supabase functions serve` to pick up edits in this mode.

```toml
[edge_runtime]
policy = "per_worker"
```

### Explicit execution region

Pin the invocation with `x-region: us-east-1`, `?forceFunctionRegion=us-east-1` when headers are unavailable, or `{ region: FunctionRegion.UsEast1 }` in the JavaScript client's `functions.invoke` options. Read the actual region from the `x-sb-edge-region` response header or `SB_REGION` in the worker. Requests pinned via `x-region` stay pinned during a regional outage.

### Nested invocation budget

Outbound `fetch()` calls to functions in the same project share a budget of at least 5,000 requests per minute per request chain, including calls made by downstream functions. When the runtime throws `Deno.errors.RateLimitError`, use its `retryAfterMs` value to delay a retry or round it up to seconds for a `429` response's `Retry-After` header.

### Hosted runtime and project limits

Hosted workers have 256 MB of memory, 2 seconds of CPU time per request excluding async I/O, and a worker lifetime of 150 seconds on Free or 400 seconds on paid plans. The separate 150-second request idle timeout returns `504` if no response is sent. Bundles are limited to 20 MB, and the per-project function limits are 100 on Free, 500 on Pro, and 1,000 on Team, with no count limit on Enterprise.

### Hosted runtime restrictions

Use a custom domain to serve HTML. On the default domain, a `GET` response with `text/html` is rewritten to `text/plain`. The runtime blocks outbound ports 25 and 587 and excludes Web Workers, `node:vm`, and Node dependencies that require multithreading.

### Runtime errors and log limits

A runtime `546 WORKER_LIMIT` means execution was stopped for a resource limit, `503 BOOT_ERROR` means startup failed, and `500 WORKER_ERROR` means the function threw an uncaught error. Inspect **Invocations** for request and response data or **Logs** for worker events and exceptions. Custom logs are capped at 10,000 characters per message and 100 events per function per 10 seconds.

### Per-function Edge Function metrics

Source attribution: `1.26.08`.

The Edge Functions overview shows each function's error rate, execution time, CPU use, and memory use.

### Deployment identifiers and secrets

Hosted `SB_EXECUTION_ID` identifies the isolate, and `DENO_DEPLOYMENT_ID` identifies the deployed code as `{project_ref}_{function_id}_{version}`. Updates made with `supabase secrets set` are available immediately. Each project can hold 100 secrets, with names up to 256 characters and values up to 48 KiB. The `SUPABASE_` prefix is reserved.

## Files, database TLS, and inference

### Persistent S3 mounts

Set `S3FS_ENDPOINT_URL`, `S3FS_REGION`, `S3FS_ACCESS_KEY_ID`, and `S3FS_SECRET_ACCESS_KEY` as function secrets to use an S3-compatible bucket as a filesystem. For example, read an object with `await Deno.readFile('/s3/my-bucket/results.csv')`.

### Invocation-local files

Use `/tmp` for files that only need to survive the current invocation. It has up to 256 MB on Free and 512 MB on paid projects. Synchronous file APIs are available during initial script evaluation only, so use async file APIs in request handlers and timers.

### Local TLS for direct Postgres connections

Hosted Edge Functions come configured for TLS to the project database. To test TLS locally, point `SSL_CERT_FILE` to the downloaded database CA certificate, set `DENO_TLS_CA_STORE=mozilla,system` in the local function environment, and restart `supabase functions serve`.

### Built-in text embeddings in Edge Functions

The Edge Runtime generates 384-dimensional text embeddings without an external API key. Set `EMBEDDING_MODEL_ID` to the runtime's supported built-in text embedding model ID for this example and reuse the session across requests.

```ts
const session = new Supabase.ai.Session(Deno.env.get('EMBEDDING_MODEL_ID')!)

Deno.serve(async (request) => {
  const { input } = await request.json()
  const embedding = await session.run(input, { mean_pool: true, normalize: true })
  return Response.json({ embedding })
})
```

### Self-managed model inference

Set `AI_INFERENCE_API_HOST` to use a self-managed inference server through `Supabase.ai.Session`. For a local Ollama server use `http://host.docker.internal:11434` in the function's environment. For Llamafile, pass `{ mode: 'openaicompatible' }` to `run()` and use the model served by the running instance.

```ts
const session = new Supabase.ai.Session('mistral')
Deno.serve(async () => Response.json(await session.run('Hello', { stream: false })))
```

## Local environment and debugging

### JWKs in the local Edge Function environment

The CLI v2.84.0 prerelease exposes JWKs through an environment variable that local Edge Functions can read for JWT verification.

### Gateway reload after local Edge Runtime restarts

The CLI v2.84.4 prerelease reloads Kong after the local Edge Runtime restarts so function requests reach the restarted runtime.

### Served Edge Function slug

Source attribution: `2026-09-supabase-cli-release-notes`.

CLI v2.117.0 exposes a served Edge Function’s slug in its environment.

### Local Edge Function inspector modes

`--inspect-mode run` accepts a debugger connection during execution, `brk` breaks at the first line, and `wait` delays execution until a debugger attaches. `--inspect` aliases `brk`. Add `--inspect-main` with either inspector flag to attach to the main worker. The port defaults to 8083 and is configurable via `[edge_runtime].inspector_port`.

```bash
supabase functions serve --inspect-mode wait
```

### Noninteractive Edge Function output

Source attribution: `2026-10-supabase-cli-release-notes`.

In v2.121.0, noninteractive `supabase functions serve` defaults to `stream-json` output.
