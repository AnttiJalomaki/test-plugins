# Language, Values, Modules, and Providers

## Module sources, static inputs, and configuration files

### OpenTofu: OpenTofu-specific configuration files

Attribution: `opentofu-1.8.0`.

When `main.tofu` and `main.tf` share a directory, OpenTofu loads `main.tofu` and skips the entire `main.tf` file. Put any declarations OpenTofu still needs in `main.tofu` or a different configuration file.

### OpenTofu: Early evaluation for module and backend settings

Attribution: `opentofu-1.8.0`.

Module `source` and registry `version` arguments, along with backend settings, can use input variables and locals. These expressions must resolve during initialization, before resource, data source, and child module outputs are available. This example uses a child module at `./modules/network`.

```hcl
variable "state_path" {
  default = "network.tfstate"
}

locals {
  network_source = "./modules/network"
}

terraform {
  backend "local" {
    path = var.state_path
  }
}

module "network" {
  source = local.network_source
}
```

### OpenTofu: Sensitive inputs during early evaluation

Attribution: `opentofu-1.8.0`.

Starting in 1.8.3, set `TOFU_ENABLE_STATIC_SENSITIVE=1` to honor `sensitive = true` for variables used in module sources, module versions, and backend settings. The 1.8 defaults retain the previous behavior and emit a warning, while 1.9.0 enables sensitivity for these uses by default.

### OpenTofu: Prompts for early inputs

Attribution: `opentofu-1.9.0`.

`tofu init` can prompt for missing input variables needed to evaluate backend settings or resolve module sources and versions.

### Terraform: Module sources and versions from inputs

Attribution: `terraform-1.15.0`.

Module `source` and registry `version` accept expressions using input variables declared with `const = true` and locals that can be resolved during initialization. Supply those inputs to `terraform init` with `-var` or `-var-file`. Starting in 1.15.5, a dynamic `version` expression can evaluate to `null` to omit the constraint.

```hcl
variable "network_source" {
  type  = string
  const = true
}

module "network" {
  source = var.network_source
}
```

```sh
terraform init -var='network_source=./modules/network'
```

### OpenTofu: Static input contracts

Attribution: `opentofu-1.12.0`.

Set `const = true` on an input variable to require a value compatible with static evaluation. Use this for module inputs that must be resolved during initialization, such as a module source.

```hcl
variable "module_source" {
  type  = string
  const = true
}
```

### OpenTofu: OpenTofu version constraints

Attribution: `opentofu-1.12.0`.

The `language` block can express version constraints specific to OpenTofu. Adopt it when the module can require OpenTofu 1.12.0 or later.

### Terraform: Slashes in Git module refs

Attribution: `terraform-1.10.0`.

Module sources on `github.com` can use refs such as `?ref=feature/network`. Terraform keeps the unencoded slash in the ref.

### OpenTofu: Prefixed module prerelease versions

Attribution: `opentofu-1.9.0`.

A registry module's `version` argument accepts a leading `v` on prerelease selections, as in `version = "v1.2.0-beta.1"`.

### OpenTofu: Modules from OCI registries

Attribution: `opentofu-1.10.0`.

Use an `oci:` source address to install a module package published to an OCI registry. For example, set `source = "oci://registry.example.com/modules/network:1.2.0"` in a `module` block.

### OpenTofu: Nullable module versions

Attribution: `opentofu-1.10.0`.

Setting `version = null` in a `module` block omits the version argument. This lets a static expression leave the version unset.

### Terraform: Child-module block diagnostics

Attribution: `terraform-1.15.0-update-2`.

Starting in Terraform 1.15.9, `terraform validate` reports errors or warnings for invalid `list`, `import`, `backend`, and `cloud` blocks in child modules.

### OpenTofu: Dependencies on modules with checks

Attribution: `opentofu-1.12.0`.

A module call can declare `depends_on` even when the called module contains `check` blocks.

## Provider selection, requirements, and schemas

