# Stripe Node SDK

For the shared July Dahlia SDK pin, see [API release and SDK compatibility](events-and-releases.md#api-release-policy-and-sdk-compatibility).

## API pins, runtime requirements, and package tags

### Node SDK API pins

Node SDK 18.0.0 pins `2025-03-31.basil`, 19.0.0 pins `2025-09-30.clover`, 20.0.0 pins `2025-11-17.clover`, and 21.0.0 pins `2026-03-25.dahlia`. Read the installed SDK's pin from `Stripe.API_VERSION` starting in 18.4.0. [v18](https://github.com/stripe/stripe-node/pull/2279) · [API_VERSION](https://github.com/stripe/stripe-node/pull/2365) · [v19](https://github.com/stripe/stripe-node/blob/master/CHANGELOG.md#1900---2025-09-30) · [v20](https://github.com/stripe/stripe-node/blob/master/CHANGELOG.md#2000---2025-11-18) · [v21](https://github.com/stripe/stripe-node/blob/v21.0.0/CHANGELOG.md)

### Node.js floor and Endive API pins (Node SDK; 2026-10-stripe-release-notes)

Node SDK 23.0.0 requires Node.js 20 or later and pins `2026-09-30.endive`. Version 23.1.0 pins `2026-10-28.endive`, and both API versions are accepted when creating webhook endpoints with the corresponding SDK release. [23.0.0](https://raw.githubusercontent.com/stripe/stripe-node/v23.0.0/CHANGELOG.md) · [23.1.0](https://raw.githubusercontent.com/stripe/stripe-node/v23.1.0/CHANGELOG.md)

### November Endive API pin (Node SDK; 2026-11-stripe-release-notes)

Node SDK 23.2.0 pins `2026-11-18.endive` and accepts that version in `api_version` when creating webhook endpoints. [23.2.0 release notes](https://raw.githubusercontent.com/stripe/stripe-node/v23.2.0/CHANGELOG.md)

### Node API major version constant

Starting in Node 22.5.0, read the SDK’s API major version from `stripe.major_api_version`. [Version constant](https://github.com/stripe/stripe-node/pull/2799)

### Node runtime and TypeScript installation

Node SDK 18.1.0 makes `@types/node` an optional peer dependency. Version 19.0.0 drops Node.js releases below 16, and 21.0.0 drops Node.js 16. [Node types](https://github.com/stripe/stripe-node/pull/2169) · [v19 runtime](https://github.com/stripe/stripe-node/pull/2432) · [v21 runtime](https://github.com/stripe/stripe-node/pull/2609)

### npm release tags

Starting in 19.0.0, use `latest`, `public-preview`, or `private-preview` in package installs and CI scripts that pinned the retired `beta` tag. [npm tags](https://github.com/stripe/stripe-node/pull/2405)

## Type and precision migrations

### Removed TypeScript aliases

Version 18.0.0 removes `AccountDebitSource` in favor of `Account` and drops old parameter aliases for nested operations. Use the parent resource and operation in the replacement name, for example `AccountListCapabilitiesParams`, `CustomerRetrieveCashBalanceParams`, `InvoiceUpdateLineItemParams`, and `TransferCreateReversalParams`. [Full alias mapping](https://github.com/stripe/stripe-node/pull/2286)

### Node v23 type migrations (Node SDK; 2026-10-stripe-release-notes)

Remove reads of `object`, `has_more`, and `url` from `V2List<T>`. Use the operation-specific v2 types for request addresses and the client's `.errors` for both type and value access after removal of the top-level `ErrorType` export. [V2 list types](https://github.com/stripe/stripe-node/pull/2856) · [Address types](https://raw.githubusercontent.com/stripe/stripe-node/v23.0.0/CHANGELOG.md) · [Error export](https://github.com/stripe/stripe-node/pull/2865)

### API v2 response types

In 19.0.0, move the `EventDestination`, `Event`, `EventBase`, and `Events.RelatedObject` type references from `Stripe.V2` to `Stripe.V2.Core`. V2 delete calls return `V2DeletedObject` with the deleted ID and object type, and nullable response properties previously typed as `prop: T | null` become optional `prop?: T`. [Event namespace](https://github.com/stripe/stripe-node/pull/2427) · [V2 response changes](https://github.com/stripe/stripe-node/pull/2398)

### Dahlia decimal fields

In 21.0.0, fields defined as `decimal_string` use `Stripe.Decimal` in requests and responses across both API versions. Construct values from strings and use `.toString()` when writing them to text storage, including fields such as `Price.unit_amount_decimal`, `InvoiceItem.quantity_decimal`, and v2 account person `percent_ownership`. [Decimal migration](https://github.com/stripe/stripe-node/pull/2617)

```ts
const amount = Stripe.Decimal.from('1.23');
const storedAmount = amount.toString();
```

### API v2 64-bit integers

Version 21.0.0 adds runtime support for v2 fields that encode 64-bit integers as strings. Preserve that precision when persisting or transforming these values. [V2 integer support](https://github.com/stripe/stripe-node/pull/2600)

### Non-exhaustive Node enums

Node 22.4.0 uses the shared `OtherString` type to mark non-exhaustive string enums. Keep a fallback when branching on one of these values because the API can return strings outside the listed literals. [Enum typing](https://github.com/stripe/stripe-node/pull/2786)

## Webhook parsing and signature verification

### Webhook helper access

In 18.0.0, `webhooks` is an object on both `Stripe` and client instances. Replace calls like `Stripe.webhooks().constructEvent(...)` with `Stripe.webhooks.constructEvent(...)`. [Webhook helper change](https://github.com/stripe/stripe-node/pull/2277)

### Node thin webhook parser and event types

In 19.0.0, replace `parseThinEvent()` with `parseEventNotification()` and replace `Stripe.ThinEvent` with the typed `Stripe.V2.EventNotification` union. For types outside the union, use `UnknownEventNotification`, whose `fetchEvent()` is typed in 19.1.0 and whose `fetchRelatedObject()` returns `null` when the payload has no `related_object`. [Parser and types](https://github.com/stripe/stripe-node/pull/2370) · [Unknown notifications](https://github.com/stripe/stripe-node/pull/2453)

### Dahlia webhook format enforcement

In 21.0.0, the SDK throws when a payload is sent to the parser for the other webhook format. Use `stripe.webhooks.constructEvent(payload, signature, secret)` for snapshots and `stripe.parseEventNotification(payload, signature, secret)` for thin notifications. [Webhook parser changes](https://github.com/stripe/stripe-node/pull/2618) · [Format checks](https://github.com/stripe/stripe-node/pull/2616)

### Webhook signing secret validation (Node SDK; 2026-09-stripe-release-notes)

Node SDK 22.6.2 rejects empty webhook signing secrets during signature verification. [Webhook secret validation](https://github.com/stripe/stripe-node/pull/2841)

### Webhook timestamp and secret validation (Node SDK; 2026-10-stripe-release-notes)

In 23.0.0, omitting `tolerance` from `stripe.webhooks.signature.verifyHeader()` or `verifyHeaderAsync()` now applies `Webhook.DEFAULT_TOLERANCE`, and `stripe.webhooks.constructEvent(payload, signature, secret, 0)` skips timestamp tolerance checking. Version 23.0.1 also rejects signing secrets made entirely of ASCII whitespace. [Tolerance](https://github.com/stripe/stripe-node/pull/2876) · [Secret validation](https://github.com/stripe/stripe-node/pull/2885)

### Parsing previously verified thin notifications

Starting in Node 22.5.0, call `stripe.parseEventNotificationWithoutVerification(payload)` to recover an `EventNotification` from a payload you already verified, such as a queued notification. The event parsing helpers also accept native EventBridge and Azure Event Grid payloads. [Event parsing helpers](https://github.com/stripe/stripe-node/pull/2794)

### Parsing already verified webhook payloads (Node SDK; 2026-10-stripe-release-notes)

Replace the removed top-level `Stripe.constructEventWithoutVerification()` with `stripe.webhooks.constructEventWithoutVerification(payload)` after independently verifying the payload. [Parser migration](https://github.com/stripe/stripe-node/pull/2862)

## Event notification types, handlers, and request context

### Request context

Version 18.3.0 types `stripeContext` on both `StripeConfig` and `RequestOptions`, and 19.0.0 adds `StripeContext`, which serializes to a header value and replaces the string type of `EventNotification.context`. In 19.0.0, the SDK preserves `Stripe-Context` on v1 requests and `Stripe-Account` on v2 requests, so omit `stripeAccount` when using `stripeContext` to avoid sending both headers. [Context option](https://github.com/stripe/stripe-node/pull/2354) · [Context class and headers](https://github.com/stripe/stripe-node/pull/2426)

### Event notification handler behavior (Node SDK; 2026-10-stripe-release-notes)

In 23.0.0, `EventNotification` supports singleton related objects, and `EventNotificationHandler` callback clients use the event's context, including when the original client has a `stripeAccount` option. In 23.0.1, `handle()` verifies signatures asynchronously for providers such as Web Crypto, and `on()` callbacks fall back to the full `EventNotification` union when the type cannot be narrowed. [Singletons](https://github.com/stripe/stripe-node/pull/2844) · [Account context](https://github.com/stripe/stripe-node/pull/2850) · [Async verification and callback types](https://github.com/stripe/stripe-node/pull/2895)

### Thin notifications for v1 resources (Node SDK; 2026-10-stripe-release-notes)

Endive types thin notifications for v1 resources, such as `V1PaymentIntentSucceededEvent` with a related `PaymentIntent`, and adds `snapshot_event` to `V2.Core.Event`. The October SDK adds more granular subscription, invoice, and Financial Connections notifications and exposes `customer` and `subscription` on the upcoming-invoice notification. [September Endive](https://github.com/stripe/stripe-node/pull/2832) · [October Endive](https://github.com/stripe/stripe-node/pull/2893)

### Event notification fetch context (Node SDK; 2026-11-stripe-release-notes)

In Node SDK 23.2.0, `fetchEvent()` and the related-object fetch helper for notifications returned by `events.retrieve()` or `events.list()` apply the notification context before issuing requests, so those requests use the correct `Stripe-Context` and `Stripe-Account` headers. [Fetch context fix](https://github.com/stripe/stripe-node/pull/2924)

## API v2 pagination, filters, and query serialization

### API v2 pagination and event filters

In 18.0.0, v2 list methods use auto-pagination or the returned `next_page_url` and `previous_page_url` for traversal. For `V2.Core.EventListParams` in 20.0.0, move `gt`, `gte`, `lt`, or `lte` under `created`. [Pagination](https://github.com/stripe/stripe-node/pull/2279) · [Event filters](https://github.com/stripe/stripe-node/pull/2502)

### Indexed API v2 query arrays

Starting in 20.0.0, v2 retrieve and list calls send array queries as `?include[0]=foo&include[1]=bar`. Update mocks and request matchers that expect repeated `include` keys. [Query serialization](https://github.com/stripe/stripe-node/pull/2497)

### GET and DELETE query serialization (Node SDK; 2026-09-stripe-release-notes)

Node SDK 22.6.1 correctly serializes schema-coerced values such as `Decimal` in GET and DELETE query parameters. [Request coercion fix](https://github.com/stripe/stripe-node/pull/2835)

### API v2 date-time range filters (Node SDK; 2026-11-stripe-release-notes)

Pass RFC 3339 strings such as `2026-11-18T00:00:00Z` as date-time range bounds. The SDK retains the numeric bound types for compatibility, and the API rejects numeric bounds. [Date-time filters](https://raw.githubusercontent.com/stripe/stripe-node/v23.2.0/CHANGELOG.md)

### API v2 Search pagination (Node SDK; 2026-10-stripe-release-notes)

Node SDK 23.0.1 adds `V2SearchResult<T>` and supports auto-pagination for v2 search responses. [API v2 Search](https://github.com/stripe/stripe-node/pull/2884)

### API v2 list failure handling

Version 20.3.1 fixes a crash in v2 list calls. Before the fix, an API error such as a 4xx or 5xx could terminate Node with `UnhandledPromiseRejection`. [List error handling](https://github.com/stripe/stripe-node/pull/2571)

## HTTP transport, streaming, errors, and notices

### Raw file streaming

Version 18.1.1 adds `host` and `streaming` to `rawRequest` options, which lets a client stream file contents from the file host. [Raw request options](https://github.com/stripe/stripe-node/pull/2308)

```ts
const file = await stripe.rawRequest(
  'GET', '/v1/files/file_123/contents', {},
  { host: 'files.stripe.com', streaming: true }
);
```

### HTTP client errors and response metadata (Node SDK; 2026-10-stripe-release-notes)

Version 23.0.0 classifies stalled or truncated response bodies as `StripeConnectionError` and supports `NodeHttpClient` requests intercepted by Nock 14 or MSW. In 23.0.1, the fetch HTTP client populates `lastResponse.statusCode` for successful JSON responses. [Connection errors](https://github.com/stripe/stripe-node/pull/2868) · [Interceptors](https://raw.githubusercontent.com/stripe/stripe-node/v23.0.0/CHANGELOG.md) · [Fetch status](https://raw.githubusercontent.com/stripe/stripe-node/v23.0.1/CHANGELOG.md)

### Multipart file creation (Node SDK; 2026-11-stripe-release-notes)

In `files.create()` multipart requests, the SDK now omits `undefined` parameters, encodes `null` as an empty string, and sends `Date` values as Unix timestamps. [Multipart encoding](https://raw.githubusercontent.com/stripe/stripe-node/v23.2.0/CHANGELOG.md)

### OAuth errors

Version 21.0.0 adds dedicated OAuth error classes. Check type-based handling of errors from OAuth calls when upgrading. [OAuth error classes](https://github.com/stripe/stripe-node/pull/2604)

### SDK error messages (Node SDK; 2026-11-stripe-release-notes)

When a request ID is available, the SDK prefixes it to the error's `message`. Webhook signature verification errors can point to an incorrect signing secret or an altered body when the `Stripe-Signature` header includes diagnostic metadata. [Request IDs](https://github.com/stripe/stripe-node/pull/2927) · [Webhook diagnostics](https://raw.githubusercontent.com/stripe/stripe-node/v23.2.0/CHANGELOG.md)

### Inactive API operation confirmation error (Node SDK; 2026-11-stripe-release-notes)

Handle `inactive_api_operation_confirmation_required` on SDK errors and on `Invoice.last_finalization_error`, `PaymentIntent.last_payment_error`, `SetupAttempt.setup_error`, `SetupIntent.last_setup_error`, and `Terminal.Reader.action.api_error`. [Error code coverage](https://github.com/stripe/stripe-node/pull/2919)

### SDK notices in test and sandbox (Node SDK; 2026-10-stripe-release-notes)

Set `STRIPE_SUPPRESS_NOTICES=true` to suppress notices in test and sandbox environments outside detected agent sessions. [Notice setting](https://github.com/stripe/stripe-node/pull/2853)

## Invoice, subscription, and payment bindings

### Removed invoice preview and usage methods

Version 18.0.0 removes `invoices.retrieveUpcoming()` and `invoices.listUpcomingLines()`, along with `subscriptionItems.createUsageRecord()` and `subscriptionItems.listUsageRecordSummaries()`. [Removed SDK methods](https://github.com/stripe/stripe-node/pull/2279)

### Invoice payment references

In 18.0.0, `Charge.invoice`, `PaymentIntent.invoice`, and `Invoice.payment_intent` are removed. Read `Invoice.payments` or list or retrieve `InvoicePayment` objects, and use `Invoice.confirmation_secret` when you need the invoice's client secret. [Invoice payment model](https://github.com/stripe/stripe-node/pull/2279)

### Checkout shipping response path

With 18.0.0, read the shipping address and name from `session.collected_information.shipping_details`. The nested type drops `carrier`, `phone`, and `tracking_number`. [Checkout response type](https://github.com/stripe/stripe-node/pull/2279)

### Subscription item periods and cancellation

Version 18.0.0 moves `current_period_start` and `current_period_end` to `SubscriptionItem`. Starting in 18.4.0, subscription creation, updates, and invoice preview `subscription_details` accept `min_period_end` or `max_period_end` as `cancel_at` values. [Period fields](https://github.com/stripe/stripe-node/pull/2279) · [Cancellation options](https://github.com/stripe/stripe-node/pull/2379)

### Billing thresholds

Version 18.0.0 removes `billing_thresholds` from subscription, subscription item, schedule, and invoice preview types. Version 18.2.0 restores it. [Removal](https://github.com/stripe/stripe-node/pull/2279) · [Restoration](https://github.com/stripe/stripe-node/pull/2338)

### Payment Record reporting

Version 19.2.0 adds `PaymentAttemptRecord` for listing and retrieving attempts. Use `PaymentRecord` to retrieve a payment record or report a payment, payment attempt, or refund. [Payment Record resources](https://github.com/stripe/stripe-node/pull/2469)

### Invoice and credit note links to Payment Records

In 19.2.0, invoice payment attachment accepts `payment_record`, and invoice payment list filters accept `payment: { type: 'payment_record', payment_record: recordId }`. Credit note create and preview requests and responses support `refunds[].payment_record_refund` and `refunds[].type`, and 19.2.1 adds the `payment_record` discriminant to `InvoicePayment.payment.type`. [Payment Record links](https://github.com/stripe/stripe-node/pull/2469) · [Invoice payment type](https://github.com/stripe/stripe-node/pull/2492)

## Accounts, reserves, and Financial Connections bindings

### Accounts v2 SDK resources

Version 20.1.0 pins `2025-12-15.clover` and adds `V2.Core.Account`, `AccountPerson`, `AccountLink`, `AccountToken`, and `AccountPersonToken` under the v2 core namespace. Close accounts with `close`, delete persons with `del`, and create and retrieve both kinds of token through their respective resources. [Accounts v2 SDK bindings](https://github.com/stripe/stripe-node/pull/2522)

### Account Session report components

Version 18.5.0 adds `balance_report`, `payout_details`, and `payout_reconciliation_report` to Account Session components. Remove `balance_report` and `payout_reconciliation_report` from component configuration when moving to 19.0.0. [Basil components](https://github.com/stripe/stripe-node/pull/2384) · [Clover changes](https://github.com/stripe/stripe-node/pull/2402)

### Weekly payout days

In 19.0.0, `settings.payouts.schedule.weekly_payout_days` on Account creation, updates, and responses drops `saturday` and `sunday`. [Payout schedule types](https://github.com/stripe/stripe-node/blob/master/CHANGELOG.md#1900---2025-09-30)

### Reserve balance transactions and webhooks

Version 20.3.0 adds `risk_reserved` to `BalanceTransaction.balance_type` and `reserve_hold` and `reserve_release` to `BalanceTransaction.type`. Version 20.4.0 adds snapshot events `reserve.hold.created`, `reserve.hold.updated`, `reserve.plan.created`, `reserve.plan.disabled`, `reserve.plan.expired`, `reserve.plan.updated`, and `reserve.release.created`. [Balance transactions](https://github.com/stripe/stripe-node/pull/2564) · [Reserve events](https://github.com/stripe/stripe-node/pull/2581)

### Financial Connections account number events

Version 20.0.0 adds `financial_connections.account.account_numbers_updated` and `financial_connections.account.upcoming_account_number_expiry` as snapshot events for Financial Connections Accounts. The Account exposes `account_numbers`, and `FinancialConnections.Session.client_secret` can now be `null`. [Financial Connections contracts](https://github.com/stripe/stripe-node/pull/2495)

## Terminal and Tax helpers

### Terminal reader actions

Version 18.2.0 adds `collect_inputs` and test helpers `succeed_input_collection` and `timeout_input_collection`. Version 18.3.0 adds separate `collect_payment_method` and `confirm_payment_intent` reader actions and the snapshot event `terminal.reader.action_updated`. [Input collection](https://github.com/stripe/stripe-node/pull/2338) · [Payment actions](https://github.com/stripe/stripe-node/pull/2348)

### Terminal onboarding links

Version 20.0.0 exposes `Terminal.OnboardingLink.create` for generating a Terminal onboarding link. [Terminal onboarding method](https://github.com/stripe/stripe-node/pull/2495)

### Tax association lookup

Version 20.0.0 exposes `Tax.Association.find` to look up a tax association. [Tax Association method](https://github.com/stripe/stripe-node/pull/2495)

## Claimable sandboxes

### Claimable sandboxes (Node SDK; 2026-11-stripe-release-notes)

`V2.Core.ClaimableSandbox` supports `create`, `retrieve`, and `renew_onboarding_link`, and `RateLimitError` can report `claimable_sandbox_creation_rate_limit_exceeded` or `claimable_sandbox_testing_creation_rate_limit_exceeded`. The sandbox is the related object in `V2CoreClaimableSandboxCreatedEvent`, `V2CoreClaimableSandboxUpdatedEvent`, `V2CoreClaimableSandboxClaimedEvent`, `V2CoreClaimableSandboxExpiringEvent`, and `V2CoreClaimableSandboxExpiredEvent`. [Sandbox operations and notifications](https://github.com/stripe/stripe-node/pull/2919)
