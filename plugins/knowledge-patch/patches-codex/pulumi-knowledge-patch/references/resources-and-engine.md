# Resources and Engine Behavior

## Replacement, deletion coupling, and protection

### Replacement dependencies, chains, and groups (3.207.0; replace-with)

Set `ReplaceWith` on the resource that should be replaced and reference the resource that triggers it. If resource B references resource A through `ReplaceWith`, replacing A also replaces B.

A `replaceWith` list triggers on replacement of any listed resource. Replacements propagate through chains, and mutually linked resources replace as a group when any member is replaced.

In 3.207.0, the option is available in Node.js, Python, Go, and Java, with C# and YAML support planned for later releases.

- Node.js uses `{ replaceWith: [database, network] }`.
- Python uses `pulumi.ResourceOptions(replace_with=[database, network])`.
- Go uses `pulumi.ReplaceWith([]pulumi.Resource{database, network})`.
- Java uses `CustomResourceOptions.builder().replaceWith(database).build()`.

### Replacement triggers based on values (3.199.0-3.214.0)

A resource's replacement trigger can hold an arbitrary value. Changing that value between runs replaces the resource. Use `pulumi.ReplacementTrigger` in Go from 3.208.0, `replacementTrigger` in Node.js from 3.211.0, and `pulumi.ResourceOptions(replacement_trigger="v2")` in Python from 3.214.0.

### Replacement triggers on remote components (3.214.1-3.228.0)

From 3.220.0, the engine forwards a remote component's replacement trigger in `Construct`.

### Replacement of resources linked by `deletedWith` (cli-changelog-part-001)

From 3.260.0, replacing the resource named in `deletedWith` also replaces the resource that refers to it.

### Inherited deletion coupling (cli-changelog-part-002)

From 3.70.0, a child inherits its parent’s `deletedWith` option across SDKs. The deletion link therefore also applies to descendants that inherit it.

### Protected-resource deletion failures (3.145.0-3.159.0)

From 3.149.0, deployments continue past deletion failures caused by `protect`, so other changes can still be applied.

### Overriding inherited protection and retention (3.145.0-3.159.0)

From 3.157.0, a child can set `protect` to `false` when it inherits `true` from its parent. From 3.158.0, a child can also override inherited `retainOnDelete` with `false`, including in Go.

### Destroy exclusions (3.182.0-3.198.0)

From 3.186.0, `pulumi destroy` can combine `--exclude` and `--exclude-protected`. From 3.190.0, `pulumi destroy --exclude-protected --remove` can remove the stack if the operation leaves it empty.

### Override deletion protection for one operation (3.255.0-3.258.0)

From 3.256.0, `up`, `preview`, and `destroy` accept `--ignore-protect` to allow deletion of protected resources without first changing their protection in state. Use `pulumi preview --ignore-protect` to preview with that override.

## Resource names, diffs, and provider options

### Stable autonaming configuration (3.145.0-3.159.0)

Autonaming configuration becomes available without experimental mode in 3.146.0. From 3.150.0, the engine applies configured autonaming strategies only to custom resources.

### Views enabled by default (3.160.0-3.181.0)

Views are enabled by default in the engine from 3.176.0 and in YAML from 3.177.0. From 3.181.0, previews include planned deletions of views.

### Missing old values in ignoreChanges (3.182.0-3.198.0)

From 3.190.0, an `ignoreChanges` path with no prior value in state uses the new input value.

### Ignored changes during initialization recovery (3.214.0)

The engine passes `ignoreChanges` to the provider when it issues an update to recover from resource initialization errors even though the resource has no diff.

### Hidden property diffs (3.199.0-3.214.0)

Use `HideDiffs` in Go and `hideDiffs` in Node.js from 3.200.0, or `pulumi.ResourceOptions(hide_diffs=["data"])` in Python from 3.202.0. The option hides diffs for selected properties in the display while the engine still applies their changes.

### Node.js provider constructor options (3.160.0-3.181.0)

From 3.170.0, Node.js passes `ignoreChanges`, `replaceOnChanges`, `customTimeouts`, `retainOnDelete`, and `deletedWith` to the provider constructor.

