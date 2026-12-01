# PCL and Conversion

## Converter selection and Terraform migration

### Automatic Terraform provider bridging during conversion (3.145.0)

When converting a Terraform program, `pulumi convert` can automatically bridge the Terraform providers that the program uses.

### Pinning a converter plugin (3.145.0-3.159.0)

From 3.146.0, `pulumi convert --from=<plugin>@<version>` selects a specific converter plugin version.

### Strict conversion (cli-changelog-part-002)

From 3.70.0, `pulumi convert` uses lenient checking by default. Pass `--strict` to require stricter validation. Later lenient conversion supports unknown resource types from 3.72.0 and unknown invokes from 3.75.0.

### Terraform migration with mixed providers (release-notes-117-update-2)

With CLI 3.153.0 or later, you can import existing resources from a converted Terraform project that uses both native Pulumi providers and bridged Terraform providers.

### Generated local SDKs and Java builds (terraform-conversion-improvements)

The Terraform converter writes SDKs for bridged providers without registry packages under `sdks/<package>/` in the generated project. In Java projects generated with CLI 3.153.0, follow the converter's instructions to copy each local SDK's sources into the project's `src/` so Maven compiles them.

```sh
cp -r "sdks/$package/src/"* src/
```

### Unused locals in generated Go code (terraform-conversion-improvements)

The Go converter can emit locals for Terraform variables the program never uses. Replace those unused bindings with `_` to make the generated program compile.

### Values from Terraform variable files (terraform-conversion-improvements)

Copy `.tfvars` values into the destination stack configuration manually. If conversion warns that it could not evaluate a provider setting, use the `TODO: var.<name>` placeholder under `config` in the generated `Pulumi.yaml` to identify which Terraform variable supplies the value.

### Import an individual resource from a bridged provider (terraform-conversion-improvements)

Add and configure the provider in the destination project, then look up the resource's type token in the schema's `resources` object. Use `terraform show` to find the resource's provider ID, then supply that ID and the schema token to the import command.

```sh
pulumi package add terraform-provider "$provider_address"
pulumi package get-schema terraform-provider "$provider_address"
pulumi import "$resource_type" example_bucket "$resource_id"
```

### Local modules in parent directories (terraform-conversion-improvements)

With the converter documented for CLI 3.153.0, move local modules out of parent directories into the deployment tree and update their source paths before converting.

### Terraform `try` expressions (terraform-conversion-improvements)

With that converter, rewrite Terraform `try(...)` expressions by hand in the target program.

### Java conversion target (java-1.0)

The IaC converter can generate Java programs from Terraform, ARM templates, and Bicep.

### HCL runtime and conversion (3.229.0-3.248.0)

From 3.235.0, `pulumi convert --from hcl` automatically installs the HCL converter. From 3.245.0, the CLI downloads the HCL language host on demand.

### Terraform conversion target (3.249.0-3.254.0)

From 3.249.0, converting a Terraform program to the `hcl` target returns an error.

### Terraform import in HCL projects (3.255.0-3.258.0)

From 3.256.0, `pulumi import --from terraform` returns an error when run in a Pulumi HCL project.

## Parameterized packages and converter protocols

### Parameterized packages in import and conversion (3.145.0-3.159.0)

Starting in 3.146.0, `pulumi import` can import resources from parameterized providers. Import JSON files can declare parameterized providers from 3.149.0, and 3.151.0 adds parameterization to provider `get-mapping` requests and source mappings used by `pulumi convert`.

### Converter plugin assets (3.160.0-3.181.0)

From 3.170.0, `ConvertProgramRequest.GeneratedProjectDirectory` exposes the generated project's destination to converter plugins. Conversion copies assets emitted by the converter into that project directory.

### Resource generation from converted state (3.182.0-3.198.0)

From 3.187.0, resource generation with `--generate-resources` applies when converting a state file with `pulumi import --from`.

### Invokes from parameterized packages in program generation (3.214.0)

Program generation now correctly binds invokes that call functions from parameterized packages.

### State converter protocol (3.249.0-3.254.0)

In 3.254.0, `ResourceImport` gains `parent` and `properties` for hierarchy and property filters. Converters can return explicit providers as resources in `ConvertState` responses and associate imports with them via `provider`, and `ConvertStateRequest` passes the converter a schema loader target.

### Converter mapping requests (3.249.0-3.254.0)

