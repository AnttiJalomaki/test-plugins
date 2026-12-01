# Wrangler, Vite, Types, and Testing

## CLI migrations and resource defaults

### Wrangler v4 resource commands

(2025)

KV key and bulk operations and R2 object operations now default to local data. Add `--remote` to scripts that target deployed resources, for example `wrangler kv key get --binding MY_KV my-key --remote`.

### Wrangler v4 removals

(2025)

Use `getPlatformProxy()` with the same arguments as `getBindingsProxy()` and `wrangler --version` in place of `wrangler version`. Remove `usage_model`, migrate `legacy_assets` and `--legacy-assets` to Workers Static Assets, and replace `node_compat` and `--node-compat` with the `nodejs_compat` compatibility flag.

### Workers Sites and service environments

(2025)

Wrangler v4 deprecates Workers Sites and service environments enabled through `legacy_env`. Migrate to Workers Static Assets and Wrangler environments, respectively.

### Removed publish and project creation commands

(wrangler-v4-migration)

Wrangler v4 removes features previously deprecated in v2 and v3. Replace `wrangler publish` with `wrangler deploy`, `wrangler pages publish` with `wrangler pages deploy`, and `wrangler generate` with `npm create cloudflare@latest`.

### Node.js support lifecycle

(wrangler-v4-migration)

Wrangler v4 supports Node.js releases in the Current, Active LTS, or Maintenance LTS phases of the official lifecycle. Upgrade development and CI environments still pinned to Node.js 16 or 18 to a supported release.

### Legacy Worker upload configuration

(wrangler-deprecations)

When migrating a Wrangler v1 project, use a top-level `main` for the Worker entry point in place of `build.upload.main` and `build.upload.dir` or `site.entry-point`. Move `build.upload.rules` to top-level `rules` and remove `build.upload.format` so Wrangler infers the Worker format.

### Zone inference for routes

(wrangler-deprecations)

Wrangler v2 deprecated the top-level `zone_id` and can infer the zone from `route` or `routes`. In `wrangler dev`, it can also infer the zone from `dev.host`.

### Pages development proxy options

(wrangler-deprecations)

Wrangler v3 deprecated `-- <command>`, `--proxy`, and `--script-path` for `wrangler pages dev`. Build the static assets into a directory and serve it directly to more closely reproduce production asset handling.

```sh
wrangler pages dev ./dist
```

### Wrangler v4 dynamic imports

(2025)

The esbuild upgrade from 0.17.19 to 0.24 bundles every file matching expressions such as `import('./data/' + kind + '.json')` and supports `using` with RPC. Wrangler can now update esbuild in minor releases.

### Upgrading to the `cf` 1.0 release candidate

(2026-11-cloudflare-workers-release-notes)

`cf` 1.0.0-rc.1 writes Build Output to `.cloudflare/output/v1/` and rebuilds on the first deploy. Vite builds require `@cloudflare/vite-plugin` 2.0.0-rc.0 or later, and Wrangler builds require Wrangler 4.163.0 or later. Replace `cf workers secrets bulk` with `cf workers secrets bulk-edit`.

When updating scripts from early betas, pass the Preview name with `cf previews deploy --preview-name my-preview`, use kebab-case generated command names, and read prompts and progress from stderr. Set `accountId` in `cloudflare.config.ts` or `CLOUDFLARE_ACCOUNT_ID` to select an account across runs. Local state moved to `.cloudflare/state` and streaming tail consumers moved to `experimental.streamingTailConsumers`.

Use `cf deploy ./dist` to deploy an assets-only Worker without a build, `cf deploy --no-provision` to fail when a binding lacks a resource ID, and `cf deploy --dry-run` to preview project setup changes. `cf dev`, `cf build`, and `cf deploy` offer `cf migrate` when they find a Wrangler config.

## Authentication and API requests

### Wrangler authentication profiles

(2026)

Wrangler can bind a named, account-scoped OAuth login to a directory and its descendants. Use `--profile` for a single command and set `account_id` in the Worker config to pin the target account. `CLOUDFLARE_API_TOKEN` takes precedence over profiles.

```sh
wrangler auth create client-a
wrangler auth activate client-a ~/clients/client-a
wrangler deploy --profile client-a
```

### Wrangler device-code login

(2026-07-30-2026-08-14)

