# Providers, Schemas, PCL, and Protocols

## Provider protocol and plugin API migrations

### Provider streaming invoke removal

Version 3.161.0 removes `StreamInvoke` from the provider service protobuf, so provider plugin implementations updating to this protocol can remove the streaming RPC handler.

*Attribution: 3.160.0-3.181.0.*

### Provider interface forward compatibility

From 3.118.0, Go implementations of `plugin.Provider` must select an explicit forward-compatibility policy when implementing the interface.

*Attribution: cli-changelog-part-002.*

### Contexts for Go plugin APIs

From 3.170.0, pass a standard `context.Context` when calling `workspace.GetPluginInfo` or `workspace.GetPluginPath`, or when creating a `plugin.Context`.

*Attribution: 3.160.0-3.181.0.*

### Plugin installation API in Go

Plugin content installation moved from the `PluginSpec.Install` method to the `InstallPluginContent` function in `pkg/workspace`.

*Attribution: 3.198.0.*

### Go plugin API migration

From 3.245.0, remove the `name` argument from plugin-loading calls and supply `Type` to `Configure` and `DiffConfig`. From 3.247.0, host methods that start or resolve plugins take a workspace-aware `plugin.Context`, and closing that context leaves a caller-supplied host open.

*Attribution: 3.229.0-3.248.0.*

### Moved Go helpers

In 3.254.0, `RetrieveGitFolder` moves to the `gitutil` package and the template helpers move from `workspace` to `pkg/cmd/pulumi/templates`.

*Attribution: 3.249.0-3.254.0.*

### Go logging migration

With the switch to `slog` in 3.232.0, test a verbosity guard with `logging.V(level).Enabled()`.

*Attribution: 3.229.0-3.248.0.*

### Go property iteration and secret checks

In 3.278.0, `property.Map.All`, `property.Map.AllStable`, and `property.Array.All` return `iter.Seq2`. Iterate with `for key, value := range properties.AllStable() { fmt.Println(key, value) }`, and rename calls to `property.Value.Secret()` to `IsSecret()`.

*Attribution: 2026-11-pulumi-pulumi-release-notes.*

### Go property values and paths

Go's `property.Value` is immutable from 3.161.0, which also adds `property.Path` for representing paths into property values. From 3.168.0, use `property.Map.Delete` to remove a key.

*Attribution: 3.160.0-3.181.0.*

### Nil property maps in Go

`MarshalProperties` and `UnmarshalProperties` now return `nil` for `nil` inputs, preserving the distinction between absent and empty property maps across RPC conversion.

*Attribution: 3.198.0.*

### Go Cloud API type aliases

From 3.278.0, the update status, update result, and API capability types in `apitype` are aliases of their Cloud SDK counterparts.

*Attribution: 2026-11-pulumi-pulumi-release-notes.*

### Explicit provider configuration

From 3.151.0, the engine calls `DiffConfig` on explicit providers to decide when to replace them. In 3.154.0, the provider `Configure` request gains the resource URN and ID.

*Attribution: 3.145.0-3.159.0.*

### Node.js provider constructor options

From 3.170.0, Node.js passes `ignoreChanges`, `replaceOnChanges`, `customTimeouts`, `retainOnDelete`, and `deletedWith` to the provider constructor.

*Attribution: 3.160.0-3.181.0.*

### Previous inputs in provider requests

Provider `Diff` and `Update` requests include previous inputs alongside previous outputs from 3.74.0, and `Delete` gets those inputs from 3.89.0. From 3.132.0, provider requests supply the resource name and type separately alongside the URN.

*Attribution: cli-changelog-part-002.*

### Persisted outputs in provider checks

From 3.261.0, the engine sends a resource's previously persisted outputs to the provider's `Check` during an update when the provider advertises the `sends_old_outputs_to_check` handshake capability.

*Attribution: cli-changelog-part-001.*

### Provider configuration check RPC

From 3.277.0, the provider protocol includes `CheckConfig2`, which has dedicated request and response types.

*Attribution: 2026-11-pulumi-pulumi-release-notes.*

### Provider failure hints

From 3.278.0, providers can attach a product hint to a failure, initially for dynamic credentials.

*Attribution: 2026-11-pulumi-pulumi-release-notes.*

### Analyzer plugin startup

Analyzers gain a handshake in 3.166.0, and 3.170.0 splits the handshake from stack configuration. From 3.171.0, the engine honors errors returned by a plugin's `Handshake` method.

*Attribution: 3.160.0-3.181.0.*

### Plugin shutdown

