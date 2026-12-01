# Language, Values, Modules, and Providers

## Configuration files, module sources, and initialization inputs

### OpenTofu-specific configuration files

*OpenTofu — `opentofu-1.8.0`.*

When `main.tofu` and `main.tf` share a directory, OpenTofu loads `main.tofu` and skips the entire `main.tf` file. Put any declarations OpenTofu still needs in `main.tofu` or a different configuration file.

### Module sources and versions from inputs

*Terraform — `terraform-1.15.0`.*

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

### Early evaluation for module and backend settings

*OpenTofu — `opentofu-1.8.0`.*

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

### Sensitive inputs during early evaluation

*OpenTofu — `opentofu-1.8.0`.*

Starting in 1.8.3, set `TOFU_ENABLE_STATIC_SENSITIVE=1` to honor `sensitive = true` for variables used in module sources, module versions, and backend settings. The 1.8 defaults retain the previous behavior and emit a warning, while 1.9.0 enables sensitivity for these uses by default.

### Prompts for early inputs

*OpenTofu — `opentofu-1.9.0`.*

`tofu init` can prompt for missing input variables needed to evaluate backend settings or resolve module sources and versions.

### Static input contracts

*OpenTofu — `opentofu-1.12.0`.*

Set `const = true` on an input variable to require a value compatible with static evaluation. Use this for module inputs that must be resolved during initialization, such as a module source.

```hcl
variable "module_source" {
  type  = string
  const = true
}
```

### Nullable module versions

*OpenTofu — `opentofu-1.10.0`.*

Setting `version = null` in a `module` block omits the version argument. This lets a static expression leave the version unset.

### Prefixed module prerelease versions

*OpenTofu — `opentofu-1.9.0`.*

A registry module's `version` argument accepts a leading `v` on prerelease selections, as in `version = "v1.2.0-beta.1"`.

### Slashes in Git module refs

*Terraform — `terraform-1.10.0`.*

Module sources on `github.com` can use refs such as `?ref=feature/network`. Terraform keeps the unencoded slash in the ref.

### Modules from OCI registries

*OpenTofu — `opentofu-1.10.0`.*

Use an `oci:` source address to install a module package published to an OCI registry. For example, set `source = "oci://registry.example.com/modules/network:1.2.0"` in a `module` block.

### OpenTofu version constraints

*OpenTofu — `opentofu-1.12.0`.*

The `language` block can express version constraints specific to OpenTofu. Adopt it when the module can require OpenTofu 1.12.0 or later.

### Dependencies on modules with checks

*OpenTofu — `opentofu-1.12.0`.*

A module call can declare `depends_on` even when the called module contains `check` blocks.

### Child-module block diagnostics

*Terraform — `terraform-1.15.0-update-2`.*

Starting in Terraform 1.15.9, `terraform validate` reports errors or warnings for invalid `list`, `import`, `backend`, and `cloud` blocks in child modules.

## Module contracts, deprecations, and types

### Deprecated module inputs and outputs

*OpenTofu — `opentofu-1.10.0`.*

Set `deprecated` to a message on a `variable` or `output` block. OpenTofu warns when another module supplies the deprecated input or reads the deprecated output.

```hcl
variable "legacy_name" {
  type       = string
  default    = null
  deprecated = "Use name instead."
}
```

### Deprecation warnings for module inputs and outputs

*Terraform — `terraform-1.15.0`.*

Set `deprecated = "Use name instead."` in a Terraform `variable` or `output` block. Terraform warns when a caller supplies the input or reads the output. For scripts, `terraform output -raw` suppresses warnings starting in 1.15.1 and `terraform output -json` does so starting in 1.15.2.

### Deprecated attributes in child module outputs

*Terraform — `terraform-1.16.0`.*

Terraform no longer warns about deprecated nested attributes in a child module output when those attributes are unreferenced.

### Output type constraints

*Terraform — `terraform-1.15.0`.*

Declare `type` on an output to enforce a type at the module boundary.

```hcl
output "ports" {
  type  = list(number)
  value = [80, 443]
}
```

### Inline type conversion

*Terraform — `terraform-1.15.0`.*

Use `convert(value, type_constraint)` to convert a value within an expression. For example, `convert(["80", "443"], list(number))` yields a list of numbers.

### Extra fields in object inputs

*OpenTofu — `opentofu-1.11.0`.*

An object literal passed as an input variable now produces a warning if it includes an attribute absent from the variable's declared object type.

### Converting unknown maps to objects

*Terraform — `terraform-1.8.0`.*

An unknown map can convert to an object even when the map's element type differs from the type of an optional object attribute. Terraform needs the map's keys to know which elements must convert to object attributes.

## Input validation and value metadata

### Input validation against data source results

