# State, Imports, and Backends

## DIY layout migration, storage, and backend settings

### Project-scoped DIY layout and legacy-store migration (2026-11-pulumi-pulumi-release-notes; cli-changelog-part-002; 3.214.1-3.228.0; 3.255.0-3.258.0)

Version 3.275.0 removes support for DIY stores in non-project mode. Migrate legacy stores to the project-scoped layout before upgrading. Run `pulumi state upgrade` to migrate an existing backend; the command accepts `--yes` from 3.110.0.

From 3.61.0, newly initialized DIY backends use project-scoped stacks and require write access at the root of `.pulumi`. That release provides `PULUMI_SELF_MANAGED_STATE_LEGACY_LAYOUT=1` to initialize with the legacy layout.

Non-project mode is deprecated from 3.228.0. From 3.257.0, the deprecation warning becomes an error, and the environment variable for bypassing the check changes from `PULUMI_DIY_BACKEND_IGNORE_DEPRECATION_WARNING` to `PULUMI_DIY_BACKEND_IGNORE_DEPRECATION_ERROR`.

DIY state files can use zstd compression from 3.224.0.

### Stack tags on DIY backends (3.199.0-3.214.0)

From 3.211.0, DIY backends support editing and filtering tags on existing and new stacks. The backend stores tags in `.pulumi-tags` files alongside checkpoints and supplies system tags such as `pulumi:project`.

```sh
pulumi stack tag set environment production
pulumi stack ls --tag-filter environment=production
```

### Compressed self-managed state (cli-changelog-part-003)

From 3.33.2, set `PULUMI_SELF_MANAGED_STATE_GZIP=true` to enable gzip compression for the file-state backend.

### Checksums for S3-compatible DIY backends (3.255.0-3.258.0)

From 3.256.0, an `s3://` backend URL with a custom endpoint defaults `request_checksum_calculation` to `when_required`.

### Azure Blob backend authentication (cli-changelog-part-003)

From 3.41.1, the Azure Blob state backend can authenticate through the Azure CLI session.

### DIY backend protocol selection (2026-09-pulumi-pulumi-release-notes)

From 3.262.0, an explicitly specified backend protocol takes precedence over `disableSSL`.

## Moving stacks and resource state

### Stack migration between backends (3.249.0-3.254.0)

From 3.254.0, `pulumi stack migrate` brings a stack from another backend into the currently logged-in backend. It re-encrypts config secrets and stack state using the destination secrets provider.

### Moving resource state between stacks (cli-changelog-part-002)

`pulumi state move` can move resources across stacks or projects from 3.124.0. From 3.126.0, provider resources cannot be selected as move targets. From 3.131.0, the destination can reuse a provider with the same URN and matching inputs. From 3.132.0, a source write failure triggers an attempt to revert the destination write, and the CLI shows the source deletion commands.

### Reparenting resources during state moves (2026-11-pulumi-pulumi-release-notes)

From 3.277.0, pass a destination resource URN to `pulumi state move --parent` to parent the moved resources under it.

```sh
pulumi state move --source "$source_stack" --dest "$destination_stack" --parent "$parent_urn" "$resource_urn"
```

## Inspecting, deleting, protecting, and tainting state

### Inspect an individual resource in state (3.255.0-3.258.0)

From 3.257.0, `pulumi state get` displays an individual resource from stack state.

### Deleting all resource state (3.145.0-3.159.0)

From 3.150.0, `pulumi state delete --all` targets every resource entry in the selected stack's state for deletion.

### Deleting multiple resource states (3.214.1-3.228.0)

From 3.228.0, pass multiple URNs to `pulumi state delete` in one command. The CLI orders their removal to respect dependencies.

```sh
pulumi state delete "$FIRST_URN" "$SECOND_URN"
```

### Deleting state with duplicate URNs (cli-changelog-part-002)

From 3.55.0, when several state entries share a URN, `pulumi state delete` removes the selected entry. Dependency checks and `--target-dependents` apply only when the removal would orphan dependents.

### Protecting a resource in state (3.160.0-3.181.0)

From 3.168.0, `pulumi state protect "$RESOURCE_URN"` sets protection on a resource directly in the selected stack's state.

### Tainting resources for replacement (3.182.0-3.198.0)

From 3.192.0, `pulumi state taint "$RESOURCE_URN"` schedules the resource for replacement on the next update. Use `pulumi state untaint "$RESOURCE_URN"` to clear the mark before that update.

### Removing an empty DIY stack (3.160.0-3.181.0)

From 3.178.0, `pulumi stack rm` can remove a DIY stack whose only remaining resource is its root stack resource.

### Removing DIY stack backups (3.182.0-3.198.0)

From 3.188.0, use `pulumi stack rm --remove-backups` to delete a DIY stack’s backups along with the stack.

## Imports, generated code, and resource identity

### Import and update in one deployment (3.160.0-3.181.0)

From 3.174.0, using the `import` resource option can adopt the existing resource and apply changes to its declared inputs in the same deployment.

### CLI import failures (3.207.0)

`pulumi import` now returns an error when an import fails, so scripts can detect the failure from the command result.

### Import files and generated PCL (3.229.0-3.248.0)

From 3.231.0, an import file can define a provider alongside the resources that use it. From 3.241.0, import can generate PCL for asset and archive inputs and preserve assets, archives, and resource references nested in maps and arrays.

### Explicit providers and state in import files (3.249.0-3.254.0)

From 3.254.0, declare explicit providers in an import file's `resources` list and reference them by name from the resources that use them. Resource entries can supply `inputs` and `outputs` directly, and providing `outputs` skips the provider read.

### Generated import files and unknown values (3.255.0-3.258.0)