The engine sends the `Cancel` RPC on shutdown to analyzer plugins from 3.182.0 and to language runtime plugins from 3.186.0.

*Attribution: 3.182.0-3.198.0.*

### Provider and language plugin interfaces

The language runtime protocol adds the bidirectional `RunPlugin2` RPC in 3.229.0, and the resource monitor gains `GetDeploymentInfo` in 3.231.0. Provider `List` arrives in the protocol and schema in 3.233.0 and is exposed by Go's `plugin.Provider` as a streaming RPC in 3.243.0.

*Attribution: 3.229.0-3.248.0.*

### Provider handshake services

The provider handshake carries a mapper service address from 3.247.0 and schema loader and package resolver service addresses from 3.248.0. Callers binding PCL programs or package schemas must supply an explicit schema loader from 3.248.0.

*Attribution: 3.229.0-3.248.0.*

### Schema loader target for language plugins

The `LanguageRuntime.LinkRequest` protobuf now carries a `loader_target` field that language plugins can use for schema loading during package linking.

*Attribution: 3.198.0.*

### Configuration in language-host run requests

The engine omits `ConfigPropertyMap` from `RunRequest` messages sent to language hosts.

*Attribution: 3.207.0.*

### Language plugin protocol

Package linking uses the `Language.Link` RPC for Python from 3.203.0, Node.js from 3.204.0, and Go from 3.206.0. Version 3.208.0 adds the `Language.Template` RPC. From 3.209.0, language plugin authors should obtain the root directory and runtime options through RPC requests, since the engine stops passing them as command-line arguments.

*Attribution: 3.199.0-3.214.0.*

### Plugin protocol and schema references

`RunPluginRequest` gains `loader_target` in 3.221.0, and SDK generation supports type references to parameterized and third-party packages. From 3.227.0, the engine populates `Name` and `Type` on `ResourceReference` values sent over the wire.

*Attribution: 3.214.1-3.228.0.*

### CLI version requirements

Plugin manifests can declare a supported CLI version range from 3.215.0. Set `requiredPulumiVersion` in `Pulumi.yaml` from 3.219.0 and in `PulumiPlugin.yaml` from 3.221.0, where it replaces `pulumiVersionRange`.

```yaml
requiredPulumiVersion: ">=3.221.0"
```

*Attribution: 3.214.1-3.228.0.*

### CLI version checks from SDKs and plugins

Version 3.216.0 adds the engine's `CheckPulumiVersion` RPC and removes `pulumi_version_range` from `ProviderHandshakeResponse`. From 3.217.0, SDKs expose `requirePulumiVersion` in Node.js, `require_pulumi_version` in Python, and `CheckPulumiVersion` in Go, and .NET code generation supports `RequirePulumiVersion` from 3.219.0.

*Attribution: 3.214.1-3.228.0.*

## Provider reads, invokes, dependencies, and configuration

### Provider Read inputs, state, and the inputs-only revert

Version 3.274.1 reverts the inputs-only provider `Read` behavior. Provider implementations should handle populated `State` on user-driven gets and imports again.

In 3.271.0, user-driven gets and imports supplied inputs separately and left the provider's `Read` request `State` empty, while refresh supplied persisted state. Node.js and Python dynamic providers fall back to the request's `inputs` when `properties` is empty from 3.268.0.

*Attribution: 2026-10-pulumi-pulumi-release-notes; 2026-11-pulumi-pulumi-release-notes.*

### Resolved IDs and dependencies on resource reads

From 3.271.0, `ReadResourceResponse.id` carries the provider-resolved ID to the SDK resource's `.id`, which is unknown if the response ID is empty during preview. Preview skips the provider read and returns unknown outputs if one of the read's dependencies is being created or replaced.

*Attribution: 2026-10-pulumi-pulumi-release-notes.*

### Awaiting provider operations

From 3.272.0, a provider can return `AwaitError` to signal that an operation still needs to be awaited. The deployment continues with unknown resource outputs and the CLI exits with code `10` (`ExitAwaitError`), with remote components preserving unknown outputs from awaiting or failed children.

*Attribution: 2026-10-pulumi-pulumi-release-notes.*

### Invoke dependencies, output arguments, and preview unknowns

The Go, Node.js, and Python SDKs skip the provider call when an invoke depends on a resource that is still unknown. During preview, the invoke can therefore remain unevaluated.

Node.js and Python output-form invokes accept explicit resource dependencies from 3.141.0. In 3.143.0, Go adds `Context.InvokeOutput` for dependency-aware invokes and .NET code generation gains `InvokeOutputOptions`. Go direct-form invokes ignore `DependsOn` from 3.144.0.

