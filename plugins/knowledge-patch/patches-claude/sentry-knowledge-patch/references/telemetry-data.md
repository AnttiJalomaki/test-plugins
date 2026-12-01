# Telemetry Data, Sessions, and Logs

## Request data, identity, and privacy

### Request user data

Source batch: `9.0.0`.

`requestDataIntegration` stops populating the event user. Set the user explicitly if you need request identity on events. The integration uses `sendDefaultPii` as a fallback only for IP collection.

### Browser IP inference

Source batch: `9.0.0-guide`.

The browser SDK leaves automatic IP inference to the backend’s defaults. Set `sendDefaultPii: true` in `Sentry.init()` to explicitly request IP inference.

### Browser data collection defaults

Source batch: `javascript-docs`.

The browser SDK sends user identity data such as IP addresses and IDs, HTTP bodies, and URL query parameters by default, replacing values for built-in denylisted keys such as `auth` and `password` with `[Filtered]`. Set `dataCollection.userInfo` to `false` to disable user identity collection.

```js
import * as Sentry from '@sentry/browser';

Sentry.init({
  dsn: '___PUBLIC_DSN___',
  dataCollection: { userInfo: false },
});
```

### Request data helpers

Source batch: `9.0.0-guide`.

Replace `addRequestDataToEvent` and `addNormalizedRequestDataToEvent` with `httpRequestToRequestData` and assign its result to `event.request`.

### Stack-frame variable filtering

Source batch: `10.68.0`.

Filter captured `stackFrameVariables` by variable name to control which variables are reported with a frame.

### HTTP header collection shorthand

Source batch: `2026-09-sentry-javascript-sdks-release-notes`.

From 10.75.0, pass a `CollectBehavior` value directly as `dataCollection: { httpHeaders: behavior }` in SDK initialization.

### Joined Set-Cookie headers

Source batch: `2026-09-sentry-javascript-sdks-release-notes`.

In 11.1.0, header collection splits joined `Set-Cookie` values into separate cookies.

### HTTP body collection

Source batch: `modern-server-frameworks`.

Set `dataCollection: { httpBodies: [] }` to disable HTTP body collection. In TanStack Start, set it in both the client and server initializers to disable collection on both sides.

### URL query parameter collection

Source batch: `2026-09-sentry-javascript-sdks-release-notes`.

From 10.75.2, `dataCollection.urlQueryParams` governs the query parameters in collected URLs as well as separately collected query strings.

### Browser query parameter filtering

Source batch: `2026-10-sentry-javascript-sdks-release-notes-1`.

In 11.7.0, `dataCollection.urlQueryParams` also covers `event.request.url`, `browser.*` and `resource.*` span names with `traceLifecycle: 'static'`, the `lcp.url` and `browser.web_vital.lcp.url` attributes, fetch, XHR, and navigation breadcrumb URLs, and `elementTimingIntegration`'s `ui.element.url`. In 11.8.0, coverage also includes the `Referer` header.

### URL fragment filtering

Source batch: `2026-11-sentry-javascript-sdks-release-notes-2`.

From 11.17.0, `dataCollection.urlQueryParams` filters `key=value` pairs in URL fragments and drops parameter-bearing fragments when set to `false`. This applies to `url.full`, `url.fragment`, request URLs, and breadcrumbs. Plain anchors such as `#details` and hash route paths such as `#/settings` are preserved.

## Error capture and processing

### Console exception classification

Source batch: `9.0.0`.

Exceptions captured by `captureConsoleIntegration` are marked `handled: true` by default, which changes how handled and unhandled errors are counted.

Source batch: `9.0.0-guide`.

With `attachStackTrace: true`, configure `Sentry.captureConsoleIntegration({ handled: false })` to keep reporting captured console messages as unhandled.

### Node.js worker threads

Source batch: `9.0.0`.

The Node SDK can capture exceptions from `worker_threads`. The `processThreadBreadcrumbIntegration` integration was removed.

### Browser errors from other realms

Source batch: `10.69.0-10.70.0`.

The browser SDK recognizes error objects from other JavaScript realms, such as an iframe, when capturing exceptions.

### Error sampling after `beforeSend`

Source batch: `10.69.0-10.70.0`.

The SDK runs `beforeSend` before applying `sampleRate` to error events. Session updates still occur when error sampling drops an event.

