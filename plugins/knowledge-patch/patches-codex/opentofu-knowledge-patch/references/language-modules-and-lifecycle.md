# Language, Modules, Providers, and Lifecycle

## Evaluate module configuration and input contracts

### OpenTofu-specific configuration files

Batch attribution: `1.8.0`.

If a directory contains both `network.tofu` and `network.tf`, OpenTofu loads `network.tofu` and ignores `network.tf`. Put the full OpenTofu version of that file in `network.tofu`.

### Early evaluation and sensitive inputs

Batch attribution: `1.8.0`.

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

Batch attribution: `1.8.0`.

Starting in 1.8.3, set `TOFU_ENABLE_STATIC_SENSITIVE=1` to honor the `sensitive` flag on inputs used in module sources, module versions, or backend settings. The 1.8 series warns by default and keeps its prior behavior unless you opt in.

Batch attribution: `1.9.0`.

OpenTofu can prompt for missing input variables needed during early evaluation. Backend configuration and module source expressions that evaluate to sensitive values are rejected.

### Static input contracts

Batch attribution: `1.12.0`.

Set `const = true` on an input variable to require a value compatible with static evaluation.

```hcl
variable "module_source" {
  type    = string
  const   = true
  default = "./modules/network"
}
```

### OpenTofu version constraints

Batch attribution: `1.12.0`.

The `language` configuration block lets modules declare OpenTofu-specific version constraints. Adopt it once the module can require OpenTofu 1.12 or later.

### Prerelease registry module versions

Batch attribution: `1.9.0`.

A registry module's `version` argument accepts a leading `v` on an exact prerelease selection, such as `version = "v1.2.3-beta.1"`.

### Nullable module versions

Batch attribution: `1.10.0`.

A module can use `version = null` to omit the version argument, including when a shared module configuration computes the version expression.

### Module interface deprecations

Batch attribution: `1.10.0`.

