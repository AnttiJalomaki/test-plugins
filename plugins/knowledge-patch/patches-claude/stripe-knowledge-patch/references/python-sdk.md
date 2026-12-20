# Stripe Python SDK

- [Stripe API release lifecycle and shared July Dahlia API pin](events-and-releases.md#api-releases-and-versioning)

## Runtime requirements and API pins

### Python and pip requirements
Version boundary: Changed in 13.0.0 and v15.0.0

13.0.0 drops Python 3.6, deprecates Python 3.7, and switches to `pyproject.toml`, which drops support for pip older than 10.0.0. v15.0.0 drops Python 3.7 and 3.8.

Source: <https://github.com/stripe/stripe-python/blob/master/CHANGELOG.md#1300---2025-09-30>, <https://api.github.com/repos/stripe/stripe-python/releases/tags/v15.0.0>

### API pins at Python SDK major upgrades
Version boundary: Changed in 12.0.0, 13.0.0, 14.0.0, and v15.0.0

The Python SDK pins `2025-03-31.basil` in 12.0.0, `2025-09-30.clover` in 13.0.0, `2025-11-17.clover` in 14.0.0, and `2026-03-25.dahlia` in v15.0.0.

Source: <https://github.com/stripe/stripe-python/blob/master/CHANGELOG.md#1200---2025-04-01>, <https://github.com/stripe/stripe-python/blob/master/CHANGELOG.md#1300---2025-09-30>, <https://github.com/stripe/stripe-python/blob/master/CHANGELOG.md#1400---2025-11-18>, <https://api.github.com/repos/stripe/stripe-python/releases/tags/v15.0.0>

## Services, imports, and types

### V1 service accessors
Version boundary: Added in 12.5.0, Deprecated in 13.0.0

Use `client.v1` for v1 services. Direct accessors such as `client.customers` are deprecated in 13.0.0 and will be removed in a future release.

```python
from stripe import StripeClient

client = StripeClient("sk_test_...")
customers = client.v1.customers.list()
```

Source: <https://github.com/stripe/stripe-python/blob/master/CHANGELOG.md#1250---2025-08-27>, <https://github.com/stripe/stripe-python/blob/master/CHANGELOG.md#1300---2025-09-30>

### Shared request parameter types
Version boundary: Changed in 13.0.0 and 13.0.1

Resource and service methods share top-level request types named for the resource and operation, such as `AccountCreateParams` for the former nested account create types. Update explicit type references. Deeply nested v2 parameter hashes with no properties use `Dict[str, Any]`. In 13.0.1, imports of nested parameter types work, for example `from stripe.params.checkout import SessionCreateParamsDiscount`.

Source: <https://github.com/stripe/stripe-python/blob/master/CHANGELOG.md#1300---2025-09-30>, <https://github.com/stripe/stripe-python/blob/master/CHANGELOG.md#1301---2025-10-03>

### Compatibility imports
Version boundary: Removed in 13.0.0, Changed in 14.0.1

Import classes directly from `stripe` in place of the old shims under `stripe`, including `api_resources`, `api_resources.abstract`, `error`, `error_object`, `http_client`, `multipart_data_generator`, `oauth`, `request_metrics`, `stripe_object`, `stripe_response`, `util`, and `webhook`. Use `stripe.File` for `FileUpload`, `stripe.UrllibClient` for `Urllib2Client`, and import `io` directly if you used `stripe.util.io`. In 14.0.1, `stripe.error` is accessible again.

Source: <https://github.com/stripe/stripe-python/blob/master/CHANGELOG.md#1300---2025-09-30>, <https://github.com/stripe/stripe-python/blob/master/CHANGELOG.md#1401---2025-11-21>

### Decimal request and response fields
Version boundary: Changed in v15.0.0

All v1 and v2 `decimal_string` fields change from `str` to `decimal.Decimal` in request parameters and response objects. This includes `Price.unit_amount_decimal`, `InvoiceItem.quantity_decimal`, and Accounts v2 `percent_ownership`. For example, supply `Decimal("12.34")` from the standard library's `decimal` module for `unit_amount_decimal`.

Source: <https://api.github.com/repos/stripe/stripe-python/releases/tags/v15.0.0>

### StripeObject dictionary access
Version boundary: Changed in v15.0.0

`StripeObject` drops its `dict` base class and methods such as `.get()`, `.update()`, and `.items()`. Use `obj.to_dict()` for a detached, recursive copy in native Python types. Assign to `obj.field` or `obj["field"]` to update the original object. Membership tests and equality between Stripe objects still work.

Source: <https://api.github.com/repos/stripe/stripe-python/releases/tags/v15.0.0>

## Requests, pagination, and async HTTP

### Async stream reads
Version boundary: Changed in 12.0.0

After awaiting `Quote.pdf_async()`, read the resulting `StripeStreamResponseAsync` with `await response.read_async()`. The stream method was previously named `read()`.

Source: <https://github.com/stripe/stripe-python/blob/master/CHANGELOG.md#1200---2025-04-01>

### Query parameter serialization
Version boundary: Changed in 12.0.1 and 14.0.0

12.0.1 sends Boolean query values as lowercase `true` and `false` for v2 compatibility. In 14.0.0, v2 retrieve and list requests use indexed array keys. Update mocks to expect `?include[0]=foo&include[1]=bar` in place of `?include=foo&include=bar`.

Source: <https://github.com/stripe/stripe-python/blob/master/CHANGELOG.md#1201---2025-04-21>, <https://github.com/stripe/stripe-python/blob/master/CHANGELOG.md#1400---2025-11-18>

### Backward list pagination
Version boundary: Changed in 12.5.1

When paging backward, passing `starting_after=None` now preserves the backward direction, just as omitting `starting_after` does.

Source: <https://github.com/stripe/stripe-python/blob/master/CHANGELOG.md#1251---2025-09-05>

### Async HTTP install extra
Version boundary: Added in 13.0.1

Install the optional dependencies for async HTTP calls with `pip install 'stripe[async]'`.

Source: <https://github.com/stripe/stripe-python/blob/master/CHANGELOG.md#1301---2025-10-03>

### Custom aiohttp sessions and connectors
Version boundary: Changed in 14.4.0

`AIOHTTPClient` can accept a caller-provided session or connector.

Source: <https://github.com/stripe/stripe-python/blob/master/CHANGELOG.md#1440---2026-02-25>

## Event notifications and context

### Thin event parser migration
Version boundary: Changed in 12.0.0, 13.0.0, and v15.0.0

In 12.0.0, read the related object's type from `ThinEvent.related_object.type` in place of `type_`. In 13.0.0, `StripeClient.parse_event_notification()` replaces `parse_thin_event()` and returns a `stripe.v2.core.EventNotification` subtype. Typed notifications provide `fetch_event()` and, when applicable, `fetch_related_object()`. For event types unknown to the SDK, the related object and fetch result may be `None`. v15.0.0 raises an error when you pass a payload to the wrong webhook parser.

Source: <https://github.com/stripe/stripe-python/blob/master/CHANGELOG.md#1200---2025-04-01>, <https://github.com/stripe/stripe-python/blob/master/CHANGELOG.md#1300---2025-09-30>, <https://api.github.com/repos/stripe/stripe-python/releases/tags/v15.0.0>

### Stripe context in notifications and requests
Version boundary: Changed in 13.0.0 and 13.1.1

A notification's `context` is now a `StripeContext`, and the `stripe_context` request option accepts either that class or a string. Starting in 13.1.1, paginated list requests also carry the `Stripe-Context` header.

Source: <https://github.com/stripe/stripe-python/blob/master/CHANGELOG.md#1300---2025-09-30>, <https://github.com/stripe/stripe-python/blob/master/CHANGELOG.md#1311---2025-10-31>

### V2 event list filters
Version boundary: Changed in 13.1.0 and 14.0.0

In 13.1.0, `v2.core.EventListParams.object_id` becomes optional and the request accepts `types` and top-level `gt`, `gte`, `lt`, and `lte`. In 14.0.0, put the time bounds under `created`.

Source: <https://github.com/stripe/stripe-python/blob/master/CHANGELOG.md#1310---2025-10-29>, <https://github.com/stripe/stripe-python/blob/master/CHANGELOG.md#1400---2025-11-18>

## Billing and invoice items

### Restored billing thresholds
Version boundary: Added in 12.2.0

The Python SDK restores `billing_thresholds` after removing it in 12.0.0. It is available on subscriptions and subscription items, schedule defaults, phases and phase items, and the corresponding create, modify, and invoice preview parameters.

Source: <https://github.com/stripe/stripe-python/blob/master/CHANGELOG.md#1200---2025-04-01>, <https://github.com/stripe/stripe-python/blob/master/CHANGELOG.md#1220---2025-05-29>

### Invoice line item modification
Version boundary: Changed in 13.0.0

Both `InvoiceLineItem.modify()` and `InvoiceLineItem.modify_async()` require `invoice` and `line_item_id` arguments.

Source: <https://github.com/stripe/stripe-python/blob/master/CHANGELOG.md#1300---2025-09-30>