Generated Go invokes can resolve outputs while preserving secrecy from 3.132.0. First-class output-form invokes arrive in Node.js in 3.133.0 and Python in 3.134.0. From 3.136.0, both SDKs preserve input secrecy and dependencies through these calls, including secrets nested in Python inputs.

From 3.256.0, PCL invokes and Go, Node.js, and Python output-form invokes resolve to unknown during preview while a declared dependency, including a child of a remote component, is pending creation. Go infers these dependencies from the arguments and carries them in the results, and Go SDKs generated from 3.257.0 require the Pulumi Go SDK v3.255.0 or later.

*Attribution: 3.145.0; cli-changelog-part-002; 3.255.0-3.258.0.*

### Output arguments in plain invokes

From 3.147.0, Node.js and Python plain invokes accept output arguments for backward compatibility.

*Attribution: 3.145.0-3.159.0.*

### Invoke secrecy

From 3.225.0, an invoke with a secret input produces secret outputs even when its provider lacks secret support.

*Attribution: 3.214.1-3.228.0.*

### Encrypted invoke results

From 3.37.0, the engine always encrypts secret values returned by `Invoke`. Language SDKs older than 3.0 can be incompatible with these results.

*Attribution: cli-changelog-part-003.*

### Preview-aware invokes

From 3.206.0, invoke requests carry a `preview` flag so invoke implementations can detect a preview.

*Attribution: 3.199.0-3.214.0.*

### Dependency-carrying values in provider invokes

From 3.268.0, the `accepts_outputs_in_invoke` provider handshake capability lets SDKs and providers exchange dependency-carrying output values in `Invoke` arguments and responses.

*Attribution: 2026-10-pulumi-pulumi-release-notes.*

### Resource monitor invoke response

From 3.256.0, the resource monitor's `Invoke` RPC has a dedicated response type for clients of the monitor API.

*Attribution: 3.255.0-3.258.0.*

### Provider inheritance and method calls

The engine handles inheritance of `provider` during resource registration from 3.225.0, and 3.225.1 corrects default-provider inheritance across resources from different packages. From 3.226.0, the engine uses provider references from `__self__` arguments to method calls.

*Attribution: 3.214.1-3.228.0.*

### Provider inheritance for invokes

From 3.255.0, an invoke with a parent resolves its provider from the parent's `providers` option, and a PCL `component` block applies `providers` to its resources and invokes. Generated component code sets the component as the invoke's parent in Node.js from 3.255.0 and in Go and Python from 3.256.0.

*Attribution: 3.255.0-3.258.0.*

### Providers for extension packages

From 3.266.0, Go and Python resources from extension packages use an explicit provider instance.

*Attribution: 2026-09-pulumi-pulumi-release-notes.*

### Parent information in transforms and analysis

From 3.151.0, resource transforms receive the parent URN. Go's `AnalyzerResourceOptions` adds `Parent` in 3.157.0.

*Attribution: 3.145.0-3.159.0.*

### Resource and invoke transforms

Resource transforms become stable in Go, Node.js, and Python in 3.115.0, followed by stack transforms in 3.118.0. Stack-wide invoke transforms arrive in Go and Node.js in 3.125.0 and Python in 3.126.0.

*Attribution: cli-changelog-part-002.*

### Ancestor transforms through resource reads

From 3.268.0, a transform registered on a component also applies to descendants parented under a resource read within that component's subtree.

*Attribution: 2026-10-pulumi-pulumi-release-notes.*

### Dependencies in resource registration

From 3.274.0, SDKs can set `uses_output_values` on `RegisterResourceRequest` to convey per-leaf dependencies in inline `OutputValue`s in place of a flat `propertyDependencies` map. After resource transforms, top-level `Dependencies` reflects explicit `depends_on` dependencies only.

*Attribution: 2026-11-pulumi-pulumi-release-notes.*

### Provider configuration key collisions

From 3.128.0, providers can use config keys such as `pluginDownloadURL` for user configuration because the engine separates its internal provider state from user-supplied values.

*Attribution: cli-changelog-part-002.*

### Provider environment variable mappings

From 3.220.0, the `EnvVarMappings` option on provider resources lets the engine remap environment variables before passing them to the provider.

*Attribution: 3.214.1-3.228.0.*

### Provider plugin selection

From 3.35.0, an explicit provider uses the same plugin as the default provider for its package unless another plugin is requested.

*Attribution: cli-changelog-part-003.*

### Merging provider resource options

From 3.23.0, Python and Node.js merge `provider` as a single value. To retain providers for multiple packages when merging options, put the providers in the `providers` lists on both sides. A custom resource rejects an explicit provider from the wrong package.

