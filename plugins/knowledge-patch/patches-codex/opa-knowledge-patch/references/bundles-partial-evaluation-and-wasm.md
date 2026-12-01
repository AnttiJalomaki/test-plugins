# Bundles, Partial Evaluation, and Wasm

## Select bundle Rego versions and capabilities

### Bundle Rego versions during a rolling upgrade

*Source batch: `1.0-migration`.*

Bundle manifests have supported `rego_version` since OPA 0.64.0, and consumers use the declared version ahead of their runtime compatibility mode. Upgrade producers first and build with `--v0-compatible` while v0.x consumers remain, using the same flag on v1.0 consumers that still load unversioned bundles containing legacy Rego.

```sh
opa build --v0-compatible ./policy
```

### Build Rego v1 bundles with OPA v0.x

*Source batch: `1-upgrade-guide`.*

On OPA v0.x releases that write versioned bundle manifests, use `opa build --v1-compatible` to build policies as Rego v1 and record `rego_version: 1` in the manifest.

```sh
opa build --v1-compatible ./policy
```

### Opt in to Rego v1 per module

*Source batch: `1-upgrade-guide`.*

When v0.x consumers support `rego.v1` and rely on module imports to select the syntax, add `import rego.v1` to each migrated module. OPA 1.0 producers can build those modules in their default mode.

```rego
package example

import rego.v1

allow if input.user == "alice"
```

### Rego v0 compatibility for custom bundles

*Source batch: `1.2.0`.*

OPA now honors `--v0-compatible` for custom bundles that rely on the flag for legacy policy syntax.

### Rego v1 feature in v0-compatible capabilities

*Source batch: `1.4.0`.*

Capabilities generated in `--v0-compatible` mode now list `rego_v1` in `features`. This allows the v0-compatible profile to advertise support for modules that opt into Rego v1.

### Rego versions during bundle deactivation in 1.0.1

*Source batch: `1.0.0`.*

OPA 1.0.1 preserves module Rego versions through bundle deactivation. This fixes reload failures for v0 bundles on runtimes configured for Rego v1.

### Per-module Rego versions in bundles

*Source batch: `1.18.0`.*

OPA fixes per-module Rego version lookup and makes selection among overlapping `file_rego_versions` patterns more deterministic. Recheck which versions are selected for modules that match multiple patterns.

### Select Rego v2 for bundles and Go callers

*Source batch: `2026-10-open-policy-agent-opa-release-notes`.*

With OPA 1.22.0, set the bundle manifest's `rego_version` to `2` or select versions per module with `file_rego_versions`. Go callers can select `ast.RegoV2` when parsing, compiling, or formatting modules.

```json
{"rego_version": 2}
```

The `rego_v2` capability also implies `template_strings` and `keywords_in_refs`.

## Root, merge, and sign bundles

### Local bundle roots and descriptor placement

*Source batch: `2026-11-open-policy-agent-opa-release-notes`.*

OPA 1.23.0 roots a local bundle directory at the directory containing its exact `.manifest` file, even when it is below the path passed to OPA. Files above that directory are excluded, with warnings from `opa build` and `opa sign`.

For local tarballs, put `.manifest`, `.signatures.json`, and `patch.json` at the archive root. The bundle plugin still loads HTTP and OCI bundles and their persisted copies with misplaced descriptors, logging a warning at each load. Rebuild affected bundles with `opa build -b ./bundle`, using the extracted manifest directory, before a future release rejects them.

### Bundle signature paths

*Source batch: `2026-11-open-policy-agent-opa-release-notes`.*

OPA 1.23.0 records file paths in `.signatures.json` relative to the bundle root, using `/` separators on every platform. Re-sign directory bundles signed with older versions of `opa sign` or `opa build -b` and update `--exclude-files-verify` patterns to match the new paths.

### Building and signing multiple bundles

*Source batch: `2026-11-open-policy-agent-opa-release-notes`.*

When `opa build -b` merges bundles in OPA 1.23.0, it places each input's files under its supplied path and writes a new root manifest. Leading `..` segments become the directory names they refer to, and two bundles mapped to the same output path cause the build to fail.