### Read timeouts (3.229.0-3.248.0)

Set the `read` field in a resource's custom timeouts from 3.246.0 to bound provider reads, for example `customTimeouts: { read: "30s" }` in Node.js.

## Lifecycle hooks, error hooks, and transforms

### Resource lifecycle hooks (3.182.0-3.198.0)

The engine and the Go, Node.js, and Python SDKs support resource hooks from 3.182.0, with the resource name and type available in `ResourceHookArgs`. For a stack with delete hooks, run `pulumi destroy --run-program` so the program registers the hooks before deletion.

### Hooks in transforms and components (3.182.0-3.198.0)

Transforms can set hooks in Python from 3.183.0 and in Go and Node.js from 3.184.0. Component after-delete hooks run from 3.182.0, and hook forwarding to remote Go components works from 3.192.0.

### Secret inputs and outputs in resource hooks (3.199.0-3.214.0)

From 3.204.0, Node.js and Python resource hooks receive secret property values as secret `Output` objects, preserving their secret marking.

### Custom retry hooks (3.214.1-3.228.0)

The engine adds the `OnError` resource hook for custom retry policies in 3.217.0. SDK support starts in Go at 3.217.1, Node.js at 3.218.0, and Python at 3.219.0.

### Resource hook behavior (3.229.0-3.248.0)

From 3.231.0, PCL supports resource hooks, the engine passes resource options to hooks, and Python has decorator variants for resource and error hooks. An after-hook failure fails the deployment from 3.238.0, and all provider errors reach error hooks for retry handling from 3.244.0.

### Error hooks in PCL and generated programs (3.249.0-3.254.0)

In 3.254.0, the PCL runtime and Go, Node.js, and Python program generators support binding a command to a resource's `onError` hook. A successful command exit retries the failed resource operation.

### Error hooks on remote components and partial creates (2026-09-pulumi-pulumi-release-notes)

From 3.263.0, caller-provided error hooks are forwarded to remote component providers. From 3.264.0, when `OnError` retries a partially successful create, it updates the partially created resource.

### Parent information in transforms and analysis (3.145.0-3.159.0)

From 3.151.0, resource transforms receive the parent URN. Go's `AnalyzerResourceOptions` adds `Parent` in 3.157.0.

### Imports from resource transforms (3.199.0-3.214.0)

From 3.199.0, a resource transform can attach an import ID through the resource's import option. The engine can then adopt the existing resource during the deployment.

### Resource and invoke transforms (cli-changelog-part-002)

Resource transforms become stable in Go, Node.js, and Python in 3.115.0, followed by stack transforms in 3.118.0. Stack-wide invoke transforms arrive in Go and Node.js in 3.125.0 and Python in 3.126.0.

### Ancestor transforms through resource reads (2026-10-pulumi-pulumi-release-notes)

From 3.268.0, a transform registered on a component also applies to descendants parented under a resource read within that component's subtree.

## Targeting and dependency traversal

### Excluding targets (3.145.0-3.159.0)

From 3.158.0, `--exclude` omits a resource from an engine operation and `--exclude-dependents` also omits its children. For example, `pulumi preview --exclude "$RESOURCE_URN" --exclude-dependents` previews the remaining changes.

### Including dependents in targeted refreshes (3.145.0-3.159.0)

From 3.158.0, `pulumi refresh` honors `--target-dependents`.

### Targeting resources pending deletion (3.199.0-3.214.0)

From 3.208.0, resources marked `Delete` in state can be selected with `--target` and are included in dependency calculations.

### Validation of untargeted resources (cli-changelog-part-003)

From 3.35.3, resources outside the `--target` selection still need enough valid inputs to pass the provider's `Check` call.

### Dependencies on existing resource reads (2026-09-pulumi-pulumi-release-notes)

From 3.262.0, `--target-dependents` and `--exclude-dependents` follow dependency paths through resources read with `.get()`. From 3.264.0, Go `ReadResource` calls and PCL `read` blocks honor the `dependsOn` resource option.

