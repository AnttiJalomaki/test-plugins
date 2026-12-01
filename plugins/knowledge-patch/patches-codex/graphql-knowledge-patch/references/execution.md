# GraphQL Execution

## Request metadata and response entries

### Request extensions

Put implementation-specific request metadata in the optional `extensions` map.
Use unique prefixes for its keys to avoid collisions between implementations
(`september-2025-execution`).

### Unknown response entries

Clients must ignore unrecognized top-level entries in execution results and
request error results. Services put custom response metadata in the `extensions`
map (`september-2025-execution`).

## Input defaults and field argument evaluation

### Coercion of defaults

Apply the declared type's input coercion when using a default for an omitted
variable or field argument. A field argument supplied by a variable uses the
already coerced variable value directly (`september-2025-execution`).

### Field argument coercion errors

Coercion failures during field argument evaluation are execution errors at the
field's response path, even when the input coercion rule calls the failure a
request error (`september-2025-execution`).

For a field declared as `user(id: ID! = "me"): User`, a query that passes a
nullable `$id: ID` to `user(id: $id)` raises an execution error at `["user"]`
if the client supplies `{"id": null}`.

The [OneOf coercion checks](language-and-schema.md#oneof-coercion-checks)
describe the input coercion rule's initial and final checks.

## Error paths and non-null propagation

### Execution errors at list elements

Report a list element's execution error once at its full indexed path, even
when non-null propagation nulls an enclosing list or all of `data`. When an
error propagates from a non-null response position, the executor may cancel
sibling positions that have yet to yield values (`september-2025-execution`).

## Subscription stream failures

A field execution error appears in that event's `errors` list, and the
subscription can still deliver later events. A source stream failure or an
internal exception during event execution completes the response stream with
an error, and an internal exception also cancels the source stream
(`graphql-september-2025-spec`).

For subscription root selection restrictions, see
[Subscription root directives](language-and-schema.md#subscription-root-directives).
