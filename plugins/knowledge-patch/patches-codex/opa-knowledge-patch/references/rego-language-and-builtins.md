# Rego Language and Built-ins

## Migrate rule heads and removed built-ins

### Preserve set and object shapes when rewriting rule heads

*Source batch: `1.0-migration`.*

A two-part v0 head such as `p.a { true }` adds a set member, so use `contains` to preserve the set because `p.a if { true }` produces an object field. A deeper head such as `q.a.b { true }` already produces a nested object, and its bare form `q.a.b` needs an explicit assignment to preserve the `true` value.

```rego
package migration

# Was p.a { true }
p contains "a" if { true }
# Was q.a.b { true }
q.a.b if { true }
# Was r.a
r contains "a"
# Was s.a.b
s.a.b := true
```

### Removed built-ins

*Source batch: `1.0-migration`.*

Replace calls to `any`, `all`, `re_match`, `net.cidr_overlap`, `set_diff`, `cast_array`, `cast_set`, `cast_string`, `cast_boolean`, `cast_null`, and `cast_object` before migrating policies to Rego v1.

## Opt in to language features and negation

### Opt-in negation for composite expressions

*Source batch: `1.17.0`.*

In OPA 1.17.0, `import future.keywords.not` brings argument evaluation inside the negation, so `not` succeeds if a nested expression is undefined. In this policy, `deny` is true when `input.name` is missing.

```rego
package example

import future.keywords.not

deny if not startswith(lower(input.name), "svc-")
```

### Opt in to Rego v2 in a module

*Source batch: `2026-10-open-policy-agent-opa-release-notes`.*

In OPA 1.22.0, `import rego.v2` enables `and`, `or`, and the improved `not` semantics together and implies `rego.v1` in a v0 module. The import requires the `rego_v2_import` capability feature.

```rego
package example

import rego.v2

allow if input.user.admin or not (input.user.suspended or input.user.locked)
```

### Negated set-literal lookups in Rego v2

*Source batch: `2026-11-open-policy-agent-opa-release-notes`.*

Under Rego v2, OPA 1.23.0 parses `not {"blocked"}[input.status]` as negation of a reference into a set literal.

### Brace-led expressions with `and` or `or` enabled

*Source batch: `2026-09-open-policy-agent-opa-release-notes`.*

OPA 1.20.2 fixes spurious parse errors in statements such as `{y | some y in xs} == {1, 2, 3}`. The regression started in 1.20.0 and affected policies that opted into `and` or `or`, including through `import future.keywords`.

## Write references, template strings, and annotations

### Keywords in dotted Rego references

*Source batch: `1.6.0`.*

Rego keywords can appear as field names after a dot. For example, `input.package.source` is valid in a rule body.

```rego
package example

allow if {
    input.package.source == "trusted"
}
```

### Rego string interpolation

*Source batch: `1.12.0`.*

Use `$"...{expression}..."` to interpolate Rego expressions. An undefined expression inserts `<undefined>` and evaluation continues.

```rego
package example

greeting := $"Hello, {input.name}!"
```

### Consecutive metadata annotations

*Source batch: `1.17.0`.*

Starting in OPA 1.16.0, Rego accepts consecutive `# METADATA` blocks without a blank line between them.

## Check parsing, assignments, and collection types

### Rego parser recursion limit

*Source batch: `1.5.0`.*

The Rego parser now rejects input that exceeds its recursion-depth limit. This can affect deeply nested generated policies.

### Leading zeros in number literals

*Source batch: `1.6.0`.*

The Rego parser now consistently rejects number literals with extra leading zeros. Rewrite `0123` as `123`.

### Assignment safety

*Source batch: `1.19.0`.*

The right side of `:=` must be safe independently of the left side. To avoid `rego_unsafe_var_error`, bind inputs in another expression as below, or use reference iteration such as `some k` followed by `v := obj[k]`.

```sh
opa eval 'y := 7; x := y; x == 7'
```

### Binding variables in some-in expressions

*Source batch: `2026-10-open-policy-agent-opa-release-notes`.*

OPA 1.22.0 rejects a `some … in` binding when the variable being introduced appears in the collection expression. Use a separate collection reference, as in `some x in input.items`.

### Membership type checking

*Source batch: `2026-09-open-policy-agent-opa-release-notes`.*

The OPA 1.21.0 compiler checks operands of `in` against the collection's types. Recheck policies that use membership tests with statically incompatible operands.

### Empty collections: type checks, iteration, and mocking

*Source batch: `2026-09-open-policy-agent-opa-release-notes`.*

OPA 1.21.0 rejects lookups and iteration on literal empty collections, including `some x in []`. Comparing `{}` or `[]` with a value statically known to be nonempty is also a type error, so use `count(x) == 0` for emptiness checks. Set comparisons such as `{"foo"} == set()` still compile.