*Attribution: cli-changelog-part-003.*

### Attaching to a running provider

From 3.30.0, the engine can attach to gRPC providers that implement `Attach`. Set `PULUMI_DEBUG_PROVIDERS=aws:50051,kubernetes:50052` to specify provider names and their listening ports.

*Attribution: cli-changelog-part-003.*

### Dynamic-provider refresh inputs

From 3.216.0, Node.js and Python dynamic providers can return resource inputs from `read()`. This lets refresh record the discovered inputs for subsequent diffs.

*Attribution: 3.214.1-3.228.0.*

### Configuration and secrets in dynamic providers

From 3.75.0, Python stores serialized dynamic-provider code as a secret, and Node.js marks serialized functions secret when they capture secrets. Python dynamic providers can capture secrets from 3.128.0. From 3.139.0, both Node.js and Python dynamic providers can access configuration.

*Attribution: cli-changelog-part-002.*

### Concurrent Python provider calls

From 3.255.0, Python provider servers can run `Construct` and `Call` concurrently, so shared mutable state in those handlers may need synchronization.

*Attribution: 3.255.0-3.258.0.*

## Provider SDK generation and schema validation

### Generated SDK compatibility

Generated .NET provider SDKs return to targeting .NET 6 in 3.153.0. Version 3.157.0 raises the generated Node.js SDK's `@types/node` dependency from 14 to 18.

*Attribution: 3.145.0-3.159.0.*

### PEP 440 specifiers in generated Python SDKs

Python SDK generation now accepts the full range of PEP 440 version specifiers for dependency constraints.

*Attribution: 3.207.0.*

### Building Python SDKs with pyproject.toml

From 3.81.0, opting into `pyproject.toml` generation yields a standalone file that can be built with `python -m build .`. Generated SDKs using this option omit `setup.py`.

*Attribution: cli-changelog-part-002.*

### Generated Python license metadata

From 3.277.0, generated Python SDKs emit the license as an SPDX string in `pyproject.toml`.

*Attribution: 2026-11-pulumi-pulumi-release-notes.*

### Generated Python union types

From 3.259.0, generated Python SDKs type constant properties as `Literal[value]`. The SDK resolves discriminated unions by tag from 3.260.0 and can match members without constant properties by their wire shape from 3.261.0. Generated Python output types preserve the union members for both scalar and sequence properties from 3.261.0.

*Attribution: cli-changelog-part-001.*

### Generated Python objects as inputs

From 3.261.0, generated Python classes-and-dicts input types accept the corresponding generated output object type alongside the `Args` class and `TypedDict`. This lets you pass a resource's typed object output to a compatible resource input without a type checker error.

*Attribution: cli-changelog-part-001.*

### Schema defaults on generated function inputs

From 3.260.0, generated Python and Node.js functions apply schema defaults to their inputs.

*Attribution: cli-changelog-part-001.*

### Output-only generated functions

From 3.214.0, provider SDK generation supports the `OutputStyleOnly` function flag, which emits only the output-style variant.

*Attribution: 3.199.0-3.214.0.*

### Non-object function results

Generated SDK functions support non-object return types in Python from 3.200.0 and in Go from 3.201.0. This applies to standalone function invokes.

*Attribution: 3.199.0-3.214.0.*

### Scalar provider-method results

Node.js adds `callSingle` and Python adds SDK support for scalar provider-method results in 3.171.0, followed by Go in 3.172.0. From 3.174.0, Python SDK generation also handles non-object method results.

*Attribution: 3.160.0-3.181.0.*

### Plain resource method results

From 3.95.0, Go, Node.js, and Python SDK generation supports resource methods with `plain: true` outputs. These methods can return preconfigured explicit providers as plain values for use by callers.

*Attribution: cli-changelog-part-002.*

### Provider schema alias shorthand

From 3.158.0, a resource's `aliases` in a provider schema can be an array of type-token strings, for example `"aliases": ["example:index:OldType"]`.

*Attribution: 3.145.0-3.159.0.*

### Hyphenated schema tokens

Functions can have hyphenated names from 3.167.0. From 3.258.0, Go and Node.js SDK generation handles hyphenated module names, and 3.260.0 supports hyphens in the member segment of resource, object type, and function tokens.

*Attribution: cli-changelog-part-001.*

### Stricter schema binding

State inputs named `id` are rejected from 3.232.0, and schema names cannot conflict with module paths from 3.239.0. Versions 3.243.0 through 3.247.0 reserve package names `pulumi` and `input`, reject whitespace or control characters in schema names, and reject modules nested under `index`.

