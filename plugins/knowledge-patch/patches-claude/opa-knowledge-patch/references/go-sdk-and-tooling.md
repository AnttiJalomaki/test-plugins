# Go SDK and Tooling

Source-batch attributions accompany the guidance; explicit release numbers retain their stated scope.

## Source builds and release artifacts

### Minimum Go version for source builds

*Source batch: 1.0.0.*

Building the OPA module requires Go 1.22 or later.

### Vendored Go dependencies

*Source batch: 1.12.0.*

Starting in 1.10.0, the OPA source tree omits `vendor/`. Offline source builds need the Go module dependencies prepared separately.

### Builds with OCI disabled

*Source batch: 1.12.0.*

OPA 1.12.0 fixes a build failure in the downloader when compiling with the `opa_no_oci` Go build tag.

### ARM64 release artifacts

*Source batch: 1.12.0.*

Starting in 1.10.0, OPA ships dynamically linked ARM64 executables for Linux and macOS. The `openpolicyagent/opa:latest` image also supports ARM64.

### Custom build version metadata

*Source batch: 1.5.0.*

The runtime preserves user-supplied `commit` and `timestamp` version metadata.

### Release toolchains, security rebuilds, and static binary deprecation

*Source batch: 1.0.0.*

OPA 1.0.1 was built with Go 1.23.5 to address CVE-2024-45341 and CVE-2024-45336.

*Source batch: 1.4.0.*

OPA 1.4.1 was built with Go 1.24.2 to address CVE-2025-22870 and CVE-2025-22871.

*Source batch: 1.9.0.*

OPA 1.9.0 updates the release build toolchain to Go 1.25.1.

*Source batch: 1.12.0.*

OPA 1.12.0 uses Go 1.25.5 for release builds.

*Source batch: 1.13.0.*

