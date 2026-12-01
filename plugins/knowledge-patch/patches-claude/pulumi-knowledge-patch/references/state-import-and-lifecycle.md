# State, Import, and Resource Lifecycle

## DIY backend storage, compatibility, and migration

### DIY layout migration, deprecation, and removal

Version 3.275.0 removes support for DIY stores in non-project mode. Migrate legacy stores to the project-scoped layout before upgrading.

From 3.61.0, newly initialized DIY backends use project-scoped stacks and require write access at the root of `.pulumi`. The legacy-layout initialization option introduced then was `PULUMI_SELF_MANAGED_STATE_LEGACY_LAYOUT=1`. Run `pulumi state upgrade` to migrate an existing backend; the upgrade command accepts `--yes` from 3.110.0.

Non-project mode on DIY backends is deprecated from 3.228.0. From 3.257.0, the deprecation warning becomes an error, and the environment variable for bypassing the check changes from `PULUMI_DIY_BACKEND_IGNORE_DEPRECATION_WARNING` to `PULUMI_DIY_BACKEND_IGNORE_DEPRECATION_ERROR`.

DIY state files can use zstd compression from 3.224.0.

*Attribution: 3.214.1-3.228.0; 3.255.0-3.258.0; 2026-11-pulumi-pulumi-release-notes; cli-changelog-part-002.*

### Stack migration between backends

From 3.254.0, `pulumi stack migrate` brings a stack from another backend into the currently logged-in backend. It re-encrypts config secrets and stack state using the destination secrets provider.

*Attribution: 3.249.0-3.254.0.*

### Azure Blob backend authentication

From 3.41.1, the Azure Blob state backend can authenticate through the Azure CLI session.

*Attribution: cli-changelog-part-003.*

### DIY backend protocol selection

From 3.262.0, an explicitly specified backend protocol takes precedence over `disableSSL`.

*Attribution: 2026-09-pulumi-pulumi-release-notes.*

### Checksums for S3-compatible DIY backends

From 3.256.0, an `s3://` backend URL with a custom endpoint defaults `request_checksum_calculation` to `when_required`.

*Attribution: 3.255.0-3.258.0.*

### Stack tags on DIY backends

From 3.211.0, DIY backends support editing and filtering tags on existing and new stacks. The backend stores tags in `.pulumi-tags` files alongside checkpoints and supplies system tags such as `pulumi:project`.

```sh
pulumi stack tag set environment production
pulumi stack ls --tag-filter environment=production
```

*Attribution: 3.199.0-3.214.0.*

### Compressed self-managed state

From 3.33.2, set `PULUMI_SELF_MANAGED_STATE_GZIP=true` to enable gzip compression for the file-state backend.

*Attribution: cli-changelog-part-003.*

### Version 4 state compatibility

The CLI can read v4 checkpoints and deployments from 3.183.0 and write them from 3.187.0.

*Attribution: 3.182.0-3.198.0.*

### Journaling default

Journaling is enabled by default from 3.225.0. Set `PULUMI_DISABLE_JOURNALING=true` to opt out.

*Attribution: 3.214.1-3.228.0.*

### Final-only checkpoints

In 3.40.1, setting `PULUMI_EXPERIMENTAL=true PULUMI_SKIP_CHECKPOINTS=true` enables experimental final-only checkpointing for deployments. A crash or disconnect before the final save can leave resource changes that require manual state recovery.

*Attribution: cli-changelog-part-003.*

### Locks on self-managed stacks

File-state backends always lock stack writes from 3.20.0. From 3.21.0, a preview can run while the stack is locked, and from 3.26.0, `pulumi cancel` supports the file-state backend.

*Attribution: cli-changelog-part-003.*

### Preview-only operations on DIY backends

A preview-only refresh skips taking the DIY backend state lock from 3.229.0. Preview-only destroy and import do the same from 3.231.0.

*Attribution: 3.229.0-3.248.0.*

### Removing an empty DIY stack

From 3.178.0, `pulumi stack rm` can remove a DIY stack whose only remaining resource is its root stack resource.

*Attribution: 3.160.0-3.181.0.*

