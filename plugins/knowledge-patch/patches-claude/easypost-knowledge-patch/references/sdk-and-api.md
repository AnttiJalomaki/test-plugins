# SDK and API compatibility

## Node.js migration

### Node.js SDK transport migration

The August 8, 2026 release moved the Node.js SDK transport from `superagent` to `fetch` and dropped Node 16 support. When migrating custom HTTP integrations, use `httpMiddleware` in place of `superagentMiddleware` and `httpClient` in place of `fetchClient`.

### Node.js SDK response objects

Starting with the August 1, 2026 release, API resources return plain JSON-compatible objects. Update consumers that rely on SDK model classes or check responses with `instanceof`.

## API access and pagination

### Arbitrary SDK requests

The C#, Java, Node.js, PHP, and Ruby SDKs support making arbitrary API requests through a generic request interface. This lets callers reach endpoints that lack a resource-specific SDK method.

### Index endpoint rate limits

API index endpoints enforce request-per-second limits. Pace paginated reads and other workflows that call list endpoints in parallel.

### Address and tracker pagination

Both list endpoints default to `page_size=20` and cap it at 100. Use one cursor per request, `before_id` for older records or `after_id` for newer records, and read `has_more` to detect another page.

## Enterprise scripting

### Enterprise script table queries

Use the `Context.Tables` helper to query custom tables from scripts with `LookupAsync`, `FindAsync`, `QueryAsync`, and `ColumnsAsync`. The Tables builder tab can generate queries using live table and column pickers.

### Enterprise script address validation

Call `Carrier.ValidateAddressAsync` from any hook point to validate independently of the address validation hook. It returns a suggested address and a residential determination exposed as `AddressValidationResponseDto.Residential`, which drives residential service selection.

### Enterprise script timeout budget

A script's timeout clock pauses during host helper calls. The helpers share a separate 120-second wall-time budget per run.

## Enterprise integration configuration

### Enterprise integration configuration

The SFTP Client Service supports FTP and SFTP, with SSH key authentication and secure credential storage for SFTP. Integration Manager supports External Targets, and Enterprise endpoints can enforce configurable concurrency limits.

## MCP app actions

### MCP app sign-in (2026-10-easypost-release-notes)

Install the MCP app from a supported chat app directory and sign in with your shipping account. Signing in connects the app without an API key.

### MCP label quotes and purchases (2026-10-easypost-release-notes)

`create_shipment` quotes US domestic rates, and `buy_shipment` buys one selected rate and returns its label and tracking code. The purchase price must match the price the user approved, and retrying a timed-out purchase returns the same label from the original purchase.

### MCP insurance and refunds (2026-10-easypost-release-notes)

Add insurance during label purchase or later with `insure_shipment`. Use `create_refund` to request a refund for one unused label.

### MCP tracking, address verification, and delivery dates (2026-10-easypost-release-notes)

Use `create_tracker` for tracking numbers obtained outside the platform, `create_and_verify_address` to check address deliverability, and `smartrate_delivery_date` to estimate each rate’s delivery date for a planned ship date. These calls are billed or metered.

### MCP account lookups (2026-10-easypost-release-notes)

`whoami` now includes the billing account’s postage wallet balance, and `list_payment_methods` returns each method’s brand, last four digits, and priority. Use `get_address` to retrieve a stored address.