OPA 1.13.0 release builds use Go 1.25.6. The 1.13.2 binaries and container images use Go 1.25.7, which fixes [GO-2026-4337](https://pkg.go.dev/vuln/GO-2026-4337).

*Source batch: 1.15.0.*

OPA 1.14.0 uses Go 1.26.0 for release builds. OPA 1.14.1 and 1.15.0 use Go 1.26.1.

*Source batch: 1.17.0.*

OPA 1.16.2 builds its binaries and images with Go 1.26.3 for standard-library security fixes. OPA 1.17.1 uses Go 1.26.4 to address GO-2026-5039 and GO-2026-5037 in code used by the HTTP handler and crypto built-ins.

*Source batch: 1.19.0.*

OPA 1.19.0 release builds use Go 1.26.5, and the AST package supports Go 1.27 and `jsonv2`. Upgrade prebuilt binaries and images to 1.19.1 for Go 1.26.6 security fixes affecting the HTTP handler and cryptographic built-ins.

*Source batch: 2026-09-open-policy-agent-opa-release-notes.*

OPA 1.20.2 and 1.21.0 use Go 1.27.1 for release builds.

*Source batch: 2026-10-open-policy-agent-opa-release-notes.*

OPA 1.22.0 deprecates the `_static` binaries and builds release artifacts with Go 1.27.3. The 1.21.2 security rebuild uses Go 1.27.2 and `golang.org/x/net` 0.60.0.

*Source batch: 2026-11-open-policy-agent-opa-release-notes.*

OPA 1.22.4 updates the published binaries and container images with the Go HTTP/1 fix for CVE-2026-97054. For source builds, select a Go toolchain that carries the fix. OPA 1.23.0 release builds use Go 1.27.4.

## Evaluation options, contexts, and result conversion

### Custom HTTP transports for queries and SDK decisions

*Source batch: 1.0.0.*

Use `EvalHTTPRoundTrip` for an evaluation or `WithHTTPRoundTrip` for a query. The callback takes the transport configured by OPA and returns the `http.RoundTripper` that `http.send` uses.

*Source batch: 1.19.0.*

Go SDK callers can customize the `http.RoundTripper` for an individual `Decision`.

### Custom base-document caches in Go

*Source batch: 1.2.0.*

Go callers using the Rego or topdown APIs can supply a custom base-document cache to control how evaluation caches lookups of stored data.

### Query tracing and cancellation in Go

*Source batch: 1.9.0.*

Go integrations can access `QueryTracers`, `tracing.Options`, and `Cancel` from `rego.QueryContext` in 1.7.0. Tracing options also propagate to `EvalContext`.

### Default caching for nondeterministic built-ins

*Source batch: 1.9.0.*

Go runtime integrations can enable the nondeterministic built-in cache by default starting in 1.7.0.

### Partial-evaluation time and options

*Source batch: 1.4.0.*

The Go topdown API now initializes the evaluation's wall-clock time in `Query.PartialRun`.

*Source batch: 2026-09-open-policy-agent-opa-release-notes.*

In OPA 1.21.0, Go callers' `EvalDisableInlining` options take effect and `(*rego.Rego).Partial` propagates the configured time and random seed.

*Source batch: 2026-10-open-policy-agent-opa-release-notes.*

OPA 1.22.0 preserves Go evaluation options when preparing a query with partial evaluation.

### Result bindings and JSON generation

*Source batch: 1.5.0.*

The Go Rego API skips JSON conversion for values bound to wildcard and generated keys when constructing a result set.

*Source batch: 1.17.0.*

Go callers can supply a `GenerateJSON` function for an individual Rego evaluation starting in OPA 1.17.0.

### Shared defaults for SDK instances

*Source batch: 1.9.0.*

Go embedders can set default options that apply to all SDK instances starting in 1.7.0.

### Request and response metadata for custom built-ins

*Source batch: 1.17.0.*

Starting in OPA 1.16.0, extra top-level Data API request fields reach Go built-ins through `BuiltinContext.RequestMetadata`, and built-ins can populate `BuiltinContext.ResponseMetadata` to add top-level response fields. The decision log records them under `custom.request_metadata` and `custom.response_metadata`, and response metadata is emitted only when populated. OPA 1.17.0 extends request and response metadata to the Compile API.

```sh
curl -H 'Content-Type: application/json' \
  --data '{"input":{"user":"alice"},"com.example.opa/metadata":{"tenant":"acme"}}' \
  http://localhost:8181/v1/data/example/allow
```

## AST, compiler, oracle, and Go test tooling

### Additional inputs to `ast.InterfaceToValue`

*Source batch: 1.2.0.*

`ast.InterfaceToValue` accepts `[]string` and existing `ast.Value` values directly. A string slice converts to a Rego array.

### AST feature registration

*Source batch: 1.9.0.*

Go extensions can register features with the AST package in 1.7.0.

### Custom built-ins in module compilation

*Source batch: 1.12.0.*

Go callers can compile modules that use custom built-ins with `ast.CompileModulesWithOpt` starting in 1.11.0.

### Typed compiler stage identifiers

*Source batch: 1.15.0.*

In OPA 1.14.0, `WithStageAfterID` takes an `ast.StageID` in both the module compiler and the query compiler. Update Go callers that pass a stage name held in a string variable.

### Typed rules in the AST rule tree

*Source batch: 1.15.0.*

Starting in OPA 1.14.0, the rule-tree node's `Values` field has type `[]*ast.Rule`.

### Decode quantified expressions from AST JSON

*Source batch: 2026-11-open-policy-agent-opa-release-notes.*

In OPA 1.23.0, Go AST JSON decoding supports `some` declarations and `every` expressions. Type JSON decoding also accepts set types with no element type.

### Policy oracle definitions and compiler reuse

*Source batch: 1.2.0.*

Go tools can import `github.com/open-policy-agent/opa/v1/ast/oracle` for policy definition lookups. Pass an existing compiler to reuse it for those lookups.

*Source batch: 1.6.0.*

The Go policy oracle's `FindDefinition` now supports `some` declarations, `every` expressions, and object references.

*Source batch: 1.18.0.*

The Go policy oracle's `FindDefinition` can now look up definitions referenced inside `ast.Not` nodes. The inner expressions also carry source locations.

### External rule sources

*Source batch: 1.19.0.*

External rule sources can resolve references under a prefix and distinguish absent rules from unknown ones.

### JSON round trips for Go test results

*Source batch: 1.19.0.*

Go tooling can marshal a `tester.Result` to JSON and unmarshal it back into that type.

### Custom Go logger compatibility

*Source batch: 1.15.0.*

OPA 1.15.0 added a required `WithContext` method to the `v1/logging.Logger` interface, which can break builds that supply a custom logger. OPA 1.15.1 makes the method optional.

## Stores, bundles, discovery, and embedded CLI

### Custom stores and bundle activation

*Source batch: 1.9.0.*

OPA 1.7.0 adds extension points for custom stores in the Go runtime and supports plugins for bundle storage and activation.

### Default Rego version in the bundle API

*Source batch: 1.5.0.*

The Go bundle API now supplies a default Rego version when no version is set.

### Bundle paths in the Go API

*Source batch: 2026-11-open-policy-agent-opa-release-notes.*

In OPA 1.23.0, `bundle.Reader` expects bundle-relative descriptor paths and rejects manifests from directory loaders using `SlashRooted` or `Passthrough` path formats. `Reader.WithBaseDir` includes the manifest's directory in module paths, so custom wrappers around directory loaders should forward `RootOffset() string`.

### Manual bundle triggers and callback errors

*Source batch: 1.0.0.*

Callers that manually trigger the bundle plugin can handle errors returned by its trigger method.

*Source batch: 1.9.0.*

A bundle download manually triggered through the Go SDK returns errors from its callback to the caller.

### Discovery options and factory registration

*Source batch: 1.9.0.*

Go embedders can pass additional discovery options through `runtime.Params.ExtraDiscoveryOpts` in 1.7.0. The discovery plugin's `Factories()` option merges factory registrations.

### Embed the OPA CLI

*Source batch: 1.9.0.*

In 1.7.0, CLI `Run` functions return control to the embedding application without calling `os.Exit()`. OPA 1.7.1 restores `cmd.RootCommand` for Go embedders and fixes a possible panic in embedded `opa parse`.

## Wasm runtime and query cleanup

### Pure-Go Wasm evaluation and engine lifetime

*Source batch: 1.18.0.*

OPA's `wasm` evaluation target and Wasm SDK use the pure-Go `wazero` runtime, which removes their cgo build dependency. Wasm linear memory is now allocated on the Go heap and appears in Go heap profiles.

*Source batch: 2026-11-open-policy-agent-opa-release-notes.*

In OPA 1.23.0, `Rego.Eval` closes its Wasm engine after evaluation, and closing a prepared query closes the Wasm resolvers it loaded.
