# Components and Packages

## Component manifests and local SDKs

### Cross-language component package manifest (components-2025)

Put `PulumiPlugin.yaml` in the component package directory and set `runtime` to the authoring language. The plugin runs in that runtime even when the consumer uses a different language.

```yaml
runtime: nodejs
```

The other runtime values are `python`, `dotnet`, `go`, `java`, and `yaml`. TypeScript and YAML packages need no separate provider entry point.

### Local component packages (components-2025)

Run `pulumi package add` from the consuming project with a relative or absolute path to the component source directory. The CLI generates a local SDK from the component schema in the consumer’s language. Regenerate the SDK when the component’s interface changes.

```sh
pulumi package add ./components/buckets
```

### Project package declarations and installation (3.145.0-3.159.0)

`Pulumi.yaml` gains a `packages` section in 3.157.0. `pulumi install` supports Git plugins from 3.154.0 and installs the project's package SDKs from 3.158.0.

### Saved package sources and explicit local paths (3.160.0-3.181.0)

From 3.163.0, `pulumi package add` saves the source under `packages` in `Pulumi.yaml`. From 3.181.0, use `./` or `../` to identify a relative package source as a filesystem path.

### Package references and recursive install (3.199.0-3.214.0)

From 3.199.0, `pulumi package add` and `pulumi install` support package references in plugin projects. From 3.208.0, `pulumi install` also recurses into local packages.

### Multiple components from one Git repository (3.199.0-3.214.0)

From 3.211.0, a project can reference multiple Git-sourced components in the same repository. In a nested project or plugin, `pulumi package add` uses the innermost project or plugin.

### Package installation from schemas (cli-changelog-part-002)

From 3.130.0, `pulumi package add` can generate SDKs from arbitrary schema sources. Package references and parameterized providers become stable in 3.133.0, and `pulumi package add` sets up package dependencies automatically where possible from 3.143.0.

## Component hosts and provider entry points

### Experimental component hosts and explicit Node.js classes (3.145.0-3.159.0; 3.159.0)

The Node.js and Python hosts infer component schemas, with support for optional and complex inputs in Node.js and assets and archives in Python. From 3.159.0, Node.js `RunPlugin` starts `componentProviderHost` when component classes are exported, and Python's `component_provider_host` accepts an explicit component list and sets the provider name and namespace.

The Node.js component provider instantiates components from explicitly supplied classes.

### Node.js component namespaces (3.159.0)

Set the namespace for Node.js components in `PulumiPlugin.yaml`.

### Python provider entry point (components-2025)

Import the component host from `pulumi.provider.experimental` and start it in the package’s Python entry point.

```python
from pulumi.provider.experimental import component_provider_host
from staticpage import MyComponent

if __name__ == "__main__":
    component_provider_host(name="python-components", components=[MyComponent])
```

### Go provider entry point (components-2025)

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

### .NET provider entry point (components-2025)

Start the experimental component host from `Program.cs`.

```csharp
await Pulumi.Experimental.Provider.ComponentProviderHost.Serve(args);
```

### Java provider entry point (components-2025)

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

### Python component startup and provider modules (3.160.0-3.181.0)

From 3.165.0, Python component providers can run without a bootstrap entry point. The experimental component provider implementation moved from `pulumi.provider.experimental.provider` to `pulumi.provider.experimental.component` in 3.166.0, and a new experimental provider interface was added at `pulumi.provider.experimental.provider` in 3.171.0.

## Component inputs, outputs, and schema inference

### Resource references in packaged components (3.145.0-3.159.0)

From 3.153.0, the Go, Node.js, and Python SDKs exclude resource references from property dependency lists for packaged components. The experimental Python component host rejects resource references as of 3.150.0, and the Node.js component provider adds support for them in 3.157.0.

### Python component input types (3.160.0-3.181.0)

Python component schema inference supports enums from 3.161.0 and optional annotations such as `str | None` from 3.163.0. Python component providers gain resource references in 3.168.0 and enum references in 3.171.0.

### Component input types (3.214.1-3.228.0)

From 3.221.0, Node.js component schema inference supports TypeScript enums, `Partial<T>`, and `Required<T>`. Python component providers receive integer inputs as `int` from 3.224.0.

### Python component argument types (3.229.0-3.248.0)

From 3.237.0, Python component resource arguments declared with `TypedDict` support `NotRequired`, `Required`, and `total=False` for per-key requiredness.

### Inherited component inputs in generated schemas (cli-changelog-part-001)

From 3.230.0, component schema inference includes inherited input properties from extended TypeScript interfaces and Python argument base classes.

### Node.js component enum and constant types (2026-10-pulumi-pulumi-release-notes)