### Removing DIY stack backups

From 3.188.0, use `pulumi stack rm --remove-backups` to delete a DIY stack’s backups along with the stack.

*Attribution: 3.182.0-3.198.0.*

### Upgrading stacks created with 0.8

Version 0.9.8 changes the checkpoint format for local and managed stacks. The release guidance for stacks created with 0.8 is to destroy them with the 0.8 CLI and recreate them with the 0.9.x CLI.

*Attribution: cli-changelog-part-004.*

## State repair, movement, deletion, and saved values

### Repairing snapshot integrity

Version 3.136.0 adds `pulumi state repair` for snapshot integrity errors. From 3.143.0, the CLI suggests it when reporting an integrity panic.

*Attribution: cli-changelog-part-002.*

### Snapshot integrity during refresh

The engine expands snapshot integrity checks for resources. `pulumi up --refresh --run-program` now handles providers whose dependencies are outside the run's resource creation set without raising a snapshot integrity error for that case.

*Attribution: 3.198.0.*

### Stack-state import and recovery

From 3.217.0, `pulumi stack import` reconfigures a service-backed secrets manager for the destination stack when required. From 3.226.0, the service backend can automatically repair snapshot integrity issues.

*Attribution: 3.214.1-3.228.0.*

### Moving resource state between stacks

`pulumi state move` can move resources across stacks or projects from 3.124.0. From 3.126.0, provider resources cannot be selected as move targets. From 3.131.0, the destination can reuse a provider with the same URN and matching inputs. From 3.132.0, a source write failure triggers an attempt to revert the destination write, and the CLI shows the source deletion commands.

*Attribution: cli-changelog-part-002.*

### Reparenting resources during state moves

From 3.277.0, pass a destination resource URN to `pulumi state move --parent` to parent the moved resources under it.

```sh
pulumi state move --source "$source_stack" --dest "$destination_stack" --parent "$parent_urn" "$resource_urn"
```

*Attribution: 2026-11-pulumi-pulumi-release-notes.*

### Deleting all resource state

From 3.150.0, `pulumi state delete --all` targets every resource entry in the selected stack's state for deletion.

*Attribution: 3.145.0-3.159.0.*

### Deleting multiple resource states

From 3.228.0, pass multiple URNs to `pulumi state delete` in one command. The CLI orders their removal to respect dependencies.

```sh
pulumi state delete "$FIRST_URN" "$SECOND_URN"
```

*Attribution: 3.214.1-3.228.0.*

### Deleting state with duplicate URNs

From 3.55.0, when several state entries share a URN, `pulumi state delete` removes the selected entry. Dependency checks and `--target-dependents` apply only when the removal would orphan dependents.

*Attribution: cli-changelog-part-002.*

### Inspect an individual resource in state

From 3.257.0, `pulumi state get` displays an individual resource from stack state.

*Attribution: 3.255.0-3.258.0.*

### Saving values in state

From 3.208.0, the built-in `Stash` resource can save a value in stack state.

*Attribution: 3.199.0-3.214.0.*

### Importing a Stash

From 3.262.0, use `pulumi import pulumi:index:Stash restored "$stash_id"` to adopt a Stash ID. The imported value starts as `null`, and the program's configured value is applied on the next update.

*Attribution: 2026-09-pulumi-pulumi-release-notes.*

### Non-finite numbers in state

From 3.206.0, resource state supports floating-point `NaN` and positive and negative infinity.

*Attribution: 3.199.0-3.214.0.*

### Views enabled by default

Views are enabled by default in the engine from 3.176.0 and in YAML from 3.177.0. From 3.181.0, previews include planned deletions of views.

*Attribution: 3.160.0-3.181.0.*

## Imports, resource hierarchies, and generated code

### Parameterized packages in import and conversion

Starting in 3.146.0, `pulumi import` can import resources from parameterized providers. Import JSON files can declare parameterized providers from 3.149.0, and 3.151.0 adds parameterization to provider `get-mapping` requests and source mappings used by `pulumi convert`.

*Attribution: 3.145.0-3.159.0.*

### Import and update in one deployment

