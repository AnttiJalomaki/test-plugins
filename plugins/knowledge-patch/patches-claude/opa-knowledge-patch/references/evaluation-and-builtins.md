# Evaluation and Built-ins

Source-batch attributions accompany the guidance; explicit release numbers retain their stated scope.

## Compile API data filters

### Compile API SQL identifier quoting

*Source batch: 1.19.0.*

Upgrade OPA instances that emit Compile API SQL filters to 1.19.0 or later for the SQL injection fix. OPA now quotes field-name segments that require SQL identifier delimiters and escapes embedded quote characters.

### String predicates in MySQL filters

*Source batch: 2026-11-open-policy-agent-opa-release-notes.*

OPA 1.23.0 rejects `startswith`, `endswith`, and `contains` for `application/vnd.opa.sql.mysql+json` and for multitarget requests that include `mysql`. These predicates previously translated to `LIKE`, whose matching under default MySQL collations is case- and accent-insensitive.

### Compile Rego decisions into SQL filters

*Source batch: 1.9.0.*

POST to the decision-specific `/v1/compile/<path>` endpoint with a SQL media type in `Accept`. In this example, the `compile.unknowns` annotation leaves `input.fruits` for SQL translation and the request supplies the known value of `input.favorite`.

```rego
package filters

# METADATA
# scope: document
# compile:
#   unknowns: [input.fruits]
include if input.fruits.name == input.favorite
```

Send the request to OPA on port 8181 with the policy loaded.

```sh
curl -sS http://localhost:8181/v1/compile/filters/include \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/vnd.opa.sql.postgresql+json' \
  --data '{"input":{"favorite":"pineapple"}}'
```

The response contains `result.query` with the value `WHERE fruits.name = E'pineapple'`.

### SQL filters for field presence

*Source batch: 1.12.0.*

Starting in 1.10.0, the SQL Compile API can translate checks for any value in a field into `IS NOT NULL`.

### Lucene filters for Solr

*Source batch: 2026-11-open-policy-agent-opa-release-notes.*

OPA 1.23.0 accepts `application/vnd.opa.lucene.solr+json` in the Compile API to produce a query for Solr's `fq` or `q`. Use the document being searched as the single unknown and request this target on its own.

```rego
# METADATA
# scope: package
# compile:
#   unknowns: [input.doc]
package filters

include if {
    input.doc.owner == input.user
    input.doc.level >= 3
    not input.doc.status == "draft"
}
```

```sh
curl -sS http://localhost:8181/v1/compile/filters/include \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/vnd.opa.lucene.solr+json' \
  --data '{"input":{"user":"alice"}}'
```