### OpenTofu: Iterated provider configurations

Attribution: `opentofu-1.9.0`.

Use `for_each` on an aliased provider block to configure one provider instance per key. A resource can select an instance by indexing the provider alias in its `provider` argument.

```hcl
locals {
  regions = toset(["us-east-1", "us-west-2"])
}

provider "aws" {
  alias    = "by_region"
  for_each = local.regions
  region   = each.key
}

resource "aws_vpc" "regional" {
  for_each   = local.regions
  provider   = aws.by_region[each.key]
  cidr_block = "10.0.0.0/16"
}
```

### OpenTofu: Dynamic provider instance keys

Attribution: `opentofu-1.10.0`.

OpenTofu converts dynamic provider instance keys to strings in resource `provider` and module `providers` arguments. For example, a numeric selector of `1` addresses the provider instance keyed by `"1"`.

### Terraform: Prerelease provider exclusions

Attribution: `terraform-1.9.0`.

During `terraform init`, an exclusion such as `!= 1.2.0-beta.1` takes precedence over an exact requirement for the same provider prerelease.

### Terraform: Provider requirements from state

Attribution: `terraform-1.9.0`.

Starting in 1.9.8, `terraform plan` validates provider requirements from state as well as configuration. This also covers providers still referenced by state after their resources leave the configuration.

### Terraform: Underscores in provider namespaces

Attribution: `terraform-1.16.0`.

Provider source addresses can use underscores in the namespace, as in `registry.example.com/team_ops/example`.

### Terraform: Dynamic provider requirements

Attribution: `2026-10-hashicorp-terraform-release-notes`.

Terraform 1.17.0 supports input variables and locals in `required_providers`. For example, a provider's version constraint can reference a local value.

```hcl
locals {
  random_version = "~> 3.7"
}

terraform {
  required_providers {
    random = {
      version = local.random_version
    }
  }
}
```

### Terraform: Provider private data across plan and apply

Attribution: `terraform-1.16.0`.

Terraform retains private data returned by a provider during planning so the provider can use it during apply.

### Terraform: Computed nested provider blocks

Attribution: `terraform-1.16.0`.

Providers can define nested blocks as computed values in their schemas.

### Terraform: Provider deprecation warnings

Attribution: `terraform-1.15.0-update-2`.

Terraform 1.15.0 detects more uses of deprecated resource attributes and blocks. Warnings include provider-supplied deprecation messages for resources, blocks, and attributes.

### OpenTofu: Validating child modules with provider aliases

Attribution: `opentofu-1.11.0`.

`tofu validate` can validate a child module directly when it declares additional provider configurations through `configuration_aliases`.

## Module interfaces and input validation

### OpenTofu: Deprecated module inputs and outputs

Attribution: `opentofu-1.10.0`.

Set `deprecated` to a message on a `variable` or `output` block. OpenTofu warns when another module supplies the deprecated input or reads the deprecated output.

```hcl
variable "legacy_name" {
  type       = string
  default    = null
  deprecated = "Use name instead."
}
```

### Terraform: Deprecation warnings for module inputs and outputs

Attribution: `terraform-1.15.0`.

Set `deprecated = "Use name instead."` in a Terraform `variable` or `output` block. Terraform warns when a caller supplies the input or reads the output. For scripts, `terraform output -raw` suppresses warnings starting in 1.15.1 and `terraform output -json` does so starting in 1.15.2.

### Terraform: Output type constraints

Attribution: `terraform-1.15.0`.

Declare `type` on an output to enforce a type at the module boundary.

```hcl
output "ports" {
  type  = list(number)
  value = [80, 443]
}
```

### Terraform: Inline type conversion

Attribution: `terraform-1.15.0`.

Use `convert(value, type_constraint)` to convert a value within an expression. For example, `convert(["80", "443"], list(number))` yields a list of numbers.

### Terraform: Deprecated attributes in child module outputs

Attribution: `terraform-1.16.0`.