*Source batch: `2026-11-open-policy-agent-opa-release-notes`.*

OPA 1.22.2 accepts `some x in []` and lookups such as `m[_]` for `m := {}`. Iteration with a non-constant key yields no bindings, comparisons and unifications against its elements compile, and constant lookups such as `[][0]` still raise `rego_type_error`.

*Source batch: `2026-11-open-policy-agent-opa-release-notes`.*

OPA 1.22.3 treats empty collections in the type of a rule targeted by `with` as `any`. A policy can read `flags.enabled` when a test replaces `default flags := {}` using `with flags as {"enabled": true}`.

### Nested comprehensions using `some … in` or `every`

*Source batch: `2026-09-open-policy-agent-opa-release-notes`.*

OPA 1.21.1 fixes a 1.21.0 compiler regression for comprehensions nested in object or set literals. For example, `{"k": [r.a | some r in input.xs]}` could fail with `rego_unsafe_var_error`, and `{[1 | every x in input.xs { x > 0 }]}` could cause a compiler panic.

## Resolve rule indexing, recursion, and conflicts

### Rule lookups after the 1.14.0 indexing change

*Source batch: `1.15.0`.*

OPA 1.14.1 reverts indexing of variable assignments and `x in {...}` introduced in 1.14.0 because the change caused some rule lookups to fail.

### Rule indexing for overlapping array and scalar patterns

*Source batch: `1.15.0`.*

OPA 1.15.0 corrects rule indexing when array and scalar patterns overlap.

### Partial rule kinds and disjoint reference heads

*Source batch: `1.19.0`.*

The compiler rejects partial set and partial object rules that share a name. Give the set and object separate names.

```rego
package example

items contains "a"
item_flags[k] := true if {
    k := "b"
}
```

*Source batch: `2026-11-open-policy-agent-opa-release-notes`.*

OPA 1.23.0 allows different rule kinds under a shared prefix when their reference heads are disjoint.

```rego
package authz

permissions.read contains "alice"
permissions.write[user] := true if {
    user := "bob"
}
```

### Recursion checks for variable rule heads

*Source batch: `2026-09-open-policy-agent-opa-release-notes`.*

OPA 1.21.0 distinguishes rule references that differ after a variable in the head, so the evaluator accepts an acyclic dependency like the one below. IR and Wasm targets still reject this example because both definitions share the same ground prefix.

```rego
package example

p[x].foo.bar if {
    x := "a"
    not p[x].foo.baz
}

p[x].foo.baz if {
    x := "a"
    false
}
```

### Rule declaration order in conflicts and residual policies

*Source batch: `2026-09-open-policy-agent-opa-release-notes`.*

OPA 1.21.0 evaluates indexed candidates in declaration order. A conflicting complete-rule output now reports the first conflicting definition, and generated local variable names and their ordering can differ in partial-evaluation output.

### Rules listed in conflict errors

*Source batch: `2026-10-open-policy-agent-opa-release-notes`.*

In OPA 1.22.0, `eval_conflict_error` lists all conflicting rules.

### Membership against sets with dynamic elements

*Source batch: `2026-11-open-policy-agent-opa-release-notes`.*

OPA 1.22.1 fixes a regression where the evaluator could skip a rule containing `input.x in {"a", input.y}`. With `{"x":"b","y":"b"}`, the membership test now succeeds.

### Two-variable set membership

*Source batch: `1.19.0`.*

Both positions in a two-variable set membership check refer to the same element. The expression `"a", "a" in {"a"}` now evaluates to `true`.

## Use numbers, units, and exact comparisons

### Scientific notation in `units.parse`

*Source batch: `1.0.0`.*

`units.parse` accepts scientific notation in the numeric part of a quantity.

```sh
opa eval 'units.parse("1e3KB")'
```

### Non-finite strings passed to `to_number`

*Source batch: `1.0.0`.*

`to_number` rejects the strings `"Inf"`, `"Infinity"`, and `"NaN"`.

### Defined results from `numbers.range_step`

*Source batch: `1.13.0`.*

`numbers.range_step` fixes a case where it returned `undefined` instead of a range. A policy that used the erroneous undefined result to select a fallback can now receive a range.

### Integer precision and numeric comparisons

*Source batch: `1.19.0`.*

`format_int`, arithmetic operations, and aggregates preserve integer precision beyond 64 bits. Recheck results from policies that process such values.

*Source batch: `2026-10-open-policy-agent-opa-release-notes`.*

OPA 1.22.0 compares numbers of up to 15 digits as exact decimals and rejects number exponents outside the supported range.

*Source batch: `2026-11-open-policy-agent-opa-release-notes`.*

