---
name: openapi-knowledge-patch
description: OpenAPI
version: "3.2.1"
license: MIT
metadata:
  author: Nevaberry
---


# OpenAPI Knowledge Patch

Load this skill when authoring or reviewing OpenAPI documents involving
operations, tags, payloads, serialization, security schemes, servers, or
discriminators. Use the references for topic-specific guidance and examples.

## Reference index

| Reference | Topics |
| --- | --- |
| [Document Structure and Operations](references/document-structure-and-operations.md) | Nested tags, HTTP methods, response metadata, reusable media types |
| [Payloads and Serialization](references/payloads-and-serialization.md) | Query strings, headers and cookies, form restrictions, streams, multipart, XML, examples |
| [Security, Servers, and Validation](references/security-servers-and-validation.md) | Device authorization, security scheme fields and URI keys, server URLs, discriminator fallbacks |

## Form-style serialization restrictions

OpenAPI 3.2.1 prohibits the following combinations:

- For array or object cookie parameters (`in: cookie`): `style: form` with
  `explode: false`.
- When an Encoding Object applies to an array or object value: `style: form`
  with `explode: true`, including in `application/x-www-form-urlencoded`
  and `multipart/*` content.

## XML deprecations and node types

Schemas can map XML nodes with `xml.nodeType` set to `element`, `attribute`,
`text`, `cdata`, or `none`. Use `attribute` in place of deprecated
`attribute: true` and `element` in place of deprecated `wrapped: true` for
arrays, whose node type defaults to `none`.

```yaml
type: array
xml: {name: books, nodeType: element}
items: {type: string, xml: {name: book, nodeType: element}}
```

## Additional HTTP methods

Use the Path Item field `query` for HTTP QUERY operations, which can accept a
request body. Put methods without a dedicated Path Item field in
`additionalOperations`, using the actual method capitalization.

```yaml
paths:
  /items:
    query:
      responses: {'200': {description: Matching items}}
    additionalOperations:
      LINK:
        responses: {'204': {description: Linked}}
```

## Whole-query-string parameters

Use `in: querystring` with `content` to parse and validate the entire query
string as one value.

```yaml
parameters:
  - name: filters
    in: querystring
    content:
      application/x-www-form-urlencoded:
        schema:
          type: object
          properties: {q: {type: string}}
```

## Sequential media types

Put `itemSchema` on a Media Type Object to describe each item in a stream
such as `text/event-stream`, `application/jsonl`, `application/json-seq`,
or `multipart/mixed`.

```yaml
content:
  application/jsonl:
    itemSchema: {type: object}
```

## Multipart part encodings

Multipart Media Type Objects can use `prefixEncoding` for leading parts and
`itemEncoding` for subsequent parts as an alternative to `encoding`.

```yaml
content:
  multipart/mixed:
    schema:
      type: array
      prefixItems: [{type: string}]
      items: {type: object}
    prefixEncoding: [{contentType: text/plain}]
    itemEncoding: {contentType: application/json}
```

## Parameter and header serialization

`allowReserved` is available on Header Objects and parameters at any location.
It affects serialization only where the location and style automatically
percent-encode values. Header serialization leaves values unencoded.

`style: cookie` separates cookie pairs with semicolons and leaves their data
values unencoded.

```yaml
parameters:
  - name: preferences
    in: cookie
    style: cookie
    explode: true
    schema: {type: object}
```

## Structured and serialized examples

In an Example Object, use `dataValue` for structured data and
`serializedValue` for its wire representation. An `externalValue` URL points
to a serialized example.

```yaml
examples:
  result:
    dataValue: {id: 42}
    serializedValue: '{"id":42}'
```

## Nested tags

Tag Objects can name another tag in `parent` and provide a short `summary`
for display. The free-form `kind` field lets tools select tags by purpose,
with `nav` as the convention for navigation.

```yaml
tags:
  - {name: products, summary: Products, kind: nav}
  - {name: books, parent: products, kind: nav}
```

## Response metadata and reusable media types

A Response Object can use a short `summary` and omit `description`.

```yaml
responses:
  '204': {summary: Deleted}
```

Define common Media Type Objects under `components.mediaTypes` and use a
reference such as `$ref: '#/components/mediaTypes/Result'` as the value of
a media type key in `content`.

```yaml
components:
  mediaTypes:
    Result:
      schema: {type: object}
```

## Security schemes and device authorization

OAuth 2.0 Device Authorization uses `flows.deviceAuthorization` with
`deviceAuthorizationUrl` and `tokenUrl`. Security Scheme Objects also accept
`oauth2MetadataUrl` and `deprecated`, and a Security Requirement Object can
use a scheme URI as its key.

```yaml
type: oauth2
oauth2MetadataUrl: https://auth.example.com/.well-known/oauth-authorization-server
flows:
  deviceAuthorization:
    deviceAuthorizationUrl: https://auth.example.com/device
    tokenUrl: https://auth.example.com/token
    scopes: {}
```

## Server names and URL templates

Server Objects accept a `name`. Keep query strings and fragments out of `url`
and use each template variable once per URL.

```yaml
servers:
  - name: production
    url: https://{region}.example.com
    variables: {region: {default: eu}}
```

## Discriminator fallbacks

`discriminator.defaultMapping` selects a fallback schema when the discriminator
property is missing or its value is unrecognized. The discriminator can also
omit `propertyName`.

```yaml
oneOf:
  - $ref: '#/components/schemas/Known'
  - $ref: '#/components/schemas/Unknown'
discriminator:
  propertyName: kind
  defaultMapping: '#/components/schemas/Unknown'
```