From 3.271.0, Node.js component inputs and outputs support single-member enums and objects declared with `as const`.

### .NET component schema properties (components)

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

### Java component schema properties (components)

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

### Optional Go component inputs (components)

For a component registered with `infer.ComponentF`, add `,optional` to an argument field's `pulumi` struct tag to make the input optional in generated SDKs. A pointer field lets the constructor distinguish an omitted boolean from `false`.

```go
type BucketSettingsArgs struct {
    Versioning *bool `pulumi:"versioning,optional"`
}
```

## Component initialization, providers, and state

### Component inputs in state (3.199.0-3.214.0)

From 3.202.0, Go and Node.js components send their inputs to the engine for state storage, matching Python. In Node.js, set `PULUMI_NODEJS_SKIP_COMPONENT_INPUTS=true` from 3.206.0 to skip sending component inputs for diffing and state storage.

### Component version metadata (3.199.0-3.214.0)

From 3.210.0, local Node.js components use the version in `package.json`. Python component providers can set an explicit version from 3.211.0.

### Node.js component initialization (3.199.0-3.214.0)

From 3.199.0, Node.js passes the resource options, name, and type to `ComponentResource.initialize` as additional arguments. The new parameters are optional from 3.200.0.

### Providers on remote Python components (cli-changelog-part-001)

From 3.260.0, Python programs preserve every provider passed to a remote component.

## Authoring and consuming YAML components

### Authoring components in YAML (components-2025)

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

### Consuming cross-language components in YAML (components-2025)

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

## Package resolution, Git sources, and installation

### Git source paths, commits, and version tags (3.145.0-3.159.0; 3.159.0; 2026-10-pulumi-pulumi-release-notes)

Starting in 3.147.0, package and plugin commands can resolve plugins from remote Git repositories, and `pulumi package add` accepts short commit hashes as versions. Version 3.148.0 adds repository subdirectories and defaults to the latest version when no version is specified, and 3.149.0 adds support for `https://` repository URLs in `pulumi package add`.

When you pin a Git-based component to a version tag with `pulumi package add`, the CLI now resolves the correct local component path.

From 3.268.0, the CLI can download plugins from Git repositories that use version tags such as `1.2.3` without a `v` prefix.

### Git package authentication and namespaces (3.145.0-3.159.0)

In 3.159.0, `pulumi package add` accepts `GITHUB_TOKEN` and `GITLAB_TOKEN` for Git package authentication. The same release infers Git plugin namespaces, replacing the namespace override in `PulumiPlugin.yaml` introduced in 3.158.0.

### Registry package identifiers (3.182.0-3.198.0)

From 3.185.0, `pulumi package add` accepts Registry package identifiers. From 3.193.0, resolution with `PULUMI_EXPERIMENTAL=true` also considers local packages in the Registry fallback.

### Registry package resolution (3.214.1-3.228.0)

From 3.219.0, components can use private packages as local dependencies, and `pulumi package add` and `pulumi package get-schema` install transitive package dependencies. From 3.220.0, `pulumi install` and package commands resolve package names through the Cloud Registry by default.

### CLI, package, and plugin installation (3.229.0-3.248.0)

Run the CLI with `npx pulumi` from 3.242.0, or use `pulumi package add --language` from 3.238.0 to generate an SDK outside a project or plugin. Engine operations accept `--skip-plugin-pre-install` from 3.238.0, and conversion from third-party sources resolves provider plugins through the Registry from 3.246.0.

### Plugin download URLs in regenerated SDKs (cli-changelog-part-001)

From 3.260.0, SDKs regenerated by `pulumi install` retain the package's `pluginDownloadURL`.

### Local plugin installation (2026-09-pulumi-pulumi-release-notes)

From 3.262.0, installation treats providers attached through `PULUMI_DEBUG_PROVIDERS` as already installed and installs the packages required by local plugin directories before running those plugins. Relative project plugin and package paths resolve from the project directory even when a plugin starts in a subdirectory.

### Parallel plugin installation (cli-changelog-part-001)

From 3.259.0, run `pulumi plugin install --parallel` to install plugins concurrently.

### Controlling plugin acquisition (cli-changelog-part-002)

Set `PULUMI_DISABLE_AUTOMATIC_PLUGIN_ACQUISITION=1` from 3.87.0 to stop the engine from installing missing plugins. From 3.113.0, `pulumi install --no-plugins` skips plugins and `pulumi install --no-dependencies` skips language dependencies.

### Plugin download URL formats (cli-changelog-part-002)

Plugin download URLs support GitLab sources such as `gitlab://gitlab.com/43429536` from 3.56.0. From 3.92.0, HTTP plugin download URLs can use `{NAME}` for the plugin name.

### GitHub release plugins (cli-changelog-part-003)