Starting in Wrangler 4.119.0, `npx wrangler login --device` prints a verification URL and user code, then polls while you approve the login in a browser on any device. This avoids the localhost callback in SSH sessions or containers. Add `--browser=false` to suppress automatic browser launch.

### Custom CLI API headers

(2026-11-cloudflare-workers-release-notes)

Wrangler 4.160.0 and `cf` 1.0.0-beta.29 accept JSON in `CLOUDFLARE_API_HEADERS` to add headers or override generated API headers, except protected body and transport headers.

```sh
export CLOUDFLARE_API_HEADERS='{"X-Custom-Header":"value"}'
```

## Vite configuration and local bindings

### Vite Worker configuration

(2025)

In dev and build, the Vite plugin resolves the entry Worker config from `configPath`, then `CLOUDFLARE_VITE_WRANGLER_CONFIG_PATH`, then a root `wrangler.jsonc`, `wrangler.json`, or `wrangler.toml`. The plugin applies a `config` object or customizer function after loading the file and defaults the Vite environment name to the Worker name with hyphens replaced by underscores.
```ts
import { cloudflare } from "@cloudflare/vite-plugin";
import { defineConfig } from "vite";

export default defineConfig({
  plugins: [cloudflare({ configPath: "./worker/wrangler.jsonc", viteEnvironment: { name: "ssr" } })],
});
```

### Auxiliary Workers in Vite

(2025)

Each `auxiliaryWorkers` entry needs an explicit `configPath`, a programmatic `config`, or both. The entry Worker can reach auxiliary Workers through service bindings. Deploy each auxiliary Worker with `wrangler deploy -c dist/<auxiliary-worker>/wrangler.json`.

### Vite development settings

(2025)

State persists to `.wrangler/state` unless `persistState` supplies a `{ path }` or is set to `false`. `remoteBindings` defaults to `true`, `inspectorPort` defaults to `9229`, and `tunnel: { name: "my-tunnel", autoStart: true }` opens a named tunnel at startup.

### Local Artifacts bindings

(2026-11-cloudflare-workers-release-notes)

Artifacts bindings use local repositories by default in Wrangler dev, the Workers Vite plugin, and the Workers Vitest integration. Use the latest Wrangler with Git 2.32 or later on `PATH`. Local repositories emit Artifacts events for testing Workflow subscriptions, and the `remote` returned by `env.ARTIFACTS.create("starter-repo")` points to the local dev session for Git clone and push. Set `remote = true` on the binding to use deployed repositories.

```toml
[[artifacts]]
binding = "ARTIFACTS"
namespace = "default"
```

## Type generation and integration tests

### Runtime types v5

(2026)

`@cloudflare/workers-types` v5 removes dated entrypoints. The root entrypoint tracks the latest stable compatibility settings, and `@cloudflare/workers-types/experimental` exposes experimental APIs. For types that match a Worker's flags and date, run `wrangler types` and add `./worker-configuration.d.ts` to `compilerOptions.types` in `tsconfig.json`. Use `--include-env=false` to omit the generated binding types or `wrangler types --check` to verify a committed file in CI.

### Module rules affect generated declarations

(typescript)

Wrangler uses the module rules in your configuration's `rules` setting when generating declarations for module imports. Regenerate the declarations after changing those rules so TypeScript sees the current module types.

### Integration tests against production builds

(2026)

Wrangler's `createTestHarness()` serves Workers built with Wrangler or the Workers Vite plugin locally in any Node.js test runner. Use `server.fetch()` to dispatch requests through configured routes and `server.reset()` between tests to reset storage. Use the harness in place of `unstable_startWorker()` or `unstable_dev()` for integration tests.

```js
import { createTestHarness } from "wrangler";

const server = createTestHarness({
  workers: [{ configPath: "./wrangler.jsonc" }],
});
await server.listen();
try {
  const response = await server.fetch("http://example.com/");
  if (!response.ok) throw new Error(`Unexpected status ${response.status}`);
} finally {
  await server.close();
}
```

### Workers Vitest v1 package migration

(1)

Version 1 moves from `@cloudflare/vitest-pool-workers` to `@cloudflare/vitest-plugin`. Update the dependency, package imports, and test TypeScript `types` entries to the new name, or run the codemod to update all three.

