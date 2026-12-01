# Components, Packages, and Runtimes

## Cross-language component packages and entry points

### Cross-language component package manifest

Put `PulumiPlugin.yaml` in the component package directory and set `runtime` to the authoring language. The plugin runs in that runtime even when the consumer uses a different language.

```yaml
runtime: nodejs
```

The other runtime values are `python`, `dotnet`, `go`, `java`, and `yaml`. TypeScript and YAML packages need no separate provider entry point.

*Attribution: components-2025.*

### Python provider entry point

Import the component host from `pulumi.provider.experimental` and start it in the package’s Python entry point.

```python
from pulumi.provider.experimental import component_provider_host
from staticpage import MyComponent

if __name__ == "__main__":
    component_provider_host(name="python-components", components=[MyComponent])
```

*Attribution: components-2025.*

### Python component startup and provider modules

From 3.165.0, Python component providers can run without a bootstrap entry point. The experimental component provider implementation moved from `pulumi.provider.experimental.provider` to `pulumi.provider.experimental.component` in 3.166.0, and a new experimental provider interface was added at `pulumi.provider.experimental.provider` in 3.171.0.

*Attribution: 3.160.0-3.181.0.*

### Go provider entry point

With `pulumi-go-provider` v1, import `github.com/pulumi/pulumi-go-provider/infer` and wrap your component constructor with `infer.ComponentF`. Build and run the provider in `main`.

```go
provider, err := infer.NewProviderBuilder().
    WithNamespace("myorg").
    WithComponents(infer.ComponentF(NewSecureBucket)).
    Build()
if err != nil {
    panic(err)
}
if err := provider.Run(context.Background(), "go-components", "v0.0.1"); err != nil {
    panic(err)
}
```

*Attribution: components-2025.*

### .NET provider entry point

Start the experimental component host from `Program.cs`.

```csharp
await Pulumi.Experimental.Provider.ComponentProviderHost.Serve(args);
```

*Attribution: components-2025.*

### Java provider entry point

Start `ComponentProviderHost` with the provider name and the Java package containing the components.

```java
package com.example.components;

import java.io.IOException;
import com.pulumi.provider.internal.ComponentProviderHost;

public class App {
    public static void main(String[] args) throws IOException, InterruptedException {
        new ComponentProviderHost("java-components", App.class.getPackage()).start(args);
    }
}
```

*Attribution: components-2025.*

### Local component packages

Run `pulumi package add` from the consuming project with a relative or absolute path to the component source directory. The CLI generates a local SDK from the component schema in the consumer’s language. Regenerate the SDK when the component’s interface changes.

```sh
pulumi package add ./components/buckets
```

*Attribution: components-2025.*

### Authoring components in YAML

Define reusable components under `components`. Declare typed `inputs`, use them in the child `resources`, and map the values you want to expose in `outputs`.

```yaml
name: buckets
runtime: yaml
components:
  Bucket:
    inputs:
      bucketName:
        type: string
    resources:
      bucket:
        type: aws:s3/bucketV2:BucketV2
        properties:
          bucket: ${bucketName}
    outputs:
      bucketName: ${bucket.id}
```

*Attribution: components-2025.*

### Consuming cross-language components in YAML

In the consuming YAML project, map the package name to its source under `packages` and use the component type in `resources`. For a component in the default module, use the short `package:Component` token.

```yaml
name: my-infrastructure
runtime: yaml
packages:
  secure-s3-component: github.com/myorg/secure-s3-component@v1.0.0
resources:
  assets:
    type: secure-s3-component:SecureBucket
    properties:
      bucketName: my-company-assets
```

*Attribution: components-2025.*

### Experimental component hosts

The Node.js and Python hosts infer component schemas, with support for optional and complex inputs in Node.js and assets and archives in Python. From 3.159.0, Node.js `RunPlugin` starts `componentProviderHost` when component classes are exported, and Python's `component_provider_host` accepts an explicit component list and sets the provider name and namespace.

