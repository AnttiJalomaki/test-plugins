# Go SDK, AST, and Extensibility

## Customize transports, caches, and result conversion

### Customize the Go transport for `http.send`

*Source batch: `1.0.0`.*

Use `EvalHTTPRoundTrip` for an evaluation or `WithHTTPRoundTrip` for a query. The callback takes the transport configured by OPA and returns the `http.RoundTripper` that `http.send` uses.

### Per-decision SDK HTTP transport

*Source batch: `1.19.0`.*

Go SDK callers can customize the `http.RoundTripper` for an individual `Decision`.

### Custom base-document caches in Go

*Source batch: `1.2.0`.*

Go callers using the Rego or topdown APIs can supply a custom base-document cache to control how evaluation caches lookups of stored data.

### Default caching for nondeterministic built-ins

*Source batch: `1.9.0`.*

Go runtime integrations can enable the nondeterministic built-in cache by default starting in 1.7.0.

### JSON conversion of Rego result bindings

*Source batch: `1.5.0`.*

The Go Rego API skips JSON conversion for values bound to wildcard and generated keys when constructing a result set.

### Per-evaluation JSON conversion in Go

*Source batch: `1.17.0`.*

Go callers can supply a `GenerateJSON` function for an individual Rego evaluation starting in OPA 1.17.0.

## Use AST values and extend compilation

### Additional inputs to `ast.InterfaceToValue`

*Source batch: `1.2.0`.*

`ast.InterfaceToValue` accepts `[]string` and existing `ast.Value` values directly. A string slice converts to a Rego array.

### AST feature registration

*Source batch: `1.9.0`.*

Go extensions can register features with the AST package in 1.7.0.

### Custom built-ins in module compilation

*Source batch: `1.12.0`.*

Go callers can compile modules that use custom built-ins with `ast.CompileModulesWithOpt` starting in 1.11.0.

### Typed compiler stage identifiers

*Source batch: `1.15.0`.*

In OPA 1.14.0, `WithStageAfterID` takes an `ast.StageID` in both the module compiler and the query compiler. Update Go callers that pass a stage name held in a string variable.

### Typed rules in the AST rule tree

*Source batch: `1.15.0`.*

Starting in OPA 1.14.0, the rule-tree node's `Values` field has type `[]*ast.Rule`.

### Schema references in the Rego compiler

*Source batch: `1.17.0`.*

The compiler supports recursive JSON Schemas starting in OPA 1.16.0. OPA 1.17.0 also allows `$ref` entries inside `allOf`.

### Escaped braces in template serialization

*Source batch: `1.12.0`.*

OPA 1.12.2 fixes AST serialization of template strings containing escaped opening braces.

### Decode quantified expressions from AST JSON

*Source batch: `2026-11-open-policy-agent-opa-release-notes`.*

In OPA 1.23.0, Go AST JSON decoding supports `some` declarations and `every` expressions. Type JSON decoding also accepts set types with no element type.

### External rule sources

*Source batch: `1.19.0`.*

External rule sources can resolve references under a prefix and distinguish absent rules from unknown ones.

## Look up policy definitions

### Policy oracle imports and supported lookups

*Source batch: `1.2.0`.*

Go tools can import `github.com/open-policy-agent/opa/v1/ast/oracle` for policy definition lookups. Pass an existing compiler to reuse it for those lookups.

*Source batch: `1.6.0`.*

The Go policy oracle's `FindDefinition` now supports `some` declarations, `every` expressions, and object references.

*Source batch: `1.18.0`.*

The Go policy oracle's `FindDefinition` can now look up definitions referenced inside `ast.Not` nodes. The inner expressions also carry source locations.

## Configure query evaluation and cleanup

### Wall-clock time in `PartialRun`

*Source batch: `1.4.0`.*

The Go topdown API now initializes the evaluation's wall-clock time in `Query.PartialRun`.

### Go partial-evaluation options

*Source batch: `2026-09-open-policy-agent-opa-release-notes`.*

In OPA 1.21.0, Go callers' `EvalDisableInlining` options take effect and `(*rego.Rego).Partial` propagates the configured time and random seed.

### Evaluation options when preparing Go queries

*Source batch: `2026-10-open-policy-agent-opa-release-notes`.*

OPA 1.22.0 preserves Go evaluation options when preparing a query with partial evaluation.

### Wasm cleanup for Go queries

*Source batch: `2026-11-open-policy-agent-opa-release-notes`.*

In OPA 1.23.0, `Rego.Eval` closes its Wasm engine after evaluation, and closing a prepared query closes the Wasm resolvers it loaded.

### Query tracing and cancellation in Go

*Source batch: `1.9.0`.*

Go integrations can access `QueryTracers`, `tracing.Options`, and `Cancel` from `rego.QueryContext` in 1.7.0. Tracing options also propagate to `EvalContext`.

## Embed the runtime and register extensions

### Custom stores and bundle activation

*Source batch: `1.9.0`.*

OPA 1.7.0 adds extension points for custom stores in the Go runtime and supports plugins for bundle storage and activation.

### Plugin HTTP routes and middleware

*Source batch: `1.9.0`.*

Embedded servers can register plugin handlers by name and path in 1.7.0. Plugins can also supply middleware for OPA's HTTP handlers.

### Shared defaults for SDK instances

*Source batch: `1.9.0`.*

Go embedders can set default options that apply to all SDK instances starting in 1.7.0.

### Discovery options and factory registration

*Source batch: `1.9.0`.*

Go embedders can pass additional discovery options through `runtime.Params.ExtraDiscoveryOpts` in 1.7.0. The discovery plugin's `Factories()` option merges factory registrations.

### Embed the OPA CLI

*Source batch: `1.9.0`.*

In 1.7.0, CLI `Run` functions return control to the embedding application without calling `os.Exit()`. OPA 1.7.1 restores `cmd.RootCommand` for Go embedders and fixes a possible panic in embedded `opa parse`.

### Custom Go logger compatibility

*Source batch: `1.15.0`.*

OPA 1.15.0 added a required `WithContext` method to the `v1/logging.Logger` interface, which can break builds that supply a custom logger. OPA 1.15.1 makes the method optional.

## Load bundles and serialize test results

### Default Rego version in the bundle API

*Source batch: `1.5.0`.*

The Go bundle API now supplies a default Rego version when no version is set.

### Bundle paths in the Go API

*Source batch: `2026-11-open-policy-agent-opa-release-notes`.*

In OPA 1.23.0, `bundle.Reader` expects bundle-relative descriptor paths and rejects manifests from directory loaders using `SlashRooted` or `Passthrough` path formats. `Reader.WithBaseDir` includes the manifest's directory in module paths, so custom wrappers around directory loaders should forward `RootOffset() string`.

### Callback errors from SDK bundle downloads

*Source batch: `1.9.0`.*

A bundle download manually triggered through the Go SDK returns errors from its callback to the caller.

### JSON round trips for Go test results

*Source batch: `1.19.0`.*

Go tooling can marshal a `tester.Result` to JSON and unmarshal it back into that type.
