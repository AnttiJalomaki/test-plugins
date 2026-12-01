# Migration and Rego

Source-batch attributions accompany the guidance; explicit release numbers retain their stated scope.

## Rego compatibility and rolling upgrades

### Rewrite legacy policies for Rego v1

*Source batch: 1-announcement.*

Use the OPA 1.0 formatter with `--v0-v1` to migrate legacy policies to Rego v1 syntax. `--write` updates the policy files in place.

```sh
opa fmt --write --v0-v1 ./policy
```

### Bundle Rego versions during a rolling upgrade

*Source batch: 1.0-migration.*

Bundle manifests have supported `rego_version` since OPA 0.64.0, and consumers use the declared version ahead of their runtime compatibility mode. Upgrade producers first and build with `--v0-compatible` while v0.x consumers remain, using the same flag on v1.0 consumers that still load unversioned bundles containing legacy Rego.

```sh
opa build --v0-compatible ./policy
```

### Build Rego v1 bundles with OPA v0.x

*Source batch: 1-upgrade-guide.*

On OPA v0.x releases that write versioned bundle manifests, use `opa build --v1-compatible` to build policies as Rego v1 and record `rego_version: 1` in the manifest.

```sh
opa build --v1-compatible ./policy
```

### Opt in to Rego v1 per module

*Source batch: 1-upgrade-guide.*

When v0.x consumers support `rego.v1` and rely on module imports to select the syntax, add `import rego.v1` to each migrated module. OPA 1.0 producers can build those modules in their default mode.

```rego
package example

import rego.v1

allow if input.user == "alice"
```

### Import and reserved-name checks are compilation defaults

*Source batch: 1.0-migration.*

OPA 1.0 rejects imports that shadow one another and reserves `input` and `data` against rule declarations and variable assignments. Use strict checking when validating against both Rego versions to catch these errors on the v0 side of the migration.

```sh
opa check --v0-v1 --strict ./policy
```

### Removed built-ins

*Source batch: 1.0-migration.*

Replace calls to `any`, `all`, `re_match`, `net.cidr_overlap`, `set_diff`, `cast_array`, `cast_set`, `cast_string`, `cast_boolean`, `cast_null`, and `cast_object` before migrating policies to Rego v1.

### Generate Rego v0 support modules during partial evaluation

*Source batch: 1.1.0.*

`opa eval --partial` now honors `--v0-compatible` when generating support modules. Use the flag when the generated policy needs to run on a Rego v0 consumer.

```sh
opa eval --partial --v0-compatible --format=source -d legacy.rego 'data.example.allow'
```

### Rego v0 compatibility for custom bundles

*Source batch: 1.2.0.*

OPA now honors `--v0-compatible` for custom bundles that rely on the flag for legacy policy syntax.

### Rego v1 feature in v0-compatible capabilities

*Source batch: 1.4.0.*

Capabilities generated in `--v0-compatible` mode now list `rego_v1` in `features`. This allows the v0-compatible profile to advertise support for modules that opt into Rego v1.

### Rego versions during bundle deactivation in 1.0.1

*Source batch: 1.0.0.*

OPA 1.0.1 preserves module Rego versions through bundle deactivation. This fixes reload failures for v0 bundles on runtimes configured for Rego v1.

### Rego version for REST policy uploads

*Source batch: 1.0.0.*

The REST policy API parses uploaded modules using the runtime's configured Rego version. A server started with `--v0-compatible` accepts legacy Rego syntax on upload.

### Rego v0 mode for `opa parse`

*Source batch: 1.6.0.*

Pass `--v0-compatible` to `opa parse` to parse a module that uses legacy Rego syntax.

```sh
opa parse --v0-compatible legacy.rego
```

### CLI compatibility selection

*Source batch: 2026-11-open-policy-agent-opa-release-notes.*

OPA 1.23.0 introduces `--compatible=<version>` for selecting a Rego compatibility version on the CLI.

## Rule heads, assignments, and recursion

### Preserve set and object shapes when rewriting rule heads

*Source batch: 1.0-migration.*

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

### Partial rule kinds and disjoint reference heads

*Source batch: 1.19.0.*

The compiler rejects partial set and partial object rules that share a name. Give the set and object separate names.

```rego
package example

items contains "a"
item_flags[k] := true if {
    k := "b"
}
```

*Source batch: 2026-11-open-policy-agent-opa-release-notes.*

OPA 1.23.0 allows different rule kinds under a shared prefix when their reference heads are disjoint.

```rego
package authz

permissions.read contains "alice"
permissions.write[user] := true if {
    user := "bob"
}
```

### Assignment safety

*Source batch: 1.19.0.*

The right side of `:=` must be safe independently of the left side. To avoid `rego_unsafe_var_error`, bind inputs in another expression as below, or use reference iteration such as `some k` followed by `v := obj[k]`.

```sh
opa eval 'y := 7; x := y; x == 7'
```

### Binding variables in some-in expressions

*Source batch: 2026-10-open-policy-agent-opa-release-notes.*

OPA 1.22.0 rejects a `some … in` binding when the variable being introduced appears in the collection expression. Use a separate collection reference, as in `some x in input.items`.

### Recursion checks for variable rule heads

*Source batch: 2026-09-open-policy-agent-opa-release-notes.*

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

## Language opt-ins and expressions

### Composite negation and Rego v2

*Source batch: 1.17.0.*