## Invokes, provider inheritance, and output dependencies

### Secrecy and dependencies in generated invokes (cli-changelog-part-002)

Generated Go invokes can resolve outputs while preserving secrecy from 3.132.0. First-class output-form invokes arrive in Node.js in 3.133.0 and Python in 3.134.0. From 3.136.0, both SDKs preserve input secrecy and dependencies through these calls, including secrets nested in Python inputs.

### Dependencies for output-form invokes (cli-changelog-part-002)

Node.js and Python output-form invokes accept explicit resource dependencies from 3.141.0. In 3.143.0, Go adds `Context.InvokeOutput` for dependency-aware invokes and .NET code generation gains `InvokeOutputOptions`. Go direct-form invokes ignore `DependsOn` from 3.144.0.

### Unknown dependencies in preview invokes (3.145.0; 3.255.0-3.258.0)

The Go, Node.js, and Python SDKs skip the provider call when an invoke depends on a resource that is still unknown. During preview, the invoke can therefore remain unevaluated.

From 3.256.0, PCL invokes and Go, Node.js, and Python output-form invokes resolve to unknown during preview while a declared dependency, including a child of a remote component, is pending creation. Go infers these dependencies from the arguments and carries them in the results, and Go SDKs generated from 3.257.0 require the Pulumi Go SDK v3.255.0 or later.

### Output arguments in plain invokes (3.145.0-3.159.0)

From 3.147.0, Node.js and Python plain invokes accept output arguments for backward compatibility.

### Invoke secrecy (3.214.1-3.228.0)

From 3.225.0, an invoke with a secret input produces secret outputs even when its provider lacks secret support.

### Encrypted invoke results (cli-changelog-part-003)

From 3.37.0, the engine always encrypts secret values returned by `Invoke`. Language SDKs older than 3.0 can be incompatible with these results.

### Provider inheritance and method calls (3.214.1-3.228.0)

The engine handles inheritance of `provider` during resource registration from 3.225.0, and 3.225.1 corrects default-provider inheritance across resources from different packages. From 3.226.0, the engine uses provider references from `__self__` arguments to method calls.

### Merging provider resource options (cli-changelog-part-003)

From 3.23.0, Python and Node.js merge `provider` as a single value. To retain providers for multiple packages when merging options, put the providers in the `providers` lists on both sides. A custom resource rejects an explicit provider from the wrong package.

### Provider inheritance for invokes (3.255.0-3.258.0)

From 3.255.0, an invoke with a parent resolves its provider from the parent's `providers` option, and a PCL `component` block applies `providers` to its resources and invokes. Generated component code sets the component as the invoke's parent in Node.js from 3.255.0 and in Go and Python from 3.256.0.

### PCL invoke options (2026-11-pulumi-pulumi-release-notes)

From 3.274.0, PCL invokes honor `parent`, `version`, and `pluginDownloadUrl`. An invoke with a custom resource as its parent uses that parent's explicit provider when the invoke omits `provider`.

### Preview-aware invokes (3.199.0-3.214.0)

From 3.206.0, invoke requests carry a `preview` flag so invoke implementations can detect a preview.

### Unknown values during updates (cli-changelog-part-002)

From 3.113.0, unknown values are possible during `pulumi up` in Go and during apply processing in Node.js and Python. Code using outputs should account for unknowns during updates as well as previews.

### Unknown outputs from unconfigured providers (cli-changelog-part-003)

From 3.10.0, preview reports outputs as unknown when a resource's provider instance is still unconfigured. For code relying on the previous behavior of returning resource inputs as outputs, that release provides `PULUMI_LEGACY_PROVIDER_PREVIEW=1`.

### Dependencies in resource registration (2026-11-pulumi-pulumi-release-notes)

From 3.274.0, SDKs can set `uses_output_values` on `RegisterResourceRequest` to convey per-leaf dependencies in inline `OutputValue`s in place of a flat `propertyDependencies` map. After resource transforms, top-level `Dependencies` reflects explicit `depends_on` dependencies only.

## Errors, unknown outputs, awaiting, and cleanup

