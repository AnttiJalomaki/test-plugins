# Payloads and Serialization

## Form-style serialization restrictions

For array or object cookie parameters (`in: cookie`), OpenAPI 3.2.1 prohibits
combining `style: form` with `explode: false`.

When an Encoding Object applies to an array or object value, it prohibits
combining `style: form` with `explode: true`, including in
`application/x-www-form-urlencoded` and `multipart/*` content.

Source batch: `2026-09-oai-openapi-specification-release-notes`.

## XML node types

Schemas can map XML nodes with `xml.nodeType` set to `element`, `attribute`,
`text`, `cdata`, or `none`. Use `attribute` in place of deprecated
`attribute: true` and `element` in place of deprecated `wrapped: true` for
arrays, whose node type defaults to `none`. (Since 3.2.0.)

```yaml
type: array
xml: {name: books, nodeType: element}
items: {type: string, xml: {name: book, nodeType: element}}
```

## Whole-query-string parameters

Use `in: querystring` with `content` to parse and validate the entire query
string as one value. (Since 3.2.0.)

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

## Parameter and header serialization

`allowReserved` is available on Header Objects and parameters at any location,
and affects serialization only where the location and style automatically
percent-encode values. Header serialization leaves values unencoded, and
`style: cookie` separates cookie pairs with semicolons and leaves their data
values unencoded. (Since 3.2.0.)

```yaml
parameters:
  - name: preferences
    in: cookie
    style: cookie
    explode: true
    schema: {type: object}
```

## Sequential media types

Put `itemSchema` on a Media Type Object to describe each item in a stream such
as `text/event-stream`, `application/jsonl`, `application/json-seq`, or
`multipart/mixed`. (Since 3.2.0.)

```yaml
content:
  application/jsonl:
    itemSchema: {type: object}
```

## Multipart part encodings

Multipart Media Type Objects can use `prefixEncoding` for leading parts and
`itemEncoding` for subsequent parts as an alternative to `encoding`.
(Since 3.2.0.)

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

## Structured and serialized examples

In an Example Object, use `dataValue` for structured data and `serializedValue`
for its wire representation. An `externalValue` URL points to a serialized
example. (Since 3.2.0.)

```yaml
examples:
  result:
    dataValue: {id: 42}
    serializedValue: '{"id":42}'
```

## Reusable media types

Define common Media Type Objects under `components.mediaTypes` and use a
reference such as `$ref: '#/components/mediaTypes/Result'` as the value of a
media type key in `content`. (Since 3.2.0.)

```yaml
components:
  mediaTypes:
    Result:
      schema: {type: object}
```