Terraform no longer warns about deprecated nested attributes in a child module output when those attributes are unreferenced.

### Terraform: Input validation against data source results

Attribution: `terraform-1.9.0-guide`.

Terraform 1.9 lets an input variable's validation condition use a data source result. Use it to validate an input against values looked up by the provider.

```hcl
data "aws_ec2_instance_types" "arm64" {
  filter {
    name   = "processor-info.supported-architecture"
    values = ["arm64"]
  }
}

variable "instance_type" {
  type = string

  validation {
    condition     = contains(data.aws_ec2_instance_types.arm64.instance_types, var.instance_type)
    error_message = "Choose an ARM64 instance type."
  }
}
```

### OpenTofu: References in input validation

Attribution: `opentofu-1.9.0`.

An input variable's `validation` can reference other inputs and data sources. For example, use `condition = contains(var.allowed_regions, var.region)` in the validation for `region` when `allowed_regions` is a list of permitted values. OpenTofu 1.9.4 fixes variable validation interfering with destroy operations.

### Terraform: Deferred validation messages

Attribution: `terraform-1.10.0`.

A variable validation rule can pass `terraform validate` with an unknown `error_message`. Terraform can finish evaluating the rule during planning when the message becomes available.

### Terraform: Input validation during destroy planning

Attribution: `terraform-1.9.0`.

Terraform 1.9.4 skips unnecessary input variable validations during destroy planning, avoiding failures when the starting state is incomplete.

### OpenTofu: Extra fields in object inputs

Attribution: `opentofu-1.11.0`.

An object literal passed as an input variable now produces a warning if it includes an attribute absent from the variable's declared object type.

### Terraform: Validation of values carrying multiple marks

Attribution: `2026-09-hashicorp-terraform-release-notes`.

Terraform 1.16.3 fixes false validation failures when a value carries more than one mark.

### Terraform: Undeclared variables from the cloud backend

Attribution: `terraform-1.15.0-update-2`.

Starting in Terraform 1.15.1, Terraform ignores input values from the cloud backend when the configuration has no corresponding variable declaration.

## Sensitivity and value marks

### Terraform: `nonsensitive` accepts non-sensitive values

Attribution: `terraform-1.7.0`.

`nonsensitive(value)` now returns an already non-sensitive value unchanged, so the same expression can handle inputs whose sensitivity varies.

### Terraform: Sensitivity tracking in state and plans

Attribution: `terraform-1.8.0`.

Terraform 1.8 tracks sensitive values more accurately across state and plans, avoiding some proposed updates with no visible attribute changes.

### Terraform: Converting unknown maps to objects

Attribution: `terraform-1.8.0`.

An unknown map can convert to an object even when the map's element type differs from the type of an optional object attribute. Terraform needs the map's keys to know which elements must convert to object attributes.

### Terraform: Sensitivity across conditional branches

Attribution: `terraform-1.10.0`.

A conditional combines marks from its condition and both result branches, so `var.use_secret ? var.secret : "public"` can be sensitive even when it selects `"public"`. Plan-time `issensitive` also handles values whose sensitivity becomes known only during apply.

### OpenTofu: Sensitive values in validation diagnostics

Attribution: `opentofu-1.8.0`.

OpenTofu 1.8.7 fixes disclosure of sensitive input values in variable validation errors.

### Terraform: Sensitivity on nested module outputs

Attribution: `terraform-1.13.0`.

Terraform 1.13.0 fixes cases where nested module outputs declared with `sensitive = true` lost their sensitivity marking.

### Terraform: Sensitive inputs in apply diagnostics

Attribution: `terraform-1.13.0`.

Terraform 1.13.2 redacts sensitive input values in diagnostics about values that changed between plan and apply.

### Terraform: Value metadata in variable validation

Attribution: `terraform-1.13.0`.

Terraform 1.13.3 preserves sensitivity and ephemerality when evaluating input variable validation conditions.

