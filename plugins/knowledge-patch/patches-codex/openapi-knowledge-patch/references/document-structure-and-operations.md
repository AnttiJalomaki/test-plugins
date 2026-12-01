# Document Structure and Operations

## Nested tags (3.2.0)

Tag Objects can name another tag in `parent` and provide a short `summary`
for display. The free-form `kind` field lets tools select tags by purpose,
with `nav` as the convention for navigation.

```yaml
tags:
  - {name: products, summary: Products, kind: nav}
  - {name: books, parent: products, kind: nav}
```

## Additional HTTP methods (3.2.0)

Use the Path Item field `query` for HTTP QUERY operations, which can accept
a request body. Put methods without a dedicated Path Item field in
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

## Response metadata (3.2.0)

A Response Object can use a short `summary` and omit `description`.

```yaml
responses:
  '204': {summary: Deleted}
```

## Reusable media types (3.2.0)

Define common Media Type Objects under `components.mediaTypes` and use a
reference such as `$ref: '#/components/mediaTypes/Result'` as the value of a
media type key in `content`.

```yaml
components:
  mediaTypes:
    Result:
      schema: {type: object}
```
