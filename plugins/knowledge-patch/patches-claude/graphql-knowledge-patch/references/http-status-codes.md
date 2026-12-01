# GraphQL-over-HTTP status codes

## Interpreting GraphQL response bodies

> **Prerelease (`graphql-over-http-2026-07`):** This guidance may change before stable release.

Clients should process `application/graphql-response+json` bodies as GraphQL
responses regardless of the HTTP status. A server unable to generate a
well-formed GraphQL response must omit that media type and should send an
appropriate `4xx` or `5xx`.

## Status codes for GraphQL results

> **Prerelease (`graphql-over-http-2026-07`):** This guidance may change before stable release.

Non-null `data` requires `2xx`, with `200` recommended when `errors` is absent,
and an absent `data` entry requires an appropriate `4xx` or `5xx`. For responses
containing both entries, including `data: null`, the status rules recommend
custom `294 Partial Success` (the field-error example still uses `200`).

## Request error status codes

> **Prerelease (`graphql-over-http-2026-07`):** This guidance may change before stable release.

The draft recommends `400` for invalid JSON or an unparseable GraphQL document.
It recommends `422` for a malformed request envelope, GraphQL validation
failure, failure to determine the operation unambiguously, or variable
coercion failure.

## HTTP status for mutations over GET

> **Prerelease (`graphql-over-http-draft`):** This guidance may change before stable release.

If `query` and `operationName` select a mutation over `GET`, stop before
execution and return an appropriate `4xx`. The draft recommends
`405 Method Not Allowed`, which requires an `Allow` header.

## Validation of persisted operations

> **Prerelease (`graphql-over-http-draft`):** This guidance may change before stable release.

The draft notes that a server may attempt execution despite validation errors
for a persisted operation that was previously known to be valid.
