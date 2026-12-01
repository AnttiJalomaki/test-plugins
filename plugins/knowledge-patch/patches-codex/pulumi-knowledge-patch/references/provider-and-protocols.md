# Provider and Protocol Development

## Inferred Go resources, components, and lifecycle tests

### Go 1.24 support (go-provider-1)

Go Provider SDK v1.0.0 supports Go 1.24.

### Inferred custom resources (go-provider-1)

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

### Inferred property descriptions and defaults (go-provider-1)

Implement `Annotate(infer.Annotator)` and pass pointers to tagged fields to describe properties or supply defaults for inferred inputs.

```go
func (s *HelloWorldState) Annotate(a infer.Annotator) {
	a.Describe(&s.Name, "Who to greet.")
	a.SetDefault(&s.Name, "user-")
	a.Describe(&s.Message, "The greeting.")
}
```

### Custom-resource lifecycle tests (go-provider-1)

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

### Type tokens in functional component constructors (go-provider-1)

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

### Mocking child resources in component tests (go-provider-1)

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

## Provider configuration, checks, and refresh requests

### Explicit provider configuration (3.145.0-3.159.0)

From 3.151.0, the engine calls `DiffConfig` on explicit providers to decide when to replace them. In 3.154.0, the provider `Configure` request gains the resource URN and ID.

### Provider-requested refresh (3.160.0-3.181.0)

From 3.172.0, providers can use the provider protocol to request a refresh by default. From 3.178.0, providers can also make that request in a partial-failure response.

### Provider environment variable mappings (3.214.1-3.228.0)

From 3.220.0, the `EnvVarMappings` option on provider resources lets the engine remap environment variables before passing them to the provider.

### Persisted outputs in provider checks (cli-changelog-part-001)

From 3.261.0, the engine sends a resource's previously persisted outputs to the provider's `Check` during an update when the provider advertises the `sends_old_outputs_to_check` handshake capability.

### Previous inputs in provider requests (cli-changelog-part-002)

Provider `Diff` and `Update` requests include previous inputs alongside previous outputs from 3.74.0, and `Delete` gets those inputs from 3.89.0. From 3.132.0, provider requests supply the resource name and type separately alongside the URN.

### Provider configuration key collisions (cli-changelog-part-002)

From 3.128.0, providers can use config keys such as `pluginDownloadURL` for user configuration because the engine separates its internal provider state from user-supplied values.

### Provider plugin selection (cli-changelog-part-003)

From 3.35.0, an explicit provider uses the same plugin as the default provider for its package unless another plugin is requested.

### Provider configuration check RPC (2026-11-pulumi-pulumi-release-notes)

From 3.277.0, the provider protocol includes `CheckConfig2`, which has dedicated request and response types.

### Provider failure hints (2026-11-pulumi-pulumi-release-notes)

From 3.278.0, providers can attach a product hint to a failure, initially for dynamic credentials.

## Provider reads and dynamic providers

### Provider read inputs, state, and the inputs-only revert (2026-10-pulumi-pulumi-release-notes; 2026-11-pulumi-pulumi-release-notes)

Version 3.274.1 reverts the inputs-only provider `Read` behavior. Provider implementations should handle populated `State` on user-driven gets and imports again.

In 3.271.0, user-driven gets and imports supplied inputs separately and left the provider's `Read` request `State` empty, while refresh supplied persisted state. This is the behavior reverted in 3.274.1. Node.js and Python dynamic providers fall back to the request's `inputs` when `properties` is empty from 3.268.0.

### Dynamic-provider refresh inputs (3.214.1-3.228.0)

From 3.216.0, Node.js and Python dynamic providers can return resource inputs from `read()`. This lets refresh record the discovered inputs for subsequent diffs.

### Concurrent Python provider calls (3.255.0-3.258.0)

From 3.255.0, Python provider servers can run `Construct` and `Call` concurrently, so shared mutable state in those handlers may need synchronization.

### Configuration and secrets in dynamic providers (cli-changelog-part-002)

From 3.75.0, Python stores serialized dynamic-provider code as a secret, and Node.js marks serialized functions secret when they capture secrets. Python dynamic providers can capture secrets from 3.128.0. From 3.139.0, both Node.js and Python dynamic providers can access configuration.

## CLI compatibility and Go plugin API migration

### CLI version requirements (3.214.1-3.228.0)

Plugin manifests can declare a supported CLI version range from 3.215.0. Set `requiredPulumiVersion` in `Pulumi.yaml` from 3.219.0 and in `PulumiPlugin.yaml` from 3.221.0, where it replaces `pulumiVersionRange`.

```yaml
requiredPulumiVersion: ">=3.221.0"
```

### CLI version checks from SDKs and plugins (3.214.1-3.228.0)

Version 3.216.0 adds the engine's `CheckPulumiVersion` RPC and removes `pulumi_version_range` from `ProviderHandshakeResponse`. From 3.217.0, SDKs expose `requirePulumiVersion` in Node.js, `require_pulumi_version` in Python, and `CheckPulumiVersion` in Go, and .NET code generation supports `RequirePulumiVersion` from 3.219.0.

### Contexts for Go plugin APIs (3.160.0-3.181.0)

From 3.170.0, pass a standard `context.Context` when calling `workspace.GetPluginInfo` or `workspace.GetPluginPath`, or when creating a `plugin.Context`.

### Provider streaming invoke removal (3.160.0-3.181.0)

