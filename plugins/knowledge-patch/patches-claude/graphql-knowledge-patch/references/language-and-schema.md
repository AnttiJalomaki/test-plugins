# GraphQL language and schema

## Descriptions in executable documents

Executable documents support descriptions. Put a string immediately before a
named operation to document its purpose (september-2025).

```graphql
"""Fetch the root query type name."""
query RootType {
  __typename
}
```

Write the explicit `query` keyword to describe an anonymous query. Place a
variable description immediately before its `$name` in the variable list and
a fragment description immediately before `fragment` (september-2025-language).

```graphql
"Find a user."
query("The user ID." $id: ID!) {
  user(id: $id) {
    ...Identity
  }
}

"The user's public identifier."
fragment Identity on User {
  id
}
```

Descriptions and comments on operation, fragment, and variable definitions have
no effect on validation, execution, or the response. Tooling may still use
them for logging or documentation (september-2025-execution).

## Quoted strings

### Unicode scalar escapes

Use `"\u{1F680}"` to escape a supplementary character in a quoted string. The
legacy fixed-width pair `"\uD83D\uDE80"` also parses, and the parser rejects
unpaired surrogates in raw source or escapes, as well as escapes above U+10FFFF
(september-2025-language).

### Control characters

LF and CR require escapes in quoted strings. Other raw control characters are
accepted by the grammar, and serializers should escape U+0000–U+001F and
U+007F–U+009F when emitting quoted strings (september-2025-language).

## Schema coordinates

### Syntax

A coordinate identifies a type, a member (field, input field, or enum value),
a field argument, a directive, or a directive argument. The standalone grammar
rejects whitespace, commas, comments, and other ignored tokens
(september-2025-language).

```text
Query
Query.user
Query.user(id:)
@deprecated
@deprecated(reason:)
```

### Resolution

A missing final element yields no value. A missing containing type, field, or
directive, or a containing type of the wrong kind, raises an error.

Resolution is undefined for meta-fields and introspection types. Refer to a
union member by its own type coordinate (september-2025-language).

## Schema definitions and validation

### Explicit schema definitions with descriptions

Keep the explicit `schema` definition when the schema itself has a description,
even with conventional root type names (september-2025).

```graphql
"""Public API."""
schema {
  query: Query
}

type Query {
  status: String
}
```

### Operation root type validation

Validation rejects an operation when the schema lacks its corresponding root
type. For example, a mutation document fails validation against a query-only
schema (september-2025).

### Indirect directive-definition cycles

Validate directive definitions for self-references through other directives or
types as well as direct uses. For example, `@a` cannot annotate an argument
definition of `@b` if `@b` also annotates an argument definition of `@a`
(september-2025-language).

## Deprecation and introspection

### Non-null deprecation reasons

`@deprecated` now takes a non-null `reason`. Omit the argument for the default
or pass a string. An explicit `reason: null` is invalid (september-2025).

### Interface field deprecation

An implementing type may deprecate a field only if the corresponding interface
field is also deprecated (september-2025).

### Non-null introspection flags

Introspection's `includeDeprecated` arguments are non-null. Omit the argument
for the default or pass `true` or `false`. An explicit `includeDeprecated: null`
is invalid (september-2025).

### Source order in introspection

When a schema is built from a type system document, introspection should return
object fields, input fields, arguments, enum values, directives, union members,
and implemented interfaces in their source order (september-2025-execution).

### Order preservation for unordered collections

Implementations should preserve the existing order of semantically unordered
collections when possible so that output stays stable (september-2025).

## Input definitions

### Cycles in input-field defaults

Schema validation rejects defaults that recursively reapply themselves through
omitted input fields, including inside list items. For example, `next: Node = {}`
on `Node` reuses its own default indefinitely, so use a terminating default such
as `null` (september-2025-language).

```graphql
input Node {
  next: Node = null
}
```

### OneOf input extensions

Apply `@oneOf` in the original input definition. An extension of a OneOf input
can add nullable fields without defaults (september-2025-language).

```graphql
input UserLookup @oneOf {
  id: ID
}

extend input UserLookup {
  email: String
}
```