*Terraform — `terraform-1.9.0-guide`.*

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

### References in input validation

*OpenTofu — `opentofu-1.9.0`.*

An input variable's `validation` can reference other inputs and data sources. For example, use `condition = contains(var.allowed_regions, var.region)` in the validation for `region` when `allowed_regions` is a list of permitted values. OpenTofu 1.9.4 fixes variable validation interfering with destroy operations.

### Deferred validation messages

*Terraform — `terraform-1.10.0`.*

A variable validation rule can pass `terraform validate` with an unknown `error_message`. Terraform can finish evaluating the rule during planning when the message becomes available.

### Input validation during destroy planning

*Terraform — `terraform-1.9.0`.*

Terraform 1.9.4 skips unnecessary input variable validations during destroy planning, avoiding failures when the starting state is incomplete.

### Sensitive values in validation diagnostics

*OpenTofu — `opentofu-1.8.0`.*

OpenTofu 1.8.7 fixes disclosure of sensitive input values in variable validation errors.

### Value metadata in variable validation

*Terraform — `terraform-1.13.0`.*

Terraform 1.13.3 preserves sensitivity and ephemerality when evaluating input variable validation conditions.

### Validation of values carrying multiple marks

*Terraform — `2026-09-hashicorp-terraform-release-notes`.*

Terraform 1.16.3 fixes false validation failures when a value carries more than one mark.

### Plan timestamps during validation

*OpenTofu — `opentofu-1.8.0`.*

Starting in 1.8.9, `plantimestamp()` returns an unknown value during validation.

## Provider functions and expression serialization

### Functions for tfvars and Terraform expressions

*Terraform — `terraform-1.8.0`.*

The built-in `terraform` provider supplies `encode_tfvars` to serialize an object as variable assignments, `decode_tfvars` to read those assignments, and `encode_expr` to serialize one value as Terraform expression text.

```hcl
locals {
  tfvars_text = provider::terraform::encode_tfvars({ region = "us-east-1" })
  inputs      = provider::terraform::decode_tfvars(local.tfvars_text)
  expression  = provider::terraform::encode_expr(local.inputs.region)
}
```

### Built-in HCL serialization in OpenTofu

*OpenTofu — `opentofu-1.10.0`.*

The built-in `terraform` provider now supplies functions to encode and decode `.tfvars` data and serialize a value as OpenTofu expression text.

### Provider functions in assertions

*Terraform — `terraform-1.8.0-guide`.*

Call functions exported by a provider plugin with `provider::<local_name>::<function_name>(...)`, using the module's local name for that provider. These functions work in input validation, checks, and test assertions. For example, with version 2.5 of the `local` provider in `required_providers`, use `direxists` to check for a directory.

```hcl
check "templates_directory" {
  assert {
    condition     = provider::local::direxists("${path.module}/templates")
    error_message = "The templates directory is missing."
  }
}
```

### Configuration-dependent provider functions

*OpenTofu — `opentofu-1.7.0`.*

OpenTofu providers can define functions dynamically from their configuration. Use at least 1.7.1 for provider functions in tests, 1.7.2 for their use in variables and outputs, and 1.7.5 for correct handling of partially unknown arguments.

### Provider functions in dynamic blocks

*OpenTofu — `opentofu-1.10.0`.*

Starting in OpenTofu 1.10.7, `for_each` inside a `dynamic` block can call provider-defined functions.

### Provider functions in schema output

*OpenTofu — `opentofu-1.8.0`.*

The `tofu providers schema` command now includes provider-defined functions alongside resource and data source schemas.

## Templates and filesystem expressions

### Template strings from a named value

*Terraform — `terraform-1.9.0-guide`.*

Terraform's `templatestring` takes a direct reference to a string in the current module, such as a local value or a data source attribute. The second argument is an object containing the template variables.

```hcl
locals {
  greeting_template = "Hello, $${name}!"
  greeting          = templatestring(local.greeting_template, { name = "Ada" })
}
```

### Dynamic templates and template recursion

*OpenTofu — `opentofu-1.7.0`.*

`templatestring("Hello, $${name}!", { name = "Ada" })` renders a template supplied as a string and returns `Hello, Ada!`. The doubled dollar sign preserves the interpolation for the template renderer. `templatefile` also supports recursive calls, with a default depth limit of 1024.

### Sensitive template file paths

*Terraform — `terraform-1.9.0`.*

`templatefile(path, vars)` returns a sensitive result when the file path is marked sensitive.

### Unknown or marked template inputs

*Terraform — `terraform-1.10.0`.*

Use 1.10.1 or later when `templatefile` can receive an entirely unknown variables map or a map containing marked values, such as sensitive inputs.

### Filesystem function consistency

*Terraform — `terraform-1.13.0`.*