Version 3.161.0 removes `StreamInvoke` from the provider service protobuf, so provider plugin implementations updating to this protocol can remove the streaming RPC handler.

### Plugin installation API in Go (3.198.0)

Plugin content installation moved from the `PluginSpec.Install` method to the `InstallPluginContent` function in `pkg/workspace`.

### Go plugin API migration (3.229.0-3.248.0)

From 3.245.0, remove the `name` argument from plugin-loading calls and supply `Type` to `Configure` and `DiffConfig`. From 3.247.0, host methods that start or resolve plugins take a workspace-aware `plugin.Context`, and closing that context leaves a caller-supplied host open.

### Provider interface forward compatibility (cli-changelog-part-002)

From 3.118.0, Go implementations of `plugin.Provider` must select an explicit forward-compatibility policy when implementing the interface.

## Plugin startup, RPCs, and service discovery

### Analyzer plugin startup (3.160.0-3.181.0)

Analyzers gain a handshake in 3.166.0, and 3.170.0 splits the handshake from stack configuration. From 3.171.0, the engine honors errors returned by a plugin's `Handshake` method.

### Plugin shutdown (3.182.0-3.198.0)

The engine sends the `Cancel` RPC on shutdown to analyzer plugins from 3.182.0 and to language runtime plugins from 3.186.0.

### Schema loader target for language plugins (3.198.0)

The `LanguageRuntime.LinkRequest` protobuf now carries a `loader_target` field that language plugins can use for schema loading during package linking.

### Configuration in language-host run requests (3.207.0)

The engine omits `ConfigPropertyMap` from `RunRequest` messages sent to language hosts.

### Language plugin protocol (3.199.0-3.214.0)

Package linking uses the `Language.Link` RPC for Python from 3.203.0, Node.js from 3.204.0, and Go from 3.206.0. Version 3.208.0 adds the `Language.Template` RPC. From 3.209.0, language plugin authors should obtain the root directory and runtime options through RPC requests, since the engine stops passing them as command-line arguments.

### Plugin protocol and schema references (3.214.1-3.228.0)

`RunPluginRequest` gains `loader_target` in 3.221.0, and SDK generation supports type references to parameterized and third-party packages. From 3.227.0, the engine populates `Name` and `Type` on `ResourceReference` values sent over the wire.

### Provider and language plugin interfaces (3.229.0-3.248.0)

The language runtime protocol adds the bidirectional `RunPlugin2` RPC in 3.229.0, and the resource monitor gains `GetDeploymentInfo` in 3.231.0. Provider `List` arrives in the protocol and schema in 3.233.0 and is exposed by Go's `plugin.Provider` as a streaming RPC in 3.243.0.

### Provider handshake services (3.229.0-3.248.0)

The provider handshake carries a mapper service address from 3.247.0 and schema loader and package resolver service addresses from 3.248.0. Callers binding PCL programs or package schemas must supply an explicit schema loader from 3.248.0.

### Resource monitor invoke response (3.255.0-3.258.0)

From 3.256.0, the resource monitor's `Invoke` RPC has a dedicated response type for clients of the monitor API.

### Dependency-carrying values in provider invokes (2026-10-pulumi-pulumi-release-notes)

From 3.268.0, the `accepts_outputs_in_invoke` provider handshake capability lets SDKs and providers exchange dependency-carrying output values in `Invoke` arguments and responses.

### Mapper target in generation requests (2026-10-pulumi-pulumi-release-notes)

From 3.271.0, language hosts receive a mapper target in `GenerateProgram` and `GenerateProject` requests.

### Provider package discovery metadata (cli-changelog-part-003)

From 3.20.0, Python, Go, and .NET use generated `pulumi-plugin.json` metadata to discover provider packages, allowing packages to use names outside the conventional Pulumi prefixes. The metadata filename replaces `pulumiplugin.json`.

## Schema binding, references, aliases, and tokens

### Provider schema alias shorthand (3.145.0-3.159.0)

From 3.158.0, a resource's `aliases` in a provider schema can be an array of type-token strings, for example `"aliases": ["example:index:OldType"]`.

### Stricter schema binding (3.229.0-3.248.0)

State inputs named `id` are rejected from 3.232.0, and schema names cannot conflict with module paths from 3.239.0. Versions 3.243.0 through 3.247.0 reserve package names `pulumi` and `input`, reject whitespace or control characters in schema names, and reject modules nested under `index`.

### Schema references and function inputs (3.229.0-3.248.0)

From 3.247.0, schema descriptions can link to other schema components with `{{% ref <target> %}}`, and the schema model supports extension parameterization. Both SDK and program generation in Go and Python support functions declaring `multiArgumentInputs` from the same release.

### Hyphenated schema tokens (cli-changelog-part-001)

Functions can have hyphenated names from 3.167.0. From 3.258.0, Go and Node.js SDK generation handles hyphenated module names, and 3.260.0 supports hyphens in the member segment of resource, object type, and function tokens.

### Provider references in schema descriptions (2026-09-pulumi-pulumi-release-notes)

From 3.266.0, SDK generation supports references to `#/provider` in package schema descriptions.

### Reserved resource name in package schemas (2026-10-pulumi-pulumi-release-notes)

From 3.268.0, SDK generation rejects schemas whose `moduleFormat` maps a resource named `provider` into the root module.

### Schema property names (2026-11-pulumi-pulumi-release-notes)

From 3.274.0, SDK generation rejects property names without an ASCII letter. It warns when names collide after reducing them to lowercase ASCII letters and digits.
