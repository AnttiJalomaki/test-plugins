# Addresses

## Creating and verifying addresses

### Address verification flags

On `POST /v2/addresses`, the presence of either top-level flag `verify` or `verify_strict` triggers verification even when its value is `false`. Omit both flags to skip verification. With `verify`, a failed check appears on the returned address in `verifications`. If both flags are present, `verify_strict` takes precedence. Strict checks still return correctable addresses and fail with `ADDRESS.VERIFY.FAILURE` for unverifiable addresses, as does `POST /v2/addresses/create_and_verify`.

### Carrier address verification

Set top-level `verify_carrier` to `"ups"` or `"fedex"` and set either `verify` or `verify_strict` to `true` to use that carrier's verification service. Read the selected carrier from `verifications.verify_carrier`. Omitting `verify_carrier` or setting it to `null` uses standard verification.

```json
{
  "address": {
    "street1": "417 Montgomery St",
    "street2": "Floor 5",
    "city": "San Francisco",
    "state": "CA",
    "zip": "94104",
    "country": "US"
  },
  "verify": true,
  "verify_carrier": "fedex"
}
```

### Existing address verification

Address fields are fixed at creation. Use `GET /v2/addresses/:id/verify` to verify a stored address and read the verified object from the response's top-level `address` key.

### Address verification results

`verifications.zip4` applies only to US addresses, where the `delivery` check also sets the `residential` flag. Each check has `success`, `errors`, and `details` fields. When available, `verifications.delivery.details` contains `latitude`, `longitude`, and an IANA `time_zone` such as `America/Los_Angeles`.

### Address line normalization

For US and Canadian addresses, a recognized trailing unit moves from `street1` to an empty `street2` when `street1` exceeds 35 characters. Since August 25, 2025, USPS verification abbreviates street names only when the validated `street1` exceeds 40 characters.

## Listing addresses

### Address list pagination

The address list endpoint defaults to `page_size=20` and caps it at 100. Use one cursor per request, `before_id` for older records or `after_id` for newer records, and read `has_more` to detect another page.

## MCP address verification

### MCP address deliverability

Source: `2026-10-easypost-release-notes`.

Use `create_and_verify_address` to check address deliverability. This call is billed or metered.
