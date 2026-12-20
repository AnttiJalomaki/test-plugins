# JSON, YAML, and GraphQL

## JSON and JSONC

### Parser inference for `tsconfig.json`
Version boundary: Changed in 3.2.5

Prettier infers `json` for `tsconfig.json`, reverting the `jsonc` inference introduced in 3.2.3. To keep using `jsonc`, which adds trailing commas by default, add this override to `.prettierrc`.

```json
{
  "overrides": [{ "files": ["tsconfig.json", "jsconfig.json"], "options": { "parser": "jsonc" } }]
}
```

Source: <https://raw.githubusercontent.com/prettier/prettier/main/CHANGELOG.md>

### Comment-only JSONC files
Version boundary: Changed in 3.6.0

The `jsonc` parser accepts files containing only comments, such as a file whose sole line is `// Comment`.

Source: <https://prettier.io/blog/2025/06/23/3.6.0>

### Parenthesized JSON values
Version boundary: Changed in 3.6.0

Formatting JSON with a parenthesized value such as `[1, (2)]` raises a syntax error. Prettier 3.5 silently removed the parentheses.

Source: <https://prettier.io/blog/2025/06/23/3.6.0>

### JSON number and string literals
Version boundary: Changed in 3.9.0

The `json-stringify` parser preserves the original number and string representations, including exponent notation, very large integers, and Unicode escapes. For example, `["\u00FF", 1e9999, -9223372036854775809, 1e3]` retains those spellings when formatted.

Source: <https://prettier.io/blog/2026/06/27/3.9.0>

## YAML

### YAML document end markers
Version boundary: Changed in 3.7.0

Prettier preserves explicit YAML document end markers (`...`).

Source: <https://prettier.io/blog/2025/11/27/3.7.0>

## GraphQL

### GraphQL executable descriptions
Version boundary: Added in 3.7.0

Prettier formats executable descriptions introduced in GraphQL 16.12, such as a description immediately before a query.

```graphql
"Description"
query {
  node {
    id
  }
}
```

Source: <https://prettier.io/blog/2025/11/27/3.7.0>

### GraphQL.js v17 syntax
Version boundary: Added in 3.9.0

Prettier formats fragment spread arguments, directives on directive definitions such as `directive @a @b on QUERY`, and directive extensions such as `extend directive @a @b`.

```graphql
fragment variableProfilePic on User {
  ...dynamicProfilePic(size: $size)
}
```

Source: <https://prettier.io/blog/2026/06/27/3.9.0>

### GraphQL selection sets containing only comments
Version boundary: Changed in 3.10.1

Prettier corrects the formatting of GraphQL selection sets that contain only comments.

Source: <https://github.com/prettier/prettier/releases/tag/3.10.1>
