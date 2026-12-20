# Stripe Node SDK

[July Dahlia API pin](events-and-releases.md#july-dahlia-api-pin).

## API pins, runtime support, and release tags

### Default API versions at major upgrades
Version boundary: Changed in 18.0.0, 19.0.0, 20.0.0, and v21.0.0

The Node SDK pins `2025-03-31.basil` in 18.0.0, `2025-09-30.clover` in 19.0.0, `2025-11-17.clover` in 20.0.0, and `2026-03-25.dahlia` in v21.0.0.

Source: <https://github.com/stripe/stripe-node/blob/master/CHANGELOG.md#1800---2025-04-01>, <https://github.com/stripe/stripe-node/blob/master/CHANGELOG.md#1900---2025-09-30>, <https://github.com/stripe/stripe-node/blob/master/CHANGELOG.md#2000---2025-11-18>, <https://api.github.com/repos/stripe/stripe-node/releases/tags/v21.0.0>

### Node.js runtime support
Version boundary: Changed in 19.0.0 and v21.0.0

19.0.0 drops support for Node.js versions below 16 and deprecates Node.js 16. v21.0.0 drops support for Node.js 16.

Source: <https://github.com/stripe/stripe-node/blob/master/CHANGELOG.md#1900---2025-09-30>, <https://api.github.com/repos/stripe/stripe-node/releases/tags/v21.0.0>

### Reading the SDK API pin
Version boundary: Added in 18.4.0

Read `Stripe.API_VERSION` to get the API version pinned by the installed SDK.

Source: <https://github.com/stripe/stripe-node/blob/master/CHANGELOG.md#1840---2025-07-30>

### npm release tags
Version boundary: Changed in 19.0.0

The SDK stops publishing to the `beta` npm tag and uses `latest`, `public-preview`, and `private-preview` according to the release phase.

Source: <https://github.com/stripe/stripe-node/blob/master/CHANGELOG.md#1900---2025-09-30>

### Major API version constant
Version boundary: Added in Node v22.5.0

Read `stripe.major_api_version` to get the major API version exposed by the Node SDK.

Source: <https://api.github.com/repos/stripe/stripe-node/releases/tags/v22.5.0>

### Node.js runtime minimum
Version boundary: Changed in 23.0.0

The Node SDK drops Node.js 18 support and requires Node.js 20 or later.

Source: <https://raw.githubusercontent.com/stripe/stripe-node/v23.0.0/CHANGELOG.md>

### September Endive API pin
Version boundary: Changed in 23.0.0

The Node SDK pins API version `2026-09-30.endive`. The same value is available in `WebhookEndpointCreateParams.api_version`.

Source: <https://raw.githubusercontent.com/stripe/stripe-node/v23.0.0/CHANGELOG.md>

### October Endive API pin
Version boundary: Changed in 23.1.0

The Node SDK pins API version `2026-10-28.endive`. The same value is available in `WebhookEndpointCreateParams.api_version`.

Source: <https://raw.githubusercontent.com/stripe/stripe-node/v23.1.0/CHANGELOG.md>

### November Endive API pin
Version boundary: Changed in 23.2.0

The Node SDK pins API version `2026-11-18.endive`. The same value is available in `WebhookEndpointCreateParams.api_version`.

Source: <https://raw.githubusercontent.com/stripe/stripe-node/v23.2.0/CHANGELOG.md>

### SDK notices in test and sandbox environments
Version boundary: Added in 23.0.0

Set `STRIPE_SUPPRESS_NOTICES=true` to suppress SDK notices in test and sandbox environments. Notices are enabled by default and remain visible when the SDK detects an AI agent.

Source: <https://raw.githubusercontent.com/stripe/stripe-node/v23.0.0/CHANGELOG.md>

## TypeScript types

### Deprecated TypeScript aliases
Version boundary: Removed in 18.0.0

Replace `AccountDebitSource` with `Account`. Endpoint parameter types use names that include the owning resource. Examples include `CapabilityListParams` → `AccountListCapabilitiesParams`, `PersonListParams` → `AccountListPersonsParams`, `CashBalanceRetrieveParams` → `CustomerRetrieveCashBalanceParams`, `FeeRefundCreateParams` → `ApplicationFeeCreateRefundParams`, and `InvoiceLineItemUpdateParams` → `InvoiceUpdateLineItemParams`.

Source: <https://github.com/stripe/stripe-node/blob/master/CHANGELOG.md#%EF%B8%8F-other-breaking-changes-in-the-sdk>

### Decimal request and response values
Version boundary: Changed in v21.0.0

All `decimal_string` fields use `Stripe.Decimal` in requests and responses, including fields such as `Price.unit_amount_decimal`, `InvoiceItem.quantity_decimal`, and `V2.Core.AccountPerson.percent_ownership`. Construct these values with `Decimal.from()` and call `.toString()` when code needs the string representation.

```ts
const unitAmount = Stripe.Decimal.from('1.23');
const unitAmountText = unitAmount.toString();
```

Source: <https://api.github.com/repos/stripe/stripe-node/releases/tags/v21.0.0>

### Non-exhaustive string enum types
Version boundary: Changed in Node v22.4.0

The Node SDK uses a shared `OtherString` type to annotate enums that can contain strings outside their listed values.

Source: <https://api.github.com/repos/stripe/stripe-node/releases/tags/v22.4.0>

### V2 request address types
Version boundary: Changed in 23.0.0

V2 request address fields use operation-specific V2 interfaces in place of shared V1 address parameter types.

Source: <https://raw.githubusercontent.com/stripe/stripe-node/v23.0.0/CHANGELOG.md>

## Queries, pagination, and file requests

### V2 list pagination parameters
Version boundary: Removed in 18.0.0

The SDK removes `page` from all V2 list method parameters. Use the auto-paginator or follow `next_page_url` and `previous_page_url`.

Source: <https://github.com/stripe/stripe-node/blob/master/CHANGELOG.md#1800---2025-04-01>

### Raw file requests
Version boundary: Added in 18.1.1

`rawRequest` accepts `host` and `streaming` in request options. Starting in 18.2.1, data can only be set for `POST` raw requests, and a v2 `GET` no longer emits the erroneous warning.

```ts
const file = await stripe.rawRequest('GET', '/v1/files/file_123/contents', {}, {
  host: 'files.stripe.com',
  streaming: true,
});
```

Source: <https://github.com/stripe/stripe-node/blob/master/CHANGELOG.md#1811---2025-05-19>, <https://github.com/stripe/stripe-node/blob/master/CHANGELOG.md#1821---2025-06-02>

### V2 response types
Version boundary: Changed in 19.0.0

V2 delete methods return a `V2DeletedObject` containing the deleted ID and a string identifying the object type. Previously nullable properties on V2 responses become optional in the SDK types, for example `prop?: string` replaces `prop: string | null`.

Source: <https://github.com/stripe/stripe-node/blob/master/CHANGELOG.md#1900---2025-09-30>

### V2 query array encoding
Version boundary: Changed in 20.0.0

V2 Retrieve and List calls serialize array arguments with indexed keys. Update mocks to expect `?include[0]=foo&include[1]=bar` where they previously expected `?include=foo&include=bar`.

Source: <https://github.com/stripe/stripe-node/blob/master/CHANGELOG.md#2000---2025-11-18>

### V2 list error propagation
Version boundary: Changed in 20.3.1

API failures from V2 List calls can be handled by the caller. Earlier releases could crash Node.js with an `UnhandledPromiseRejection` when the API returned an error.

Source: <https://github.com/stripe/stripe-node/blob/master/CHANGELOG.md#2031---2026-02-05>

### GET and DELETE query serialization
Version boundary: Changed in 22.6.1

The Node SDK correctly serializes schema-coerced values, including `Decimal`, in query parameters for `GET` and `DELETE` requests.

Source: <https://raw.githubusercontent.com/stripe/stripe-node/v22.6.1/CHANGELOG.md>

### V2 list response types
Version boundary: Removed in 23.0.0

`Stripe.V2List<T>` drops the V1-only `object`, `has_more`, and `url` fields. The SDK had never populated these fields.

Source: <https://raw.githubusercontent.com/stripe/stripe-node/v23.0.0/CHANGELOG.md>

### API v2 Search pagination
Version boundary: Added in 23.0.1

The SDK exposes `V2SearchResult<T>` and supports auto-pagination for API v2 Search results.

Source: <https://raw.githubusercontent.com/stripe/stripe-node/v23.0.1/CHANGELOG.md>

### API v2 date-time range filters
Version boundary: Changed in 23.2.0

API v2 date-time range filters accept RFC 3339 strings such as `2026-11-18T00:00:00Z` and reject numeric bounds. The SDK retains numeric bounds for interface compatibility.

Source: <https://raw.githubusercontent.com/stripe/stripe-node/v23.2.0/CHANGELOG.md>

### Multipart parameter encoding for file uploads
Version boundary: Changed in 23.2.0

In `files.create` multipart requests, the SDK omits `undefined` parameters, sends `null` as an empty string, and sends `Date` values as Unix timestamps.

Source: <https://raw.githubusercontent.com/stripe/stripe-node/v23.2.0/CHANGELOG.md>

## Errors and HTTP responses

### OAuth error classes
Version boundary: Changed in v21.0.0

The SDK introduces dedicated OAuth error classes, which changes the error classes OAuth callers can encounter.

Source: <https://api.github.com/repos/stripe/stripe-node/releases/tags/v21.0.0>

### Error type export
Version boundary: Removed in 23.0.0

Use `Stripe.errors` in place of the top-level `ErrorType` export. The `errors` namespace works in both type and value positions.

Source: <https://raw.githubusercontent.com/stripe/stripe-node/v23.0.0/CHANGELOG.md>

### Incomplete HTTP response bodies
Version boundary: Changed in 23.0.0

A response that stalls or is cut off before the full body arrives throws `StripeConnectionError` in place of `StripeAPIError`.

Source: <https://raw.githubusercontent.com/stripe/stripe-node/v23.0.0/CHANGELOG.md>

### Fetch response status codes
Version boundary: Changed in 23.0.1

With the fetch HTTP client, successful JSON responses now populate `lastResponse.statusCode` with the HTTP status code.

Source: <https://raw.githubusercontent.com/stripe/stripe-node/v23.0.1/CHANGELOG.md>

### Request IDs in error messages
Version boundary: Changed in 23.2.0

The SDK prefixes the error's `message` with its `requestId` when a request ID exists.

Source: <https://raw.githubusercontent.com/stripe/stripe-node/v23.2.0/CHANGELOG.md>

### Inactive API operation confirmation error
Version boundary: Added in 23.2.0

The SDK adds `inactive_api_operation_confirmation_required` to the error codes for `StripeError`, `Invoice.last_finalization_error`, `PaymentIntent.last_payment_error`, `SetupAttempt.setup_error`, `SetupIntent.last_setup_error`, and `Terminal.Reader.action.api_error`.

Source: <https://raw.githubusercontent.com/stripe/stripe-node/v23.2.0/CHANGELOG.md>

## Webhook parsing and signature verification

### Webhook accessor
Version boundary: Changed in 18.0.0

Both `Stripe.webhooks` and the client's `webhooks` are plain objects. If you called `Stripe.webhooks().constructEvent(...)`, use `Stripe.webhooks.constructEvent(...)`.

Source: <https://github.com/stripe/stripe-node/blob/master/CHANGELOG.md#%EF%B8%8F-other-breaking-changes-in-the-sdk>

### Node thin-event parser migration
Version boundary: Changed in 19.0.0 and 19.1.0

In 19.0.0, `parseEventNotification()` replaces `parseThinEvent()` and returns the `Stripe.V2.EventNotification` union. The `Stripe.ThinEvent` interface is removed. You can cast a parsed notification that the union does not cover to `Stripe.Events.UnknownEventNotification` for `relatedObject` and `fetchRelatedObject()`. In 19.1.0, `UnknownEventNotification` also declares `fetchEvent()`, and `fetchRelatedObject()` returns `null` when the related object is absent.

Source: <https://github.com/stripe/stripe-node/blob/master/CHANGELOG.md#1900---2025-09-30>, <https://github.com/stripe/stripe-node/blob/master/CHANGELOG.md#1910---2025-10-03>

### Webhook parser enforcement
Version boundary: Changed in v21.0.0

The SDK throws when a payload is passed to the wrong webhook parsing method. Use `parseEventNotification()` for thin event notifications and the webhook event constructor for snapshot events.

Source: <https://api.github.com/repos/stripe/stripe-node/releases/tags/v21.0.0>, <https://github.com/stripe/stripe-node/blob/master/CHANGELOG.md#1900---2025-09-30>

### Parsing previously verified events
Version boundary: Added in Node v22.5.0

Use these helpers for payloads whose authenticity you already verified, such as when consuming events verified before they were queued. The helpers support AWS EventBridge and Azure Event Grid events natively.

```js
const event = stripe.webhooks.constructEventWithoutVerification(verifiedSnapshotPayload);
const notification = stripe.parseEventNotificationWithoutVerification(verifiedThinPayload);
```

Source: <https://api.github.com/repos/stripe/stripe-node/releases/tags/v22.5.0>

### Webhook signing secret validation
Version boundary: Changed in 22.6.2

The Node SDK validates that the signing secret is non-empty when verifying webhooks.

Source: <https://raw.githubusercontent.com/stripe/stripe-node/v22.6.2/CHANGELOG.md>

### Top-level webhook constructor
Version boundary: Removed in 23.0.0

The SDK removes the top-level `Stripe.constructEventWithoutVerification()` method introduced in 22.5.0.

Source: <https://raw.githubusercontent.com/stripe/stripe-node/v23.0.0/CHANGELOG.md>

### Default webhook timestamp tolerance
Version boundary: Changed in 23.0.0

`stripe.webhooks.signature.verifyHeader()` and `verifyHeaderAsync()` now apply `Webhook.DEFAULT_TOLERANCE` when the caller omits `tolerance`.

Source: <https://raw.githubusercontent.com/stripe/stripe-node/v23.0.0/CHANGELOG.md>

### ASCII-whitespace-only webhook secrets
Version boundary: Changed in 23.0.1

Webhook signature verification rejects a signing secret made entirely of ASCII whitespace.

Source: <https://raw.githubusercontent.com/stripe/stripe-node/v23.0.1/CHANGELOG.md>

### Async event notification verification and callback types
Version boundary: Changed in 23.0.1

`EventNotificationHandler.handle()` verifies signatures asynchronously, so it works with async crypto providers such as the web platform's. If the SDK cannot narrow an `on()` callback to a specific notification type, it supplies the full `EventNotification` union in place of `never`.

Source: <https://raw.githubusercontent.com/stripe/stripe-node/v23.0.1/CHANGELOG.md>

### Webhook signature error diagnostics
Version boundary: Changed in 23.2.0

When the `Stripe-Signature` header contains diagnostic metadata, verification error messages help identify an incorrect signing secret or an altered request body.

Source: <https://raw.githubusercontent.com/stripe/stripe-node/v23.2.0/CHANGELOG.md>

## Event notification types, context, and retrieval

### Stripe context and account headers
Version boundary: Changed in 19.0.0

`stripeContext` is in `StripeConfig` and `RequestOptions` starting in 18.3.0. In 19.0.0, an event notification's `context` becomes a `StripeContext`, which is accepted wherever the context option is accepted and serialized to a string for requests. The SDK now preserves `Stripe-Context` on v1 requests and `Stripe-Account` on v2 requests. The server may reject both headers together. If you set both options, remove `stripeAccount`.

Source: <https://github.com/stripe/stripe-node/blob/master/CHANGELOG.md#1830---2025-07-01>, <https://github.com/stripe/stripe-node/blob/master/CHANGELOG.md#1900---2025-09-30>

### V2 event type paths
Version boundary: Changed in 19.0.0

Move `Stripe.V2.Event`, `Stripe.V2.EventBase`, `Stripe.V2.EventDestination`, and `Stripe.V2.Events.RelatedObject` references under `Stripe.V2.Core`.

Source: <https://github.com/stripe/stripe-node/blob/master/CHANGELOG.md#1900---2025-09-30>

### V2 event creation-time filters
Version boundary: Changed in 20.0.0

`V2.Core.EventListParams` removes the top-level `gt`, `gte`, `lt`, and `lte` parameters in favor of `created`.

Source: <https://github.com/stripe/stripe-node/blob/master/CHANGELOG.md#2000---2025-11-18>

### Typed Accounts v2 notifications
Version boundary: Added in 20.2.0

The SDK adds typed notifications for account creation, updates, closure, and changes to account configuration, capabilities, defaults, identity, and requirements, with `V2.Core.Account` as the related object. Person creation, update, and deletion notifications use `V2.Core.AccountPerson` as their related-object type. The SDK also types `V2CoreAccountLinkReturnedEvent`.

Source: <https://github.com/stripe/stripe-node/blob/master/CHANGELOG.md#2020---2026-01-16>

### Reserve snapshot events
Version boundary: Added in 20.4.0

Webhook endpoints can subscribe to `reserve.hold.created`, `reserve.hold.updated`, `reserve.plan.created`, `reserve.plan.disabled`, `reserve.plan.expired`, `reserve.plan.updated`, and `reserve.release.created`. The SDK types their snapshot payload objects as `Reserve.Hold`, `Reserve.Plan`, and `Reserve.Release` respectively.

Source: <https://github.com/stripe/stripe-node/blob/master/CHANGELOG.md#2040---2026-02-25>

### Event notifications for V1 resources
Version boundary: Added in 23.0.0

The SDK adds typed V1 event notifications for resources such as `Customer`, `Invoice`, and `PaymentIntent`, and supports notifications with singleton related objects. `V2.Core.Event` also exposes `snapshot_event`.

Source: <https://raw.githubusercontent.com/stripe/stripe-node/v23.0.0/CHANGELOG.md>

### Event notification callback account context
Version boundary: Changed in 23.0.0

`EventNotificationHandler` callback clients use the event's Stripe context. This fixes HTTP 400 errors when the original client has `stripeAccount` configured.

Source: <https://raw.githubusercontent.com/stripe/stripe-node/v23.0.0/CHANGELOG.md>

### Account context for event notification fetches
Version boundary: Changed in 23.2.0

The SDK uses `withStripeContext` to handle `Stripe-Context` and `Stripe-Account` in `fetchEvent` before it requests the event. The same handling applies when `events.retrieve()` and `events.list()` attach related-object fetch helpers.

Source: <https://raw.githubusercontent.com/stripe/stripe-node/v23.2.0/CHANGELOG.md>

## Billing, subscriptions, and invoices

### Credit note refund references
Version boundary: Changed in 18.0.0

`refunds` replaces `refund` on the `CreditNote` type and in credit note creation, previews, and preview line item listing parameters.

Source: <https://github.com/stripe/stripe-node/blob/master/CHANGELOG.md#1800---2025-04-01>

### Billing thresholds in Basil SDK types
Version boundary: Removed in 18.0.0

The SDK removes `billing_thresholds` from subscriptions, subscription items, schedule defaults, schedule phases and their items, and the corresponding create, update, and invoice preview parameters.

Source: <https://github.com/stripe/stripe-node/blob/master/CHANGELOG.md#1800---2025-04-01>

### Payment Records on Invoice Payments
Version boundary: Added in 19.2.0 and 19.2.1

In 19.2.0, `InvoiceAttachPaymentParams` accepts `payment_record`, and `InvoicePaymentListParams.payment` can filter with `{type: 'payment_record', payment_record: recordId}`. In 19.2.1, the returned `InvoicePayment.payment.type` also includes `payment_record`.

Source: <https://github.com/stripe/stripe-node/blob/master/CHANGELOG.md#1920---2025-10-29>, <https://github.com/stripe/stripe-node/blob/master/CHANGELOG.md#1921---2025-11-04>

### Billing cycle anchors for subscription changes
Version boundary: Changed in 23.0.0

The SDK changes the type of `billing_cycle_anchor` to `billing_cycle_anchor_param` on subscription update and resume requests and under `subscription_details` on invoice preview requests.

Source: <https://raw.githubusercontent.com/stripe/stripe-node/v23.0.0/CHANGELOG.md>

### Billing cycle anchors at trial end
Version boundary: Added in 23.0.0

Subscriptions expose `trial_settings.end_behavior.billing_cycle_anchor` on create and update requests and on the returned object. On create and update requests, `trial_settings.end_behavior.missing_payment_method` becomes optional.

Source: <https://raw.githubusercontent.com/stripe/stripe-node/v23.0.0/CHANGELOG.md>

### Subscription pauses in the Billing Portal
Version boundary: Added in 23.1.0

Enable `features.subscription_pause` on the Billing Portal configuration. Portal sessions support `subscription_pause` as a `flow_data.type` on create and as a `flow.type` on the response.

Source: <https://raw.githubusercontent.com/stripe/stripe-node/v23.1.0/CHANGELOG.md>

### Subscription schedule pauses
Version boundary: Changed in 23.1.0

`SubscriptionSchedule.pause_schedules`, introduced in 23.0.0 alongside the create and update parameters of the same name, becomes required on the returned schedule. Invoice previews can also accept `schedule_details.pause_schedules`.

Source: <https://raw.githubusercontent.com/stripe/stripe-node/v23.1.0/CHANGELOG.md>

### Product marketing feature loss messages
Version boundary: Added in 23.2.0

Product create and update parameters accept `marketing_features[].loss_message`, and the returned Product exposes that field.

Source: <https://raw.githubusercontent.com/stripe/stripe-node/v23.2.0/CHANGELOG.md>

## Checkout Sessions and Payment Links

### Checkout shipping details in the SDK
Version boundary: Changed in 18.0.0

`Checkout.Session.shipping_details` moves to `collected_information.shipping_details`. The SDK makes `collected_information`, its `shipping_details`, and the shipping `name` and `address` required, and removes `carrier`, `phone`, and `tracking_number` from the nested shipping details.

Source: <https://github.com/stripe/stripe-node/blob/master/CHANGELOG.md#1800---2025-04-01>

### Payment method allowlists on Checkout and Intents
Version boundary: Changed in 23.0.0

Checkout Session create parameters and the Session object gain `allowed_payment_method_types`. The SDK removes `payment_method_types` from Checkout Session creation, PaymentIntent creation, confirmation, and updates, and SetupIntent creation and updates.

Source: <https://raw.githubusercontent.com/stripe/stripe-node/v23.0.0/CHANGELOG.md>

### Invoice settings through Checkout and Payment Links
Version boundary: Added in 23.1.0

Checkout Session creation and Payment Link creation and updates accept `account_tax_ids`, `custom_fields`, `description`, and `footer` under `subscription_data.invoice_settings`.

Source: <https://raw.githubusercontent.com/stripe/stripe-node/v23.1.0/CHANGELOG.md>

### PaymentIntent data on Checkout Session updates
Version boundary: Added in 23.1.0

`Checkout.SessionUpdateParams` accepts `payment_intent_data`, making the field available when updating an existing session.

Source: <https://raw.githubusercontent.com/stripe/stripe-node/v23.1.0/CHANGELOG.md>

### Checkout automatic tax address precision
Version boundary: Added in 23.2.0

`automatic_tax.address_collection_precision` is available on Checkout Sessions and in Checkout Session create parameters.

Source: <https://raw.githubusercontent.com/stripe/stripe-node/v23.2.0/CHANGELOG.md>

### Payment Link capture method
Version boundary: Changed in 23.2.0

On Payment Link creation, `payment_intent_data.capture_method` becomes an emptyable enum with values `automatic`, `automatic_async`, and `manual`. Payment Link updates now accept `payment_intent_data.capture_method` as well.

Source: <https://raw.githubusercontent.com/stripe/stripe-node/v23.2.0/CHANGELOG.md>

## Payment methods, Payment Records, and refunds

### Expandable card mandate on Charges
Version boundary: Changed in 23.0.0

`Charge.payment_method_details.card.mandate` changes from a string to an expandable `Mandate` reference.

Source: <https://raw.githubusercontent.com/stripe/stripe-node/v23.0.0/CHANGELOG.md>

### PayTo PaymentMethod updates
Version boundary: Removed in 23.0.0

`PaymentMethodUpdateParams` drops the `payto` field.

Source: <https://raw.githubusercontent.com/stripe/stripe-node/v23.0.0/CHANGELOG.md>

### Off-session BLIK and Bancontact
Version boundary: Added in 23.0.0

`payment_method_options.blik.setup_future_usage` on PaymentIntents and `payment_method_options.bancontact.setup_future_usage` on Checkout Sessions accept `off_session` alongside `none`. PaymentIntent BLIK options also expose `mandate_options`.

Source: <https://raw.githubusercontent.com/stripe/stripe-node/v23.0.0/CHANGELOG.md>

### Canceled outcomes in Payment Record reporting
Version boundary: Added in 23.0.0

Payment Record payment and attempt reporting accept the `canceled` outcome and a `canceled` field. PaymentIntents also expose a `payment_record` reference.

Source: <https://raw.githubusercontent.com/stripe/stripe-node/v23.0.0/CHANGELOG.md>

### Card credential usage
Version boundary: Added in 23.1.0

PaymentIntent and SetupIntent card options expose `setup_credential_usage`, and PaymentIntent card options also expose `stored_credential_usage`. Charge card payment details can report both fields, and Payment Record and Payment Attempt Record card details can report `stored_credential_usage`.

Source: <https://raw.githubusercontent.com/stripe/stripe-node/v23.1.0/CHANGELOG.md>

### Link funding sources on Charges
Version boundary: Added in 23.2.0

Charges expose `funding_sources` under both `payment_method_details.card.wallet.link` and `payment_method_details.link`.

Source: <https://raw.githubusercontent.com/stripe/stripe-node/v23.2.0/CHANGELOG.md>

### TRON payment network
Version boundary: Added in 23.2.0

`payment_method_details.crypto.network` can be `tron` on Charges, Payment Records, and Payment Attempt Records.

Source: <https://raw.githubusercontent.com/stripe/stripe-node/v23.2.0/CHANGELOG.md>

### PayPay fingerprints
Version boundary: Added in 23.2.0

Charges, Payment Records, and Payment Attempt Records can report `payment_method_details.paypay.fingerprint`.

Source: <https://raw.githubusercontent.com/stripe/stripe-node/v23.2.0/CHANGELOG.md>

### Required stored credential usage on payment records
Version boundary: Changed in 23.2.0

The SDK makes `payment_method_details.card.stored_credential_usage` required on both `PaymentRecord` and `PaymentAttemptRecord`.

Source: <https://raw.githubusercontent.com/stripe/stripe-node/v23.2.0/CHANGELOG.md>

### Car rental and lodging data on PaymentIntents
Version boundary: Added in 23.2.0

PaymentIntent create, update, confirm, and capture parameters accept `payment_details.car_rental_data` and `payment_details.lodging_data`. Both fields are also available on the returned PaymentIntent.

Source: <https://raw.githubusercontent.com/stripe/stripe-node/v23.2.0/CHANGELOG.md>

### Refund application and destination details
Version boundary: Added in 23.2.0

The Refund type exposes `application` and adds `bizum` and `upi` branches under `destination_details`.

Source: <https://raw.githubusercontent.com/stripe/stripe-node/v23.2.0/CHANGELOG.md>

## Connect, Financial Connections, and Treasury

### Removed Account Session reports
Version boundary: Removed in 19.0.0

`balance_report` and `payout_reconciliation_report` are removed from `components` on `AccountSessionCreateParams` and `AccountSession`.

Source: <https://github.com/stripe/stripe-node/blob/master/CHANGELOG.md#1900---2025-09-30>

### Financial Connections country filter
Version boundary: Changed in 23.0.0

Use `filters.country` when creating a Financial Connections Session. The SDK removes `filters.countries` from both the create parameters and the returned Session type.

Source: <https://raw.githubusercontent.com/stripe/stripe-node/v23.0.0/CHANGELOG.md>

### Accounts v2 Account Link configurations
Version boundary: Removed in 23.0.0

The SDK removes `configurations` under `use_case.account_onboarding` and `use_case.account_update` from both the Account Link response and its create parameters.

Source: <https://raw.githubusercontent.com/stripe/stripe-node/v23.0.0/CHANGELOG.md>

### Connected-account rejection types
Version boundary: Changed in 23.0.0

`AccountRejectParams.reason` changes from a string to an enum. Many Accounts v2 capabilities can return `rejected` in `status` and rejection reasons such as `rejected_platform_fraud` in `status_details[].code`.

Source: <https://raw.githubusercontent.com/stripe/stripe-node/v23.0.0/CHANGELOG.md>

### Reserve plan and release types
Version boundary: Changed in 23.0.0

`Reserve.Plan` gains `manual_release` and supports `manual_release` and `other` as plan types, plus `other` as a status. `Reserve.Release.reason` gains `hold_expired` and drops `bulk_hold_expiry`.

Source: <https://raw.githubusercontent.com/stripe/stripe-node/v23.0.0/CHANGELOG.md>

### Vault bank account resources
Version boundary: Added in 23.1.0

`V2.Core.Vault.UsBankAccount` and `V2.Core.Vault.GbBankAccount` support create, list, retrieve, archive, and unarchive. The US resource also supports update, sending microdeposits, and confirming microdeposits.

Source: <https://raw.githubusercontent.com/stripe/stripe-node/v23.1.0/CHANGELOG.md>

### Money Management v2 resources
Version boundary: Added in 23.1.0

The Node SDK adds `V2.MoneyManagement` resources for financial accounts and addresses, inbound transfers, outbound payments and setup intents, transactions, and adjustments. Payouts use separate `PayoutMethod`, `PayoutIntent`, and `RecipientVerification` resources, and payout intents support confirmation and refreshing FX quotes and recipient verification.

Source: <https://raw.githubusercontent.com/stripe/stripe-node/v23.1.0/CHANGELOG.md>

### Accounts v2 recipient payout capabilities
Version boundary: Added in 23.1.0

Accounts v2 expose `bank_accounts` and `cards` under `configuration.recipient.capabilities` and `payout_methods` under `defaults`. Requirement restrictions and recipient capability status events can identify `bank_accounts.ach`, `bank_accounts.fedwire`, `bank_accounts.fps`, `bank_accounts.rtp`, `bank_accounts.sepa`, and `bank_accounts.swift`.

Source: <https://raw.githubusercontent.com/stripe/stripe-node/v23.1.0/CHANGELOG.md>

### Treasury transfer failure and return details
Version boundary: Added in 23.2.0

`network_details` is available on `Treasury.InboundTransfer.failure_details`, `Treasury.InboundTransferFailParams.testHelpers.failure_details`, and `returned_details` on both `Treasury.OutboundPayment` and `Treasury.OutboundTransfer`. `Treasury.InboundTransferReturnInboundTransferParams.testHelpers` also accepts `failure_details`.

Source: <https://raw.githubusercontent.com/stripe/stripe-node/v23.2.0/CHANGELOG.md>

### Accounts v2 dashboard links
Version boundary: Added in 23.2.0

On both `V2.Core.AccountLink` and `V2.Core.AccountLinkCreateParams`, `use_case.type` accepts `account_dashboard` and `use_case` has an `account_dashboard` field.

Source: <https://raw.githubusercontent.com/stripe/stripe-node/v23.2.0/CHANGELOG.md>

### Accounts v2 merchant payment capabilities
Version boundary: Added in 23.2.0

Accounts v2 responses and create and update parameters support `billie_payments`, `mb_way_payments`, `nz_bank_account_becs_debit_payments`, `paypay_payments`, and `pix_payments` under `configuration.merchant.capabilities`. The same values can appear as `capability` under `entries[].impact.restricts_capabilities[]` in both `requirements` and `future_requirements` and as `EventsV2CoreAccountIncludingConfigurationMerchantCapabilityStatusUpdatedEvent.updated_capability`. Those account types also expose `configuration.merchant.paypay_payments`.

Source: <https://raw.githubusercontent.com/stripe/stripe-node/v23.2.0/CHANGELOG.md>

### Accounts v2 Konbini additional material
Version boundary: Added in 23.2.0

`configuration.merchant.konbini_payments.additional_material` is available on Accounts v2 responses and in create and update parameters.

Source: <https://raw.githubusercontent.com/stripe/stripe-node/v23.2.0/CHANGELOG.md>

## Terminal, Issuing, tax, and risk

### Radar PaymentEvaluation creation
Version boundary: Added in 20.3.0

`Radar.PaymentEvaluation` supports `create` in the January Clover SDK (`2026-01-28.clover`).

Source: <https://github.com/stripe/stripe-node/blob/master/CHANGELOG.md#2030---2026-01-28>

### Radar payment evaluation scores
Version boundary: Changed in 23.0.0

`Radar.PaymentEvaluation.signals.fraudulent_payment.score` can be `null`. Payment evaluations can also return `rerouted` in `outcome.type`.

Source: <https://raw.githubusercontent.com/stripe/stripe-node/v23.0.0/CHANGELOG.md>

### Performance locations for tax calculations
Version boundary: Added in 23.0.0

The SDK adds the `Tax.Location` resource with create, list, and retrieve operations. Tax calculation line items accept and return `performance_location`, and tax breakdowns can report `performance` as their sourcing.

Source: <https://raw.githubusercontent.com/stripe/stripe-node/v23.0.0/CHANGELOG.md>

### IGIC registration fields
Version boundary: Removed in 23.0.0

The SDK drops `igic` from affected EU country branches of `Tax.Registration.country_options` and `Tax.RegistrationCreateParams.country_options`, including `country_options.es`.

Source: <https://raw.githubusercontent.com/stripe/stripe-node/v23.0.0/CHANGELOG.md>

### 3D Secure Authentication resource
Version boundary: Added in 23.0.0

`ThreeDSecure.Authentication` supports create, submit, cancel, retrieve, and list.

Source: <https://raw.githubusercontent.com/stripe/stripe-node/v23.0.0/CHANGELOG.md>

### Dispute appeals
Version boundary: Added in 23.1.0

Dispute updates accept `evidence.appeal` and `intended_submission_method`. Disputes can report `evidence_details.submission_method` and the statuses `appeal_needs_response` and `appeal_under_review`.

Source: <https://raw.githubusercontent.com/stripe/stripe-node/v23.1.0/CHANGELOG.md>

### 3D Secure authentication webhooks
Version boundary: Added in 23.1.0

Webhook endpoints can subscribe to events prefixed with `three_d_secure.authentication.` and suffixed with `canceled`, `challenge_started`, `errored`, `failed`, `requires_challenge`, `requires_submission`, and `succeeded`. The typed snapshot events carry a `ThreeDSecure.Authentication` resource.

Source: <https://raw.githubusercontent.com/stripe/stripe-node/v23.1.0/CHANGELOG.md>

### Terminal T600 and reader security configuration
Version boundary: Added in 23.1.0

Terminal configuration objects and their create and update parameters expose `stripe_t600` and `reader_security`. Reader responses and reader list filters support `stripe_t600` and `simulated_stripe_t600` as device types.

Source: <https://raw.githubusercontent.com/stripe/stripe-node/v23.1.0/CHANGELOG.md>

### Required dispute appeal field
Version boundary: Changed in 23.2.0

The SDK makes `Dispute.evidence.appeal` required on the returned Dispute type.

Source: <https://raw.githubusercontent.com/stripe/stripe-node/v23.2.0/CHANGELOG.md>

### Required Issuing card shipping timestamps
Version boundary: Changed in 23.2.0

The SDK makes both `Issuing.Card.shipping.delivered_at` and `Issuing.Card.shipping.shipped_at` required fields.

Source: <https://raw.githubusercontent.com/stripe/stripe-node/v23.2.0/CHANGELOG.md>

### Tax invoice month on report runs
Version boundary: Added in 23.2.0

`parameters.tax_invoice_month` is available on `Reporting.ReportRun` and `Reporting.ReportRunCreateParams`.

Source: <https://raw.githubusercontent.com/stripe/stripe-node/v23.2.0/CHANGELOG.md>

### Spanish IGIC registrations
Version boundary: Added in 23.2.0

`Tax.Registration` and `Tax.RegistrationCreateParams` expose `country_options.es.igic`, and their `country_options.es.type` enums include `igic`.

Source: <https://raw.githubusercontent.com/stripe/stripe-node/v23.2.0/CHANGELOG.md>

### Terminal development kit device types
Version boundary: Added in 23.2.0

Reader objects and Reader list filters support `stripe_s700_devkit`, `stripe_s710_devkit`, `stripe_t600_devkit`, `verifone_ux700_devkit`, and `verifone_v660p_devkit` as `device_type` values.

Source: <https://raw.githubusercontent.com/stripe/stripe-node/v23.2.0/CHANGELOG.md>

## Apps and sandboxes

### App installation resource
Version boundary: Added in 23.0.0

`Apps.Install` supports create, list, retrieve, update, and uninstall. Webhook endpoints can subscribe to `apps.install.created`, `apps.install.updated`, and `apps.install.deleted`.

Source: <https://raw.githubusercontent.com/stripe/stripe-node/v23.0.0/CHANGELOG.md>

### Claimable Sandbox resource
Version boundary: Added in 23.2.0

`V2.Core.ClaimableSandbox` supports `create`, `renew_onboarding_link`, and `retrieve`. The related object for `V2CoreClaimableSandboxClaimedEvent`, `V2CoreClaimableSandboxCreatedEvent`, `V2CoreClaimableSandboxExpiredEvent`, `V2CoreClaimableSandboxExpiringEvent`, and `V2CoreClaimableSandboxUpdatedEvent` is a Claimable Sandbox. `RateLimitError` can report `claimable_sandbox_creation_rate_limit_exceeded` or `claimable_sandbox_testing_creation_rate_limit_exceeded`.

Source: <https://raw.githubusercontent.com/stripe/stripe-node/v23.2.0/CHANGELOG.md>
