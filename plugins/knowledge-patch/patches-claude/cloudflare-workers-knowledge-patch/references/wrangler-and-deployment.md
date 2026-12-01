# Wrangler and deployment

## CLI migrations and resource operations

### Node.js support lifecycle

Wrangler v4 supports Node.js releases in the Current, Active LTS, or Maintenance LTS phases of the official lifecycle. Upgrade development and CI environments still pinned to Node.js 16 or 18 to a supported release.

### Removed publish and project creation commands

Wrangler v4 removes features previously deprecated in v2 and v3. Replace `wrangler publish` with `wrangler deploy`, `wrangler pages publish` with `wrangler pages deploy`, and `wrangler generate` with `npm create cloudflare@latest`.

### Wrangler v4 removals (batch `2025`)

Use `getPlatformProxy()` with the same arguments as `getBindingsProxy()` and `wrangler --version` in place of `wrangler version`. Remove `usage_model`, migrate `legacy_assets` and `--legacy-assets` to Workers Static Assets, and replace `node_compat` and `--node-compat` with the `nodejs_compat` compatibility flag.

### Workers Sites and service environments (batch `2025`)

Wrangler v4 deprecates Workers Sites and service environments enabled through `legacy_env`. Migrate to Workers Static Assets and Wrangler environments, respectively.

### Pages development proxy options

Wrangler v3 deprecated `-- <command>`, `--proxy`, and `--script-path` for `wrangler pages dev`. Build the static assets into a directory and serve it directly to more closely reproduce production asset handling.

```sh
wrangler pages dev ./dist
```

### Legacy Worker upload configuration

When migrating a Wrangler v1 project, use a top-level `main` for the Worker entry point in place of `build.upload.main` and `build.upload.dir` or `site.entry-point`. Move `build.upload.rules` to top-level `rules` and remove `build.upload.format` so Wrangler infers the Worker format.

### Zone inference for routes

Wrangler v2 deprecated the top-level `zone_id` and can infer the zone from `route` or `routes`. In `wrangler dev`, it can also infer the zone from `dev.host`.

### Wrangler v4 resource commands (batch `2025`)

KV key and bulk operations and R2 object operations now default to local data. Add `--remote` to scripts that target deployed resources, for example `wrangler kv key get --binding MY_KV my-key --remote`.

### Wrangler v4 dynamic imports (batch `2025`)

The esbuild upgrade from 0.17.19 to 0.24 bundles every file matching expressions such as `import('./data/' + kind + '.json')` and supports `using` with RPC. Wrangler can now update esbuild in minor releases.

### Upgrading to the `cf` 1.0 release candidate (batch `2026-11-cloudflare-workers-release-notes`)

`cf` 1.0.0-rc.1 writes Build Output to `.cloudflare/output/v1/` and rebuilds on the first deploy. Vite builds require `@cloudflare/vite-plugin` 2.0.0-rc.0 or later, and Wrangler builds require Wrangler 4.163.0 or later. Replace `cf workers secrets bulk` with `cf workers secrets bulk-edit`.

When updating scripts from early betas, pass the Preview name with `cf previews deploy --preview-name my-preview`, use kebab-case generated command names, and read prompts and progress from stderr. Set `accountId` in `cloudflare.config.ts` or `CLOUDFLARE_ACCOUNT_ID` to select an account across runs. Local state moved to `.cloudflare/state` and streaming tail consumers moved to `experimental.streamingTailConsumers`.

Use `cf deploy ./dist` to deploy an assets-only Worker without a build, `cf deploy --no-provision` to fail when a binding lacks a resource ID, and `cf deploy --dry-run` to preview project setup changes. `cf dev`, `cf build`, and `cf deploy` offer `cf migrate` when they find a Wrangler config.

## Authentication and API requests

### Wrangler authentication profiles (batch `2026`)

Wrangler can bind a named, account-scoped OAuth login to a directory and its descendants. Use `--profile` for a single command and set `account_id` in the Worker config to pin the target account. `CLOUDFLARE_API_TOKEN` takes precedence over profiles.

```sh
wrangler auth create client-a
wrangler auth activate client-a ~/clients/client-a
wrangler deploy --profile client-a
```

### Wrangler device-code login (batch `2026-07-30-2026-08-14`)

Starting in Wrangler 4.119.0, `npx wrangler login --device` prints a verification URL and user code, then polls while you approve the login in a browser on any device. This avoids the localhost callback in SSH sessions or containers. Add `--browser=false` to suppress automatic browser launch.

### Optional OAuth scopes

In the Wrangler or API MCP server consent dialog, select **Edit Permissions** to choose optional scopes. If a command or tool needs a scope you skipped, reauthorize the client and grant it.

### Custom CLI API headers (batch `2026-11-cloudflare-workers-release-notes`)

Wrangler 4.160.0 and `cf` 1.0.0-beta.29 accept JSON in `CLOUDFLARE_API_HEADERS` to add headers or override generated API headers, except protected body and transport headers.

```sh
export CLOUDFLARE_API_HEADERS='{"X-Custom-Header":"value"}'
```

