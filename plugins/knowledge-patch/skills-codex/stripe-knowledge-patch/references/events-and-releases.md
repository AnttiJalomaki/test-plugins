# Events, Destinations, and API Releases

[Node event notification support](node-sdk.md#event-notification-types-context-and-retrieval) and [Python event parsing and filters](python-sdk.md#event-parsing-context-and-filters).

## API and SDK releases

### SDK releases for each API version
Version boundary: Changed in Acacia

Each API release ships a new SDK for every supported language. The SDKs continue to use semantic versioning, with each SDK version directly associated with an API release.

Source: <https://stripe.com/blog/introducing-stripes-new-api-release-process>

### July Dahlia API pin
Version boundary: Changed in Node v22.4.0 and Python v15.4.0

Both SDKs pin API version `2026-07-29.dahlia` and accept it in `WebhookEndpointCreateParams.api_version`.

Source: <https://api.github.com/repos/stripe/stripe-node/releases/tags/v22.4.0>, <https://api.github.com/repos/stripe/stripe-python/releases/tags/v15.4.0>

### List total counts
Version boundary: Removed in 2025-03-31.basil

List API methods no longer support expanding `total_count`.

Source: <https://docs.stripe.com/changelog/basil>

### OpenAPI coverage for v2
Version boundary: Added in 2026-01-28.clover

A unified OpenAPI specification includes v2 endpoints and events alongside v1 endpoints in one file.

Source: <https://docs.stripe.com/changelog/clover>

## Event destination configuration

### Event destination pagination
Version boundary: Removed in 2025-03-31.basil

Event destination listing no longer accepts the `page` parameter.

Source: <https://docs.stripe.com/changelog/basil>

### Azure Event Grid event destination
Version boundary: Added in 2026-04-22.dahlia

Azure Event Grid is available as an event destination in GA after appearing in the March Dahlia public preview.

Source: <https://docs.stripe.com/changelog/dahlia>

### Event destination sources
Version boundary: Changed in 2026-03-25.dahlia

The event destination `events_from` parameter accepts string values.

Source: <https://docs.stripe.com/changelog/dahlia>

### Event destination limits
Version boundary: unversioned, documented as of 2026-12-20

You can register up to 16 event destinations per livemode or sandbox account. When using versions different from the merchant’s default, you can register up to three uniquely versioned snapshot event destinations.

Source: <https://stripe.com/docs/event-destinations>

## Event payloads, retrieval, and delivery

### Thin event retrieval
Version boundary: Added in 2024-09-30.acacia

The v2 API can retrieve thin events. These events are unversioned and identify related objects by ID.

Source: <https://docs.stripe.com/changelog/acacia>

### Events v2 type filter
Version boundary: Added in 2025-10-29.clover

The Events v2 API supports filtering events by type.

Source: <https://docs.stripe.com/changelog/clover>

### Thin events for API v1 resources
Version boundary: unversioned, documented as of 2026-12-20

Thin events for API v1 resources are available in private preview.

Source: <https://stripe.com/docs/event-destinations>

### Snapshot events from API v2
Version boundary: unversioned, documented as of 2026-12-20

API v2 endpoints can generate snapshot events, which you access through the Events v1 API. Snapshot payloads are versioned, so manage API versions on both the event destination and the client.

Source: <https://stripe.com/docs/event-destinations>

### Fetching thin event details
Version boundary: unversioned, documented as of 2026-12-20

The initial `{EventType}EventNotification` can include a `reason` describing the trigger. Call `fetchRelatedObject()` on the notification to fetch the resource’s latest state in one request, or `fetchEvent()` to retrieve a typed `{EventType}Event` that can include event-specific details in `data` and previous attribute values in `changes`.

```java
com.stripe.model.v2.core.EventNotification notification =
    client.parseEventNotification(payload, signatureHeader, endpointSecret);
if (notification instanceof V1BillingMeterErrorReportTriggeredEventNotification) {
    V1BillingMeterErrorReportTriggeredEventNotification meterNotification =
        (V1BillingMeterErrorReportTriggeredEventNotification) notification;
    Meter meter = meterNotification.fetchRelatedObject();
}
```

Source: <https://stripe.com/docs/event-destinations>

### Event access permissions
Version boundary: unversioned, documented as of 2026-12-20

Viewing events in the Dashboard requires the Admin or Developer role. A secret API key can retrieve all event types by default, and a restricted API key requires `Read` access to the event type’s resource, such as `payment_intent` for `payment_intent.succeeded`.

Source: <https://stripe.com/docs/event-destinations>

### Event history and redelivery
Version boundary: unversioned, documented as of 2026-12-20

The Workbench Events tab shows 13 months of history, with full payloads, delivery attempts, and manual resend for events less than 15 days old, full payloads only for events 16–30 days old, and truncated summaries for events older than 30 days. The Events v2 retrieve and list APIs provide full payloads for the past 30 days.

Source: <https://stripe.com/docs/event-destinations>

## Apps, Activity Logs, and batch jobs

### KYC prerequisite for app distribution
Version boundary: Removed in 2026-04-22.dahlia

Stripe Apps no longer require payments KYC onboarding for app distribution.

Source: <https://docs.stripe.com/changelog/dahlia>

### Activity Logs API
Version boundary: Added in 2026-04-22.preview

The v2 Activity Logs API is in public preview and provides programmatic access to account security activity such as API key management, user invitations, and role changes.

Source: <https://docs.stripe.com/changelog/dahlia>

### Batch jobs in API v2
Version boundary: unversioned, documented as of 2026-07-29

In the March Dahlia public preview, v2 Batch Jobs can run API operations in bulk, such as creating customers or migrating subscriptions.

Source: <https://docs.stripe.com/changelog/dahlia>