*Attribution: 3.145.0-3.159.0.*

### Explicit Node.js component classes

The Node.js component provider instantiates components from explicitly supplied classes.

*Attribution: 3.159.0.*

### Node.js component namespaces

Set the namespace for Node.js components in `PulumiPlugin.yaml`.

*Attribution: 3.159.0.*

## Component schemas, inputs, providers, and initialization

### .NET component schema properties

For .NET component schema inference, use `[Input("...")]` on properties of the constructor's `ResourceArgs` class and `[Output("...")]` on the component's output properties. The attribute names set the schema property names.

```csharp
using System.Collections.Generic;
using Pulumi;

public class BucketSettingsArgs : ResourceArgs
{
    [Input("versioning")]
    public bool? Versioning { get; set; }
}

public class BucketSettings : ComponentResource
{
    [Output("versioningEnabled")]
    public Output<bool> VersioningEnabled { get; private set; }

    public BucketSettings(string name, BucketSettingsArgs? args, ComponentResourceOptions? opts = null)
        : base("example:index:BucketSettings", name, opts)
    {
        VersioningEnabled = Output.Create(args?.Versioning ?? true);
        RegisterOutputs(new Dictionary<string, object?> { ["versioningEnabled"] = VersioningEnabled });
    }
}
```

*Attribution: components.*

### Java component schema properties

For Java component schema inference, annotate the fields of the constructor's `ResourceArgs` class with `@Import(name = "...")` and annotate the component's `Output<T>` fields with `@Export`.

```java
import com.pulumi.core.Output;
import com.pulumi.core.annotations.Export;
import com.pulumi.core.annotations.Import;
import com.pulumi.resources.ComponentResource;
import com.pulumi.resources.ComponentResourceOptions;
import com.pulumi.resources.ResourceArgs;
import java.util.Map;

class BucketSettingsArgs extends ResourceArgs {
    @Import(name = "bucketName")
    private Output<String> bucketName;

    private BucketSettingsArgs() {}

    public BucketSettingsArgs(Output<String> bucketName) {
        this.bucketName = bucketName;
    }

    public Output<String> bucketName() {
        return bucketName;
    }
}

public class BucketSettings extends ComponentResource {
    @Export
    public final Output<String> bucketName;

    public BucketSettings(String name, BucketSettingsArgs args, ComponentResourceOptions opts) {
        super("example:index:BucketSettings", name, opts);
        this.bucketName = args.bucketName();
        registerOutputs(Map.of("bucketName", this.bucketName));
    }
}
```

*Attribution: components.*

### Optional Go component inputs

For a component registered with `infer.ComponentF`, add `,optional` to an argument field's `pulumi` struct tag to make the input optional in generated SDKs. A pointer field lets the constructor distinguish an omitted boolean from `false`.

```go
type BucketSettingsArgs struct {
    Versioning *bool `pulumi:"versioning,optional"`
}
```

*Attribution: components.*

### Component resource references and Python input types

From 3.153.0, the Go, Node.js, and Python SDKs exclude resource references from property dependency lists for packaged components. The experimental Python component host rejects resource references as of 3.150.0, and the Node.js component provider adds support for them in 3.157.0.

Python component schema inference supports enums from 3.161.0 and optional annotations such as `str | None` from 3.163.0. Python component providers gain resource references in 3.168.0 and enum references in 3.171.0.

*Attribution: 3.145.0-3.159.0; 3.160.0-3.181.0.*

### Component input types

From 3.221.0, Node.js component schema inference supports TypeScript enums, `Partial<T>`, and `Required<T>`. Python component providers receive integer inputs as `int` from 3.224.0.

*Attribution: 3.214.1-3.228.0.*

### Python component argument types

From 3.237.0, Python component resource arguments declared with `TypedDict` support `NotRequired`, `Required`, and `total=False` for per-key requiredness.

*Attribution: 3.229.0-3.248.0.*