From 3.256.0, generated import files include explicit providers in `resources`. From 3.258.0, `pulumi preview --import-file` omits unknown values, and `pulumi import` rejects files that contain them.

### Canonical IDs after import (3.249.0-3.254.0)

From 3.252.0, a resource imported with an identifier that differs from its canonical ID survives subsequent updates that previously deleted it because of the mismatch.

### Imported inputs with equivalent values (cli-changelog-part-001)

From 3.260.0, wrapping an imported resource's plain input in a secret or output leaves the resource in place when the underlying value is unchanged.

### Code generation for imported local components (cli-changelog-part-001)

From 3.259.0, `pulumi import` generates a component resource definition when importing a local component.

### Importing resource hierarchies (cli-changelog-part-002)

From 3.94.0, a single import can include a parent and its children, or create an empty component to parent imported resources. A parent declared in the same file needs no URN in the name table. From 3.98.0, import distinguishes logical names from source names, and from 3.103.0 state converter plugins can supply components and logical names.

### Generating an import file during preview (cli-changelog-part-002)

From 3.96.0, `pulumi preview --import-file import.json` writes placeholder import records for resources that the preview would create. Go, Node.js, and Python Automation API previews support the option from 3.115.0.

### Import property selection and validation (cli-changelog-part-003)

From 3.24.0, use `pulumi import --properties` to supply the property set when the engine cannot infer it correctly. From 3.26.0, provider validation failures produce warnings and the import attempts to write state and generate code anyway. Use `--generate-code=false` to import state alone.

### Import code generation (2026-11-pulumi-pulumi-release-notes)

From 3.274.0, `pulumi import --preview-only` emits generated resource code. Version 3.275.0 also prints generated programs when conversion produces local SDK metadata, as with `pulumi import --from hcl`, and generates code for resources in indexed modules such as modules using `count` or `for_each`.

## State formats, integrity, locking, and plans

### Version 4 state compatibility (3.182.0-3.198.0)

The CLI can read v4 checkpoints and deployments from 3.183.0 and write them from 3.187.0.

### Unresolved-reference validation (3.160.0-3.181.0)

Starting in 3.168.0, the CLI treats unresolved references as validation errors. Pass `--allow-dangling-references` to opt out of that validation.

### Snapshot integrity during refresh (3.198.0)

The engine expands snapshot integrity checks for resources. `pulumi up --refresh --run-program` now handles providers whose dependencies are outside the run's resource creation set without raising a snapshot integrity error for that case.

### Repairing snapshot integrity (cli-changelog-part-002)

Version 3.136.0 adds `pulumi state repair` for snapshot integrity errors. From 3.143.0, the CLI suggests it when reporting an integrity panic.

### Stack-state import and recovery (3.214.1-3.228.0)

From 3.217.0, `pulumi stack import` reconfigures a service-backed secrets manager for the destination stack when required. From 3.226.0, the service backend can automatically repair snapshot integrity issues.

### Journaling default (3.214.1-3.228.0)

Journaling is enabled by default from 3.225.0. Set `PULUMI_DISABLE_JOURNALING=true` to opt out.

### Final-only checkpoints (cli-changelog-part-003)

In 3.40.1, setting `PULUMI_EXPERIMENTAL=true PULUMI_SKIP_CHECKPOINTS=true` enables experimental final-only checkpointing for deployments. A crash or disconnect before the final save can leave resource changes that require manual state recovery.

### Locks on self-managed stacks (cli-changelog-part-003)

File-state backends always lock stack writes from 3.20.0. From 3.21.0, a preview can run while the stack is locked, and from 3.26.0, `pulumi cancel` supports the file-state backend.

### Preview-only operations on DIY backends (3.229.0-3.248.0)

A preview-only refresh skips taking the DIY backend state lock from 3.229.0. Preview-only destroy and import do the same from 3.231.0.

### Internal properties in update plans (cli-changelog-part-001)

From 3.261.0, update plan generation and validation ignore property keys that start with an underscore.

### Upgrading stacks created with 0.8 (cli-changelog-part-004)

Version 0.9.8 changes the checkpoint format for local and managed stacks. The release guidance for stacks created with 0.8 is to destroy them with the 0.8 CLI and recreate them with the 0.9.x CLI.

## Persisted values, pending creates, and state migrations

### Saving and importing Stash values (3.199.0-3.214.0; 2026-09-pulumi-pulumi-release-notes)

From 3.208.0, the built-in `Stash` resource can save a value in stack state.

From 3.262.0, use `pulumi import pulumi:index:Stash restored "$stash_id"` to adopt a Stash ID. The imported value starts as `null`, and the program's configured value is applied on the next update.

### Non-finite numbers in state (3.199.0-3.214.0)

From 3.206.0, resource state supports floating-point `NaN` and positive and negative infinity.

### Non-UTF-8 strings in programs (3.255.0-3.258.0)

From 3.255.0, strings containing non-UTF-8 bytes can pass through providers, the engine, and state. Go and PCL are the first runtimes to opt in.

### Interactive resolution of pending creates (cli-changelog-part-003)

From 3.39.0, `pulumi refresh` can resolve pending resource creates interactively.

### Resource and component state migration callbacks (cli-changelog-part-001; 2026-09-pulumi-pulumi-release-notes)

From 3.261.0, resource registrations can supply callbacks to migrate resource state.

Version 3.264.0 adds component state migration resource options in Python, Go, and Node.js and supports those migrations on hosted updates using journal v2. Aliased remote components can migrate and callbacks can split state using compatible resource identities from 3.262.0, and a remote component's provider migrations run alongside caller-supplied migrations from 3.263.0.