```sh
npx @cloudflare/codemods vitest:pool-workers-to-vitest-plugin
```

### Outbound request mocks in Workers tests

(1)

Use the `@msw/cloudflare` integration to mock outbound requests made by Workers under Vitest.

## Observability, Tracing, Logs, and Profiling

### Tracing locally and on the platform

#### Automatic tracing

(2025)

With `enable_workers_observability_tracing` (2025-11-05), `observability.enabled` also enables tracing. On older compatibility dates, use `{"observability":{"traces":{"enabled":true}}}` in your Wrangler JSON configuration.

#### Local Worker tracing

(2026-07-30-2026-08-14; product-changelog)

`wrangler dev` and `vite dev` automatically capture OpenTelemetry spans for handlers, outbound `fetch()` calls, and binding calls, with correlated console logs and any custom spans. Inspect them in Local Explorer or use the OpenAPI schema at `/cdn-cgi/local/explorer/api` to find its read-only endpoint for querying local traces and logs and inspecting binding state. The development tooling prints the URL when it detects an agent session.

#### Agent traces

(product-changelog)

With Workers tracing enabled, Think and Flue emit agent traces automatically. For direct AI SDK v6 or v7 calls, call generation methods through `wrapAISDK(ai)` and pass `{ storeMessages: true, storeTools: true }` as its second argument to opt in to recording those payloads.

```js
import * as ai from "ai";
import { wrapAISDK } from "agents/observability/ai";

const tracedAI = wrapAISDK(ai);
```

#### Explicit custom span lifetime

(product-changelog)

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

#### Queue metrics tracing

(2026-10-cloudflare-workers-release-notes)

Workers traces now include spans for `queue.metrics()` calls.

### Tail events and error reporting

#### Streaming logs with `cf`

(2026-11-cloudflare-workers-release-notes)

`cf observability tail` streams newline-delimited JSON and accepts `--worker`, `--zone`, or `--all` to select events. Enable Workers Logs for the target Worker and optionally supply inline JSON or a file for `--filters`, for example `cf observability tail --worker my-worker --filters @filters.json`.

#### Preview warnings in Tail Workers

(runtime-changelog)

Since 2025-10-22, warnings from preview sessions also reach the attached Tail Worker.

#### Tail event truncation

(runtime-changelog)

A Tail Worker event with `truncated: true` indicates that the event buffer filled up and events were dropped.

#### Tail exception stack traces

(runtime-changelog)

Exceptions reported to Tail Workers include a `stack` property when a stack trace is available.

#### Explicit error reporting

(runtime-changelog)

The global `reportError(err)` first emits a global `error` event. By default, the error then appears in console output and in Tail Worker exceptions.

#### Internal error references

(runtime-changelog)

Some runtime exceptions include a reference ID after `internal error`. Include that ID in support requests so the failure can be identified.

### Startup and Preview profiling

#### Wrangler startup inspection

(2026-07-30-2026-08-14)

In Wrangler 4.116.0 and later, `wrangler check startup` reports raw and gzip bundle sizes and summarizes sampled, active, garbage collection, and idle time. It still writes `worker-startup.cpuprofile` for flamegraph inspection. The profile measures local startup. Use a deployment or version upload to measure startup on the platform.

#### Profiling a Worker Preview

(2026-11-cloudflare-workers-release-notes)

Capture a CPU or heap profile for a specific Worker Preview deployment, or use `latest` for the newest one. To profile a Durable Object on a Preview, use its ID from the Preview's own namespace.

```sh
cf previews deployments profile latest --worker my-worker --preview my-preview --duration-ms 5000 --profile-type cpu > preview-cpu.pprof
```

## Deployments, Access, Builds, and Usage

### Routes, Access policies, and namespace permissions

#### `workers.dev` default when routes are configured

(wrangler-deprecations)

`workers_dev` defaults to `true` when the Wrangler config has neither `route` nor `routes`, and to `false` when routes are configured. Set `workers_dev = true` explicitly to keep the `workers.dev` URL when you add a route.

#### Dashboard-managed routes

(wrangler-deprecations)

When both Wrangler and the dashboard define routes, the deployment uses the routes from Wrangler. To manage routes in the dashboard, remove `route` and `routes` from the Wrangler config and set `workers_dev = false`.

#### Worker-level Access policies and identity