Terraform checks filesystem function results for consistency during apply. Keep files used by those expressions stable from plan through apply. Terraform 1.13.5 allows results to change in provider configurations and fixes false consistency errors in `templatefile` involving impure functions.

### Escaped glob characters in `fileset`

*OpenTofu — `opentofu-1.11.0`.*

Escape glob metacharacters to match them literally in filenames. For example, `fileset(path.module, "report\\[1\\].txt")` matches a file named `report[1].txt`.

## Logical, numeric, collection, and text functions

### Short-circuiting logical operators

*Terraform — `terraform-1.12.0`.*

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

### Short-circuit expressions in OpenTofu

*OpenTofu — `opentofu-1.10.0`.*

Starting in OpenTofu 1.10, `&&` and `||` skip the right operand when the left operand determines the result, so a null check can guard a following attribute access.

### Negative indices in `element`

*Terraform — `terraform-1.10.0`.*

`element(items, -1)` selects the last item. Use 1.10.5 or later for negative indices into tuples.

### YAML scalars containing a plus sign

*OpenTofu — `opentofu-1.9.0`.*

`yamldecode("+")` returns the string `"+"` under YAML 1.2 scalar rules.

### Null formatting arguments

*OpenTofu — `opentofu-1.10.0`.*

`format` and `formatlist` accept `null` arguments without returning an unknown result during apply.

### Long Unicode property names in regular expressions

*OpenTofu — `opentofu-1.11.0`.*

`regex` and `regexall` accept long Unicode property names in `\p` and `\P` escapes. For example, `regexall("\\p{Letter}+", "é42")` matches `é`.

### YAML merge sequences

*OpenTofu — `opentofu-1.12.0`.*

With `yamldecode`, a YAML `<<` merge key can take a sequence of mappings. For example, `yamldecode("merged:\n  <<: [{a: 1}, {b: 2}]").merged` contains both `a = 1` and `b = 2`.

### Null membership checks

*Terraform — `terraform-1.16.0`.*

`contains` accepts `null` as the value to search for. For example, `contains([null, "ready"], null)` returns `true`.

### Non-finite math results

*Terraform — `2026-10-hashicorp-terraform-release-notes`.*

In Terraform 1.17.0, `log` and `pow` report errors for positive or negative infinity and handle NaN results without panicking.

## Provider configuration, schemas, and requirements

### Iterated provider configurations

*OpenTofu — `opentofu-1.9.0`.*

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

### Dynamic provider instance keys

*OpenTofu — `opentofu-1.10.0`.*

OpenTofu converts dynamic provider instance keys to strings in resource `provider` and module `providers` arguments. For example, a numeric selector of `1` addresses the provider instance keyed by `"1"`.

### Validating child modules with provider aliases

*OpenTofu — `opentofu-1.11.0`.*

`tofu validate` can validate a child module directly when it declares additional provider configurations through `configuration_aliases`.

### Prerelease provider exclusions

*Terraform — `terraform-1.9.0`.*

During `terraform init`, an exclusion such as `!= 1.2.0-beta.1` takes precedence over an exact requirement for the same provider prerelease.

### Provider requirements from state

*Terraform — `terraform-1.9.0`.*

Starting in 1.9.8, `terraform plan` validates provider requirements from state as well as configuration. This also covers providers still referenced by state after their resources leave the configuration.

### Underscores in provider namespaces

*Terraform — `terraform-1.16.0`.*

Provider source addresses can use underscores in the namespace, as in `registry.example.com/team_ops/example`.

### Dynamic provider requirements

*Terraform — `2026-10-hashicorp-terraform-release-notes`.*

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

### Provider deprecation warnings

*Terraform — `terraform-1.15.0-update-2`.*

Terraform 1.15.0 detects more uses of deprecated resource attributes and blocks. Warnings include provider-supplied deprecation messages for resources, blocks, and attributes.

### Provider private data across plan and apply

*Terraform — `terraform-1.16.0`.*

Terraform retains private data returned by a provider during planning so the provider can use it during apply.

### Computed nested provider blocks

*Terraform — `terraform-1.16.0`.*

Providers can define nested blocks as computed values in their schemas.

## Sensitivity propagation and inspection

### `nonsensitive` accepts non-sensitive values

*Terraform — `terraform-1.7.0`.*

`nonsensitive(value)` now returns an already non-sensitive value unchanged, so the same expression can handle inputs whose sensitivity varies.

### Sensitivity tracking in state and plans

*Terraform — `terraform-1.8.0`.*

Terraform 1.8 tracks sensitive values more accurately across state and plans, avoiding some proposed updates with no visible attribute changes.

### Sensitivity across conditional branches

*Terraform — `terraform-1.10.0`.*