### Inherited component inputs in generated schemas

From 3.230.0, component schema inference includes inherited input properties from extended TypeScript interfaces and Python argument base classes.

*Attribution: cli-changelog-part-001.*

### Node.js component enum and constant types

From 3.271.0, Node.js component inputs and outputs support single-member enums and objects declared with `as const`.

*Attribution: 2026-10-pulumi-pulumi-release-notes.*

### Component inputs in state

From 3.202.0, Go and Node.js components send their inputs to the engine for state storage, matching Python. In Node.js, set `PULUMI_NODEJS_SKIP_COMPONENT_INPUTS=true` from 3.206.0 to skip sending component inputs for diffing and state storage.

*Attribution: 3.199.0-3.214.0.*

### Component version metadata

From 3.210.0, local Node.js components use the version in `package.json`. Python component providers can set an explicit version from 3.211.0.

*Attribution: 3.199.0-3.214.0.*

### Node.js component initialization

From 3.199.0, Node.js passes the resource options, name, and type to `ComponentResource.initialize` as additional arguments. The new parameters are optional from 3.200.0.

*Attribution: 3.199.0-3.214.0.*

### Providers on remote Python components

From 3.260.0, Python programs preserve every provider passed to a remote component.

*Attribution: cli-changelog-part-001.*

## Package sources, installation, and publishing

### Project package declarations and installation

`Pulumi.yaml` gains a `packages` section in 3.157.0. `pulumi install` supports Git plugins from 3.154.0 and installs the project's package SDKs from 3.158.0.

*Attribution: 3.145.0-3.159.0.*

### Saved package sources and explicit local paths

From 3.163.0, `pulumi package add` saves the source under `packages` in `Pulumi.yaml`. From 3.181.0, use `./` or `../` to identify a relative package source as a filesystem path.

*Attribution: 3.160.0-3.181.0.*

### Git-sourced plugins

Starting in 3.147.0, package and plugin commands can resolve plugins from remote Git repositories, and `pulumi package add` accepts short commit hashes as versions. Version 3.148.0 adds repository subdirectories and defaults to the latest version when no version is specified, and 3.149.0 adds support for `https://` repository URLs in `pulumi package add`.

*Attribution: 3.145.0-3.159.0.*

### Git package authentication and namespaces

In 3.159.0, `pulumi package add` accepts `GITHUB_TOKEN` and `GITLAB_TOKEN` for Git package authentication. The same release infers Git plugin namespaces, replacing the namespace override in `PulumiPlugin.yaml` introduced in 3.158.0.

*Attribution: 3.145.0-3.159.0.*

### Tagged Git components

When you pin a Git-based component to a version tag with `pulumi package add`, the CLI now resolves the correct local component path.

*Attribution: 3.159.0.*

### Package references and recursive install

From 3.199.0, `pulumi package add` and `pulumi install` support package references in plugin projects. From 3.208.0, `pulumi install` also recurses into local packages.

*Attribution: 3.199.0-3.214.0.*

### Multiple components from one Git repository

From 3.211.0, a project can reference multiple Git-sourced components in the same repository. In a nested project or plugin, `pulumi package add` uses the innermost project or plugin.

*Attribution: 3.199.0-3.214.0.*

### Registry package identifiers

From 3.185.0, `pulumi package add` accepts Registry package identifiers. From 3.193.0, resolution with `PULUMI_EXPERIMENTAL=true` also considers local packages in the Registry fallback.

*Attribution: 3.182.0-3.198.0.*

### Registry package resolution

From 3.219.0, components can use private packages as local dependencies, and `pulumi package add` and `pulumi package get-schema` install transitive package dependencies. From 3.220.0, `pulumi install` and package commands resolve package names through the Cloud Registry by default.

*Attribution: 3.214.1-3.228.0.*

### Package installation from schemas

