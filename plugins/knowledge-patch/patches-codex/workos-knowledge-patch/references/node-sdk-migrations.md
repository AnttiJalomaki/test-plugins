# Node SDK Migrations and Contracts

## API values and typed responses

### API timestamp values

v12.0.0 deserializes API timestamps as JavaScript `Date` objects. Update consumers that parse or compare these fields as strings. [Release change](https://github.com/workos/workos-node/issues/1736)

### Nullable SSO profile fields

In v12.0.0, nullable fields on the SSO `Profile` type are required properties that can hold `null`. Handle `null` in profile consumers and supply it for missing values in typed fixtures. [Release change](https://github.com/workos/workos-node/issues/1737)

### API enums and nullability

v12.0.0 aligns SDK enums and nullable types with the API spec. Check exhaustive enum branches and nullable response fields when upgrading. [Release change](https://github.com/workos/workos-node/issues/1735)

## Event handlers and listing

### Expanded event union and unknown events

v12.0.0 adds `UnknownEvent` to the SDK's `Event` union. Include a fallback for unrecognized event types in exhaustive event handlers. [Release change](https://github.com/workos/workos-node/issues/1734)

v12.0.0 adds 28 SDK event types defined in the API spec. Review exhaustive handlers against the expanded union. [Release change](https://github.com/workos/workos-node/issues/1739)

### Agent lifecycle event types

v12.0.0 types agent blueprint, instance, and registration events for SDK consumers. [Release change](https://github.com/workos/workos-node/issues/1729)

### API key revocation event

Starting with v8.3.1, match `api_key.revoked` in handlers that previously matched `api_key.deleted`.

### Event ordering option and removal

The SDK added an `order` option to `listEvents()` in v8.10.0, but the later removal notes describe the option as unsupported. When upgrading to v12.2.0, drop `order` from `listEvents()` calls. The SDK removes the option because the endpoint does not support it. [Release change](https://github.com/workos/workos-node/issues/1747)

## HTTP requests and exceptions

### API request redirects

Starting in v12.3.0, SDK API requests stop at HTTP redirect responses. [Release change](https://github.com/workos/workos-node/issues/1752)

### Path parameter encoding in legacy modules

From v10.14.0, legacy modules URL-encode caller-supplied path parameters. Pass raw parameter values so the SDK encodes them once. [Release change](https://github.com/workos/workos-node/issues/1710)

### Request timeouts cover response bodies

From v10.14.0, the SDK's request timeout also covers reading the response body. A slow body can time out after the response headers have arrived. [Release change](https://github.com/workos/workos-node/issues/1711)

### Query parameters on DELETE requests (since 10.10.0)

DELETE requests now forward query parameters supplied through the `query` option.

### Configurable HTTP retries (since 10.10.0)

The SDK's HTTP client supports configurable automatic retries.

### HTTP 422 exception fields

From v10.12.0, read the response's `error` field and request ID from the SDK exception for an HTTP 422.

### Conflict exceptions

v9 exports `ConflictException` from the SDK and exposes its `code` field for handling specific conflicts.

### Successful whitelisting

Starting in v12.0.0, successful whitelisting completes without the previous exception. [Release change](https://github.com/workos/workos-node/issues/1716)

## Automatic pagination

### Automatic pagination cursors

From v12.0.0, automatic pagination drops the initial `before` cursor on follow-up requests. [Release change](https://github.com/workos/workos-node/issues/1720)

### First page in automatic pagination

From v12.2.0, `autoPagination()` starts with the page already returned by the list call and fetches subsequent pages as needed. [Release change](https://github.com/workos/workos-node/issues/1748)

## Webhook endpoints and signature verification

### Webhook endpoint management

v10 adds webhook endpoint creation, retrieval, update, and deletion. When constructing `Webhooks` directly, pass the SDK client as in `new Webhooks(sdk)` in place of the previous crypto provider argument.

### Raw webhook signature payloads

From v9.3.1, pass the raw request bytes to webhook signature verification. Preserve the request body before JSON parsing if the framework would otherwise discard it.

### Webhook timestamp validation

v12.0.0 rejects malformed webhook timestamps and timestamps in the future during webhook verification. [Release change](https://github.com/workos/workos-node/issues/1723)

Source batches: `2026-10-workos-workos-node-release-notes`, `node-sdk-releases`, `2026-11-workos-workos-node-release-notes`, `2026-09-workos-workos-node-release-notes`, `10.10.0`.