## Routes and deployment controls

### `workers.dev` default when routes are configured

`workers_dev` defaults to `true` when the Wrangler config has neither `route` nor `routes`, and to `false` when routes are configured. Set `workers_dev = true` explicitly to keep the `workers.dev` URL when you add a route.

### Dashboard-managed routes

When both Wrangler and the dashboard define routes, the deployment uses the routes from Wrangler. To manage routes in the dashboard, remove `route` and `routes` from the Wrangler config and set `workers_dev = false`.

### Worker bundle size limit

Free and paid plans now allow up to 64 MiB of uncompressed Worker code per bundle. Use the `Total Upload` figure from this dry run to check the limit.

```sh
wrangler deploy --outdir bundled/ --dry-run
```

### Wrangler startup inspection (batch `2026-07-30-2026-08-14`)

In Wrangler 4.116.0 and later, `wrangler check startup` reports raw and gzip bundle sizes and summarizes sampled, active, garbage collection, and idle time. It still writes `worker-startup.cpuprofile` for flamegraph inspection. The profile measures local startup. Use a deployment or version upload to measure startup on the platform.

### Gradual Deployment targeting and support

Use a version override to send a request to a specific Worker version during a Gradual Deployment. Gradual Deployments also work with Smart Placement enabled or with an mTLS binding.

### Rollbacks across secret changes

When a rollback through the Deployments API would change a secret value, pass `?force=true` to confirm and proceed.

### Temporary preview accounts API

Collect the user's acceptance of the terms and privacy policy, obtain and solve the proof-of-work challenge, then create the preview account. Deploy with the returned account ID and API token and give the user both the deployed URL and the claim URL.

```sh
curl -X POST 'https://api.cloudflare.com/client/v4/provisioning/previews/challenge' \
  -H 'Content-Type: application/json' --data '{}'

# Supply the token and checkpoints from the solved challenge.
curl -X POST 'https://api.cloudflare.com/client/v4/provisioning/previews' \
  -H 'Content-Type: application/json' --data '{
    "termsOfService": "https://www.cloudflare.com/terms/",
    "privacyPolicy": "https://www.cloudflare.com/privacypolicy/",
    "acceptTermsOfService": "yes",
    "challengeToken": "<CHALLENGE_TOKEN>",
    "solution": { "checkpoints": "<BASE64_CHECKPOINTS>" }
  }'
```

## Build environments and retention

### Node.js default for Workers Builds (batch `2026-07-30-2026-08-14`)

Workers Builds now defaults to Node.js `24.18.0`, and the build image also preinstalls `22.23.2`. Set `NODE_VERSION`, `.nvmrc`, or `.node-version` to select a different build version.

### pnpm 10 in Workers Builds

Workers Builds supports pnpm 10 projects with their existing configuration.

### Superseded Workers Builds

Workers Builds skips a queued build when a newer build for the same trigger is also queued.

### Workers Builds retention (batch `2026-10-cloudflare-workers-release-notes`)

Workers Builds removes build records and logs 90 days after each build finishes. The resulting Worker versions and deployments remain in version history for rollback. To retain logs longer, download them through the Workers Builds **Get build logs** API before expiry.

### Worker version and Pages deployment retention (batch `2026-11-cloudflare-workers-release-notes`)

Worker versions and Pages deployments expire after 30 days, except for the 100 most recent and currently deployed Worker versions or the current Pages production deployment. Expiry removes rollback targets and invalidates their Version URLs, including `--preview-alias` URLs, or their Pages preview URLs. Worker Preview URLs serve the latest deployment of that Preview.

## Observability, access, and billing

### Tracing and custom span lifetime

#### Automatic tracing (batch `2025`)

With `enable_workers_observability_tracing` (2025-11-05), `observability.enabled` also enables tracing. On older compatibility dates, use `{"observability":{"traces":{"enabled":true}}}` in your Wrangler JSON configuration.

#### Local Worker tracing (batch `2026-07-30-2026-08-14`)

`wrangler dev` and `vite dev` automatically capture OpenTelemetry spans for handlers, outbound `fetch()` calls, and binding calls, with correlated console logs and any custom spans. Inspect them in Local Explorer or use its OpenAPI schema at `/cdn-cgi/local/explorer/api` to find its read-only endpoint for querying local traces and logs and inspecting binding state. The development tooling prints the URL when it detects an agent session.

#### Agent traces

With Workers tracing enabled, Think and Flue emit agent traces automatically. For direct AI SDK v6 or v7 calls, call generation methods through `wrapAISDK(ai)` and pass `{ storeMessages: true, storeTools: true }` as its second argument to opt in to recording those payloads.

```js
import * as ai from "ai";
import { wrapAISDK } from "agents/observability/ai";

const tracedAI = wrapAISDK(ai);
```

#### Explicit custom span lifetime

`tracing.startActiveSpan()` keeps the span open after its callback returns. Call `span.end()` when the work completes or is canceled.