### Default Node.js and Bun error deduplication

Source batch: `2026-10-sentry-javascript-sdks-release-notes-1`.

From 11.2.0, the Node.js and Bun SDKs send only the first of two consecutive captures of the same error. Remove the default integration if both events should be sent.

```js
Sentry.init({
  integrations: defaults => defaults.filter(integration => integration.name !== 'Dedupe'),
});
```

### Suppressed errors in exception chains

Source batch: `2026-10-sentry-javascript-sdks-release-notes-1`.

From 11.8.0, the `LinkedErrors` integration supports `SuppressedError` when collecting linked exceptions.

### Deno and Bun request error data

Source batch: `2026-10-sentry-javascript-sdks-release-notes-2`.

From 11.10.0, errors on `HEAD` and `OPTIONS` requests include request data, and both SDKs preserve every response `Set-Cookie` header. Deno captures failures from streaming response sources and marks those request spans as failed.

### Bun system error capture

Source batch: `2026-10-sentry-javascript-sdks-release-notes-2`.

In 11.10.0, the Bun SDK enables `systemErrorIntegration()` by default.

### WebAssembly stack frames

Source batch: `2026-09-sentry-javascript-sdks-release-notes`.

In 11.1.0, `wasm://` stack frames are mapped to registered debug images for symbolication.

### Deno client reports

Source batch: `2026-11-sentry-javascript-sdks-release-notes-2`.

The Deno SDK sends client reports for dropped telemetry starting in 11.16.0.

### SDK configuration reports

Source batch: `2026-11-sentry-javascript-sdks-release-notes-2`.

From 11.17.0, SDK configuration reports include explicitly configured integrations and their options and omit DSN, release, and dist. From 11.18.0, they identify browser runtimes, omit environment, and report placeholders for `initialScope` values and non-finite numbers.

## Sessions and release health

### Session scope

Source batch: `9.0.0`.

The SDK always reads the current session from the isolation scope. A session attached only to a local scope is ignored by session tracking.

### Node.js session collection

Source batch: `9.0.0`.

The Node SDK collects request sessions through HTTP instrumentation and provides `processSessionIntegration()` for process sessions.

### Session tracking controls

Source batch: `9.0.0-guide`.

Replace `autoSessionTracking` with integration settings. To disable tracking in browsers, remove `browserSessionIntegration()` from the default integrations. In Node.js, set `trackIncomingRequestsAsSessions: false` on `httpIntegration()` to disable request sessions.

### Node.js release health sessions

Source batch: `2026-10-sentry-javascript-sdks-release-notes-1`.

From 11.7.0, the Node SDK drops the process session when it records the first request session. Scripts, CLIs, and workers without request sessions keep the process session, as do servers configured with `httpServerIntegration({ sessions: false })`.

### Deno and Bun request sessions

Source batch: `2026-10-sentry-javascript-sdks-release-notes-2`.

`denoServeIntegration()` in 11.9.0 and `bunServerIntegration()` in 11.10.0 record a session for each request and send the aggregates when `release` is set. Pass `sessions: false` to turn off request sessions or set `sessionFlushingDelayMS` to change the aggregation delay.

## Feedback and Replay

### Replay feedback flushing

Source batches: `10.0.0`, `10.0.0-guide`.

Submitting feedback now flushes Replay by default, so an explicit `_experiments.autoFlushOnFeedback` opt-in is unnecessary. Remove any remaining `_experiments.autoFlushOnFeedback: false` settings from Replay configuration because v10 removes the option.

### Report dialog error callback

Source batch: `2026-09-sentry-javascript-sdks-release-notes`.

In 11.1.0, `showReportDialog` accepts an `onError` callback.

```js
Sentry.showReportDialog({ onError: () => console.error('Could not open the report dialog') });
```

### Replay breadcrumb masking

Source batch: `2026-10-sentry-javascript-sdks-release-notes-2`.

In 10.77.1 and 11.10.0, Replay's attribute masking applies to breadcrumb messages.

### Feedback under Trusted Types

Source batch: `2026-11-sentry-javascript-sdks-release-notes-2`.

From 11.18.0, the feedback widget renders without assigning to `innerHTML`, allowing it to run with Trusted Types enforcement.

## Structured logs and shared attributes