From 3.174.0, using the `import` resource option can adopt the existing resource and apply changes to its declared inputs in the same deployment.

*Attribution: 3.160.0-3.181.0.*

### Imports from resource transforms

From 3.199.0, a resource transform can attach an import ID through the resource's import option. The engine can then adopt the existing resource during the deployment.

*Attribution: 3.199.0-3.214.0.*

### Importing resource hierarchies

From 3.94.0, a single import can include a parent and its children, or create an empty component to parent imported resources. A parent declared in the same file needs no URN in the name table. From 3.98.0, import distinguishes logical names from source names, and from 3.103.0 state converter plugins can supply components and logical names.

*Attribution: cli-changelog-part-002.*

### Import property selection and validation

From 3.24.0, use `pulumi import --properties` to supply the property set when the engine cannot infer it correctly. From 3.26.0, provider validation failures produce warnings and the import attempts to write state and generate code anyway. Use `--generate-code=false` to import state alone.

*Attribution: cli-changelog-part-003.*

### Import files, explicit providers, and supplied state

From 3.231.0, an import file can define a provider alongside the resources that use it. From 3.241.0, import can generate PCL for asset and archive inputs and preserve assets, archives, and resource references nested in maps and arrays.

From 3.254.0, declare explicit providers in an import file's `resources` list and reference them by name from the resources that use them. Resource entries can supply `inputs` and `outputs` directly, and providing `outputs` skips the provider read. From 3.256.0, generated import files include explicit providers in `resources`. From 3.258.0, `pulumi preview --import-file` omits unknown values, and `pulumi import` rejects files that contain them.

*Attribution: 3.229.0-3.248.0; 3.249.0-3.254.0; 3.255.0-3.258.0.*

### Generating an import file during preview

From 3.96.0, `pulumi preview --import-file import.json` writes placeholder import records for resources that the preview would create. Go, Node.js, and Python Automation API previews support the option from 3.115.0.

*Attribution: cli-changelog-part-002.*

### Resource generation from converted state

From 3.187.0, resource generation with `--generate-resources` applies when converting a state file with `pulumi import --from`.

*Attribution: 3.182.0-3.198.0.*

### Code generation for imported local components

From 3.259.0, `pulumi import` generates a component resource definition when importing a local component.

*Attribution: cli-changelog-part-001.*

### Import code generation

From 3.274.0, `pulumi import --preview-only` emits generated resource code. Version 3.275.0 also prints generated programs when conversion produces local SDK metadata, as with `pulumi import --from hcl`, and generates code for resources in indexed modules such as modules using `count` or `for_each`.

*Attribution: 2026-11-pulumi-pulumi-release-notes.*

### Canonical IDs after import

From 3.252.0, a resource imported with an identifier that differs from its canonical ID survives subsequent updates that previously deleted it because of the mismatch.

*Attribution: 3.249.0-3.254.0.*

### Imported inputs with equivalent values

From 3.260.0, wrapping an imported resource's plain input in a secret or output leaves the resource in place when the underlying value is unchanged.

*Attribution: cli-changelog-part-001.*

## Protection, deletion, replacement, and hidden diffs

### Protected-resource deletion failures

From 3.149.0, deployments continue past deletion failures caused by `protect`, so other changes can still be applied.

*Attribution: 3.145.0-3.159.0.*

### Overriding inherited protection and retention

From 3.157.0, a child can set `protect` to `false` when it inherits `true` from its parent. From 3.158.0, a child can also override inherited `retainOnDelete` with `false`, including in Go.

*Attribution: 3.145.0-3.159.0.*

### Protecting a resource in state

From 3.168.0, `pulumi state protect "$RESOURCE_URN"` sets protection on a resource directly in the selected stack's state.

*Attribution: 3.160.0-3.181.0.*

### Override deletion protection for one operation

From 3.256.0, `up`, `preview`, and `destroy` accept `--ignore-protect` to allow deletion of protected resources without first changing their protection in state. Use `pulumi preview --ignore-protect` to preview with that override.

*Attribution: 3.255.0-3.258.0.*

### Destroy exclusions