OPA 1.23.0 compares numeric values exactly beyond the precision of `float64`.

### Longer duration units

*Source batch: `1.17.0`.*

Starting in OPA 1.16.0, `time.parse_duration_ns` accepts durations expressed in days, weeks, and years.

## Use collection, string, and graph built-ins

### `walk` regression fixed in 1.5.1

*Source batch: `1.5.0`.*

OPA 1.5.1 fixes a regression in the `walk` built-in introduced in 1.5.0.

### Empty delimiters in `split`

*Source batch: `1.12.0`.*

OPA 1.10.1 fixes an infinite loop in 1.10.0 when `split` is given an empty delimiter.

### Cancellation in string built-ins

*Source batch: `1.12.0`.*

OPA 1.12.0 makes `concat`, `replace`, and `strings.replace_n` respect evaluation cancellation. It also enabled cancellation in `regex.replace`, a change reverted in 1.12.1 to restore behavior for anchored patterns.

*Source batch: `1.13.0`.*

`regex.replace` respects evaluation cancellation again, restoring the behavior reverted in 1.12.1.

### Flatten arrays in Rego

*Source batch: `1.13.0`.*

Use `array.flatten` to combine nested arrays into one array. OPA 1.13.1 fixes its handling of single-item arrays.

```sh
opa eval 'array.flatten([[1, 2], [3, 4]])'
```

### Missing keys in `strings.render_template`

*Source batch: `1.13.0`.*

`strings.render_template` drops its hard-coded missing-key error. Update tests or callers that match the old diagnostic text.

### Select the first or last split fields

*Source batch: `1.19.0`.*

`strings.split_n(s, delimiter, n)` returns the first `n` fields for positive counts and the last `abs(n)` fields in their original order for negative counts. Zero returns an empty array, and counts larger than the number of fields return all fields.

```sh
opa eval --format=raw 'strings.split_n("a.b.c.d", ".", 2)'   # ["a","b"]
opa eval --format=raw 'strings.split_n("a.b.c.d", ".", -2)'  # ["c","d"]
```

### Complete reachable paths

*Source batch: `1.17.0`.*

OPA 1.16.0 fixes `graph.reachable_paths` to return all reachable paths. Policies that consume its result may see additional paths after upgrading.

### Escape a JSON Pointer token

*Source batch: `2026-11-open-policy-agent-opa-release-notes`.*

OPA 1.23.0 adds `json.pointer_escape` for one reference token. `json.pointer_escape("a/b~c")` returns `"a~1b~0c"`.

## Use JWT, HTTP, URI, YAML, and JSON Schema

### Cache JWT token verification

*Source batch: `1.1.0`.*

OPA provides a configurable token cache for the `io.jwt` verification built-ins so repeated verification calls can reuse cached work.

### EdDSA for JWTs

*Source batch: `1.9.0`.*

OPA 1.8.0 adds `io.jwt.verify_eddsa` for signature verification. EdDSA is also supported by `io.jwt.decode_verify` for decoding and verification and by `io.jwt.encode_sign` and `io.jwt.encode_sign_raw` for signing.

### JSON response headers in `http.send`

*Source batch: `1.6.0`.*

`http.send` recognizes more variants of the `application/json` response content type when deciding whether to decode the body as JSON.

### URI parsing and validation in Rego

*Source batch: `1.17.0`.*

OPA 1.16.0 adds `uri.parse`, which returns RFC 3986 components and omits empty ones. The example returns `hostname` as `"example.com"`, `port` as the string `"8080"`, and `raw_query` as `"q=1"`. Use `uri.is_valid` for a boolean indicating whether a URI can be parsed.

```sh
opa eval 'uri.parse("https://example.com:8080/api?q=1#top")'
```

### YAML 1.2 core schema

*Source batch: `2026-09-open-policy-agent-opa-release-notes`.*

OPA 1.21.0 parses bare `y`, `n`, `yes`, `no`, `on`, and `off` as strings in YAML loaded through `--data`, bundles, server configuration, and `yaml.unmarshal`. A document containing `on: push` now loads as `{"on":"push"}`. Use `true` and `false` for boolean values.

### Validate array documents against JSON Schema

*Source batch: `1.13.0`.*

`json.match_schema` accepts an array as the document to validate. Use an array schema to check the document and its items directly.

```sh
opa eval 'json.match_schema([1, 2], {"type": "array", "items": {"type": "number"}})'
```

### JSON Schema pattern checks

*Source batch: `1.17.0`.*

OPA 1.17.0 enables `pattern` validation in `json.verify_schema` and `json.match_schema`. The match below fails because the field contains digits.

```sh
opa eval 'json.match_schema({"id":"123"}, {"properties":{"id":{"type":"string","pattern":"^[a-z]+$"}}})'
```