From 3.130.0, `pulumi package add` can generate SDKs from arbitrary schema sources. Package references and parameterized providers become stable in 3.133.0, and `pulumi package add` sets up package dependencies automatically where possible from 3.143.0.

*Attribution: cli-changelog-part-002.*

### CLI, package, and plugin installation

Run the CLI with `npx pulumi` from 3.242.0, or use `pulumi package add --language` from 3.238.0 to generate an SDK outside a project or plugin. Engine operations accept `--skip-plugin-pre-install` from 3.238.0, and conversion from third-party sources resolves provider plugins through the Registry from 3.246.0.

*Attribution: 3.229.0-3.248.0.*

### Extension-parameterized package installation and tokens

From 3.255.0, package commands accept `--extension`, and `pulumi install` reinstalls extension-parameterized packages declared in `Pulumi.yaml`. From 3.257.0, generated resource and function tokens use the extension package's own namespace.

*Attribution: 3.255.0-3.258.0.*

### Extension-parameterized packages

From 3.251.0, import supports extension-parameterized providers, and code generation supports both SDKs and programs for extension-parameterized packages. That release also lets state converters specify parameterized providers for the resources they import.

*Attribution: 3.249.0-3.254.0.*

### Package and template publication

The CLI adds the experimental `pulumi package publish` command in 3.158.0, and it becomes stable in 3.166.0. The package command's Registry source defaults to private from 3.165.0. The CLI adds experimental `pulumi template publish` for publishing project templates to the Registry by 3.181.0. From 3.274.1, `pulumi package publish` supports npm trusted publishing credentials.

*Attribution: 3.145.0-3.159.0; 3.160.0-3.181.0; 2026-11-pulumi-pulumi-release-notes.*

### Registry package deletion

From 3.210.0, use `pulumi package delete` to delete a package version from the Registry.

*Attribution: 3.199.0-3.214.0.*

### Package schema output

From 3.210.0, `pulumi package get-schema` emits the schema before reporting any binding errors.

*Attribution: 3.199.0-3.214.0.*

### Source-based schema checks

From 3.225.0, `pulumi schema check ./components/network` can validate the schema of a source-based package.

*Attribution: 3.214.1-3.228.0.*

### Packages whose schemas omit a version

From 3.273.0, `pulumi package add` can generate and pack an SDK when the provider schema omits its version.

*Attribution: 2026-10-pulumi-pulumi-release-notes.*

### Go import paths for generated SDKs

From 3.273.0, `pulumi package add` prints the generated Go SDK's import path when the schema sets a Go module path or import base path.

*Attribution: 2026-10-pulumi-pulumi-release-notes.*

### Plugin download URLs in regenerated SDKs

From 3.260.0, SDKs regenerated by `pulumi install` retain the package's `pluginDownloadURL`.

*Attribution: cli-changelog-part-001.*

### Git version tags without a prefix

From 3.268.0, the CLI can download plugins from Git repositories that use version tags such as `1.2.3` without a `v` prefix.

*Attribution: 2026-10-pulumi-pulumi-release-notes.*

## Plugin acquisition and local development

### Controlling plugin acquisition

Set `PULUMI_DISABLE_AUTOMATIC_PLUGIN_ACQUISITION=1` from 3.87.0 to stop the engine from installing missing plugins. From 3.113.0, `pulumi install --no-plugins` skips plugins and `pulumi install --no-dependencies` skips language dependencies.

*Attribution: cli-changelog-part-002.*

### Plugin download URL formats

Plugin download URLs support GitLab sources such as `gitlab://gitlab.com/43429536` from 3.56.0. From 3.92.0, HTTP plugin download URLs can use `{NAME}` for the plugin name.

*Attribution: cli-changelog-part-002.*

### GitHub release plugins

From 3.35.3, use a download URL such as `github://api.github.com/pulumiverse` for GitHub release assets. In 3.41.1 this URL scheme replaces the experimental private-release mechanism. GitHub release authentication switched to `GITHUB_TOKEN` in 3.27.0, accepting a personal access token there.

