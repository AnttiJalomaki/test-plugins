# JSON, GraphQL, and YAML formatting

## JSON and JSONC

### Parenthesized JSON values (Prettier 3.6.0)

Parenthesized values such as `[1, (2)]` now raise a syntax error. Remove the parentheses before formatting such files.

### Comment-only JSONC files (Prettier 3.6.0)

The `jsonc` parser can format a file containing only comments, without a JSON value.

### JSON number and string literals (Prettier 3.9.0)

The `json-stringify` parser preserves the original spelling of numbers and strings, including Unicode escapes, exponent notation, and numbers that would round or overflow in JavaScript. For example, `["\u00FF", 1e9999, -9223372036854775809]` retains those literal representations.

## GraphQL

### GraphQL executable descriptions (Prettier 3.7.0)

Prettier accepts GraphQL 16.12 executable descriptions, such as a string immediately before a query.

```graphql
"Returns the root type name"
query TypeName {
  __typename
}
```

### GraphQL.js v17 syntax (Prettier 3.9.0)

Prettier formats arguments on fragment spreads, directives on directive definitions, and `extend directive` declarations.

```graphql
fragment Profile on User {
  ...ProfilePic(size: $size)
}

directive @a @b on QUERY
extend directive @a @b
```

### GraphQL selection set formatting

Prettier 3.10.1 fixes formatting of selection sets that contain comments but no selections.

Source batch: `2026-11-prettier-release-notes`.

## YAML

### YAML document end markers (Prettier 3.7.0)

Prettier preserves an explicit `...` after a YAML document, including in multi-document streams.