From 3.251.0, converters can set `ecosystem` in mapping requests to look up mappings for the ecosystem whose configuration they consume.

### Extension-parameterized packages (3.249.0-3.254.0)

From 3.251.0, import supports extension-parameterized providers, and code generation supports both SDKs and programs for extension-parameterized packages. That release also lets state converters specify parameterized providers for the resources they import.

### Resource data and package resolution in state converters (3.255.0-3.258.0)

From 3.255.0, a state converter can supply resource inputs and outputs in its `ConvertState` response. From 3.256.0, `ConvertStateRequest.resolver_target` points to the package resolver service so converters can resolve package specifications as the CLI does.

## PCL package, component, and resource declarations

### Parameterized packages in PCL (cli-changelog-part-002)

From 3.138.0, use PCL package descriptor blocks to load parameterized packages. Version 3.139.0 adds TypeScript provider parameterization and generation of PCL invoke options in .NET, Go, Node.js, and Python programs.

### Mutually dependent components in PCL (cli-changelog-part-002)

PCL can describe mutually dependent components from 3.139.0. Node.js and Python add deferred outputs in 3.141.0, and from 3.143.0 generated .NET, Node.js, and Python programs use deferred outputs for these component relationships.

### PCL language changes (3.214.1-3.228.0)

PCL gains secret config reads in 3.225.0 and support for resource ranges in 3.226.0. Labels on `package` blocks are deprecated from 3.227.0, and component inputs are type-checked from 3.228.0.

### PCL resource declarations (3.229.0-3.248.0)

PCL supports parameterized providers from 3.229.0, key indexing into resources created with a map `range` from 3.230.0, and `read` blocks that retrieve existing resources by ID or query from 3.235.0. From 3.248.0, the engine can store PCL snippets in state to track ad-hoc resources.

### Resource IDs in PCL (3.255.0-3.258.0)

From 3.256.0, PCL has an `ID` type for resource identifiers.

### Schema defaults in PCL resources (cli-changelog-part-001)

From 3.229.0, PCL applies defaults from the resource schema for omitted inputs.

### PCL resource input type checking (2026-09-pulumi-pulumi-release-notes)

From 3.265.0, binding checks string, number, and boolean literals against schema constants and enums, and reports type mismatches on input-only properties. A resource can also be assigned directly to a plain property typed as a reference to that resource type.

## PCL functions, types, and generated expressions

### PCL intrinsics and Node.js generation (3.145.0-3.159.0)

PCL gains `call` in 3.146.0 and initial support for `try` and `can` in 3.151.0. Node.js program generation gains output-aware `try` in 3.158.0 and output-aware `can` in 3.159.0.

### PCL types and removed functions (3.229.0-3.248.0)

Integer literals have type `int` from 3.229.0, and from 3.231.0 list and tuple indices and the relevant inputs to `element` and `range` use integers. PCL removes `mimeType` and `readDir` in 3.230.0.

### PCL positional arguments (3.249.0-3.254.0)

From 3.251.0, PCL invokes functions that declare `multiArgumentInputs` using positional arguments.

### PCL method calls with plain returns (cli-changelog-part-001)

From 3.233.0, PCL `call(...)` on a method with a plain return type binds to a plain value. Generated Node.js programs await the SDK's `Promise<T>` for these methods in an async entry point.

### PCL interpreter collection functions (2026-09-pulumi-pulumi-release-notes)

From 3.265.0, the PCL interpreter supports `range`, for example `range(3)`, and accepts objects and maps in `length`. Node.js code generated for `length` on a map or object counts its keys.

### Length of a conditional list in PCL (2026-10-pulumi-pulumi-release-notes)

From 3.273.0, PCL accepts a conditional expression with a list branch and a `null` branch as an argument to `length`, as in `length(enabled ? items : null)`.

### Conditional resource references in generated programs (3.248.0)

Generated Python and Node.js programs guard references to PCL resources declared with a boolean `range` so the code type-checks when the resource may be absent.

### Map resource ranges in generated programs (3.248.0)

Generated Python and Node.js programs represent resources declared with a map `range` as collections indexed by the original map keys.

## PCL hidden diff paths

### Input and output paths in PCL hidden diffs (2026-10-pulumi-pulumi-release-notes; 2026-11-pulumi-pulumi-release-notes)

From 3.273.0, PCL resolves `hideDiffs` paths against resource output properties. From 3.274.0, these paths can also name resource input properties.
