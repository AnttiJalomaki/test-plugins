# Logging, privacy, and events

## Request identity, bodies, headers, and URL filtering

### Request user data

(`9.0.0`)

`requestDataIntegration` stops populating the event user. Set the user explicitly if you need request identity on events. The integration uses `sendDefaultPii` as a fallback only for IP collection.

### Browser IP inference

(`9.0.0-guide`)

The browser SDK leaves automatic IP inference to the backend’s defaults. Set `sendDefaultPii: true` in `Sentry.init()` to explicitly request IP inference.

### Browser data collection defaults

(`javascript-docs`)

The browser SDK sends user identity data such as IP addresses and IDs, HTTP bodies, and URL query parameters by default, replacing values for built-in denylisted keys such as `auth` and `password` with `[Filtered]`. Set `dataCollection.userInfo` to `false` to disable user identity collection.

```js
import * as Sentry from '@sentry/browser';

Sentry.init({
  dsn: '___PUBLIC_DSN___',
  dataCollection: { userInfo: false },
});
```

### HTTP body collection

(`modern-server-frameworks`)

Set `dataCollection: { httpBodies: [] }` to disable HTTP body collection. In TanStack Start, set it in both the client and server initializers to disable collection on both sides.

### HTTP header collection shorthand

(`2026-09-sentry-javascript-sdks-release-notes`)

From 10.75.0, pass a `CollectBehavior` value directly as `dataCollection: { httpHeaders: behavior }` in SDK initialization.

### Joined Set-Cookie headers

(`2026-09-sentry-javascript-sdks-release-notes`)

In 11.1.0, header collection splits joined `Set-Cookie` values into separate cookies.

### URL query parameter collection

(`2026-09-sentry-javascript-sdks-release-notes`)

From 10.75.2, `dataCollection.urlQueryParams` governs the query parameters in collected URLs as well as separately collected query strings.

### Browser query parameter filtering

(`2026-10-sentry-javascript-sdks-release-notes-1`)

In 11.7.0, `dataCollection.urlQueryParams` also covers `event.request.url`, `browser.*` and `resource.*` span names with `traceLifecycle: 'static'`, the `lcp.url` and `browser.web_vital.lcp.url` attributes, fetch, XHR, and navigation breadcrumb URLs, and `elementTimingIntegration`'s `ui.element.url`. In 11.8.0, coverage also includes the `Referer` header.

### URL fragment filtering

(`2026-11-sentry-javascript-sdks-release-notes-2`)

From 11.17.0, `dataCollection.urlQueryParams` filters `key=value` pairs in URL fragments and drops parameter-bearing fragments when set to `false`. This applies to `url.full`, `url.fragment`, request URLs, and breadcrumbs. Plain anchors such as `#details` and hash route paths such as `#/settings` are preserved.

### Stack-frame variable filtering

(`10.68.0`)

Filter captured `stackFrameVariables` by variable name to control which variables are reported with a frame.

## Error capture, processing, and deduplication

### Console exception classification and unhandled reporting

(`9.0.0`; `9.0.0-guide`)

Exceptions captured by `captureConsoleIntegration` are marked `handled: true` by default, which changes how handled and unhandled errors are counted.

With `attachStackTrace: true`, configure `Sentry.captureConsoleIntegration({ handled: false })` to keep reporting captured console messages as unhandled.

### Request data helpers

(`9.0.0-guide`)

Replace `addRequestDataToEvent` and `addNormalizedRequestDataToEvent` with `httpRequestToRequestData` and assign its result to `event.request`.

### Browser errors from other realms

(`10.69.0-10.70.0`)

The browser SDK recognizes error objects from other JavaScript realms, such as an iframe, when capturing exceptions.

### Error sampling after `beforeSend`

(`10.69.0-10.70.0`)

The SDK runs `beforeSend` before applying `sampleRate` to error events. Session updates still occur when error sampling drops an event.

### Default Node.js and Bun error deduplication

(`2026-10-sentry-javascript-sdks-release-notes-1`)

From 11.2.0, the Node.js and Bun SDKs send only the first of two consecutive captures of the same error. Remove the default integration if both events should be sent.

```js
Sentry.init({
  integrations: defaults => defaults.filter(integration => integration.name !== 'Dedupe'),
});
```

### Suppressed errors in exception chains

(`2026-10-sentry-javascript-sdks-release-notes-1`)

From 11.8.0, the `LinkedErrors` integration supports `SuppressedError` when collecting linked exceptions.

### WebAssembly stack frames

(`2026-09-sentry-javascript-sdks-release-notes`)

In 11.1.0, `wasm://` stack frames are mapped to registered debug images for symbolication.

### Bun system error capture

(`2026-10-sentry-javascript-sdks-release-notes-2`)

In 11.10.0, the Bun SDK enables `systemErrorIntegration()` by default.

## Structured logs and shared attributes

### Experimental log options

(`10.0.0`)

Remove `enableLogs` and `beforeSendLog` from `_experiments` in SDK initialization. These are top-level options.

### Searchable message parameters

(`structured-logs`)

Use `Sentry.logger.fmt` as a tagged template to make interpolated values searchable as log attributes.

```js
Sentry.logger.info(Sentry.logger.fmt`Order ${orderId} created`);
```

### Shared attribute value types

(`structured-logs`)

For logs and metrics, `setAttribute()` and `setAttributes()` are available from SDK 10.61.0. Attribute values can be strings, numbers, booleans, or arrays of these values.

### Console and Consola ingestion

(`structured-logs`)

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

(`structured-logs`)

Logs emitted during an active span automatically include `sentry.trace.parent_span_id`. On platforms with Session Replay, logs emitted during an active replay include `sentry.replay_id`.

## Feedback and Replay

### Replay flushing on feedback

(`10.0.0`; `10.0.0-guide`)

Submitting feedback flushes Replay by default in v10. The `_experiments.autoFlushOnFeedback` option is removed, so an explicit opt-in is unnecessary. Remove any remaining `_experiments.autoFlushOnFeedback: false` settings from Replay configuration.

### Report dialog error callback

(`2026-09-sentry-javascript-sdks-release-notes`)

In 11.1.0, `showReportDialog` accepts an `onError` callback.

```js
Sentry.showReportDialog({ onError: () => console.error('Could not open the report dialog') });
```

### Replay breadcrumb masking

(`2026-10-sentry-javascript-sdks-release-notes-2`)

In 10.77.1 and 11.10.0, Replay's attribute masking applies to breadcrumb messages.

### Feedback under Trusted Types

(`2026-11-sentry-javascript-sdks-release-notes-2`)

From 11.18.0, the feedback widget renders without assigning to `innerHTML`, allowing it to run with Trusted Types enforcement.

## Metrics reports and SDK configuration reports

### Metrics rate-limit category

(`2026-10-sentry-javascript-sdks-release-notes-2`)

From 11.9.0 and 10.78.0, use the `trace_metric` data category for metrics rate limits and client reports.

### SDK configuration reports

(`2026-11-sentry-javascript-sdks-release-notes-2`)

From 11.17.0, SDK configuration reports include explicitly configured integrations and their options and omit DSN, release, and dist. From 11.18.0, they identify browser runtimes, omit environment, and report placeholders for `initialScope` values and non-finite numbers.