From 3.186.0, `pulumi destroy` can combine `--exclude` and `--exclude-protected`. From 3.190.0, `pulumi destroy --exclude-protected --remove` can remove the stack if the operation leaves it empty.

*Attribution: 3.182.0-3.198.0.*

### Tainting resources for replacement

From 3.192.0, `pulumi state taint "$RESOURCE_URN"` schedules the resource for replacement on the next update. Use `pulumi state untaint "$RESOURCE_URN"` to clear the mark before that update.

*Attribution: 3.182.0-3.198.0.*

### Replacement dependencies, chains, and groups

Set `ReplaceWith` on the resource that should be replaced and reference the resource that triggers it. If resource B references resource A through `ReplaceWith`, replacing A also replaces B.

A `replaceWith` list triggers on replacement of any listed resource. Replacements propagate through chains, and mutually linked resources replace as a group when any member is replaced.

In 3.207.0, the option is available in Node.js, Python, Go, and Java, with C# and YAML support planned for later releases.

- Node.js uses `{ replaceWith: [database, network] }`.
- Python uses `pulumi.ResourceOptions(replace_with=[database, network])`.
- Go uses `pulumi.ReplaceWith([]pulumi.Resource{database, network})`.
- Java uses `CustomResourceOptions.builder().replaceWith(database).build()`.

*Attribution: 3.207.0; replace-with.*

### Replacement triggers based on values

A resource's replacement trigger can hold an arbitrary value. Changing that value between runs replaces the resource. Use `pulumi.ReplacementTrigger` in Go from 3.208.0, `replacementTrigger` in Node.js from 3.211.0, and `pulumi.ResourceOptions(replacement_trigger="v2")` in Python from 3.214.0.

*Attribution: 3.199.0-3.214.0.*

### Replacement triggers on remote components

From 3.220.0, the engine forwards a remote component's replacement trigger in `Construct`.

*Attribution: 3.214.1-3.228.0.*

### Inherited deletion coupling

From 3.70.0, a child inherits its parent’s `deletedWith` option across SDKs. The deletion link therefore also applies to descendants that inherit it.

*Attribution: cli-changelog-part-002.*

### Replacement of resources linked by `deletedWith`

From 3.260.0, replacing the resource named in `deletedWith` also replaces the resource that refers to it.

*Attribution: cli-changelog-part-001.*

### Missing old values in ignoreChanges

From 3.190.0, an `ignoreChanges` path with no prior value in state uses the new input value.

*Attribution: 3.182.0-3.198.0.*

### Ignored changes during initialization recovery

The engine passes `ignoreChanges` to the provider when it issues an update to recover from resource initialization errors even though the resource has no diff.

*Attribution: 3.214.0.*

### Hidden property diffs and PCL property paths

Use `HideDiffs` in Go and `hideDiffs` in Node.js from 3.200.0, or `pulumi.ResourceOptions(hide_diffs=["data"])` in Python from 3.202.0. The option hides diffs for selected properties in the display while the engine still applies their changes.

From 3.273.0, PCL resolves `hideDiffs` paths against resource output properties.

From 3.274.0, `hideDiffs` in PCL can name resource input properties as well as output properties.

*Attribution: 3.199.0-3.214.0; 2026-10-pulumi-pulumi-release-notes; 2026-11-pulumi-pulumi-release-notes.*

### Stable autonaming configuration

Autonaming configuration becomes available without experimental mode in 3.146.0. From 3.150.0, the engine applies configured autonaming strategies only to custom resources.

*Attribution: 3.145.0-3.159.0.*

## Resource hooks, retry policies, and timeouts

### Resource lifecycle hooks

The engine and the Go, Node.js, and Python SDKs support resource hooks from 3.182.0, with the resource name and type available in `ResourceHookArgs`. For a stack with delete hooks, run `pulumi destroy --run-program` so the program registers the hooks before deletion.

*Attribution: 3.182.0-3.198.0.*

### Hooks in transforms and components

Transforms can set hooks in Python from 3.183.0 and in Go and Node.js from 3.184.0. Component after-delete hooks run from 3.182.0, and hook forwarding to remote Go components works from 3.192.0.