### Experimental log options

Source batch: `10.0.0`.

Remove `enableLogs` and `beforeSendLog` from `_experiments` in SDK initialization. These are top-level options.

### Searchable message parameters

Source batch: `structured-logs`.

Use `Sentry.logger.fmt` as a tagged template to make interpolated values searchable as log attributes.

```js
Sentry.logger.info(Sentry.logger.fmt`Order ${orderId} created`);
```

### Console and Consola ingestion

Source batch: `structured-logs`.

Configure `consoleLoggingIntegration` with the console methods to capture in `levels`. From SDK 10.13.0, additional console arguments become searchable attributes such as `message.parameter.0` and `message.parameter.1`. For Consola, `Sentry.createConsolaReporter()` is available from SDK 10.12.0.

```js
Sentry.init({
  dsn,
  enableLogs: true,
  integrations: [Sentry.consoleLoggingIntegration({ levels: ["log", "warn", "error"] })],
});

console.log("Executed action for user", 123, true);
```

### Trace and replay correlation

Source batch: `structured-logs`.

Logs emitted during an active span automatically include `sentry.trace.parent_span_id`. On platforms with Session Replay, logs emitted during an active replay include `sentry.replay_id`.

### Shared attributes for spans, logs, and metrics

Source batch: `streamed-spans`.

Use `Sentry.setAttribute()` or `Sentry.setAttributes()` to attach shared metadata to streamed spans, logs, and metrics. Keep tags for error events. Use the same attribute methods on `getGlobalScope()` for app-wide values or on the current scope for values local to an operation.

```js
Sentry.getGlobalScope().setAttribute("service", "checkout");

Sentry.withScope((scope) => {
  scope.setAttributes({ request_id: requestId, priority: true });
  return Sentry.startSpan({ name: "process-order" }, processOrder);
});
```

Source batch: `structured-logs`.

For logs and metrics, `setAttribute()` and `setAttributes()` are available from SDK 10.61.0. Attribute values can be strings, numbers, booleans, or arrays of these values.

## Metrics rate limits

### Metrics rate-limit category

Source batch: `2026-10-sentry-javascript-sdks-release-notes-2`.

From 11.9.0 and 10.78.0, use the `trace_metric` data category for metrics rate limits and client reports.

## Cron monitoring

### Node.js cron monitors

Source batch: `2026-11-sentry-javascript-sdks-release-notes-1`.

In 11.11.0, add `Sentry.cronJobIntegration({ excludeJobs: ['cleanup'] })` to `integrations` to monitor named `CronJob` instances from `cron` 4.3 or later. Each name becomes a monitor slug. The SDK also adds `nodeCronIntegration()` for `node-cron` and `nodeScheduleIntegration()` for `node-schedule`. Migrate from `Sentry.cron.instrumentCron` and `Sentry.cron.instrumentNodeCron` to their corresponding integrations.

### Cron schedule conversion

Source batch: `2026-11-sentry-javascript-sdks-release-notes-1`.

From 11.14.0, `Sentry.cron.instrumentCron`, `instrumentNodeCron`, and `instrumentNodeSchedule` use the server's time zone when the job supplies none. For schedules monitors cannot represent exactly, such as per-second schedules, the wrapper omits the monitor config and preserves the schedule configured on the monitor.

### Cloudflare Cron Trigger monitoring

Source batch: `2026-10-sentry-javascript-sdks-release-notes-1`.

From 11.7.0, opt in with `cronTriggersIntegration()` to send check-ins and create a monitor on the first run using the trigger schedule. The `monitorSlug` callback can return a slug, settings such as `{ monitorSlug: 'daily-report', maxRuntime: 30 }`, or `undefined` to skip a trigger.

```ts
// src/instrument.server.ts with the Cloudflare Vite plugin
import * as Sentry from '@sentry/cloudflare';

export default Sentry.defineCloudflareOptions(env => ({
  dsn: env.SENTRY_DSN,
  integrations: [
    Sentry.cronTriggersIntegration({
      monitorSlug: cron => cron === '30 9 * * MON-FRI' ? 'daily-report' : undefined,
    }),
  ],
}));
```

Pass the integration to `Sentry.withSentry` when deploying directly with Wrangler. Omitting `monitorSlug` derives the slug from the cron expression.