### OpenTofu: Sensitivity of unknown values

Attribution: `opentofu-1.11.0`.

`issensitive` now returns an unknown result for an unknown argument. Base `count` or `for_each` on a value known at plan time if those arguments previously depended on the sensitivity of an unknown value.

### Terraform: Null comparisons with marked values

Attribution: `terraform-1.15.0`.

A comparison such as `value == null` uses only the marks on the container itself. A container without a sensitivity mark can contain a sensitive element and still produce a non-sensitive result.

## Ephemeral values and write-only arguments

### Terraform: Ephemeral resource lifetime

Attribution: `terraform-1.10.0`.

Terraform reads ephemeral resources anew in each evaluation phase. Their values stay out of saved plans and state. Terraform 1.10.4 fixes a crash when evaluating an ephemeral result in `terraform console`.

### Terraform: Removing ephemeral values from an expression

Attribution: `terraform-1.10.0`.

Input variables and child-module outputs can declare `ephemeral = true`. Use `ephemeralasnull` to replace ephemeral parts of a value with ordinary nulls while preserving its type and non-ephemeral parts.

```hcl
variable "session_token" {
  type      = string
  ephemeral = true
}

locals {
  plan_metadata = ephemeralasnull({ token = var.session_token, purpose = "deploy" })
}
```

### Terraform: Ephemeral Secrets Manager credentials for a provider

Attribution: `terraform-1.10.0-guide`.

For an existing RDS instance with its master credentials in Secrets Manager, fetch the secret with `ephemeral "aws_secretsmanager_secret_version"` and decode its `secret_string` in a local. The PostgreSQL provider can consume the resulting username and password directly.

```hcl
provider "aws" {
  region = "eu-west-2"
}

data "aws_db_instance" "example" {
  db_instance_identifier = "testdbinstance"
}

ephemeral "aws_secretsmanager_secret_version" "db_master" {
  secret_id = data.aws_db_instance.example.master_user_secret[0].secret_arn
}

locals {
  credentials = jsondecode(ephemeral.aws_secretsmanager_secret_version.db_master.secret_string)
}

provider "postgresql" {
  host     = data.aws_db_instance.example.address
  port     = data.aws_db_instance.example.port
  username = local.credentials.username
  password = local.credentials.password
}

resource "postgresql_database" "example" {
  name = "new_db"
}
```

### Terraform: Provider-specific ephemeral resource types

Attribution: `terraform-1.10.0-guide`.

Use a provider version that exposes the ephemeral type. At Terraform 1.10's release, available types included `aws_lambda_invocation`, `azurerm_key_vault_secret`, `azurerm_key_vault_certificate`, `kubernetes_token_request`, and `kubernetes_certificate_signing_request`.

### Terraform: Detecting apply in ephemeral expressions

Attribution: `terraform-1.10.0-guide`.

The ephemeral Boolean `terraform.applying` is `true` during apply and `false` during planning. Use it in an ephemeral context when the value needs to vary between phases.

```hcl
locals {
  phase = terraform.applying ? "apply" : "plan"
}
```

### Terraform: Managed-resource write-only arguments

Attribution: `terraform-1.11.0-guide`.

A provider-defined write-only argument accepts either an ephemeral or an ordinary value, which Terraform sends to the provider during operations and omits from saved plans and state. Increment the provider's separate version argument, when available, to make the rotation visible in the plan and trigger the update.

### Terraform: Store and rotate a generated database password

Attribution: `terraform-1.11.0-guide`.

Store the generated password through `secret_string_wo`, retrieve it ephemerally for `password_wo`, and use the same stored version to rotate both writes. When the read's secret ID is unknown until apply, Terraform defers the read until the ID becomes available.