*Attribution: cli-changelog-part-003.*

### Plugin download sources

The CLI can resolve plugin download URLs through the Registry from 3.176.0, and `pulumi plugin install --file` skips Registry lookup from 3.178.0. Direct plugin installation from repositories also supports private GitHub and GitLab instances from 3.168.0.

*Attribution: 3.160.0-3.181.0.*

### Plugin download overrides during fallback

The CLI now honors plugin download URL overrides on the fallback download path.

*Attribution: 3.214.0.*

### Direct plugin download URLs

From 3.256.0, `--server` skips package resolution and supplies the plugin download URL for `pulumi package add`, `publish`, `get-schema`, `get-mapping`, `gen-sdk`, `info`, and `pulumi schema check`. From 3.257.0, `pulumi package add "$PACKAGE" --server "$PLUGIN_DOWNLOAD_URL"` preserves the URL in the `packages` entry in `Pulumi.yaml`.

*Attribution: 3.255.0-3.258.0.*

### Plugin checksums

From 3.39.0, pass `--checksum` to `pulumi plugin install` to verify the downloaded plugin.

*Attribution: cli-changelog-part-003.*

### Installing an unpacked plugin

From 3.37.0, the path passed to `pulumi plugin install -f` can point to an executable or a directory.

*Attribution: cli-changelog-part-003.*

### Local plugin development

From 3.171.0, run `pulumi install` in a plugin project to install its dependencies, and use `--attach-debugger plugin=<name>` on a deployment command to debug a source-based plugin. By 3.181.0, `pulumi plugin run` can also execute a local binary plugin.

*Attribution: 3.160.0-3.181.0.*

### Local plugin installation

From 3.262.0, installation treats providers attached through `PULUMI_DEBUG_PROVIDERS` as already installed and installs the packages required by local plugin directories before running those plugins. Relative project plugin and package paths resolve from the project directory even when a plugin starts in a subdirectory.

*Attribution: 2026-09-pulumi-pulumi-release-notes.*

### Parallel plugin installation

From 3.259.0, run `pulumi plugin install --parallel` to install plugins concurrently.

*Attribution: cli-changelog-part-001.*

### Provider package discovery metadata

From 3.20.0, Python, Go, and .NET use generated `pulumi-plugin.json` metadata to discover provider packages, allowing packages to use names outside the conventional Pulumi prefixes. The metadata filename replaces `pulumiplugin.json`.

*Attribution: cli-changelog-part-003.*

## Node.js, TypeScript, and Bun

### Node.js and Go compatibility

The Node.js SDK targets ES2020 from 3.163.0, supports Node.js 24 from 3.168.0, and requires at least Node.js 20 from 3.174.0. Generated Go programs target Go 1.23 from 3.160.0, and the Go SDK moves to Go 1.23 in 3.168.0.

*Attribution: 3.160.0-3.181.0.*

### Node.js runtime compatibility

The Node.js SDK requires Node.js 22 or later from 3.249.0 and supports pnpm 11 from 3.251.0. In 3.252.0, serialized function archives include dependency contents when using pnpm or symlinked workspace packages.

*Attribution: 3.249.0-3.254.0.*

### Closure serialization on Node.js 25.2.0

The Node.js SDK supports closure serialization on Node.js 25.2.0.

*Attribution: 3.207.0.*

### Node.js module loading

From 3.183.0, the Node.js runtime configures ESM automatically. Entrypoint resolution honors `package.json`’s `exports` from 3.184.0, and explicit Node.js `--import` or `--require` flags disable automatic ESM configuration from 3.186.0.

*Attribution: 3.182.0-3.198.0.*

### Bun for Node.js dependencies

From 3.187.0, Node.js projects can use Bun as their package manager.

*Attribution: 3.182.0-3.198.0.*

### Native Bun runtime

Set `runtime: bun` to run a project or plugin under Bun from 3.226.0, which also adds debugger support. Version 3.227.0 bundles `pulumi-language-bun` and can run policy packs under Bun.