*Attribution: 3.229.0-3.248.0.*

### Reserved resource name in package schemas

From 3.268.0, SDK generation rejects schemas whose `moduleFormat` maps a resource named `provider` into the root module.

*Attribution: 2026-10-pulumi-pulumi-release-notes.*

### Schema property names

From 3.274.0, SDK generation rejects property names without an ASCII letter. It warns when names collide after reducing them to lowercase ASCII letters and digits.

*Attribution: 2026-11-pulumi-pulumi-release-notes.*

### Schema references and function inputs

From 3.247.0, schema descriptions can link to other schema components with `{{% ref <target> %}}`, and the schema model supports extension parameterization. Both SDK and program generation in Go and Python support functions declaring `multiArgumentInputs` from the same release.

*Attribution: 3.229.0-3.248.0.*

### Provider references in schema descriptions

From 3.266.0, SDK generation supports references to `#/provider` in package schema descriptions.

*Attribution: 2026-09-pulumi-pulumi-release-notes.*

### Go imports for .NET code generation

Version 3.220.0 deprecates `github.com/pulumi/pulumi/pkg/v3/codegen/dotnet`. Go callers of the .NET generator can migrate to `github.com/pulumi/pulumi-dotnet/pulumi-language-dotnet/v3/codegen`.

*Attribution: 3.214.1-3.228.0.*

## PCL resources, functions, types, and program generation

### PCL intrinsics and Node.js generation

PCL gains `call` in 3.146.0 and initial support for `try` and `can` in 3.151.0. Node.js program generation gains output-aware `try` in 3.158.0 and output-aware `can` in 3.159.0.

*Attribution: 3.145.0-3.159.0.*

### Mutually dependent components in PCL

PCL can describe mutually dependent components from 3.139.0. Node.js and Python add deferred outputs in 3.141.0, and from 3.143.0 generated .NET, Node.js, and Python programs use deferred outputs for these component relationships.

*Attribution: cli-changelog-part-002.*

### Parameterized packages in PCL

From 3.138.0, use PCL package descriptor blocks to load parameterized packages. Version 3.139.0 adds TypeScript provider parameterization and generation of PCL invoke options in .NET, Go, Node.js, and Python programs.

*Attribution: cli-changelog-part-002.*

### Invokes from parameterized packages in program generation

Program generation now correctly binds invokes that call functions from parameterized packages.

*Attribution: 3.214.0.*

### PCL language changes

PCL gains secret config reads in 3.225.0 and support for resource ranges in 3.226.0. Labels on `package` blocks are deprecated from 3.227.0, and component inputs are type-checked from 3.228.0.

*Attribution: 3.214.1-3.228.0.*

### PCL resource declarations

PCL supports parameterized providers from 3.229.0, key indexing into resources created with a map `range` from 3.230.0, and `read` blocks that retrieve existing resources by ID or query from 3.235.0. From 3.248.0, the engine can store PCL snippets in state to track ad-hoc resources.

*Attribution: 3.229.0-3.248.0.*

### PCL types and removed functions

Integer literals have type `int` from 3.229.0, and from 3.231.0 list and tuple indices and the relevant inputs to `element` and `range` use integers. PCL removes `mimeType` and `readDir` in 3.230.0.

*Attribution: 3.229.0-3.248.0.*

### Conditional resource references in generated programs

Generated Python and Node.js programs guard references to PCL resources declared with a boolean `range` so the code type-checks when the resource may be absent.

*Attribution: 3.248.0.*

### Map resource ranges in generated programs

Generated Python and Node.js programs represent resources declared with a map `range` as collections indexed by the original map keys.

*Attribution: 3.248.0.*

### PCL positional arguments

From 3.251.0, PCL invokes functions that declare `multiArgumentInputs` using positional arguments.

*Attribution: 3.249.0-3.254.0.*

### Resource IDs in PCL

From 3.256.0, PCL has an `ID` type for resource identifiers.

*Attribution: 3.255.0-3.258.0.*

### Read resources with output-valued IDs

From 3.260.0, a PCL `read` resource's `id` can be an output. Generated Node.js `Resource.get` methods also resolve output-only properties as unknown during preview when the ID is unknown.

*Attribution: cli-changelog-part-001.*

### PCL method calls with plain returns

From 3.233.0, PCL `call(...)` on a method with a plain return type binds to a plain value. Generated Node.js programs await the SDK's `Promise<T>` for these methods in an async entry point.

*Attribution: cli-changelog-part-001.*

