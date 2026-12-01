# GraphQL execution and coercion

## Defaults and field arguments

### Coercion of defaults

Apply the declared type's input coercion when using a default for an omitted
variable or field argument. A field argument supplied by a variable uses the
already coerced variable value directly (september-2025-execution).

### Field argument coercion errors

Coercion failures during field argument evaluation are execution errors at the
field's response path, even when the input coercion rule calls the failure a
request error. For a field declared as `user(id: ID! = "me"): User`, a query
that passes a nullable `$id: ID` to `user(id: $id)` raises an execution error at
`["user"]` if the client supplies `{"id": null}` (september-2025-execution).

## OneOf inputs

### Variables in OneOf literals

Declare a variable used directly as a OneOf field value with a non-null type,
such as `$cat: CatInput!` for `pet: { cat: $cat }`, even though the schema field
is nullable. Count variable-supplied fields when validating that the literal
contains exactly one field (september-2025-execution).

### OneOf coercion checks

Check for exactly one entry with a non-null value both before input-object
coercion and in the resulting map. The OneOf coercion rule classifies failure
of the initial check as a request error and failure of the final check as an
execution error (september-2025-language).

### OneOf introspection

`__Type.isOneOf` returns `true` for OneOf input objects, `false` for ordinary
input objects, and `null` for other type kinds (graphql-september-2025-spec).

## Fragment spreads across interface inheritance

A fragment on a child interface can be spread in a selection on an interface
it implements, even if the child has no concrete implementors. For example,
`node { ... on Resource { url } }` is valid for a `node` field of type `Node`
when `Resource implements Node` and defines `url` (september-2025-execution).

## Execution errors at list elements

Report a list element's execution error once at its full indexed path, even
when non-null propagation nulls an enclosing list or all of `data`. When an
error propagates from a non-null response position, the executor may cancel
sibling positions that have yet to yield values (september-2025-execution).

## Subscriptions

### Subscription root directives

`@skip` and `@include` are forbidden in a subscription's root selection set.
Put conditional selections below the root field (september-2025).

```graphql
subscription Events($withText: Boolean!) {
  event {
    id
    text @include(if: $withText)
  }
}
```

### Subscription stream failures

A field execution error appears in that event's `errors` list, and the
subscription can still deliver later events. A source stream failure or an
internal exception during event execution completes the response stream with
an error, and an internal exception also cancels the source stream
(graphql-september-2025-spec).

## Request and response metadata

### Request extensions

Put implementation-specific request metadata in the optional `extensions` map.
Use unique prefixes for its keys to avoid collisions between implementations
(september-2025-execution).

### Unknown response entries

Clients must ignore unrecognized top-level entries in execution results and
request error results. Services put custom response metadata in the
`extensions` map (september-2025-execution).