*Attribution: 3.214.1-3.228.0.*

### Node.js toolchain selection during installation

Version 3.107.0 detects npm and Yarn workspaces and selects pnpm when it finds `pnpm-lock.yaml`. `pulumi install` detects pnpm workspaces from 3.121.0 and honors `.node-version` and `.nvmrc` from 3.131.0.

*Attribution: cli-changelog-part-002.*

### Package manifests and local installs in Node.js projects

From 3.231.0, the Node.js runtime supports `package.yaml` when using pnpm. From 3.247.0, local SDKs can run their `postinstall` scripts under npm 12.

*Attribution: cli-changelog-part-001.*

### Production-only Node.js dependency installation

From 3.252.0, set the Node.js runtime option `production` to have `pulumi install` omit `devDependencies` with npm, pnpm, or Yarn.

```yaml
name: example
runtime:
  name: nodejs
  options:
    production: true
```

*Attribution: 3.249.0-3.254.0.*

### TypeScript and ts-node dependencies

From 3.113.0, the Node.js SDK treats TypeScript and ts-node as optional peers and falls back to bundled versions. Declare TypeScript in the project’s dependencies or devDependencies if scripts need the `tsc` binary in `node_modules/.bin`.

*Attribution: cli-changelog-part-002.*

### Generated Node.js SDKs

From 3.190.0, generated Node.js SDKs target ES2020, and generated local SDKs include TypeScript as a regular dependency.

*Attribution: 3.182.0-3.198.0.*

### Node.js toolchain and mocks

From 3.229.0, generated TypeScript config uses `nodenext` for `module` and `moduleResolution`, and the SDK accepts TypeScript 6 as a peer dependency. From 3.247.0, tests can retrieve registered resources from the Node.js mock monitor.

*Attribution: 3.229.0-3.248.0.*

### Switching to built-in TypeScript compilation

Upgrade both the CLI and `@pulumi/pulumi` to 0.15.0 to have `pulumi up` compile TypeScript on demand with or without a `tsconfig.json`. JavaScript takes precedence when both sources are present, so remove stale compiled output and obsolete `main`, `typings`, and build-script entries when migrating to direct TypeScript execution.

*Attribution: cli-changelog-part-004.*

### Referencing imports from serialized functions

With 0.11.0, a deployed closure that needs a module at runtime should load it inside the function with `require()` or `await import()`, or capture a precomputed value. Version 0.15.0 supports capturing top-level imports and helpers defined in other files.

*Attribution: cli-changelog-part-004.*

### Multiple Node.js SDK versions in one program

From 0.12.0, a Node.js program can load multiple versions of `@pulumi/pulumi`, so its packages and their dependencies can declare SDK versions independently.

*Attribution: cli-changelog-part-004.*

### Node.js version pin in the early SDK

The 0.10.0 SDK requires Node.js 6.10.2 exactly. Version 0.11.3 lifts the pin and supports Node.js releases after 6.10.x that are Active LTS or Current.

*Attribution: cli-changelog-part-004.*

## Python runtimes and toolchains

### Python interpreter compatibility

Python 3.12 support starts in 3.103.0, and 3.105.0 raises the minimum for the SDK and newly generated provider SDKs to Python 3.8. The SDK supports Python 3.13 from 3.137.0 and drops Python 3.8 support in 3.143.0.

*Attribution: cli-changelog-part-002.*

### Python 3.14 support

Python 3.14 support starts in 3.202.0. From 3.210.0, the SDK requires `grpcio>=1.75.1` on Python 3.14.

*Attribution: 3.199.0-3.214.0.*

### Protobuf compatibility in Python

The Python SDK supports protobuf 6 from 3.219.0.

*Attribution: cli-changelog-part-001.*

### Python 3 migration and interpreter selection