```hcl
ephemeral "random_password" "db" {
  length           = 16
  override_special = "!#$%&*()-_=+[]{}<>:?"
}

resource "aws_secretsmanager_secret" "db" {
  name = "example-db-password"
}

resource "aws_secretsmanager_secret_version" "db" {
  secret_id                = aws_secretsmanager_secret.db.id
  secret_string_wo         = ephemeral.random_password.db.result
  secret_string_wo_version = 1
}

ephemeral "aws_secretsmanager_secret_version" "db" {
  secret_id = aws_secretsmanager_secret_version.db.secret_id
}

resource "aws_db_instance" "example" {
  instance_class      = "db.t3.micro"
  allocated_storage   = 20
  engine              = "postgres"
  username            = "example"
  skip_final_snapshot = true
  password_wo         = ephemeral.aws_secretsmanager_secret_version.db.secret_string
  password_wo_version = aws_secretsmanager_secret_version.db.secret_string_wo_version
}
```

### Terraform: Provider-specific write-only fields

Attribution: `terraform-1.11.0-guide`.

Use a provider version that exposes the field on the resource.

- `aws_rds_cluster`, `aws_docdb_cluster`, and `aws_redshift_cluster` expose `master_password_wo`. `aws_ssm_parameter` exposes `value_wo`.
- `azurerm_key_vault_secret` exposes `value_wo` and `value_wo_version`, and its ephemeral form returns `value`. `azurerm_mysql_flexible_server` uses `administrator_password_wo` and `administrator_password_wo_version`.
- `vault_kv_secret_v2` exposes `data_json_wo` and `data_json_wo_version`, and its ephemeral form returns a `data` map.
- `google_secret_manager_secret_version` exposes `secret_data_wo`, `google_sql_user` exposes `password_wo`, and `google_bigquery_data_transfer_config` exposes `sensitive_params.secret_access_key_wo`.
- `kubernetes_secret_v1` exposes `data_wo` and `binary_data_wo`. `helm_release` exposes `set_wo`.

### Terraform: Partially ephemeral outputs

Attribution: `terraform-1.12.0`.

Terraform 1.12.2 accepts values with both ephemeral and ordinary parts in outputs declared with `ephemeral = true`.

### OpenTofu: Ephemeral values and write-only resource arguments

Attribution: `opentofu-1.11.0`.

OpenTofu 1.11 adds `ephemeral = true` for inputs and child-module outputs, provider-defined ephemeral resources, and provider-defined write-only arguments on managed resources. Ephemeral resources can supply short-lived credentials to providers or provisioners while keeping those values out of saved plans and state.

### Terraform: Carrying values across plan and apply

Attribution: `terraform-1.16.0`.

Use the `store` block in a `terraform_data` resource to carry ephemeral or sensitive values from plan to apply.

### OpenTofu: Ephemeral values in `count`

Attribution: `opentofu-1.12.0`.

Use a non-ephemeral expression for `count`. OpenTofu rejects an ephemeral value as an instance count.

### Terraform: Ephemeral resource renewal diagnostics

> **Prerelease (`terraform-tf-changelog-main-current`):** This guidance may change before stable release.

Attribution: `terraform-tf-changelog-main-current`.

Terraform now acts on and displays diagnostics raised during ephemeral resource renewal. Renewal warnings can appear in the CLI, and renewal errors can surface directly.

## Provider functions and serialization

### Terraform: Provider functions in assertions

Attribution: `terraform-1.8.0-guide`.

Call functions exported by a provider plugin with `provider::<local_name>::<function_name>(...)`, using the module's local name for that provider. These functions work in input validation, checks, and test assertions. For example, with version 2.5 of the `local` provider in `required_providers`, use `direxists` to check for a directory.

```hcl
check "templates_directory" {
  assert {
    condition     = provider::local::direxists("${path.module}/templates")
    error_message = "The templates directory is missing."
  }
}
```

### Terraform: Functions for tfvars and Terraform expressions

Attribution: `terraform-1.8.0`.

The built-in `terraform` provider supplies `encode_tfvars` to serialize an object as variable assignments, `decode_tfvars` to read those assignments, and `encode_expr` to serialize one value as Terraform expression text.