### Continuing after resource errors (cli-changelog-part-002)

`pulumi destroy` supports `--continue-on-error` from 3.112.0 and `pulumi up` from 3.114.0. Go, Node.js, and Python Automation APIs add the corresponding destroy and update options in 3.113.0 and 3.114.0. From 3.122.0, `PULUMI_CONTINUE_ON_ERROR` can set the CLI flag.

### Output recovery and unknowns after resource failures (3.229.0-3.248.0; 3.249.0-3.254.0; 2026-09-pulumi-pulumi-release-notes; 2026-10-pulumi-pulumi-release-notes)

Use `Output.recover` to catch exceptions and recover from a failed output in Python from 3.247.0 and in Node.js from 3.248.0.

From 3.252.0, a registration error faults the resource's outputs, so consumers can observe the failure.

In a `--continue-on-error` update, from 3.264.0 a skipped read can return the last-known outputs of a resource already in state. From 3.265.0, reads and imports skipped because a dependency failed signal `Unknown=true` to the SDK so it can propagate unknown values.

From 3.271.0, failed resources and reads yield unknown outputs under `--continue-on-error`, so `Output.recover` can no longer catch those failures. From 3.272.0, dependents of skipped resources receive dry-run outputs and can still register.

### Awaiting provider operations (2026-10-pulumi-pulumi-release-notes)

From 3.272.0, a provider can return `AwaitError` to signal that an operation still needs to be awaited. The deployment continues with unknown resource outputs and the CLI exits with code `10` (`ExitAwaitError`), with remote components preserving unknown outputs from awaiting or failed children.

### Program cleanup after deployment errors (2026-11-pulumi-pulumi-release-notes)

From 3.278.0, programs get up to five seconds to finish cleanup and flush telemetry after a deployment error.

## Reading resources and checking existence

### Hydrating read resources (3.145.0)

The `pulumi:pulumi:getResource` invoke can now hydrate resources obtained through the engine's `Read` operation.

### Read resources with output-valued IDs (cli-changelog-part-001)

From 3.260.0, a PCL `read` resource's `id` can be an output. Generated Node.js `Resource.get` methods also resolve output-only properties as unknown during preview when the ID is unknown.

### Resolved IDs and dependencies on resource reads (2026-10-pulumi-pulumi-release-notes)

From 3.271.0, `ReadResourceResponse.id` carries the provider-resolved ID to the SDK resource's `.id`, which is unknown if the response ID is empty during preview. Preview skips the provider read and returns unknown outputs if one of the read's dependencies is being created or replaced.

### Resource existence checks across languages (2026-10-pulumi-pulumi-release-notes; 2026-11-pulumi-pulumi-release-notes)

From 3.273.0, PCL's `resourceExists` checks for a resource by ID without adopting it into the stack, and Node.js SDK generation emits static `exists` methods for the check. Node.js program generation supports the PCL builtin, and the provider receives a `Read` request with inputs and an empty `State`.

From 3.274.0, generated Go SDKs provide `<Resource>Exists` functions, generated Python SDKs provide static `exists` methods, and both PCL generators support `resourceExists`. Go's `Context.ExistsResource` accepts a `pulumi.StringInput` import ID, and Python's `pulumi.runtime.exists_resource` resolves the provider from its options and parent when called without a resource.

## Operation parallelism

### Engine and DIY backend parallelism (3.145.0-3.159.0)

From 3.154.0, `PULUMI_PARALLEL` supplies the `--parallel` value, and 3.155.0 accounts for cgroup limits. From 3.157.0, `PULUMI_PARALLEL_DIFF` enables concurrent diffs and `PULUMI_DIY_BACKEND_PARALLEL` configures parallel stack fetching for DIY object-storage backends.

### Early resource parallelism defaults (cli-changelog-part-004)

Version 0.15.0 parallelizes dependency-ordered creates and updates in Node.js and Go, with a default limit of 10 and `-p=1` for serial execution. Version 0.16.0 extends parallelism to deletes, 0.16.1 allows as many concurrent operations as possible by default, and 0.16.4 supports parallelism in Python programs.