`opa sign` with multiple bundle paths uses the same path prefixes. Sign the merged build separately so its new manifest is covered.

### Require signatures and control unsigned deltas

*Source batch: `2026-10-open-policy-agent-opa-release-notes`.*

In OPA 1.21.3, a bundle or discovery `signing` block requires a signature on snapshot bundles. `signing.keyid` selects the verification key, and OPA warns at startup about bundles configured with top-level `keys` alone.

*Source batch: `2026-10-open-policy-agent-opa-release-notes`.*

OPA 1.21.3 rejects delta bundles by default when signature verification is enabled. To keep accepting unsigned deltas, set `bundles.<name>.signing.allow_unsigned_delta_bundles` or `discovery.signing.allow_unsigned_delta_bundles` to `true`. Snapshot bundles still require signatures.

### Bundle signature filenames

*Source batch: `2026-10-open-policy-agent-opa-release-notes`.*

OPA 1.22.0 requires the exact basename `.signatures.json` at any directory depth and rejects bundles with multiple such files. Re-sign affected bundles with 1.22.0 or later so the signature also covers ordinary files whose names end in `signatures.json`.

### Canonical signing of YAML data

*Source batch: `2026-10-open-policy-agent-opa-release-notes`.*

OPA 1.22.0 canonicalizes `data.yml` for bundle signatures.

## Download bundles

### Bundle polling interval validation

*Source batch: `1.12.0`.*

OPA 1.12.0 validates configured bundle polling intervals to prevent accidental polling at nanosecond intervals.

### OCI bundles behind an image index

*Source batch: `2026-09-open-policy-agent-opa-release-notes`.*

The OPA 1.21.0 OCI downloader can resolve bundles referenced through an OCI image index.

### Conditional requests for superseded bundles

*Source batch: `2026-10-open-policy-agent-opa-release-notes`.*

OPA 1.22.0 can optionally include superseded bundle ETags in the download request's `If-None-Match` header.

## Build optimized policies and plan artifacts

### Multi-term entrypoints for optimized bundles

*Source batch: `1.3.0`.*

An optimized `opa build` requires each entrypoint path to contain at least two terms.

```sh
opa build -O 1 -e example/allow ./policy
```

### Package names in optimized bundles

*Source batch: `1.15.0`.*

Starting in OPA 1.14.0, optimized builds preserve original package names containing special characters.

### Metadata comments in optimized bundles

*Source batch: `1.15.0`.*

OPA 1.15.0 corrects metadata comment filtering during bundle optimization.

### Generated bundle manifests

*Source batch: `2026-11-open-policy-agent-opa-release-notes`.*

Set `"generated": true` in the OPA 1.23.0 bundle manifest to load generated policies without source locations while retaining annotations.

```json
{"roots": ["authz"], "generated": true}
```

### Published schemas for IR plans and bundle manifests

*Source batch: `1.17.0`.*

OPA 1.17.0 publishes JSON Schemas for IR plans and bundle manifests so tooling can validate either artifact.

### Index field in serialized IR

*Source batch: `1.17.0`.*

OPA 1.17.0 serializes the `MakeNumberRefStmt` field as `index`. Readers of plans from older versions may also encounter `Index`.

### Plan bundle formats

*Source batch: `1.19.0`.*

Use `opa build --target=plan --format` to choose between JSON and Protocol Buffers for a plan bundle.

```sh
opa build --target=plan --format=json --entrypoint=example/allow ./policy
```

### Rebuilding plan and Wasm bundles

*Source batch: `2026-11-open-policy-agent-opa-release-notes`.*

In OPA 1.23.0, `opa build -t plan` replaces the plan carried in from input bundles, and `opa build -t wasm` replaces their Wasm resolvers.

## Build and evaluate Wasm policies

### Preserve `print` statements in Wasm builds

*Source batch: `1.0.0`.*

Use the print-preservation option in `opa build` when compiling a Wasm bundle that needs Rego `print` statements for debugging.

### Wasm evaluation of reference-head rules

*Source batch: `1.3.0`.*

Rebuild affected Wasm bundles with 1.3.0 to pick up a planner fix for reference-head rules that could yield different results in Wasm and native evaluation.

### Pure-Go WebAssembly runtime