*Attribution: 3.182.0-3.198.0.*

### Secret inputs and outputs in resource hooks

From 3.204.0, Node.js and Python resource hooks receive secret property values as secret `Output` objects, preserving their secret marking.

*Attribution: 3.199.0-3.214.0.*

### Custom retry hooks

The engine adds the `OnError` resource hook for custom retry policies in 3.217.0. SDK support starts in Go at 3.217.1, Node.js at 3.218.0, and Python at 3.219.0.

*Attribution: 3.214.1-3.228.0.*

### Resource hook behavior

From 3.231.0, PCL supports resource hooks, the engine passes resource options to hooks, and Python has decorator variants for resource and error hooks. An after-hook failure fails the deployment from 3.238.0, and all provider errors reach error hooks for retry handling from 3.244.0.

*Attribution: 3.229.0-3.248.0.*

### Error hooks in PCL and generated programs

In 3.254.0, the PCL runtime and Go, Node.js, and Python program generators support binding a command to a resource's `onError` hook. A successful command exit retries the failed resource operation.

*Attribution: 3.249.0-3.254.0.*

### Error hooks on remote components and partial creates

From 3.263.0, caller-provided error hooks are forwarded to remote component providers. From 3.264.0, when `OnError` retries a partially successful create, it updates the partially created resource.

*Attribution: 2026-09-pulumi-pulumi-release-notes.*

### Read timeouts

Set the `read` field in a resource's custom timeouts from 3.246.0 to bound provider reads, for example `customTimeouts: { read: "30s" }` in Node.js.

*Attribution: 3.229.0-3.248.0.*

## Reads, unknown outputs, and failures

### Hydrating read resources

The `pulumi:pulumi:getResource` invoke can now hydrate resources obtained through the engine's `Read` operation.

*Attribution: 3.145.0.*

### Dependencies on existing resource reads

From 3.262.0, `--target-dependents` and `--exclude-dependents` follow dependency paths through resources read with `.get()`. From 3.264.0, Go `ReadResource` calls and PCL `read` blocks honor the `dependsOn` resource option.

*Attribution: 2026-09-pulumi-pulumi-release-notes.*

### Provider-requested refresh

From 3.172.0, providers can use the provider protocol to request a refresh by default. From 3.178.0, providers can also make that request in a partial-failure response.

*Attribution: 3.160.0-3.181.0.*

### Undecryptable stack-reference outputs

From 3.171.0, a `StackReference` omits outputs that fail to decrypt. Code consuming those outputs should handle them as missing.

*Attribution: 3.160.0-3.181.0.*

### Unknown values during updates

From 3.113.0, unknown values are possible during `pulumi up` in Go and during apply processing in Node.js and Python. Code using outputs should account for unknowns during updates as well as previews.

*Attribution: cli-changelog-part-002.*

### Unknown outputs from unconfigured providers

From 3.10.0, preview reports outputs as unknown when a resource's provider instance is still unconfigured. For code relying on the previous behavior of returning resource inputs as outputs, that release provides `PULUMI_LEGACY_PROVIDER_PREVIEW=1`.

*Attribution: cli-changelog-part-003.*

### Output recovery and failures when continuing after errors

Use `Output.recover` to catch exceptions and recover from a failed output in Python from 3.247.0 and in Node.js from 3.248.0.

From 3.252.0, a registration error faults the resource's outputs, so consumers can observe the failure.

In a `--continue-on-error` update, from 3.264.0 a skipped read can return the last-known outputs of a resource already in state. From 3.265.0, reads and imports skipped because a dependency failed signal `Unknown=true` to the SDK so it can propagate unknown values.

From 3.271.0, failed resources and reads yield unknown outputs under `--continue-on-error`, so `Output.recover` can no longer catch those failures. From 3.272.0, dependents of skipped resources receive dry-run outputs and can still register.

*Attribution: 3.229.0-3.248.0; 3.249.0-3.254.0; 2026-09-pulumi-pulumi-release-notes; 2026-10-pulumi-pulumi-release-notes.*

## Stateful snippets and direct resource operations

### Direct resource operations

