# Language, modules, and lifecycle

## Configuration files, static evaluation, and module sources

### OpenTofu-specific configuration files (1.8.0)

If a directory contains both `network.tofu` and `network.tf`, OpenTofu loads `network.tofu` and ignores `network.tf`. Put the full OpenTofu version of that file in `network.tofu`.

### Early evaluation for module and backend settings (1.8.0)

Module sources, registry module versions, and backend settings can use input variables and locals. The values must be available during `tofu init`, before resources, data sources, or provider-defined functions can be evaluated.

```hcl
variable "environment" {
  default = "dev"
}

locals {
  network_source = "./modules/${var.environment}/network"
}

terraform {
  backend "local" {
    path = "state/${var.environment}.tfstate"
  }
}

module "network" {
  source = local.network_source
}
```

### Sensitive inputs during early evaluation (1.8.0)

Starting in 1.8.3, set `TOFU_ENABLE_STATIC_SENSITIVE=1` to honor the `sensitive` flag on inputs used in module sources, module versions, or backend settings. The 1.8 series warns by default and keeps its prior behavior unless you opt in.

### Early evaluation inputs (1.9.0)

OpenTofu can prompt for missing input variables needed during early evaluation. Backend configuration and module source expressions that evaluate to sensitive values are rejected.

### Static input contracts (1.12.0)

Set `const = true` on an input variable to require a value compatible with static evaluation.

```hcl
variable "module_source" {
  type    = string
  const   = true
  default = "./modules/network"
}
```

### Prerelease registry module versions (1.9.0)

A registry module's `version` argument accepts a leading `v` on an exact prerelease selection, such as `version = "v1.2.3-beta.1"`.

### Nullable module versions (1.10.0)

A module can use `version = null` to omit the version argument, including when a shared module configuration computes the version expression.

### OpenTofu version constraints (1.12.0)

The `language` configuration block lets modules declare OpenTofu-specific version constraints. Adopt it once the module can require OpenTofu 1.12 or later.

## Provider instances, functions, and planning

### Iterated provider configurations (1.9.0)

Set `for_each` on an aliased provider configuration to create an instance per key. A resource can select the corresponding provider instance with `provider = aws.by_region[each.key]`.

```hcl
locals {
  regions = toset(["us-east-1", "us-west-2"])
}

provider "aws" {
  alias    = "by_region"
  for_each = local.regions
  region   = each.key
}

resource "aws_ssm_parameter" "environment" {
  for_each = local.regions
  provider = aws.by_region[each.key]
  name     = "/example/environment"
  type     = "String"
  value    = "dev"
}
```

### Provider instance key conversion (1.10.0)

Computed indices in resource `provider` selections and module `providers` mappings are converted to strings. For example, `provider = aws.by_region[count.index]` can select an instance keyed by `"0"`.

### Indexed provider references in JSON (1.11.0)

An indexed provider alias is now valid in `.tf.json`. For example, a resource with `for_each` can select its provider with `"provider": "null.some_alias[each.key]"`.

### Configuration-dependent provider functions (1.7.0)

A provider can expose functions based on its configuration. Call them with `provider::<provider_name>::<function_name>(args)`, using the provider's local name.

### Partially unknown provider function arguments (1.7.0-update-2)

Starting in 1.7.5, provider functions honor their parameter's unknown-value handling for partially unknown arguments, such as a list with an element that is only known after apply.

### Provider functions in tests and expressions (1.7.0-update-2)

Provider function calls work in `tofu test` starting in 1.7.1. Version 1.7.2 fixes their evaluation in variable and output expressions.

### Provider functions in dynamic block iteration (1.9.0-update-2; 1.10.0-update-2)

The 1.9 changelog lists support for provider-defined functions in a `dynamic` block's `for_each` under 1.9.5 (unreleased).

On the 1.10 branch, `for_each` in a `dynamic` block can call provider-defined functions starting in 1.10.7.

### Planning with unknown provider configuration values (1.11.0-update-2)

