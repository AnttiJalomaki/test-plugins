# Stripe Python SDK

## Install and migrate service access

### Python SDK API pins

(python-sdk-stable-2025-2026)

Python SDK 12.0.0 pins `2025-03-31.basil`, 13.0.0 pins `2025-09-30.clover`, 14.0.0 pins `2025-11-17.clover`, and 15.0.0 pins `2026-03-25.dahlia`. [12.0.0](https://github.com/stripe/stripe-python/blob/master/CHANGELOG.md#1200---2025-04-01) · [13.0.0](https://github.com/stripe/stripe-python/blob/master/CHANGELOG.md#1300---2025-09-30) · [14.0.0](https://github.com/stripe/stripe-python/blob/master/CHANGELOG.md#1400---2025-11-18) · [15.0.0](https://github.com/stripe/stripe-python/blob/v15.0.0/CHANGELOG.md)

Python SDK 12.1.0–12.5.0 pin Basil dates `2025-04-30`, `2025-05-28`, `2025-06-30`, `2025-07-30`, and `2025-08-27`, respectively. Clover pins advance to `2025-10-29.clover` in 13.1.0, `2025-12-15.clover` in 14.1.0, `2026-01-28.clover` in 14.3.0, and `2026-02-25.clover` in 14.4.0. [Basil minor releases](https://github.com/stripe/stripe-python/blob/master/CHANGELOG.md#1250---2025-08-27) · [13.1.0](https://github.com/stripe/stripe-python/blob/master/CHANGELOG.md#1310---2025-10-29) · [14.1.0](https://github.com/stripe/stripe-python/blob/master/CHANGELOG.md#1410---2025-12-16) · [14.3.0](https://github.com/stripe/stripe-python/blob/master/CHANGELOG.md#1430---2026-01-28) · [14.4.0](https://github.com/stripe/stripe-python/blob/master/CHANGELOG.md#1440---2026-02-25)

### Python and pip requirements

(python-sdk-stable-2025-2026)

Version 13.0.0 requires Python 3.7 or later and pip 10 or later following the move to `pyproject.toml`. Version 15.0.0 raises the Python minimum to 3.9. [Python 3.6 removal](https://github.com/stripe/stripe-python/pull/1606) · [Installer requirement](https://github.com/stripe/stripe-python/pull/1572) · [Python 3.7 and 3.8 removal](https://github.com/stripe/stripe-python/pull/1764)

### StripeClient v1 services

(python-sdk-stable-2025-2026)

Version 12.5.0 adds `client.v1` for v1 services, and 13.0.0 deprecates the direct accessors such as `client.customers`. [v1 namespace](https://github.com/stripe/stripe-python/pull/1549) · [Deprecation](https://github.com/stripe/stripe-python/blob/master/CHANGELOG.md#1300---2025-09-30)

```python
from stripe import StripeClient

client = StripeClient("sk_test_...")
customers = client.v1.customers.list()
```

### Compatibility imports

(python-sdk-stable-2025-2026)

Version 13.0.0 removes deprecated shims including `stripe.error`, `stripe.http_client`, `stripe.api_resources`, and `stripe.util`. Use top-level imports such as `from stripe import StripeError, File, UrllibClient` to replace legacy exception imports, `FileUpload`, and `Urllib2Client`, respectively, and import `io` directly if you used `stripe.util.io`. [Removed exports](https://github.com/stripe/stripe-python/pull/1603) · [HTTP client rename](https://github.com/stripe/stripe-python/pull/1569)

`stripe.error` becomes accessible again in 14.0.1. [Error module](https://github.com/stripe/stripe-python/pull/1684)

### Request parameter types

(python-sdk-stable-2025-2026)

Version 13.0.0 moves explicitly referenced parameter types from resource and service classes to shared types under `stripe.params`, such as `from stripe.params import AccountCreateParams`. Use 13.0.1 or later for nested imports such as `from stripe.params.checkout import SessionCreateParamsDiscount`, which failed in 13.0.0. [Shared parameter types](https://github.com/stripe/stripe-python/pull/1596) · [Nested parameter imports](https://github.com/stripe/stripe-python/pull/1626)

## Configure async transport and read streams

### Async installation

(python-sdk-stable-2025-2026)

Starting in 13.0.1, run `pip install 'stripe[async]'` to include the dependencies for async HTTP calls. [Async extra](https://github.com/stripe/stripe-python/pull/1633)

### Async streaming reads

(python-sdk-stable-2025-2026)

In 12.0.0, `StripeStreamResponseAsync.read()` becomes `read_async()`. For an async quote PDF response, read the body with `await response.read_async()`. [Async stream method](https://github.com/stripe/stripe-python/pull/1474)

### Custom aiohttp sessions

(python-sdk-stable-2025-2026)

Starting in 14.4.0, `AIOHTTPClient` accepts an existing aiohttp session or connector, so integrations can reuse their configured HTTP transport. [Custom session or connector](https://github.com/stripe/stripe-python/pull/1737)

## Parse webhooks, preserve context, and paginate

### Typed thin webhook notifications

(python-sdk-stable-2025-2026)

In 13.0.0, `client.parse_event_notification` replaces `parse_thin_event` and returns a `stripe.v2.core.EventNotification` subclass, or `UnknownEventNotification` for an unrecognized event type. Call `fetch_event()` for the typed event and `fetch_related_object()` where available for the related resource (`None` if an unknown notification has no related object). [Typed notifications](https://github.com/stripe/stripe-python/pull/1538)

```python
from stripe.events import V1BillingMeterErrorReportTriggeredEventNotification

def fetch_meter_error(client, payload, signature, secret):
    notification = client.parse_event_notification(payload, signature, secret)
    if isinstance(notification, V1BillingMeterErrorReportTriggeredEventNotification):
        return notification.fetch_event()
```

### ThinEvent related object type

(python-sdk-stable-2025-2026)

In 12.0.0, `ThinEvent.related_object.type` replaces `ThinEvent.related_object.type_`. [Related object type](https://github.com/stripe/stripe-python/pull/1471)

### Webhook parser enforcement

(python-sdk-stable-2025-2026)

Version 15.0.0 raises an error when the webhook format mismatches the parser. Use `stripe.Webhook.construct_event` for snapshots and `client.parse_event_notification` for thin notifications. [Webhook parser enforcement](https://github.com/stripe/stripe-python/pull/1767)

### Request context and pagination

(python-sdk-stable-2025-2026)

In 13.0.0, request option `stripe_context` accepts a string or `StripeContext`, and `EventNotification.context` becomes a `StripeContext`. Use 13.1.1 or later to preserve `Stripe-Context` on subsequent list pages. [Request context](https://github.com/stripe/stripe-python/pull/1589) · [Paged list header](https://github.com/stripe/stripe-python/pull/1660)

### Reverse list iteration

(python-sdk-stable-2025-2026)

Starting in 12.5.1, list iteration treats `starting_after=None` as an omitted starting cursor when deciding whether to paginate backwards. [Reverse pagination](https://github.com/stripe/stripe-python/pull/1563)

### API v2 query migration

(python-sdk-stable-2025-2026)

Python SDK 13.1.0 makes `object_id` optional for `EventListParams` and adds `types` filtering. In 14.0.0, pass date bounds as `{"created": {"gte": lower_bound}}` and update HTTP mocks for v2 retrieve and list calls to match indexed arrays such as `include[0]=foo&include[1]=bar`. [Event list options](https://github.com/stripe/stripe-python/pull/1650) · [Created filter](https://github.com/stripe/stripe-python/pull/1673) · [Indexed arrays](https://github.com/stripe/stripe-python/pull/1669)

## Migrate resource and value types

### API v2 Python types

(python-sdk-stable-2025-2026)

In 13.0.0, the Python v2 Event and Event Destination modules move under `stripe.v2.core`. The `StripeClient.v2` delete methods now return `V2DeletedObject` with the deleted object's ID and type. [Event namespace](https://github.com/stripe/stripe-python/pull/1602) · [Delete responses](https://github.com/stripe/stripe-python/pull/1565)

### Accounts v2 bindings

(python-sdk-stable-2025-2026)

Python SDK 14.1.0 adds `Account`, `AccountPerson`, `AccountLink`, `AccountToken`, and `AccountPersonToken` under `stripe.v2.core`. Version 14.2.0 adds typed thin notifications for Accounts, Account Links, and Account Persons. [Resources](https://github.com/stripe/stripe-python/pull/1696) · [Notifications](https://github.com/stripe/stripe-python/pull/1720)

### StripeObject mapping migration

(python-sdk-stable-2025-2026)

In 15.0.0, `StripeObject` drops `dict` inheritance and methods such as `.get()`, `.items()`, and `.update()`. Use `obj.to_dict()` for a recursively converted dictionary copy, `key in obj` for membership, and `obj[key] = value` or attribute assignment to write to the live object. [Mapping migration](https://github.com/stripe/stripe-python/pull/1762)

### Decimal request and response values

(python-sdk-stable-2025-2026)

In 15.0.0, v1 and v2 fields declared as `decimal_string` use `decimal.Decimal` in requests and responses, for example `Decimal("12.34")` for `Price.unit_amount_decimal`. Apply the same migration to fields such as Checkout Session `fx_rate` and Accounts v2 person `percent_ownership`. [Python Decimal migration](https://github.com/stripe/stripe-python/pull/1769)

## Use invoice, Checkout, and payment methods

### Invoice line item modification

(python-sdk-stable-2025-2026)

In 13.0.0, `InvoiceLineItem.modify(invoice, line_item_id, ...)` and `modify_async` require both IDs. Use a dictionary for update fields where code previously used `InvoiceLineItem.ModifyParam`. [Invoice line item signatures](https://github.com/stripe/stripe-python/pull/1604)

### Credit Note refunds and amounts

(python-sdk-stable-2025-2026)

In 12.0.0, use `refunds` in place of `refund` on Credit Note creation, previews, and responses. In 12.2.0, handle `type="mixed"` and read `pre_payment_amount` and `post_payment_amount` for the split. [Refund collection](https://github.com/stripe/stripe-python/pull/1463) · [Mixed credit notes](https://github.com/stripe/stripe-python/pull/1517)

### Inline prices on Payment Links

(python-sdk-stable-2025-2026)

Starting in 12.4.0, a Payment Link creation request can supply `line_items[].price_data` and omit `line_items[].price`. [Inline prices](https://github.com/stripe/stripe-python/pull/1541)

### PaymentMethod update fields

(python-sdk-stable-2025-2026)

Version 13.0.0 removes `link` and `pay_by_bank` from PaymentMethod modification parameters. [Clover changes](https://github.com/stripe/stripe-python/blob/master/CHANGELOG.md#1300---2025-09-30)

### Card-present PaymentIntent capture

(python-sdk-stable-2025-2026)

Starting in 13.2.0, PaymentIntent creation, confirmation, and updates accept `payment_method_options.card_present.capture_method`. [Card-present capture](https://github.com/stripe/stripe-python/pull/1662)

### Listing PaymentIntent amount details

(python-sdk-stable-2025-2026)

Starting in 13.1.0, use `PaymentIntentAmountDetailsLineItem.list` to list the line items on the intent's amount details. [Line item resource](https://github.com/stripe/stripe-python/pull/1650)

### Checkout Session line item updates

(python-sdk-stable-2025-2026)

Starting in 14.1.0, Checkout Session modification accepts `line_items`. [Session update parameters](https://github.com/stripe/stripe-python/pull/1696)