(2026-07-30-2026-08-14)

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

#### Dispatch namespace permissions

(2026-11-cloudflare-workers-release-notes)

Scope an account-owned API token to **Specified Namespaces**, or a member or User Group policy to **Individual Namespaces**. The chosen role applies to current and future Workers in those namespaces.

- **Workers Namespace Metadata Read-Only** can view Workers, settings, and bindings.
- **Workers Namespace Content Read-Only** also lets you read script code and see secret names.
- **Workers Namespace Editor** can create, deploy, update, and delete Workers and manage their secrets.
- **Workers Namespace Admin** also lets you view, update, and delete the namespace itself.

### Build environments, limits, and retention

#### Node.js default for Workers Builds

(2026-07-30-2026-08-14)

Workers Builds now defaults to Node.js `24.18.0`, and the build image also preinstalls `22.23.2`. Set `NODE_VERSION`, `.nvmrc`, or `.node-version` to select a different build version.

#### pnpm 10 in Workers Builds

(runtime-changelog)

Workers Builds supports pnpm 10 projects with their existing configuration.

#### Superseded Workers Builds

(product-changelog)

Workers Builds skips a queued build when a newer build for the same trigger is also queued.

#### Worker bundle size limit

(product-changelog)

Free and paid plans now allow up to 64 MiB of uncompressed Worker code per bundle. Use the `Total Upload` figure from this dry run to check the limit.

```sh
wrangler deploy --outdir bundled/ --dry-run
```

#### Workers Builds retention

(2026-10-cloudflare-workers-release-notes)

Workers Builds removes build records and logs 90 days after each build finishes. The resulting Worker versions and deployments remain in version history for rollback. To retain logs longer, download them through the Workers Builds **Get build logs** API before expiry.

#### Worker version and Pages deployment retention

(2026-11-cloudflare-workers-release-notes)

Worker versions and Pages deployments expire after 30 days, except for the 100 most recent and currently deployed Worker versions or the current Pages production deployment. Expiry removes rollback targets and invalidates their Version URLs, including `--preview-alias` URLs, or their Pages preview URLs. Worker Preview URLs serve the latest deployment of that Preview.

### Deployment targeting and placement

#### Gradual Deployment targeting and support

(runtime-changelog)

Use a version override to send a request to a specific Worker version during a Gradual Deployment. Gradual Deployments also work with Smart Placement enabled or with an mTLS binding.

#### Rollbacks across secret changes

(runtime-changelog)

When a rollback through the Deployments API would change a secret value, pass `?force=true` to confirm and proceed.

#### Smart Placement with D1

(2025)

Since 2025-02-13, Smart Placement applies its regular placement logic to Workers with D1 bindings, without automatically placing them with the database.

#### Temporary preview accounts API

(product-changelog)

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

### Rate limits, spending, and scheduled execution

#### Weighted rate limiting

(2026-11-cloudflare-workers-release-notes)

Pass `delta` to a Rate Limiting binding's `limit()` to consume multiple units from the same key's allowance, for example `await env.MY_RATE_LIMITER.limit({ key: userId, delta: 10 })`. The default weight is 1, local development requires Wrangler 4.157.0 or later, and TypeScript support starts at `@cloudflare/workers-types` 5.20261106.1.

#### Spending limits that block invocations

(2026-11-cloudflare-workers-release-notes)

A product-specific `usage_block` spend policy applies to recorded usage in the current subscription billing period. When it takes effect, a Workers policy blocks new invocations. Usage resumes if you raise the limit above recorded spend, turn it off, remove it, or start a new billing period. Reporting and blocking can lag, so spend can exceed the threshold.

```sh
cf billing spend-policies create --name 'Workers spending limit' --product-id workers --enabled true --threshold-cents 5000 --action usage_block
```

Use US cents for the threshold and `--product-id durable_objects` for a separate Durable Objects limit.

#### Default pay-as-you-go budget alerts

(product-changelog)

Eligible accounts without an existing budget alert get a $10 account-level alert starting with their next billing cycle. It emails the day after usage-based spend reaches the threshold, and the threshold can be edited in **Manage Account > Billing > Billable Usage**.

#### Cron Trigger limits

(runtime-changelog)

A Worker can have more than three Cron Triggers. The limit applies to the account's total across all Workers.
