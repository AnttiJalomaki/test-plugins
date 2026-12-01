# Payloads and Serialization

## Form-style serialization restrictions

For array or object cookie parameters (`in: cookie`), OpenAPI 3.2.1 prohibits
combining `style: form` with `explode: false`. When an Encoding Object applies
to an array or object value, it prohibits combining `style: form` with
`explode: true`, including in `application/x-www-form-urlencoded` and
`multipart/*` content.

Source batch: `2026-09-oai-openapi-specification-release-notes`.

## XML node types (3.2.0)

Schemas can map XML nodes with `xml.nodeType` set to `element`, `attribute`,
`text`, `cdata`, or `none`. Use `attribute` in place of deprecated
`attribute: true` and `element` in place of deprecated `wrapped: true` for
arrays, whose node type defaults to `none`.

```yaml
type: array
xml: {name: books, nodeType: element}
items: {type: string, xml: {name: book, nodeType: element}}
```

## Whole-query-string parameters (3.2.0)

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

## Parameter and header serialization (3.2.0)

`allowReserved` is available on Header Objects and parameters at any location,
and affects serialization only where the location and style automatically
percent-encode values. Header serialization leaves values unencoded, and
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

## Sequential media types (3.2.0)

Put `itemSchema` on a Media Type Object to describe each item in a stream such
as `text/event-stream`, `application/jsonl`, `application/json-seq`, or
`multipart/mixed`.

```yaml
content:
  application/jsonl:
    itemSchema: {type: object}
```

## Multipart part encodings (3.2.0)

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

## Structured and serialized examples (3.2.0)

In an Example Object, use `dataValue` for structured data and `serializedValue`
for its wire representation. An `externalValue` URL points to a serialized
example.

```yaml
examples:
  result:
    dataValue: {id: 42}
    serializedValue: '{"id":42}'
```
