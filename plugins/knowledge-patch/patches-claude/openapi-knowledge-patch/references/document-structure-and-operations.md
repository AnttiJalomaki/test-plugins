# Document Structure and Operations

## Nested tags

Tag Objects can name another tag in `parent` and provide a short `summary` for
display. The free-form `kind` field lets tools select tags by purpose, with
`nav` as the convention for navigation. (Since 3.2.0.)

```yaml
tags:
  - {name: products, summary: Products, kind: nav}
  - {name: books, parent: products, kind: nav}
```

## Additional HTTP methods

Use the Path Item field `query` for HTTP QUERY operations, which can accept a
request body. Put methods without a dedicated Path Item field in
`additionalOperations`, using the actual method capitalization. (Since 3.2.0.)

```yaml
paths:
  /items:
    query:
      responses: {'200': {description: Matching items}}
    additionalOperations:
      LINK:
        responses: {'204': {description: Linked}}
```

## Response metadata

A Response Object can use a short `summary` and omit `description`.
(Since 3.2.0.)

```yaml
responses:
  '204': {summary: Deleted}
```