*Source batch: `1.18.0`.*

OPA's `wasm` evaluation target and Wasm SDK use the pure-Go `wazero` runtime, which removes their cgo build dependency. Wasm linear memory is now allocated on the Go heap and appears in Go heap profiles.

### Package annotations in Wasm bundles

*Source batch: `1.19.0`.*

Wasm builds now preserve Rego package annotations in the bundle.

### Wasm module paths in bundle manifests

*Source batch: `2026-10-open-policy-agent-opa-release-notes`.*

OPA 1.22.0 resolves manifest Wasm paths relative to the bundle base directory.

### Wasm overrides of non-object values

*Source batch: `2026-11-open-policy-agent-opa-release-notes`.*

OPA 1.23.0 lets a Wasm policy apply `with input.user.active as true` when `input.user` is a scalar, replacing the intermediate value with an object during the override.

## Partially evaluate policies

### Evaluate nondeterministic built-ins and JSON Schema calls

*Source batch: `1.1.0`.*

The Go Rego API and the server's Compile API can opt in to evaluating nondeterministic built-ins during partial evaluation. With the option enabled, a built-in such as `http.send` can run while OPA specializes the policy if its arguments are known.

*Source batch: `2026-09-open-policy-agent-opa-release-notes`.*

OPA 1.21.0 treats `json.verify_schema` and `json.match_schema` as nondeterministic. Opt in to nondeterministic built-ins if those calls should run during partial evaluation.

### Generate Rego v0 support modules during partial evaluation

*Source batch: `1.1.0`.*

`opa eval --partial` now honors `--v0-compatible` when generating support modules. Use the flag when the generated policy needs to run on a Rego v0 consumer.

```sh
opa eval --partial --v0-compatible --format=source -d legacy.rego 'data.example.allow'
```

### Default functions during partial evaluation

*Source batch: `1.4.0`.*

Partial evaluation now handles user-defined functions with a `default` definition. Regenerate residual policies produced by older releases if the partial evaluation query calls functions with defaults.

### Partial evaluation of every

*Source batch: `1.18.0`.*

Partial evaluation now handles negation using `future.keywords.not` inside `every` and correctly namespaces variables in comprehensions nested inside `every`. Regenerate residual policies that use these patterns.

*Source batch: `2026-10-open-policy-agent-opa-release-notes`.*

OPA 1.22.0 unrolls `every` over a known collection when its body contains unknowns, with a 32-element limit counted across nested `every` expressions. The Compile API can translate the resulting conjunction of one condition per element for data filtering.

```rego
every role in ["reader", "editor"] {
    input.roles[role] == true
}
```

### Partial-evaluation results

*Source batch: `1.19.0`.*

OPA fixes cases where internal variables leaked into partial-evaluation results or copy propagation through calls introduced circular references. Regenerate affected residual policies after upgrading.

## Translate decisions into data filters

### Compile Rego decisions into SQL filters

*Source batch: `1.9.0`.*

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

*Source batch: `1.12.0`.*

Starting in 1.10.0, the SQL Compile API can translate checks for any value in a field into `IS NOT NULL`.

### Compile API SQL identifier quoting

*Source batch: `1.19.0`.*

Upgrade OPA instances that emit Compile API SQL filters to 1.19.0 or later for the SQL injection fix. OPA now quotes field-name segments that require SQL identifier delimiters and escapes embedded quote characters.

### Compile API filter translation

*Source batch: `2026-10-open-policy-agent-opa-release-notes`.*

OPA 1.22.0 reports fragment errors for policies it cannot translate. When it moves an unknown from the right to the left of a comparison, it mirrors the operator, as in `5 < input.x` becoming `input.x > 5`.

### Lucene filters for Solr

*Source batch: `2026-11-open-policy-agent-opa-release-notes`.*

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

### String predicates in MySQL filters

*Source batch: `2026-11-open-policy-agent-opa-release-notes`.*

OPA 1.23.0 rejects `startswith`, `endswith`, and `contains` for `application/vnd.opa.sql.mysql+json` and for multitarget requests that include `mysql`. These predicates previously translated to `LIKE`, whose matching under default MySQL collations is case- and accent-insensitive.