A conditional combines marks from its condition and both result branches, so `var.use_secret ? var.secret : "public"` can be sensitive even when it selects `"public"`. Plan-time `issensitive` also handles values whose sensitivity becomes known only during apply.

### Sensitivity on nested module outputs

*Terraform — `terraform-1.13.0`.*

Terraform 1.13.0 fixes cases where nested module outputs declared with `sensitive = true` lost their sensitivity marking.

### Sensitivity of unknown values

*OpenTofu — `opentofu-1.11.0`.*

`issensitive` now returns an unknown result for an unknown argument. Base `count` or `for_each` on a value known at plan time if those arguments previously depended on the sensitivity of an unknown value.

### Null comparisons with marked values

*Terraform — `terraform-1.15.0`.*

A comparison such as `value == null` uses only the marks on the container itself. A container without a sensitivity mark can contain a sensitive element and still produce a non-sensitive result.

## Ephemeral values and write-only arguments

### Ephemeral resource lifetime

*Terraform — `terraform-1.10.0`.*

Terraform reads ephemeral resources anew in each evaluation phase. Their values stay out of saved plans and state. Terraform 1.10.4 fixes a crash when evaluating an ephemeral result in `terraform console`.

### Removing ephemeral values from an expression

*Terraform — `terraform-1.10.0`.*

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

### Ephemeral Secrets Manager credentials for a provider

*Terraform — `terraform-1.10.0-guide`.*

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

### Provider-specific ephemeral resource types

*Terraform — `terraform-1.10.0-guide`.*

Use a provider version that exposes the ephemeral type. At Terraform 1.10's release, available types included `aws_lambda_invocation`, `azurerm_key_vault_secret`, `azurerm_key_vault_certificate`, `kubernetes_token_request`, and `kubernetes_certificate_signing_request`.

### Detecting apply in ephemeral expressions

*Terraform — `terraform-1.10.0-guide`.*

The ephemeral Boolean `terraform.applying` is `true` during apply and `false` during planning. Use it in an ephemeral context when the value needs to vary between phases.

```hcl
locals {
  phase = terraform.applying ? "apply" : "plan"
}
```

### Managed-resource write-only arguments

*Terraform — `terraform-1.11.0-guide`.*

A provider-defined write-only argument accepts either an ephemeral or an ordinary value, which Terraform sends to the provider during operations and omits from saved plans and state. Increment the provider's separate version argument, when available, to make the rotation visible in the plan and trigger the update.

### Store and rotate a generated database password

*Terraform — `terraform-1.11.0-guide`.*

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

### Provider-specific write-only fields

*Terraform — `terraform-1.11.0-guide`.*

Use a provider version that exposes the field on the resource.

- `aws_rds_cluster`, `aws_docdb_cluster`, and `aws_redshift_cluster` expose `master_password_wo`. `aws_ssm_parameter` exposes `value_wo`.
- `azurerm_key_vault_secret` exposes `value_wo` and `value_wo_version`, and its ephemeral form returns `value`. `azurerm_mysql_flexible_server` uses `administrator_password_wo` and `administrator_password_wo_version`.
- `vault_kv_secret_v2` exposes `data_json_wo` and `data_json_wo_version`, and its ephemeral form returns a `data` map.
- `google_secret_manager_secret_version` exposes `secret_data_wo`, `google_sql_user` exposes `password_wo`, and `google_bigquery_data_transfer_config` exposes `sensitive_params.secret_access_key_wo`.
- `kubernetes_secret_v1` exposes `data_wo` and `binary_data_wo`. `helm_release` exposes `set_wo`.

### Partially ephemeral outputs

*Terraform — `terraform-1.12.0`.*

Terraform 1.12.2 accepts values with both ephemeral and ordinary parts in outputs declared with `ephemeral = true`.

### Ephemeral values and write-only resource arguments

*OpenTofu — `opentofu-1.11.0`.*

OpenTofu 1.11 adds `ephemeral = true` for inputs and child-module outputs, provider-defined ephemeral resources, and provider-defined write-only arguments on managed resources. Ephemeral resources can supply short-lived credentials to providers or provisioners while keeping those values out of saved plans and state.

### Carrying values across plan and apply

*Terraform — `terraform-1.16.0`.*

Use the `store` block in a `terraform_data` resource to carry ephemeral or sensitive values from plan to apply.

### Ephemeral values in `count`

*OpenTofu — `opentofu-1.12.0`.*

Use a non-ephemeral expression for `count`. OpenTofu rejects an ephemeral value as an instance count.

### Ephemeral resource renewal diagnostics

> **Prerelease (`terraform-tf-changelog-main-current`):** This guidance may change before stable release.

Terraform now acts on and displays diagnostics raised during ephemeral resource renewal. Renewal warnings can appear in the CLI, and renewal errors can surface directly.