```js
import { tracing } from "cloudflare:workers";

export default {
  fetch() {
    return tracing.startActiveSpan("stream-response", (span) => {
      const body = new ReadableStream({
        pull(controller) {
          controller.enqueue(new TextEncoder().encode("complete\n"));
          controller.close();
          span.end();
        },
        cancel() {
          span.end();
        },
      }, { highWaterMark: 0 });
      return new Response(body);
    });
  },
};
```

#### Queue metrics tracing (batch `2026-10-cloudflare-workers-release-notes`)

Workers traces now include spans for `queue.metrics()` calls.

### Logs, exceptions, and profiling

#### Preview warnings in Tail Workers

Since 2025-10-22, warnings from preview sessions also reach the attached Tail Worker.

#### Tail event truncation

A Tail Worker event with `truncated: true` indicates that the event buffer filled up and events were dropped.

#### Internal error references

Some runtime exceptions include a reference ID after `internal error`. Include that ID in support requests so the failure can be identified.

#### Explicit error reporting

The global `reportError(err)` first emits a global `error` event. By default, the error then appears in console output and in Tail Worker exceptions.

#### Tail exception stack traces

Exceptions reported to Tail Workers include a `stack` property when a stack trace is available.

#### Streaming logs with `cf` (batch `2026-11-cloudflare-workers-release-notes`)

`cf observability tail` streams newline-delimited JSON and accepts `--worker`, `--zone`, or `--all` to select events. Enable Workers Logs for the target Worker and optionally supply inline JSON or a file for `--filters`, for example `cf observability tail --worker my-worker --filters @filters.json`.

#### Profiling a Worker Preview (batch `2026-11-cloudflare-workers-release-notes`)

Capture a CPU or heap profile for a specific Worker Preview deployment, or use `latest` for the newest one. To profile a Durable Object on a Preview, use its ID from the Preview's own namespace.

```sh
cf previews deployments profile latest --worker my-worker --preview my-preview --duration-ms 5000 --profile-type cpu > preview-cpu.pprof
```

### Access identities and namespace permissions

#### Worker-level Access policies and identity (batch `2026-07-30-2026-08-14`)

Access policies follow a Worker across its routes, custom domains, `workers.dev` URL, and preview URLs as those endpoints change. In Workers & Pages or through the Workers API, protect one Worker or set a private default for all existing and future Workers, with per-Worker exemptions for public services. Apply protection to previews alone or to previews and production, and choose who can sign in by account membership, email address, or email domain.

On an authenticated request, read `ctx.access.aud` and await `ctx.access.getIdentity()` for the user's email, name, and groups.

```js
export default {
  async fetch(request, env, ctx) {
    if (!ctx.access) return new Response("Unauthorized", { status: 401 });
    const identity = await ctx.access.getIdentity();
    return Response.json({ aud: ctx.access.aud, email: identity?.email });
  },
};
```

In `wrangler dev`, configure `access.dev` in `wrangler.jsonc` to inject a test identity. Remove the `dev` block to exercise unauthenticated requests.

```jsonc
{
  "access": {
    "dev": { "aud": "my-app", "identity": { "email": "admin@example.com" } }
  }
}
```

#### Dispatch namespace permissions (batch `2026-11-cloudflare-workers-release-notes`)

Scope an account-owned API token to **Specified Namespaces**, or a member or User Group policy to **Individual Namespaces**. The chosen role applies to current and future Workers in those namespaces.

- **Workers Namespace Metadata Read-Only** can view Workers, settings, and bindings.
- **Workers Namespace Content Read-Only** also lets you read script code and see secret names.
- **Workers Namespace Editor** can create, deploy, update, and delete Workers and manage their secrets.
- **Workers Namespace Admin** also lets you view, update, and delete the namespace itself.

### Rate limiting, alerts, and spend policies

#### Weighted rate limiting (batch `2026-11-cloudflare-workers-release-notes`)

Pass `delta` to a Rate Limiting binding's `limit()` to consume multiple units from the same key's allowance, for example `await env.MY_RATE_LIMITER.limit({ key: userId, delta: 10 })`. The default weight is 1, local development requires Wrangler 4.157.0 or later, and TypeScript support starts at `@cloudflare/workers-types` 5.20261106.1.

#### Default pay-as-you-go budget alerts

Eligible accounts without an existing budget alert get a $10 account-level alert starting with their next billing cycle. It emails the day after usage-based spend reaches the threshold, and the threshold can be edited in **Manage Account > Billing > Billable Usage**.

#### Spending limits that block invocations (batch `2026-11-cloudflare-workers-release-notes`)

A product-specific `usage_block` spend policy applies to recorded usage in the current subscription billing period. When it takes effect, a Workers policy blocks new invocations. Usage resumes if you raise the limit above recorded spend, turn it off, remove it, or start a new billing period. Reporting and blocking can lag, so spend can exceed the threshold.

```sh
cf billing spend-policies create --name 'Workers spending limit' --product-id workers --enabled true --threshold-cents 5000 --action usage_block
```

Use US cents for the threshold and `--product-id durable_objects` for a separate Durable Objects limit.
