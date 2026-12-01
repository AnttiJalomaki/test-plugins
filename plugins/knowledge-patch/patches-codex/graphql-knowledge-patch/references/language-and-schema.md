# GraphQL Language and Schema

## Descriptions in documents and schemas

### Descriptions on operations

Executable documents support descriptions. Put a string immediately before a
named operation to document its purpose (`september-2025`).

```graphql
"""Fetch the root query type name."""
query RootType {
  __typename
}
```

### Description placement in executable documents

Write the explicit `query` keyword to describe an anonymous query. Place a
variable description immediately before its `$name` in the variable list and
a fragment description immediately before `fragment` (`september-2025-language`).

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

### Executable descriptions and comments

Descriptions and comments on operation, fragment, and variable definitions
have no effect on validation, execution, or the response. Tooling may still
use them for logging or documentation (`september-2025-execution`).

### Explicit schema definitions with descriptions

Keep the explicit `schema` definition when the schema itself has a description,
even with conventional root type names (`september-2025`).

```graphql
"""Public API."""
schema {
  query: Query
}

type Query {
  status: String
}
```

## String syntax and serialization

### Unicode scalar escapes

Use `"\u{1F680}"` to escape a supplementary character in a quoted string. The
legacy fixed-width pair `"\uD83D\uDE80"` also parses. The parser rejects unpaired
surrogates in raw source or escapes, as well as escapes above U+10FFFF
(`september-2025-language`).

### Control characters in quoted strings

LF and CR require escapes in quoted strings. Other raw control characters are
accepted by the grammar, and serializers should escape U+0000–U+001F and
U+007F–U+009F when emitting quoted strings (`september-2025-language`).

## Schema coordinates

### Schema coordinate syntax

A coordinate identifies a type, a member (field, input field, or enum value),
a field argument, a directive, or a directive argument. The standalone grammar
rejects whitespace, commas, comments, and other ignored tokens
(`september-2025-language`).

```text
Query
Query.user
Query.user(id:)
@deprecated
@deprecated(reason:)
```

### Schema coordinate resolution

A missing final element yields no value. A missing containing type, field, or
directive, or a containing type of the wrong kind, raises an error.

Resolution is undefined for meta-fields and introspection types. Refer to a
union member by its own type coordinate (`september-2025-language`).

## Operation and selection validation

### Operation root type validation

Validation rejects an operation when the schema lacks its corresponding root
type. For example, a mutation document fails validation against a query-only
schema (`september-2025`).

### Subscription root directives

`@skip` and `@include` are forbidden in a subscription's root selection set.
Put conditional selections below the root field (`september-2025`).

```graphql
subscription Events($withText: Boolean!) {
  event {
    id
    text @include(if: $withText)
  }
}
```

### Fragment spreads across interface inheritance

A fragment on a child interface can be spread in a selection on an interface
it implements, even if the child has no concrete implementors. For example,
`node { ... on Resource { url } }` is valid for a `node` field of type `Node`
when `Resource implements Node` and defines `url` (`september-2025-execution`).

## Deprecation and directive validation

### Non-null deprecation reasons

`@deprecated` now takes a non-null `reason`. Omit the argument for the default
or pass a string. An explicit `reason: null` is invalid (`september-2025`).

### Interface field deprecation

An implementing type may deprecate a field only if the corresponding interface
field is also deprecated (`september-2025`).

### Indirect directive-definition cycles

Validate directive definitions for self-references through other directives
or types as well as direct uses. For example, `@a` cannot annotate an argument
definition of `@b` if `@b` also annotates an argument definition of `@a`
(`september-2025-language`).

## Input objects and defaults

### Cycles in input-field defaults

Schema validation rejects defaults that recursively reapply themselves through
omitted input fields, including inside list items. For example, `next: Node = {}`
on `Node` reuses its own default indefinitely, so use a terminating default such
as `null` (`september-2025-language`).

```graphql
input Node {
  next: Node = null
}
```

### OneOf coercion checks

Check for exactly one entry with a non-null value both before input-object
coercion and in the resulting map. The OneOf coercion rule classifies failure
of the initial check as a request error and failure of the final check as an
execution error (`september-2025-language`).

For failures during field argument evaluation, see
[Field argument coercion errors](execution.md#field-argument-coercion-errors).

### Variables in OneOf literals

Declare a variable used directly as a OneOf field value with a non-null type,
such as `$cat: CatInput!` for `pet: { cat: $cat }`, even though the schema field
is nullable. Count variable-supplied fields when validating that the literal
contains exactly one field (`september-2025-execution`).

### OneOf input extensions

Apply `@oneOf` in the original input definition. An extension of a OneOf input
can add nullable fields without defaults (`september-2025-language`).

```graphql
input UserLookup @oneOf {
  id: ID
}

extend input UserLookup {
  email: String
}
```

### OneOf introspection

`__Type.isOneOf` returns `true` for OneOf input objects, `false` for ordinary
input objects, and `null` for other type kinds (`graphql-september-2025-spec`).

## Introspection flags and collection order

### Non-null introspection flags

Introspection's `includeDeprecated` arguments are non-null. Omit the argument
for the default or pass `true` or `false`. An explicit `includeDeprecated: null`
is invalid (`september-2025`).

### Order preservation and introspection source order

Implementations should preserve the existing order of semantically unordered
collections when possible so that output stays stable (`september-2025`).

When a schema is built from a type system document, introspection should return
object fields, input fields, arguments, enum values, directives, union members,
and implemented interfaces in their source order (`september-2025-execution`).