Module authors can deprecate individual input variables and output values. Other modules receive a warning when they supply a deprecated input or read a deprecated output. [Module deprecations](https://github.com/opentofu/opentofu/issues/1005)

### Unexpected input object attributes

Batch attribution: `1.11.0`.

OpenTofu warns when an object constructor used to set an input variable contains a key absent from the variable's declared object type.

### Cross-object input validation

Batch attribution: `1.9.0`.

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

### Input validation during destroy

Batch attribution: `1.9.0-update-2`.

Version 1.9.4 fixes destroy failures caused by input variable validation blocks.

### Validation of child modules with provider aliases

Batch attribution: `1.11.0`.

Run `tofu validate` in a child module directory even when the module declares required provider configurations through `configuration_aliases`.

## Select providers and call provider functions

### Iterated provider configurations and indexed selections

Batch attribution: `1.9.0`.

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

Batch attribution: `1.10.0`.

Computed indices in resource `provider` selections and module `providers` mappings are converted to strings. For example, `provider = aws.by_region[count.index]` can select an instance keyed by `"0"`.

Batch attribution: `1.11.0`.

An indexed provider alias is now valid in `.tf.json`. For example, a resource with `for_each` can select its provider with `"provider": "null.some_alias[each.key]"`.

### Configuration-dependent provider functions

Batch attribution: `1.7.0`.

A provider can expose functions based on its configuration. Call them with `provider::<provider_name>::<function_name>(args)`, using the provider's local name.

### Partially unknown provider function arguments

Batch attribution: `1.7.0-update-2`.

Starting in 1.7.5, provider functions honor their parameter's unknown-value handling for partially unknown arguments, such as a list with an element that is only known after apply.

### Provider functions in tests and expressions

Batch attribution: `1.7.0-update-2`.

Provider function calls work in `tofu test` starting in 1.7.1. Version 1.7.2 fixes their evaluation in variable and output expressions.

### Provider functions in dynamic block iteration

Batch attribution: `1.9.0-update-2`.

The 1.9 changelog lists support for provider-defined functions in a `dynamic` block's `for_each` under 1.9.5 (unreleased).

Batch attribution: `1.10.0-update-2`.

On the 1.10 branch, `for_each` in a `dynamic` block can call provider-defined functions starting in 1.10.7.

### Planning with unknown provider configuration values

Batch attribution: `1.11.0-update-2`.

Starting in 1.11.2, `hashicorp/helm` and `hashicorp/kubernetes` can again plan with unknown provider configuration values if the plan can be computed without those values. The same patch removed the automatic `-exclude` hint, so invoke `tofu plan -exclude=ADDRESS` manually if unknown values block planning. [1.11.2 upgrade notes](https://github.com/opentofu/opentofu/blob/v1.11/CHANGELOG.md#1112)

### Provider deferral capability

Batch attribution: `1.11.0-update-2`.

Starting in 1.11.4, OpenTofu stopped advertising `DeferralAllowed` when configuring provider plugins. [Provider configuration change](https://github.com/opentofu/opentofu/pull/3676)

## Import, move, remove, and replace resources

### Loopable imports and dynamic target indices

Batch attribution: `1.7.0`.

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

### Provider-defined import identities

Batch attribution: `1.12.0`.

An `import` block can use `identity = var.resource_identity` to identify an existing object. Supply an object matching the resource type's provider-defined identity schema, and choose exactly one of `identity` and `id`.

### Provider selection during import

Batch attribution: `1.9.0-update-2`.

Version 1.9.1 fixes provider selection during import. Upgrade from 1.9.0 if an import resolves to the wrong provider.

### Expressions in import blocks

Batch attribution: `1.10.0-update-2`.

On the 1.10 branch, use 1.10.10 or later for provider-defined functions in an `import` block's `id` expression. Earlier patches could fail with `BUG: Uninitialized function provider`.

Batch attribution: `1.11.0-update-2`.

On the 1.11 branch, use 1.11.1 or later when `import.for_each` references input variables and 1.11.6 or later when `import.id` calls a provider-defined function. [Import iteration fix](https://github.com/opentofu/opentofu/pull/3564) · [Import function fix](https://github.com/opentofu/opentofu/issues/3803)

### Import blocks during destroy

Batch attribution: `1.9.0`.

`tofu destroy` skips `import` blocks, so they can stay in configuration during teardown.

### Moves between resource types

Batch attribution: `1.10.0`.

A `moved` block can move a managed object to an instance of a different resource type. For supported moves, OpenTofu migrates the saved state to the destination type.

### Resource moves involving provider address changes

Batch attribution: `1.11.0-update-2`.

Version 1.11.12 fixes source provider address handling for explicit `moved` blocks. Use 1.11.13 or later for implicit moves that coincide with provider address changes. [Explicit move fix](https://github.com/opentofu/opentofu/blob/v1.11/CHANGELOG.md#11112) · [Implicit move fix](https://github.com/opentofu/opentofu/pull/4375)

Batch attribution: `1.12.0-update-2`.

On the 1.12 branch, use 1.12.4 or later for explicit `moved` blocks involving provider source address changes. Use 1.12.5 or later for implicit moves that coincide with provider address changes. [Provider address comparison fix](https://github.com/opentofu/opentofu/pull/4280) · [Move request fix](https://github.com/opentofu/opentofu/pull/4355) · [Implicit move fix](https://github.com/opentofu/opentofu/pull/4375)

### Lifecycle and provisioners on removal

Batch attribution: `1.10.0`.

A `removed` block can contain `lifecycle` and `provisioner` blocks. Use `lifecycle { destroy = false }` to leave the object in place, or attach a destroy-time provisioner when the removal needs cleanup.

### Conditional resources and modules with `enabled`

Batch attribution: `1.11.0`.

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

Batch attribution: `1.11.0-update-2`.

Version 1.11.1 fixes serialization of `lifecycle.enabled` in saved plans. Use a non-ephemeral value for the condition. [Saved-plan fix](https://github.com/opentofu/opentofu/pull/3566) · [Ephemeral value restriction](https://github.com/opentofu/opentofu/pull/4220)

### Expressions in destruction protection

Batch attribution: `1.12.0`.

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

### Forget resources during destruction and evaluate destroy expressions

Batch attribution: `1.12.0`.

Set `lifecycle { destroy = false }` on a managed resource to remove it from state and keep the remote object when a plan would destroy it. Use 1.12.4 or later to save a plan that replaces a resource with this setting.

Batch attribution: `2026-10-opentofu-opentofu-release-notes`.

Use 1.12.8 or later on the 1.12 branch, or 1.13.2 or later on the 1.13 branch, when a `lifecycle.destroy` expression contains references. Earlier patches could crash while evaluating the expression. [Lifecycle fix](https://github.com/opentofu/opentofu/pull/4648)

### Replacement propagation

Batch attribution: `1.12.0`.

`replace_triggered_by` now triggers replacement when a referenced resource is itself replaced. Validation and planning check that referenced attributes exist, and 1.12.1 fixes a validation regression introduced in 1.12.0.

### Replacement ordering with refresh disabled

Batch attribution: `1.9.0`.

`tofu plan -refresh=false` now honors changes to `create_before_destroy` for resources that require replacement.

### Unknown dynamic blocks in plans

Batch attribution: `1.9.0-update-2`.

Starting in 1.9.0, the `tofu plan` change description includes information about blocks generated by a `dynamic` block even when its `for_each` value is unknown.

## Handle ephemeral and sensitive values

### Ephemeral values and write-only attributes

Batch attribution: `1.11.0`.

Mark input variables and child module outputs with `ephemeral = true` to keep their values out of state snapshots and saved plans. With a provider that supports them, use `ephemeral` resource blocks for temporary credentials or connections used by providers or provisioners, and pass transient secrets to write-only arguments on managed resources.

```hcl
variable "session_token" {
  type      = string
  ephemeral = true
}
```

### Ephemeral values in instance counts

Batch attribution: `1.12.0-update-2`.

Use a non-ephemeral value for `count`. Supply the instance count separately if the configuration also takes an ephemeral input. [Count validation](https://github.com/opentofu/opentofu/pull/3924)

### Ephemeral resources in saved plans

Batch attribution: `1.12.0-update-2`.

Saved plans now omit ephemeral resource entries themselves. [Saved-plan change](https://github.com/opentofu/opentofu/pull/3897)

### Ephemeral outputs during apply

Batch attribution: `2026-10-opentofu-opentofu-release-notes`.

Starting in 1.13.1, OpenTofu always reevaluates ephemeral outputs during apply, so consumers receive the value computed in that phase. [Ephemeral output fix](https://github.com/opentofu/opentofu/issues/4582)

### Sensitive and nonsensitive inputs

Batch attribution: `1.7.0`.

`nonsensitive(x)` accepts both sensitive and nonsensitive values, so modules can apply it to inputs whose sensitivity varies.

### Sensitivity checks on unknown values

Batch attribution: `1.11.0`.

`issensitive(x)` returns an unknown result when `x` is unknown. If the result controls `count` or `for_each`, base that decision on values known during planning.

### Null comparisons with sensitive attributes

Batch attribution: `1.12.0`.

For a complex value, `x == null` is sensitive only when the entire value is marked sensitive. For example, `enabled = !(var.settings == null)` can test an object containing a sensitive attribute when the object itself is unmarked.

### Sensitive input validation

Batch attribution: `1.8.0`.

Starting in 1.8.7, diagnostics for sensitive input variable validation redact the sensitive value.

### Sensitive attribute change detection

Batch attribution: `1.8.0-update-2`, `1.9.0-update-2`.

Version 1.8.10 corrects erroneous change detection involving sensitive resource attributes. Regenerate affected plans on 1.8.10 or later. On the 1.9 branch, if an earlier patch reports spurious changes to sensitive resource attributes, regenerate the plan on 1.9.2 or later.

## Use templates, encoding, and collection functions

### Rendering a template from a string

Batch attribution: `1.7.0`.

`templatestring(var.template, { name = "world" })` renders the template text in `var.template` with `name` available to the template.

### Recursive template files and sensitive paths

Batch attribution: `1.7.0`.

A template rendered by `templatefile` can call `templatefile` again, with a default call depth limit of 1024.

Batch attribution: `1.9.0-update-2`.

Starting in 1.9.0, `templatefile` accepts filenames derived from sensitive values without crashing.

### Decoding functions

Batch attribution: `1.7.0`.

`base64gunzip(base64gzip("hello"))` returns the decompressed string `"hello"`. `urldecode("hello%20world")` returns `"hello world"`.

### Sensitive base64 decoding errors

Batch attribution: `1.10.0-update-2`.

Starting in 1.10.0, `base64gunzip` protects sensitive inputs from disclosure in base64 decoding errors.

### Changed `base64gzip` output

Batch attribution: `2026-09-opentofu-opentofu-release-notes`.

In 1.13, `base64gzip` can produce a different encoded string for the same input. Compare decompressed content with `base64gunzip` when tests only need to check the payload.

### Plan timestamp during validation

Batch attribution: `1.7.0-update-2`.

Starting in 1.7.8, `plantimestamp()` is unknown during `tofu validate`. Checks that need the actual timestamp can evaluate it during planning.

### YAML scalar decoding and merge sequences

Batch attribution: `1.9.0`.

`yamldecode("+")` now returns the string `"+"`. Numeric scalar interpretation follows YAML 1.2.

Batch attribution: `1.12.0`.

`yamldecode` accepts a sequence of mappings under the merge key, as in `yamldecode("<<: [{region: west}, {tier: dev}]")`.

### Short-circuit logical operators

Batch attribution: `1.10.0`.

`&&` and `||` can skip the right operand when the left operand determines the result. For example, `var.settings != null && var.settings.enabled` can guard access to an attribute of a nullable object.

### Negative indices in element

Batch attribution: `1.10.0`.

`element(["a", "b", "c"], -1)` returns `"c"`. Negative indices wrap backward through the sequence.

### Built-in provider serialization functions

Batch attribution: `1.10.0`.

The built-in `terraform` provider can encode and decode `.tfvars` data and serialize a value as OpenTofu expression syntax. [Serialization functions](https://github.com/opentofu/opentofu/pull/2306)

### Long Unicode property names

Batch attribution: `1.11.0`.

`regex` and `regexall` accept long Unicode general category names in `\p` and `\P` escapes. For example, `regex("\\p{Letter}+", "123abc")` returns `"abc"`.

### Escaped glob metacharacters

Batch attribution: `1.11.0`.

`fileset(path.module, "report\\[1\\].txt")` can match the literal filename `report[1].txt`.

## Supply planner hints

### Plan-time hints

Batch attribution: `2026-09-opentofu-opentofu-release-notes`.

OpenTofu 1.13 adds functions that let module authors supply facts the planner cannot infer on its own, reducing unknowns in plans.