Starting in 1.11.2, `hashicorp/helm` and `hashicorp/kubernetes` can again plan with unknown provider configuration values if the plan can be computed without those values. The same patch removed the automatic `-exclude` hint, so invoke `tofu plan -exclude=ADDRESS` manually if unknown values block planning. [1.11.2 upgrade notes](https://github.com/opentofu/opentofu/blob/v1.11/CHANGELOG.md#1112)

### Provider deferral capability (1.11.0-update-2)

Starting in 1.11.4, OpenTofu stopped advertising `DeferralAllowed` when configuring provider plugins. [Provider configuration change](https://github.com/opentofu/opentofu/pull/3676)

## Input validation and sensitivity

### Cross-object input validation (1.9.0)

A variable's `validation` block can refer to other inputs, locals, and data sources. It can also call provider-defined functions.

```hcl
variable "allowed_regions" {
  default = ["us-east-1", "us-west-2"]
}

variable "region" {
  type = string
  validation {
    condition     = contains(var.allowed_regions, var.region)
    error_message = "Choose a region from allowed_regions."
  }
}
```

### Input validation during destroy (1.9.0-update-2)

Version 1.9.4 fixes destroy failures caused by input variable validation blocks.

### Sensitive input validation (1.8.0)

Starting in 1.8.7, diagnostics for sensitive input variable validation redact the sensitive value.

### Unexpected input object attributes (1.11.0)

OpenTofu warns when an object constructor used to set an input variable contains a key absent from the variable's declared object type.

### Validation of child modules with provider aliases (1.11.0)

Run `tofu validate` in a child module directory even when the module declares required provider configurations through `configuration_aliases`.

### Sensitive and nonsensitive inputs (1.7.0)

`nonsensitive(x)` accepts both sensitive and nonsensitive values, so modules can apply it to inputs whose sensitivity varies.

### Sensitivity checks on unknown values (1.11.0)

`issensitive(x)` returns an unknown result when `x` is unknown. If the result controls `count` or `for_each`, base that decision on values known during planning.

### Null comparisons with sensitive attributes (1.12.0)

For a complex value, `x == null` is sensitive only when the entire value is marked sensitive. For example, `enabled = !(var.settings == null)` can test an object containing a sensitive attribute when the object itself is unmarked.

### Sensitive attribute change detection (1.8.0-update-2; 1.9.0-update-2)

Version 1.8.10 corrects erroneous change detection involving sensitive resource attributes. Regenerate affected plans on 1.8.10 or later. If an earlier 1.9 patch reports spurious changes to sensitive resource attributes, regenerate the plan on 1.9.2 or later.

## Templates, encodings, expressions, and built-in functions

### Rendering a template from a string (1.7.0)

`templatestring(var.template, { name = "world" })` renders the template text in `var.template` with `name` available to the template.

### Recursive template files (1.7.0)

A template rendered by `templatefile` can call `templatefile` again, with a default call depth limit of 1024.

### Sensitive template paths (1.9.0-update-2)

Starting in 1.9.0, `templatefile` accepts filenames derived from sensitive values without crashing.

### Decoding functions (1.7.0)

`base64gunzip(base64gzip("hello"))` returns the decompressed string `"hello"`. `urldecode("hello%20world")` returns `"hello world"`.

### Sensitive base64 decoding errors (1.10.0-update-2)

Starting in 1.10.0, `base64gunzip` protects sensitive inputs from disclosure in base64 decoding errors.

### Changed `base64gzip` output (2026-09-opentofu-opentofu-release-notes)

In 1.13, `base64gzip` can produce a different encoded string for the same input. Compare decompressed content with `base64gunzip` when tests only need to check the payload.

### YAML scalar decoding (1.9.0)

`yamldecode("+")` now returns the string `"+"`. Numeric scalar interpretation follows YAML 1.2.

### YAML merge sequences (1.12.0)

`yamldecode` accepts a sequence of mappings under the merge key, as in `yamldecode("<<: [{region: west}, {tier: dev}]")`.

### Short-circuit logical operators (1.10.0)

`&&` and `||` can skip the right operand when the left operand determines the result. For example, `var.settings != null && var.settings.enabled` can guard access to an attribute of a nullable object.

### Negative indices in element (1.10.0)

`element(["a", "b", "c"], -1)` returns `"c"`. Negative indices wrap backward through the sequence.

### Built-in provider serialization functions (1.10.0)

The built-in `terraform` provider can encode and decode `.tfvars` data and serialize a value as OpenTofu expression syntax. [Serialization functions](https://github.com/opentofu/opentofu/pull/2306)

### Long Unicode property names (1.11.0)

`regex` and `regexall` accept long Unicode general category names in `\p` and `\P` escapes. For example, `regex("\\p{Letter}+", "123abc")` returns `"abc"`.

### Escaped glob metacharacters (1.11.0)

`fileset(path.module, "report\\[1\\].txt")` can match the literal filename `report[1].txt`.

### Plan timestamp during validation (1.7.0-update-2)

Starting in 1.7.8, `plantimestamp()` is unknown during `tofu validate`. Checks that need the actual timestamp can evaluate it during planning.

## Importing existing resources

### Loopable imports and dynamic target indices (1.7.0)

Use `for_each` in an `import` block to import multiple instances. Index keys in `to` can use expressions, including variables, locals, conditionals, and resource or data source references.

```hcl
locals {
  buckets = { audit = "example-existing-audit-bucket" }
}

resource "aws_s3_bucket" "existing" {
  for_each = local.buckets
  bucket   = each.value
}

import {
  for_each = local.buckets
  to       = aws_s3_bucket.existing[each.key]
  id       = each.value
}
```

### Provider selection during import (1.9.0-update-2)

Version 1.9.1 fixes provider selection during import. Upgrade from 1.9.0 if an import resolves to the wrong provider.

### Expressions and provider functions in import blocks (1.10.0-update-2; 1.11.0-update-2)

On the 1.10 branch, use 1.10.10 or later for provider-defined functions in an `import` block's `id` expression. Earlier patches could fail with `BUG: Uninitialized function provider`.

On the 1.11 branch, use 1.11.1 or later when `import.for_each` references input variables and 1.11.6 or later when `import.id` calls a provider-defined function. [Import iteration fix](https://github.com/opentofu/opentofu/pull/3564) · [Import function fix](https://github.com/opentofu/opentofu/issues/3803)

### Provider-defined import identities (1.12.0)

An `import` block can use `identity = var.resource_identity` to identify an existing object. Supply an object matching the resource type's provider-defined identity schema, and choose exactly one of `identity` and `id`.

### Import blocks during destroy (1.9.0)

`tofu destroy` skips `import` blocks, so they can stay in configuration during teardown.

## Lifecycle conditions, replacement, moves, and removal

### Conditional resources and modules with enabled (1.11.0; 1.11.0-update-2)

Set `enabled` inside `lifecycle` to choose between zero and one instances while keeping the unindexed address when enabled. Guard references with the same condition when the object can be absent. Starting in 1.11.4, a module call using `enabled` is rejected if the child module defines its own provider configurations.

```hcl
variable "create_marker" {
  type    = bool
  default = false
}

resource "terraform_data" "marker" {
  lifecycle { enabled = var.create_marker }
}
```

Version 1.11.1 fixes serialization of `lifecycle.enabled` in saved plans. Use a non-ephemeral value for the condition. [Saved-plan fix](https://github.com/opentofu/opentofu/pull/3566) · [Ephemeral value restriction](https://github.com/opentofu/opentofu/pull/4220)

### Expressions in destruction protection (1.12.0)

A managed resource's `lifecycle.prevent_destroy` can reference values in the same module, including input variables.

```hcl
variable "protect_marker" {
  type    = bool
  default = true
}

resource "terraform_data" "marker" {
  lifecycle { prevent_destroy = var.protect_marker }
}
```

### Forgetting resources during destruction (1.12.0; 2026-10-opentofu-opentofu-release-notes)

Set `lifecycle { destroy = false }` on a managed resource to remove it from state and keep the remote object when a plan would destroy it. Use 1.12.4 or later to save a plan that replaces a resource with this setting.

Use 1.12.8 or later on the 1.12 branch, or 1.13.2 or later on the 1.13 branch, when a `lifecycle.destroy` expression contains references. Earlier patches could crash while evaluating the expression. [Lifecycle fix](https://github.com/opentofu/opentofu/pull/4648)

### Replacement propagation (1.12.0)

`replace_triggered_by` now triggers replacement when a referenced resource is itself replaced. Validation and planning check that referenced attributes exist, and 1.12.1 fixes a validation regression introduced in 1.12.0.

### Replacement ordering with refresh disabled (1.9.0)

`tofu plan -refresh=false` now honors changes to `create_before_destroy` for resources that require replacement.

### Moves between resource types (1.10.0)

A `moved` block can move a managed object to an instance of a different resource type. For supported moves, OpenTofu migrates the saved state to the destination type.

### Resource moves involving provider address changes (1.11.0-update-2; 1.12.0-update-2)

For explicit `moved` blocks involving provider source address changes, version 1.11.12 fixes source provider address handling; on the 1.12 branch, use 1.12.4 or later. For implicit moves that coincide with provider address changes, use 1.11.13 or later on the 1.11 branch, or 1.12.5 or later on the 1.12 branch. [1.11 explicit move fix](https://github.com/opentofu/opentofu/blob/v1.11/CHANGELOG.md#11112) · [Provider address comparison fix](https://github.com/opentofu/opentofu/pull/4280) · [Move request fix](https://github.com/opentofu/opentofu/pull/4355) · [Implicit move fix](https://github.com/opentofu/opentofu/pull/4375)

### Lifecycle and provisioners on removal (1.10.0)

A `removed` block can contain `lifecycle` and `provisioner` blocks. Use `lifecycle { destroy = false }` to leave the object in place, or attach a destroy-time provisioner when the removal needs cleanup.

## Ephemeral values and saved plans

### Ephemeral values and write-only attributes (1.11.0)

Mark input variables and child module outputs with `ephemeral = true` to keep their values out of state snapshots and saved plans. With a provider that supports them, use `ephemeral` resource blocks for temporary credentials or connections used by providers or provisioners, and pass transient secrets to write-only arguments on managed resources.

```hcl
variable "session_token" {
  type      = string
  ephemeral = true
}
```

### Ephemeral values in instance counts (1.12.0-update-2)

Use a non-ephemeral value for `count`. Supply the instance count separately if the configuration also takes an ephemeral input. [Count validation](https://github.com/opentofu/opentofu/pull/3924)

### Ephemeral resources in saved plans (1.12.0-update-2)

Saved plans now omit ephemeral resource entries themselves. [Saved-plan change](https://github.com/opentofu/opentofu/pull/3897)

### Ephemeral outputs during apply (2026-10-opentofu-opentofu-release-notes)

Starting in 1.13.1, OpenTofu always reevaluates ephemeral outputs during apply, so consumers receive the value computed in that phase. [Ephemeral output fix](https://github.com/opentofu/opentofu/issues/4582)

## Module and provider-schema deprecations

### Module interface deprecations (1.10.0)

Module authors can deprecate individual input variables and output values. Other modules receive a warning when they supply a deprecated input or read a deprecated output. [Module deprecations](https://github.com/opentofu/opentofu/issues/1005)

### Provider-schema deprecation warnings (1.12.0)

References to resource attributes or blocks marked deprecated in the provider schema now emit warnings. The `-deprecation` option controls these diagnostics.

## Plan-time hints and experimental language features

### Plan-time hints (2026-09-opentofu-opentofu-release-notes)

OpenTofu 1.13 adds functions that let module authors supply facts the planner cannot infer on its own, reducing unknowns in plans.

### Experimental symbol libraries in modules and saved plans (2026-09-opentofu-opentofu-release-notes; 2026-10-opentofu-opentofu-release-notes; 2026-11-opentofu-opentofu-release-notes)

Symbol libraries are an experimental design for sharing values, functions, and type aliases. The design uses the same source types as modules.

Create saved plans that use symbol libraries with 1.13.2 or later. These versions store the libraries in the plan file so they are available when the plan is applied. [Saved-plan fix](https://github.com/opentofu/opentofu/pull/4734)

OpenTofu 1.13.10 enables planning when modules use symbol libraries and fixes a crash when a symbol library is uninitialized. [Module planning fix](https://github.com/opentofu/opentofu/pull/4816) · [Initialization fix](https://github.com/opentofu/opentofu/pull/4861)

### Built-in linting experiment (2026-09-opentofu-opentofu-release-notes)

OpenTofu 1.13 includes early experimental support for built-in linting.