```hcl
locals {
  tfvars_text = provider::terraform::encode_tfvars({ region = "us-east-1" })
  inputs      = provider::terraform::decode_tfvars(local.tfvars_text)
  expression  = provider::terraform::encode_expr(local.inputs.region)
}
```

### OpenTofu: Configuration-dependent provider functions

Attribution: `opentofu-1.7.0`.

OpenTofu providers can define functions dynamically from their configuration. Use at least 1.7.1 for provider functions in tests, 1.7.2 for their use in variables and outputs, and 1.7.5 for correct handling of partially unknown arguments.

### OpenTofu: Provider functions in schema output

Attribution: `opentofu-1.8.0`.

The `tofu providers schema` command now includes provider-defined functions alongside resource and data source schemas.

### OpenTofu: Built-in HCL serialization in OpenTofu

Attribution: `opentofu-1.10.0`.

The built-in `terraform` provider now supplies functions to encode and decode `.tfvars` data and serialize a value as OpenTofu expression text.

### OpenTofu: Provider functions in dynamic blocks

Attribution: `opentofu-1.10.0`.

Starting in OpenTofu 1.10.7, `for_each` inside a `dynamic` block can call provider-defined functions.

## Templates and filesystem expressions

### OpenTofu: Dynamic templates and template recursion

Attribution: `opentofu-1.7.0`.

`templatestring("Hello, $${name}!", { name = "Ada" })` renders a template supplied as a string and returns `Hello, Ada!`. The doubled dollar sign preserves the interpolation for the template renderer. `templatefile` also supports recursive calls, with a default depth limit of 1024.

### Terraform: Template strings from a named value

Attribution: `terraform-1.9.0-guide`.

Terraform's `templatestring` takes a direct reference to a string in the current module, such as a local value or a data source attribute. The second argument is an object containing the template variables.

```hcl
locals {
  greeting_template = "Hello, $${name}!"
  greeting          = templatestring(local.greeting_template, { name = "Ada" })
}
```

### Terraform: Sensitive template file paths

Attribution: `terraform-1.9.0`.

`templatefile(path, vars)` returns a sensitive result when the file path is marked sensitive.

### Terraform: Unknown or marked template inputs

Attribution: `terraform-1.10.0`.

Use 1.10.1 or later when `templatefile` can receive an entirely unknown variables map or a map containing marked values, such as sensitive inputs.

### Terraform: Filesystem function consistency

Attribution: `terraform-1.13.0`.

Terraform checks filesystem function results for consistency during apply. Keep files used by those expressions stable from plan through apply. Terraform 1.13.5 allows results to change in provider configurations and fixes false consistency errors in `templatefile` involving impure functions.

### OpenTofu: Escaped glob characters in `fileset`

Attribution: `opentofu-1.11.0`.

Escape glob metacharacters to match them literally in filenames. For example, `fileset(path.module, "report\\[1\\].txt")` matches a file named `report[1].txt`.

## Logical, numeric, collection, and encoding functions

### Terraform: Short-circuiting logical operators

Attribution: `terraform-1.12.0`.

When an operand of `&&` or `||` determines the result, Terraform can suppress evaluation errors from the other operand. This validation accepts an unset threshold and requires a positive number when set.

```hcl
variable "threshold" {
  type    = number
  default = null

  validation {
    condition     = var.threshold == null || var.threshold > 0
    error_message = "Set threshold to a positive number."
  }
}
```

### OpenTofu: Short-circuit expressions in OpenTofu

Attribution: `opentofu-1.10.0`.

Starting in OpenTofu 1.10, `&&` and `||` skip the right operand when the left operand determines the result, so a null check can guard a following attribute access.

### Terraform: Negative indices in `element`

Attribution: `terraform-1.10.0`.

`element(items, -1)` selects the last item. Use 1.10.5 or later for negative indices into tuples.

### Terraform: Null membership checks