In OPA 1.17.0, `import future.keywords.not` brings argument evaluation inside the negation, so `not` succeeds if a nested expression is undefined. In this policy, `deny` is true when `input.name` is missing.

```rego
package example

import future.keywords.not

deny if not startswith(lower(input.name), "svc-")
```

*Source batch: 2026-10-open-policy-agent-opa-release-notes.*

In OPA 1.22.0, `import rego.v2` enables `and`, `or`, and the improved `not` semantics together and implies `rego.v1` in a v0 module. The import requires the `rego_v2_import` capability feature.

```rego
package example

import rego.v2

allow if input.user.admin or not (input.user.suspended or input.user.locked)
```

With OPA 1.22.0, set the bundle manifest's `rego_version` to `2` or select versions per module with `file_rego_versions`. Go callers can select `ast.RegoV2` when parsing, compiling, or formatting modules.

```json
{"rego_version": 2}
```

The `rego_v2` capability also implies `template_strings` and `keywords_in_refs`.

*Source batch: 2026-11-open-policy-agent-opa-release-notes.*

Under Rego v2, OPA 1.23.0 parses `not {"blocked"}[input.status]` as negation of a reference into a set literal.

### Keywords in dotted Rego references

*Source batch: 1.6.0.*

Rego keywords can appear as field names after a dot. For example, `input.package.source` is valid in a rule body.

```rego
package example

allow if {
    input.package.source == "trusted"
}
```

### String interpolation and serialization

*Source batch: 1.12.0.*

Use `$"...{expression}..."` to interpolate Rego expressions. An undefined expression inserts `<undefined>` and evaluation continues.

```rego
package example

greeting := $"Hello, {input.name}!"
```

OPA 1.12.2 fixes AST serialization of template strings containing escaped opening braces.

### Brace-led expressions with `and` or `or` enabled

*Source batch: 2026-09-open-policy-agent-opa-release-notes.*

OPA 1.20.2 fixes spurious parse errors in statements such as `{y | some y in xs} == {1, 2, 3}`. The regression started in 1.20.0 and affected policies that opted into `and` or `or`, including through `import future.keywords`.

## Collection types, membership, and parser checks

### Empty collections: iteration, comparisons, and mocks

*Source batch: 2026-09-open-policy-agent-opa-release-notes.*

OPA 1.21.0 rejects lookups and iteration on literal empty collections, including `some x in []`. Comparing `{}` or `[]` with a value statically known to be nonempty is also a type error, so use `count(x) == 0` for emptiness checks. Set comparisons such as `{"foo"} == set()` still compile.

*Source batch: 2026-11-open-policy-agent-opa-release-notes.*

OPA 1.22.2 accepts `some x in []` and lookups such as `m[_]` for `m := {}`. Iteration with a non-constant key yields no bindings, comparisons and unifications against its elements compile, and constant lookups such as `[][0]` still raise `rego_type_error`.

OPA 1.22.3 treats empty collections in the type of a rule targeted by `with` as `any`. A policy can read `flags.enabled` when a test replaces `default flags := {}` using `with flags as {"enabled": true}`.

### Membership type checking

*Source batch: 2026-09-open-policy-agent-opa-release-notes.*

The OPA 1.21.0 compiler checks operands of `in` against the collection's types. Recheck policies that use membership tests with statically incompatible operands.

### Two-variable set membership

*Source batch: 1.19.0.*

Both positions in a two-variable set membership check refer to the same element. The expression `"a", "a" in {"a"}` now evaluates to `true`.

### Membership against sets with dynamic elements

*Source batch: 2026-11-open-policy-agent-opa-release-notes.*

OPA 1.22.1 fixes a regression where the evaluator could skip a rule containing `input.x in {"a", input.y}`. With `{"x":"b","y":"b"}`, the membership test now succeeds.

### Rego parser recursion limit

*Source batch: 1.5.0.*

The Rego parser now rejects input that exceeds its recursion-depth limit. This can affect deeply nested generated policies.

### Leading zeros in number literals

*Source batch: 1.6.0.*

The Rego parser now consistently rejects number literals with extra leading zeros. Rewrite `0123` as `123`.

### Nested comprehensions using `some … in` or `every`

*Source batch: 2026-09-open-policy-agent-opa-release-notes.*

OPA 1.21.1 fixes a 1.21.0 compiler regression for comprehensions nested in object or set literals. For example, `{"k": [r.a | some r in input.xs]}` could fail with `rego_unsafe_var_error`, and `{[1 | every x in input.xs { x > 0 }]}` could cause a compiler panic.

## Annotations, schemas, and YAML

### Consecutive metadata annotations

*Source batch: 1.17.0.*

Starting in OPA 1.16.0, Rego accepts consecutive `# METADATA` blocks without a blank line between them.

### Schema references in the Rego compiler

*Source batch: 1.17.0.*

The compiler supports recursive JSON Schemas starting in OPA 1.16.0. OPA 1.17.0 also allows `$ref` entries inside `allOf`.

### YAML 1.2 core schema

*Source batch: 2026-09-open-policy-agent-opa-release-notes.*

OPA 1.21.0 parses bare `y`, `n`, `yes`, `no`, `on`, and `off` as strings in YAML loaded through `--data`, bundles, server configuration, and `yaml.unmarshal`. A document containing `on: push` now loads as `{"on":"push"}`. Use `true` and `false` for boolean values.