Version 0.16.4 drops Python 2.7, requires Python 3.6 or later, and renames `pulumi.stack_output` to `pulumi.export`. Version 0.16.6 switches the launcher from `python` to `python3`, accepts `PULUMI_PYTHON_CMD` to select another executable, and stops installing dependencies by default when `pulumi new` creates a Python project.

*Attribution: cli-changelog-part-004.*

### Poetry and uv as Python toolchains

Poetry becomes a Python toolchain in 3.120.0. From 3.121.0, selecting Poetry can convert `requirements.txt` to `pyproject.toml`, and from 3.135.0 the runtime searches parent directories for `pyproject.toml` when using Poetry. The Python runtime adds uv in 3.139.0.

*Attribution: cli-changelog-part-002.*

### Python tooling support with uv and Poetry

With uv, the Python runtime can read `pulumi-plugin.json` and enumerate packages. Python dynamic providers work with both Poetry and uv.

*Attribution: 3.145.0.*

### Python plugin virtual environments

From 3.148.0, Python `RunPlugin` uses a virtual environment by default, and `pulumi package add` and `pulumi package link` honor the `virtualenv` runtime option. This release also supports pip 25.

*Attribution: 3.145.0-3.159.0.*

### Python lockfile-aware toolchains

From 3.226.0, the Python runtime reads Poetry and uv lockfiles to determine program dependencies. From 3.227.0, lockfile detection also informs which Python toolchain to use.

*Attribution: 3.214.1-3.228.0.*

### Virtual environment paths with uv

From 3.255.0, `UV_PROJECT_ENVIRONMENT` overrides the virtual environment path when Pulumi uses uv. For example, run `UV_PROJECT_ENVIRONMENT=.venv-infra pulumi install` in a project configured to use uv.

*Attribution: 3.255.0-3.258.0.*

### Plugin discovery in uv workspaces

From 3.264.0, Python plugin discovery uses the dependencies of the current uv workspace member.

*Attribution: 2026-09-pulumi-pulumi-release-notes.*

### Installing Python plugins and policy packs with uv

From 3.267.0, `pulumi install` supports uv-based Python plugins and policy packs whose `pyproject.toml` contains a `[build-system]` table.

*Attribution: 2026-10-pulumi-pulumi-release-notes.*

### Native async Python entry points

Use `pulumi.run` from 3.254.0 for a Python program with a natively awaited entry point that can return stack outputs.

*Attribution: 3.249.0-3.254.0.*

## Go execution and compatibility

### Go compatibility

The Go Automation API supports Go 1.26 from 3.221.0. From 3.226.0, generated `go.mod` files target Go 1.25 for both programs and SDKs.

*Attribution: 3.214.1-3.228.0.*

### Go compiler support

The Go SDK supports Go 1.27 from 3.260.0.

*Attribution: cli-changelog-part-001.*

### Go build output path

From 3.39.0, the Go runtime compiles with `go build` by default. Set `PULUMI_GO_USE_RUN=true` to select `go run`. From 3.40.2, set `buildTarget` under the Go runtime options in `Pulumi.yaml` to write the compiled binary to a fixed location.

```yaml
name: example
runtime:
  name: go
  options:
    buildTarget: ./example-bin
```

*Attribution: cli-changelog-part-003.*

### Prebuilt Go programs

From 3.275.0, a prebuilt Go program can run on a host without the Go toolchain.

*Attribution: 2026-11-pulumi-pulumi-release-notes.*

## Outputs, resource metadata, and SDK testing

### Deferred outputs in Go

Go programs can create a deferred output before its backing output is available and resolve it later with that output. Go program generation also supports deferred outputs.

*Attribution: 3.145.0.*

### SDK project and resource introspection

From 3.153.0, .NET, Go, Java, Node.js, Python, and YAML programs can look up the project root. Starting in 3.158.0, Go and Python can also retrieve a resource's runtime name and type token.

*Attribution: 3.145.0-3.159.0.*

### SDK resource and enum type metadata