Attribution: `terraform-1.16.0`.

`contains` accepts `null` as the value to search for. For example, `contains([null, "ready"], null)` returns `true`.

### OpenTofu: YAML scalars containing a plus sign

Attribution: `opentofu-1.9.0`.

`yamldecode("+")` returns the string `"+"` under YAML 1.2 scalar rules.

### OpenTofu: YAML merge sequences

Attribution: `opentofu-1.12.0`.

With `yamldecode`, a YAML `<<` merge key can take a sequence of mappings. For example, `yamldecode("merged:\n  <<: [{a: 1}, {b: 2}]").merged` contains both `a = 1` and `b = 2`.

### OpenTofu: Null formatting arguments

Attribution: `opentofu-1.10.0`.

`format` and `formatlist` accept `null` arguments without returning an unknown result during apply.

### OpenTofu: Long Unicode property names in regular expressions

Attribution: `opentofu-1.11.0`.

`regex` and `regexall` accept long Unicode property names in `\p` and `\P` escapes. For example, `regexall("\\p{Letter}+", "é42")` matches `é`.

### OpenTofu: Plan timestamps during validation

Attribution: `opentofu-1.8.0`.

Starting in 1.8.9, `plantimestamp()` returns an unknown value during validation.

### Terraform: Non-finite math results

Attribution: `2026-10-hashicorp-terraform-release-notes`.

In Terraform 1.17.0, `log` and `pow` report errors for positive or negative infinity and handle NaN results without panicking.

## Conditional instances and resource actions

### OpenTofu: Conditional resources and modules with `lifecycle.enabled`

Attribution: `opentofu-1.11.0`.

Set the Boolean `enabled` inside `lifecycle` to declare zero or one instance of a resource or module. Reference the instance without an index and guard the reference when the instance can be disabled.

```hcl
variable "enable_worker" {
  type    = bool
  default = false
}

resource "terraform_data" "worker" {
  lifecycle {
    enabled = var.enable_worker
  }
}

output "worker_id" {
  value = var.enable_worker ? terraform_data.worker.id : null
}
```

OpenTofu 1.11.1 fixes serialization of `lifecycle.enabled` in saved plans. Starting in 1.11.4, use this argument only on modules without local provider configurations.

### OpenTofu: Null checks for conditional instances

Attribution: `opentofu-1.12.0`.

An object with sensitive fields can be compared with `null` in `lifecycle.enabled` when the object itself is unmarked. For example, use `enabled = var.settings != null` when only an attribute of `var.settings` is sensitive.

### Terraform: Provider-defined actions

Attribution: `terraform-1.14.0`.

Use a top-level `action` block to configure a provider operation such as invoking a Lambda function. Trigger it through a resource lifecycle or invoke it directly with `-invoke`, as in this example for a configured `aws_lambda_invoke` action named `example`.

```sh
terraform apply -invoke=action.aws_lambda_invoke.example
```

### Terraform: Action timing and empty modules

Attribution: `terraform-1.14.0`.

Starting in 1.14.1, `after_create` and `after_update` actions run after Terraform applies the corresponding resource change. Terraform 1.14.4 fixes planning failures for actions in modules with no instances.

### Terraform: Failure handling for resource actions

Attribution: `terraform-1.16.0`.

Set `on_failure` on a resource action trigger to control what happens when the action fails. The supported modes are `halt`, `taint`, and `continue`.

### Terraform: Action timing during destroy

Attribution: `terraform-1.16.0`.

Resource action triggers support `before_destroy` and `after_destroy` events. Terraform also takes all resource dependencies into account when scheduling actions.

### Terraform: Selecting an action's calling instance

Attribution: `terraform-1.16.0`.

When multiple resource instances trigger the same action, pair `-invoke` with `-target` to select the calling instance. For example, `terraform apply -invoke=action.aws_lambda_invoke.example -target=terraform_data.example` selects `terraform_data.example` as the caller.