### Schema defaults in PCL resources

From 3.229.0, PCL applies defaults from the resource schema for omitted inputs.

*Attribution: cli-changelog-part-001.*

### PCL interpreter collection functions

From 3.265.0, the PCL interpreter supports `range`, for example `range(3)`, and accepts objects and maps in `length`. Node.js code generated for `length` on a map or object counts its keys.

*Attribution: 2026-09-pulumi-pulumi-release-notes.*

### PCL resource input type checking

From 3.265.0, binding checks string, number, and boolean literals against schema constants and enums, and reports type mismatches on input-only properties. A resource can also be assigned directly to a plain property typed as a reference to that resource type.

*Attribution: 2026-09-pulumi-pulumi-release-notes.*

### Mapper target in generation requests

From 3.271.0, language hosts receive a mapper target in `GenerateProgram` and `GenerateProject` requests.

*Attribution: 2026-10-pulumi-pulumi-release-notes.*

### Resource existence checks in PCL and generated SDKs

From 3.273.0, PCL's `resourceExists` checks for a resource by ID without adopting it into the stack, and Node.js SDK generation emits static `exists` methods for the check. Node.js program generation supports the PCL builtin, and the provider receives a `Read` request with inputs and an empty `State`.

From 3.274.0, generated Go SDKs provide `<Resource>Exists` functions, generated Python SDKs provide static `exists` methods, and both PCL generators support `resourceExists`. Go's `Context.ExistsResource` accepts a `pulumi.StringInput` import ID, and Python's `pulumi.runtime.exists_resource` resolves the provider from its options and parent when called without a resource.

*Attribution: 2026-10-pulumi-pulumi-release-notes; 2026-11-pulumi-pulumi-release-notes.*

### Length of a conditional list in PCL

From 3.273.0, PCL accepts a conditional expression with a list branch and a `null` branch as an argument to `length`, as in `length(enabled ? items : null)`.

*Attribution: 2026-10-pulumi-pulumi-release-notes.*

### PCL invoke options

From 3.274.0, PCL invokes honor `parent`, `version`, and `pluginDownloadUrl`. An invoke with a custom resource as its parent uses that parent's explicit provider when the invoke omits `provider`.

*Attribution: 2026-11-pulumi-pulumi-release-notes.*

### Non-UTF-8 strings in programs

From 3.255.0, strings containing non-UTF-8 bytes can pass through providers, the engine, and state. Go and PCL are the first runtimes to opt in.

*Attribution: 3.255.0-3.258.0.*

## Terraform, HCL, and state conversion

### Automatic Terraform provider bridging during conversion

When converting a Terraform program, `pulumi convert` can automatically bridge the Terraform providers that the program uses.

*Attribution: 3.145.0.*

### Pinning a converter plugin

From 3.146.0, `pulumi convert --from=<plugin>@<version>` selects a specific converter plugin version.

*Attribution: 3.145.0-3.159.0.*

### Converter plugin assets

From 3.170.0, `ConvertProgramRequest.GeneratedProjectDirectory` exposes the generated project's destination to converter plugins. Conversion copies assets emitted by the converter into that project directory.

*Attribution: 3.160.0-3.181.0.*

### State converter protocol

In 3.254.0, `ResourceImport` gains `parent` and `properties` for hierarchy and property filters. Converters can return explicit providers as resources in `ConvertState` responses and associate imports with them via `provider`, and `ConvertStateRequest` passes the converter a schema loader target.

*Attribution: 3.249.0-3.254.0.*

### Converter mapping requests

From 3.251.0, converters can set `ecosystem` in mapping requests to look up mappings for the ecosystem whose configuration they consume.

*Attribution: 3.249.0-3.254.0.*

### Resource data and package resolution in state converters

From 3.255.0, a state converter can supply resource inputs and outputs in its `ConvertState` response. From 3.256.0, `ConvertStateRequest.resolver_target` points to the package resolver service so converters can resolve package specifications as the CLI does.

*Attribution: 3.255.0-3.258.0.*

### HCL runtime and conversion

From 3.235.0, `pulumi convert --from hcl` automatically installs the HCL converter. From 3.245.0, the CLI downloads the HCL language host on demand.

*Attribution: 3.229.0-3.248.0.*

### Terraform conversion target

From 3.249.0, converting a Terraform program to the `hcl` target returns an error.

*Attribution: 3.249.0-3.254.0.*

### Terraform import in HCL projects

From 3.256.0, `pulumi import --from terraform` returns an error when run in a Pulumi HCL project.

*Attribution: 3.255.0-3.258.0.*

### Strict conversion