Python resource classes expose the static `pulumi_type` property from 3.163.0, and `pulumi.type_token` is available as a decorator from 3.165.0, with type-token decoration on resources and enums from 3.166.0. In Node.js, `pulumi.resourceName(resource)` and `pulumi.resourceType(resource)` retrieve the runtime name and type token from 3.165.0.

*Attribution: 3.160.0-3.181.0.*

### Missing Python stack outputs

From 3.208.0, an optional Python `StackReference` lookup treats a nonexistent output as missing instead of raising.

*Attribution: 3.199.0-3.214.0.*

### Typed object keys in Python stack outputs

From 3.260.0, Python serializes typed object stack outputs using their wire-format property names, such as camelCase. Consumers of the exported object should read those keys.

*Attribution: cli-changelog-part-001.*

### Failing on Output-to-string coercion

From 3.99.0, set `PULUMI_ERROR_OUTPUT_STRING=1` to make the Node.js SDK throw when code tries to convert an `Output` to a string.

*Attribution: cli-changelog-part-002.*

### Dependency cycles in Python

From 3.95.0, the Python runtime raises `RuntimeError` when it detects a dependency cycle. Setting `PULUMI_ERROR_ON_DEPENDENCY_CYCLES=False` restores the previous behavior, which can hang on a cycle.

*Attribution: cli-changelog-part-002.*

### Awaiting Go outputs in component providers

From 3.41.1, the Go SDK exposes `UnsafeAwaitOutput` for advanced cases such as a component provider that decides whether to create a child resource based on an output.

*Attribution: cli-changelog-part-003.*

### Organization lookups in programs

Version 3.39.0 adds organization lookup to Node.js and Python, with the fallback string `"organization"` from 3.40.2. The same release adds `Deployment.OrganizationName` in .NET and `Context.Organization` in Go.

*Attribution: cli-changelog-part-003.*

### .NET input collection initializers

From 3.21.0, `InputList<T>` and `InputMap<T>` initializers append values that implicitly convert to the collection type. For example, `new InputList<string> { "a", Output.Create("b"), new[] { "c", "d" } }` combines a literal, an output, and an array.

*Attribution: cli-changelog-part-003.*

### Combining outputs with the Node.js iterable module

Version 0.16.4 adds an `iterable` module to `@pulumi/pulumi`. Its `toObject` and `groupBy` combinators assemble multiple `Output<T>` values into an object.

*Attribution: cli-changelog-part-004.*

### Go input interface fields

From 3.262.0, the Go SDK can marshal outputs and immediately available values into fields typed as input interfaces such as `pulumi.StringInput`.

*Attribution: 2026-09-pulumi-pulumi-release-notes.*

### Python SDK type checking

From 3.274.1, `pulumi.runtime.test` preserves decorated function argument types. Indexing a Python `Output` preserves its element type and checks the key type.

*Attribution: 2026-11-pulumi-pulumi-release-notes.*

### Go output JSON marshaling

From 3.278.0, output resolution preserves unexported struct fields, so `JSONMarshal` supports custom marshalers that read them.

*Attribution: 2026-11-pulumi-pulumi-release-notes.*

### Parameterized packages in Node.js tests

Node.js programs can use parameterized packages when running under SDK mocks.

*Attribution: 3.181.0.*

### Resources and exports in tests

Go tests can retrieve registered resources from the mock monitor and inspect stack exports through `GetCurrentExportMap` from 3.195.0. Python tests can retrieve registered resources from the mock monitor from 3.198.0.

*Attribution: 3.182.0-3.198.0.*

### Mocking resource transforms

From 3.260.0, SDK tests can mock transforms in Go, Node.js, and Python.

*Attribution: cli-changelog-part-001.*

### Integration test runtimes and npm

`integration.ProgramTest` recognizes the `hcl` and `pcl` runtimes from 3.238.0 and can run Node.js tests with npm from 3.249.0.

*Attribution: cli-changelog-part-001.*