This produces `(owner:"alice" AND level:[3 TO *] AND NOT status:"draft")`. Declare multivalued fields with `schemas` annotations and match their elements with expressions such as `"a" in input.doc.tags`. [Solr schema annotation generator](https://www.openpolicyagent.org/filtering/solr_schema.rego)

### Compile API filter translation

*Source batch: 2026-10-open-policy-agent-opa-release-notes.*

OPA 1.22.0 reports fragment errors for policies it cannot translate. When it moves an unknown from the right to the left of a comparison, it mirrors the operator, as in `5 < input.x` becoming `input.x > 5`.

## Partial evaluation and diagnostics

### Nondeterministic built-ins during partial evaluation

*Source batch: 1.1.0.*

The Go Rego API and the server's Compile API can opt in to evaluating nondeterministic built-ins during partial evaluation. With the option enabled, a built-in such as `http.send` can run while OPA specializes the policy if its arguments are known.

*Source batch: 2026-09-open-policy-agent-opa-release-notes.*

OPA 1.21.0 treats `json.verify_schema` and `json.match_schema` as nondeterministic. Opt in to nondeterministic built-ins if those calls should run during partial evaluation.

### Default functions during partial evaluation

*Source batch: 1.4.0.*

Partial evaluation now handles user-defined functions with a `default` definition. Regenerate residual policies produced by older releases if the partial evaluation query calls functions with defaults.

### Partial evaluation inside every

*Source batch: 1.18.0.*

Partial evaluation now handles negation using `future.keywords.not` inside `every` and correctly namespaces variables in comprehensions nested inside `every`. Regenerate residual policies that use these patterns.

*Source batch: 2026-10-open-policy-agent-opa-release-notes.*

OPA 1.22.0 unrolls `every` over a known collection when its body contains unknowns, with a 32-element limit counted across nested `every` expressions. The Compile API can translate the resulting conjunction of one condition per element for data filtering.

```rego
every role in ["reader", "editor"] {
    input.roles[role] == true
}
```

### Partial-evaluation results

*Source batch: 1.19.0.*

OPA fixes cases where internal variables leaked into partial-evaluation results or copy propagation through calls introduced circular references. Regenerate affected residual policies after upgrading.

### Rule ordering and conflict diagnostics

*Source batch: 2026-09-open-policy-agent-opa-release-notes.*

OPA 1.21.0 evaluates indexed candidates in declaration order. A conflicting complete-rule output now reports the first conflicting definition, and generated local variable names and their ordering can differ in partial-evaluation output.

*Source batch: 2026-10-open-policy-agent-opa-release-notes.*

In OPA 1.22.0, `eval_conflict_error` lists all conflicting rules.

### Cancellation, timeouts, and stack traces

*Source batch: 1.0.0.*

The `eval_cancel_error` diagnostic distinguishes explicit cancellation from an evaluation timeout.

*Source batch: 2026-09-open-policy-agent-opa-release-notes.*

OPA 1.21.0 includes stack traces in topdown evaluation errors.

## Strings, arrays, numbers, and duration values

### Scientific notation in `units.parse`

*Source batch: 1.0.0.*

`units.parse` accepts scientific notation in the numeric part of a quantity.

```sh
opa eval 'units.parse("1e3KB")'
```

### Non-finite strings passed to `to_number`

*Source batch: 1.0.0.*

`to_number` rejects the strings `"Inf"`, `"Infinity"`, and `"NaN"`.

### String built-in cancellation and regex behavior

*Source batch: 1.12.0.*

OPA 1.12.0 makes `concat`, `replace`, and `strings.replace_n` respect evaluation cancellation. It also enabled cancellation in `regex.replace`, a change reverted in 1.12.1 to restore behavior for anchored patterns.

*Source batch: 1.13.0.*

`regex.replace` respects evaluation cancellation again, restoring the behavior reverted in 1.12.1.

### Empty delimiters in `split`

*Source batch: 1.12.0.*

OPA 1.10.1 fixes an infinite loop in 1.10.0 when `split` is given an empty delimiter.

### Select the first or last split fields

*Source batch: 1.19.0.*

`strings.split_n(s, delimiter, n)` returns the first `n` fields for positive counts and the last `abs(n)` fields in their original order for negative counts. Zero returns an empty array, and counts larger than the number of fields return all fields.

```sh
opa eval --format=raw 'strings.split_n("a.b.c.d", ".", 2)'   # ["a","b"]
opa eval --format=raw 'strings.split_n("a.b.c.d", ".", -2)'  # ["c","d"]
```

### Missing keys in `strings.render_template`

*Source batch: 1.13.0.*

`strings.render_template` drops its hard-coded missing-key error. Update tests or callers that match the old diagnostic text.

### Flatten arrays in Rego

*Source batch: 1.13.0.*

Use `array.flatten` to combine nested arrays into one array. OPA 1.13.1 fixes its handling of single-item arrays.

```sh
opa eval 'array.flatten([[1, 2], [3, 4]])'
```

### Defined results from `numbers.range_step`

*Source batch: 1.13.0.*

`numbers.range_step` fixes a case where it returned `undefined` instead of a range. A policy that used the erroneous undefined result to select a fallback can now receive a range.

### Longer duration units

*Source batch: 1.17.0.*

Starting in OPA 1.16.0, `time.parse_duration_ns` accepts durations expressed in days, weeks, and years.

### Integer and decimal precision

*Source batch: 1.19.0.*

`format_int`, arithmetic operations, and aggregates preserve integer precision beyond 64 bits. Recheck results from policies that process such values.

*Source batch: 2026-10-open-policy-agent-opa-release-notes.*

OPA 1.22.0 compares numbers of up to 15 digits as exact decimals and rejects number exponents outside the supported range.

*Source batch: 2026-11-open-policy-agent-opa-release-notes.*

OPA 1.23.0 compares numeric values exactly beyond the precision of `float64`.

## JSON Schema, URI, and JSON Pointer built-ins

### JSON Schema arrays and pattern validation

*Source batch: 1.13.0.*

`json.match_schema` accepts an array as the document to validate. Use an array schema to check the document and its items directly.

```sh
opa eval 'json.match_schema([1, 2], {"type": "array", "items": {"type": "number"}})'
```

*Source batch: 1.17.0.*

OPA 1.17.0 enables `pattern` validation in `json.verify_schema` and `json.match_schema`. The match below fails because the field contains digits.

```sh
opa eval 'json.match_schema({"id":"123"}, {"properties":{"id":{"type":"string","pattern":"^[a-z]+$"}}})'
```

### URI parsing and validation in Rego

*Source batch: 1.17.0.*

OPA 1.16.0 adds `uri.parse`, which returns RFC 3986 components and omits empty ones. The example returns `hostname` as `"example.com"`, `port` as the string `"8080"`, and `raw_query` as `"q=1"`. Use `uri.is_valid` for a boolean indicating whether a URI can be parsed.

```sh
opa eval 'uri.parse("https://example.com:8080/api?q=1#top")'
```

### Escape a JSON Pointer token

*Source batch: 2026-11-open-policy-agent-opa-release-notes.*

OPA 1.23.0 adds `json.pointer_escape` for one reference token. `json.pointer_escape("a/b~c")` returns `"a~1b~0c"`.

## JWT verification and signing

### Cache JWT token verification

*Source batch: 1.1.0.*

OPA provides a configurable token cache for the `io.jwt` verification built-ins so repeated verification calls can reuse cached work.

### EdDSA for JWTs

*Source batch: 1.9.0.*

OPA 1.8.0 adds `io.jwt.verify_eddsa` for signature verification. EdDSA is also supported by `io.jwt.decode_verify` for decoding and verification and by `io.jwt.encode_sign` and `io.jwt.encode_sign_raw` for signing.

## HTTP results, caches, traversal, and rule evaluation

### JSON response headers in `http.send`

*Source batch: 1.6.0.*

`http.send` recognizes more variants of the `application/json` response content type when deciding whether to decode the body as JSON.

### Disable a named inter-query built-in cache

*Source batch: 1.15.0.*

OPA 1.14.0 adds a configuration option to disable a named inter-query built-in cache.

### `walk` regression fixed in 1.5.1

*Source batch: 1.5.0.*

OPA 1.5.1 fixes a regression in the `walk` built-in introduced in 1.5.0.

### Complete reachable paths

*Source batch: 1.17.0.*

OPA 1.16.0 fixes `graph.reachable_paths` to return all reachable paths. Policies that consume its result may see additional paths after upgrading.

### Rule indexing fixes

*Source batch: 1.15.0.*

OPA 1.14.1 reverts indexing of variable assignments and `x in {...}` introduced in 1.14.0 because the change caused some rule lookups to fail.

OPA 1.15.0 corrects rule indexing when array and scalar patterns overlap.

### Wasm overrides of non-object values

*Source batch: 2026-11-open-policy-agent-opa-release-notes.*

OPA 1.23.0 lets a Wasm policy apply `with input.user.active as true` when `input.user` is a scalar, replacing the intermediate value with an object during the override.
