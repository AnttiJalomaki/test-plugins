# GraphQL-over-HTTP transport and negotiation

## Response media negotiation

### Required response media type

> **Prerelease (`graphql-over-http-2026-07`):** This guidance may change before stable release.

Clients must include `application/graphql-response+json` in `Accept`. Servers
must support that type and choose the highest-priority supported type offered
by the client.

```http
Accept: application/graphql-response+json, application/json;q=0.9
```

This header is recommended when server support is unknown.

### Unacceptable response media types

> **Prerelease (`graphql-over-http-2026-07`):** This guidance may change before stable release.

If `Accept` offers no supported media type, the server must either return `406`
and stop processing or disregard the header. The draft recommends `406` when
the header also omits `application/json`.

### Legacy JSON fallback

> **Prerelease (`graphql-over-http-2026-07`):** This guidance may change before stable release.

If a legacy client accepts `application/json` but none of the server's
preferred media types, the draft recommends applying the
`application/graphql-response+json` status rules. Relabel only `2xx` responses
as `application/json`.

## Request parameters and POST envelopes

### Optional request parameter values

> **Prerelease (`graphql-over-http-2026-07`):** This guidance may change before stable release.

An empty optional GET parameter or a JSON `null` value for an optional POST
parameter counts as omission. In GET, encode nonempty `variables` and
`extensions` as JSON before URL encoding, and use `operationName=null` only to
select an operation literally named `null`.

```http
GET /graphql?query=query+null+%7B+__typename+%7D&operationName=null&variables= HTTP/1.1
Host: example.com
Accept: application/graphql-response+json
```

### JSON POST envelopes

> **Prerelease (`graphql-over-http-2026-07`):** This guidance may change before stable release.

Servers must ignore unrecognized top-level JSON properties. Envelope validation
requires a string `query` and checks the types of known parameters independently
of GraphQL parsing and validation.

### JSON POST content type

> **Prerelease (`graphql-over-http-2026-07`):** This guidance may change before stable release.

Servers must support UTF-8 `application/json` requests and assume UTF-8 when a
recognized GraphQL media type omits its encoding. The draft recommends
rejecting POST requests that omit `Content-Type` with an appropriate `4xx`.

## Access and schema selection

### Authorization during execution

> **Prerelease (`graphql-over-http-2026-07`):** This guidance may change before stable release.

The draft permits HTTP-level access checks such as authentication or payment.
It recommends applying authorization that depends on the contents of a
well-formed request during GraphQL execution so the service can return partial
results.

### Schema selection at a shared URL

> **Prerelease (`graphql-over-http-draft`):** This guidance may change before stable release.

The same endpoint URL may expose different GraphQL schemas to different
clients, for example a schema with additional fields for authenticated clients.