From 3.35.3, use a download URL such as `github://api.github.com/pulumiverse` for GitHub release assets. In 3.41.1 this URL scheme replaces the experimental private-release mechanism. GitHub release authentication switched to `GITHUB_TOKEN` in 3.27.0, accepting a personal access token there.

### Plugin checksums (cli-changelog-part-003)

From 3.39.0, pass `--checksum` to `pulumi plugin install` to verify the downloaded plugin.

### Installing an unpacked plugin (cli-changelog-part-003)

From 3.37.0, the path passed to `pulumi plugin install -f` can point to an executable or a directory.

### Plugin download sources (3.160.0-3.181.0)

The CLI can resolve plugin download URLs through the Registry from 3.176.0, and `pulumi plugin install --file` skips Registry lookup from 3.178.0. Direct plugin installation from repositories also supports private GitHub and GitLab instances from 3.168.0.

### Plugin download overrides during fallback (3.214.0)

The CLI now honors plugin download URL overrides on the fallback download path.

### Direct plugin download URLs (3.255.0-3.258.0)

From 3.256.0, `--server` skips package resolution and supplies the plugin download URL for `pulumi package add`, `publish`, `get-schema`, `get-mapping`, `gen-sdk`, `info`, and `pulumi schema check`. From 3.257.0, `pulumi package add "$PACKAGE" --server "$PLUGIN_DOWNLOAD_URL"` preserves the URL in the `packages` entry in `Pulumi.yaml`.

### Packages whose schemas omit a version (2026-10-pulumi-pulumi-release-notes)

From 3.273.0, `pulumi package add` can generate and pack an SDK when the provider schema omits its version.

### Go import paths for generated SDKs (2026-10-pulumi-pulumi-release-notes)

From 3.273.0, `pulumi package add` prints the generated Go SDK's import path when the schema sets a Go module path or import base path.

## Package publishing, schemas, and extension packages

### Package and template publication (3.145.0-3.159.0; 3.160.0-3.181.0)

The CLI introduces experimental `pulumi package publish` in 3.158.0; it becomes stable in 3.166.0. The package command's Registry source defaults to private from 3.165.0. The CLI adds experimental `pulumi template publish` for publishing project templates to the Registry by 3.181.0.

### Trusted publishing for npm (2026-11-pulumi-pulumi-release-notes)

From 3.274.1, `pulumi package publish` supports npm trusted publishing credentials.

### Registry package deletion (3.199.0-3.214.0)

From 3.210.0, use `pulumi package delete` to delete a package version from the Registry.

### Package schema output (3.199.0-3.214.0)

From 3.210.0, `pulumi package get-schema` emits the schema before reporting any binding errors.

### Source-based schema checks (3.214.1-3.228.0)

From 3.225.0, `pulumi schema check ./components/network` can validate the schema of a source-based package.

### Extension-parameterized package installation and tokens (3.255.0-3.258.0)

From 3.255.0, package commands accept `--extension`, and `pulumi install` reinstalls extension-parameterized packages declared in `Pulumi.yaml`. From 3.257.0, generated resource and function tokens use the extension package's own namespace.

### Providers for extension packages (2026-09-pulumi-pulumi-release-notes)

From 3.266.0, Go and Python resources from extension packages use an explicit provider instance.

### Local plugin development (3.160.0-3.181.0)

From 3.171.0, run `pulumi install` in a plugin project to install its dependencies, and use `--attach-debugger plugin=<name>` on a deployment command to debug a source-based plugin. By 3.181.0, `pulumi plugin run` can also execute a local binary plugin.

## Azure Native SDK and API version migration

### Default ARM API versions (azure-native-3)

Azure Native v3 ships only the default ARM API versions in its main SDK and refreshes the defaults across nearly all resources. The v3 release sets EventGrid to `2025-02-15`, MachineLearningServices to `2024-10-01`, Storage to `2024-01-01`, and KeyVault to `2024-03-01`.

### Version-specific local packages (azure-native-3)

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

### Generic ARM resource (azure-native-3)

Use `azure-native.resources.Resource` to address an ARM resource at an explicit API version when the resource or version is unavailable in a typed SDK, including older versions unavailable through local packages. See the [generic resource guide](https://www.pulumi.com/registry/packages/azure-native/version-guide/#using-the-generic-resource).

### Upgrade path from v1 and v2 (azure-native-3)

Resolve v1 deprecation warnings on v2 before moving to v3. Stacks already on v2 can start with the second migration. [v1 to v2 guide](https://www.pulumi.com/registry/packages/azure-native/from-v1-to-v2/) · [v2 to v3 guide](https://www.pulumi.com/registry/packages/azure-native/from-v2-to-v3/)