From 3.70.0, `pulumi convert` uses lenient checking by default. Pass `--strict` to require stricter validation. Later lenient conversion supports unknown resource types from 3.72.0 and unknown invokes from 3.75.0.

*Attribution: cli-changelog-part-002.*

### Java conversion target

The IaC converter can generate Java programs from Terraform, ARM templates, and Bicep.

*Attribution: java-1.0.*

### Terraform migration with mixed providers

With CLI 3.153.0 or later, you can import existing resources from a converted Terraform project that uses both native Pulumi providers and bridged Terraform providers.

*Attribution: release-notes-117-update-2.*

### Generated local SDKs and Java builds

The Terraform converter writes SDKs for bridged providers without registry packages under `sdks/<package>/` in the generated project. In Java projects generated with CLI 3.153.0, follow the converter's instructions to copy each local SDK's sources into the project's `src/` so Maven compiles them.

```sh
cp -r "sdks/$package/src/"* src/
```

*Attribution: terraform-conversion-improvements.*

### Unused locals in generated Go code

The Go converter can emit locals for Terraform variables the program never uses. Replace those unused bindings with `_` to make the generated program compile.

*Attribution: terraform-conversion-improvements.*

### Values from Terraform variable files

Copy `.tfvars` values into the destination stack configuration manually. If conversion warns that it could not evaluate a provider setting, use the `TODO: var.<name>` placeholder under `config` in the generated `Pulumi.yaml` to identify which Terraform variable supplies the value.

*Attribution: terraform-conversion-improvements.*

### Import an individual resource from a bridged provider

Add and configure the provider in the destination project, then look up the resource's type token in the schema's `resources` object. Use `terraform show` to find the resource's provider ID, then supply that ID and the schema token to the import command.

```sh
pulumi package add terraform-provider "$provider_address"
pulumi package get-schema terraform-provider "$provider_address"
pulumi import "$resource_type" example_bucket "$resource_id"
```

*Attribution: terraform-conversion-improvements.*

### Local modules in parent directories

With the converter documented for CLI 3.153.0, move local modules out of parent directories into the deployment tree and update their source paths before converting.

*Attribution: terraform-conversion-improvements.*

### Terraform `try` expressions

With the converter documented for CLI 3.153.0, rewrite Terraform `try(...)` expressions by hand in the target program.

*Attribution: terraform-conversion-improvements.*

## Go Provider SDK authoring and tests

### Go 1.24 support

Go Provider SDK v1.0.0 supports Go 1.24.

*Attribution: go-provider-1.*

### Inferred custom resources

Register a controller with `WithResources(infer.Resource(&HelloWorld{}))`. The required `Create` method takes a standard `context.Context`, the logical name, typed inputs, and a preview flag, and returns the resource ID, typed state, and an error. Use the preview flag to avoid side effects.

```go
type HelloWorld struct{}

type HelloWorldArgs struct {
	Name string `pulumi:"name"`
}

type HelloWorldState struct {
	HelloWorldArgs
	Message string `pulumi:"message"`
}

func (HelloWorld) Create(_ context.Context, name string, input HelloWorldArgs, preview bool) (string, HelloWorldState, error) {
	state := HelloWorldState{HelloWorldArgs: input}
	if !preview {
		state.Message = "Hello, " + input.Name
	}
	return name, state, nil
}
```

*Attribution: go-provider-1.*

### Inferred property descriptions and defaults

Implement `Annotate(infer.Annotator)` and pass pointers to tagged fields to describe properties or supply defaults for inferred inputs.

```go
func (s *HelloWorldState) Annotate(a infer.Annotator) {
	a.Describe(&s.Name, "Who to greet.")
	a.SetDefault(&s.Name, "user-")
	a.Describe(&s.Message, "The greeting.")
}
```

*Attribution: go-provider-1.*

### Custom-resource lifecycle tests

Use `integration.NewServer` with `integration.WithProvider` to exercise a provider through `integration.LifeCycleTest`. Supply operation inputs as a `property.Map` and inspect the operation's inputs and outputs in its `Hook`.

```go
func TestHelloWorldLifecycle(t *testing.T) {
	provider, err := infer.NewProviderBuilder().
		WithResources(infer.Resource(&HelloWorld{})).
		Build()
	require.NoError(t, err)
	server, err := integration.NewServer(t.Context(), "pkg", semver.Version{Major: 1},
		integration.WithProvider(provider),
	)
	require.NoError(t, err)

	integration.LifeCycleTest{
		Resource: "pkg:index:HelloWorld",
		Create: integration.Operation{
			Inputs: property.NewMap(map[string]property.Value{
				"name": property.New("tester"),
			}),
			Hook: func(inputs, outputs property.Map) {
				require.Equal(t, "Hello, tester", outputs.Get("message").AsString())
			},
		},
	}.Run(t, server)
}
```