From 3.246.0, `pulumi do` requires `--stateless` for `create`, `patch`, and `delete` to call the provider directly. From 3.247.0, use `--provider` to reuse configuration from an existing provider in stack state.

*Attribution: 3.229.0-3.248.0.*

### Stateful resource operations

In 3.254.0, `pulumi do create` and `pulumi do delete` can record their changes in stack state, and `pulumi do upsert` creates or updates a resource in the stack. Numeric and boolean inputs can be expressions.

*Attribution: 3.249.0-3.254.0.*

### Providers for stateful `pulumi do` operations

From 3.256.0, stateful `pulumi do` operations accept `--provider` to use an existing provider. They can also register a provider resource from provider inputs supplied on the command line.

*Attribution: 3.255.0-3.258.0.*

### Patch a stored resource snippet

From 3.257.0, `pulumi do <pkg> <resource> patch <name>` supports stateful mode and overlays the supplied inputs onto the existing snippet.

*Attribution: 3.255.0-3.258.0.*

### Existing resources in `pulumi do` expressions

From 3.255.0, `--resources` makes existing stack resources available to `pulumi do` input expressions. From 3.257.0, identifiers are assigned automatically, and `pulumi do show-resources` lists the identifiers you can use.

*Attribution: 3.255.0-3.258.0.*

### Run `pulumi do` outside a project

From 3.257.0, `pulumi do` outside a Pulumi project falls back to a project and stack that the CLI creates under `PULUMI_HOME`.

*Attribution: 3.255.0-3.258.0.*

### Attribute-only conversion in `pulumi do`

`pulumi do` invokes the converter plugin even when only attributes need conversion.

*Attribution: 3.254.0.*

### Retrying failed stateful snippet deletion

From 3.259.0, a failed `pulumi do` deletion preserves the stored snippet so the deletion can be retried.

*Attribution: cli-changelog-part-001.*

### Validation before storing snippets

The engine rejects invalid PCL snippets before writing them to stack state.

*Attribution: 3.254.0.*

### Targeting stored snippets

From 3.251.0, use `TargetSnippets` in engine deployment options to select stored snippets by UUID.

*Attribution: 3.249.0-3.254.0.*

### Promoting stored snippets to program code

From 3.260.0, use `pulumi state promote` to turn stateful snippets into Pulumi program code.

From 3.263.0, `pulumi state promote` protects retained resources against deletion during an update before their generated definitions are added to the program.

*Attribution: cli-changelog-part-001; 2026-09-pulumi-pulumi-release-notes.*

## State migration callbacks and deployment validation

### Resource and component state migration callbacks

From 3.261.0, resource registrations can supply callbacks to migrate resource state.

Version 3.264.0 adds component state migration resource options in Python, Go, and Node.js and supports those migrations on hosted updates using journal v2. Aliased remote components can migrate and callbacks can split state using compatible resource identities from 3.262.0, and a remote component's provider migrations run alongside caller-supplied migrations from 3.263.0.

*Attribution: cli-changelog-part-001; 2026-09-pulumi-pulumi-release-notes.*

### Unresolved-reference validation

Starting in 3.168.0, the CLI treats unresolved references as validation errors. Pass `--allow-dangling-references` to opt out of that validation.

*Attribution: 3.160.0-3.181.0.*

### Validation of untargeted resources

From 3.35.3, resources outside the `--target` selection still need enough valid inputs to pass the provider's `Check` call.

*Attribution: cli-changelog-part-003.*

### Targeting resources pending deletion

From 3.208.0, resources marked `Delete` in state can be selected with `--target` and are included in dependency calculations.

*Attribution: 3.199.0-3.214.0.*

### Experimental deployment plans

In 3.24.0, set `PULUMI_EXPERIMENTAL=true` on both `pulumi preview --save-plan=plan.json` and `pulumi up --plan=plan.json` to constrain the update to the planned operations. Automation API gains the corresponding plan options in 3.31.0.

*Attribution: cli-changelog-part-003.*

### Internal properties in update plans

From 3.261.0, update plan generation and validation ignore property keys that start with an underscore.

*Attribution: cli-changelog-part-001.*