*Attribution: go-provider-1.*

### Type tokens in functional component constructors

Register the component with the type token supplied by `p.GetTypeToken(ctx)` and forward the constructor's resource options.

```go
type PasswordArgs struct{}

type Password struct {
	pulumi.ResourceState
	Result pulumi.StringOutput `pulumi:"result"`
}

func NewPassword(ctx *pulumi.Context, name string, _ PasswordArgs, opts ...pulumi.ResourceOption) (*Password, error) {
	component := &Password{}
	if err := ctx.RegisterComponentResource(p.GetTypeToken(ctx), name, component, opts...); err != nil {
		return nil, err
	}
	child, err := random.NewRandomPassword(ctx, name+"-password", &random.RandomPasswordArgs{
		Length: pulumi.Int(12),
	}, pulumi.Parent(component))
	if err != nil {
		return nil, err
	}
	component.Result = child.Result
	return component, nil
}
```

*Attribution: go-provider-1.*

### Mocking child resources in component tests

Pass `integration.WithMocks` a `MockResourceMonitor` with a `NewResourceF` callback. Use the callback to check child inputs and return a mock ID and state, then call `server.Construct` and assert the resulting component state, including secret flags.

```go
func TestPassword(t *testing.T) {
	provider, err := infer.NewProviderBuilder().
		WithComponents(infer.ComponentF(NewPassword)).
		Build()
	require.NoError(t, err)
	result := property.NewMap(map[string]property.Value{
		"result": property.New("example").WithSecret(true),
	})
	server, err := integration.NewServer(t.Context(), "pkg", semver.Version{Major: 1},
		integration.WithProvider(provider),
		integration.WithMocks(&integration.MockResourceMonitor{
			NewResourceF: func(args integration.MockResourceArgs) (string, property.Map, error) {
				if args.TypeToken == "random:index/randomPassword:RandomPassword" {
					assert.Equal(t, 12.0, args.Inputs.Get("length").AsNumber())
					return args.Name, result, nil
				}
				return "", property.Map{}, nil
			},
		}),
	)
	require.NoError(t, err)
	resp, err := server.Construct(p.ConstructRequest{
		Urn: "urn:pulumi:stack::project::pkg:index:Password::example",
	})
	require.NoError(t, err)
	require.Equal(t, result, resp.State)
}
```

*Attribution: go-provider-1.*

## Azure Native v3 API versions and migration

### Default ARM API versions

Azure Native v3 ships only the default ARM API versions in its main SDK and refreshes the defaults across nearly all resources. The v3 release sets EventGrid to `2025-02-15`, MachineLearningServices to `2024-10-01`, Storage to `2024-01-01`, and KeyVault to `2024-03-01`.

*Attribution: azure-native-3.*

### Version-specific local packages

To keep using typed resources at an explicit ARM API version, generate a local package for the service and version and switch your imports to it. This command generates the local Storage package for `2024-01-01`.

```sh
pulumi package add azure-native storage v20240101
```

```ts
import { ResourceGroup } from "@pulumi/azure-native/resources";
import * as versionedStorage from "@pulumi/azure-native_storage_v20240101";

const group = new ResourceGroup("example", { location: "westus2" });
new versionedStorage.storage.StorageAccount("sa", {
    resourceGroupName: group.name,
    sku: { name: versionedStorage.storage.SkuName.Standard_LRS },
    kind: versionedStorage.storage.Kind.StorageV2,
});
```

The equivalent YAML resource type is `azure-native_storage_v20240101:storage:StorageAccount`.

*Attribution: azure-native-3.*

### Generic ARM resource

Use `azure-native.resources.Resource` to address an ARM resource at an explicit API version when the resource or version is unavailable in a typed SDK, including older versions unavailable through local packages. See the [generic resource guide](https://www.pulumi.com/registry/packages/azure-native/version-guide/#using-the-generic-resource).

*Attribution: azure-native-3.*

### Upgrade path from v1 and v2

Resolve v1 deprecation warnings on v2 before moving to v3. Stacks already on v2 can start with the second migration. [v1 to v2 guide](https://www.pulumi.com/registry/packages/azure-native/from-v1-to-v2/) · [v2 to v3 guide](https://www.pulumi.com/registry/packages/azure-native/from-v2-to-v3/)

*Attribution: azure-native-3.*
