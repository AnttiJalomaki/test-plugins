# State, Import, and Refactoring

## Removal, retention, and destroy protection

### Plannable removal of a module from state

*Terraform — `terraform-1.7.0-guide`.*

Replace a module block with a `removed` block and set `destroy = false` to drop the module's resources from state while keeping its infrastructure. Review the removal in the plan before applying it, including in VCS-driven workspaces.

```hcl
removed {
  from = module.legacy

  lifecycle {
    destroy = false
  }
}
```

### Destroy-time provisioners in `removed` blocks

*Terraform — `terraform-1.9.0`.*

A `removed` block can run a provisioner when Terraform destroys the associated instances. Use at least 1.9.5 for resources in nested modules.

```hcl
removed {
  from = terraform_data.legacy

  lifecycle {
    destroy = true
  }

  provisioner "local-exec" {
    when    = destroy
    command = "echo Retiring legacy resource"
  }
}
```

### Cleanup configuration for removed resources

*OpenTofu — `opentofu-1.10.0`.*

OpenTofu `removed` blocks accept `lifecycle` and `provisioner` blocks so you can control destruction and run cleanup for a resource whose declaration was removed.

### Resource destroy protection and dependency fixes

*Terraform — `terraform-1.16.0`.*

Set `destroy = false` in a resource's `lifecycle` block to prevent Terraform from destroying the resource.

```hcl
resource "terraform_data" "retained" {
  lifecycle {
    destroy = false
  }
}
```

*Terraform — `2026-09-hashicorp-terraform-release-notes`.*

Terraform 1.16.3 corrects how `lifecycle.destroy = false` applies to instances with `create_before_destroy`.

*Terraform — `2026-11-hashicorp-terraform-release-notes`.*

Terraform 1.17.2 fixes a dependency cycle that could occur when a provider configuration references a managed resource with `lifecycle.destroy = false`.

### Forget managed resources during destroy

*OpenTofu — `opentofu-1.12.0`.*

Set `destroy = false` in a managed resource's `lifecycle` block to have OpenTofu drop the object from state and leave the remote object in place. Use `tofu destroy -suppress-forget-errors` when intentionally forgetting resources should allow the destroy command to exit successfully.

```hcl
resource "terraform_data" "retained" {
  lifecycle {
    destroy = false
  }
}
```

### Dynamic `prevent_destroy`

*OpenTofu — `opentofu-1.12.0`.*

A managed resource's `lifecycle.prevent_destroy` can reference values in the same module. A shared module can protect a resource by default and let callers disable the protection through an input.

```hcl
variable "protect" {
  type    = bool
  default = true
}

resource "terraform_data" "example" {
  lifecycle {
    prevent_destroy = var.protect
  }
}
```

## Conditional instances and replacement ordering

### Conditional resources and modules with `lifecycle.enabled`

*OpenTofu — `opentofu-1.11.0`.*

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

### Null checks for conditional instances

*OpenTofu — `opentofu-1.12.0`.*

An object with sensitive fields can be compared with `null` in `lifecycle.enabled` when the object itself is unmarked. For example, use `enabled = var.settings != null` when only an attribute of `var.settings` is sensitive.

### Replacement ordering with refresh disabled

*Terraform — `terraform-1.9.0`.*

Terraform 1.9.0 fixes replacement ordering when `create_before_destroy` changes and you run `terraform apply -refresh=false`.

### Persisted replacement order

*Terraform — `terraform-1.10.0`.*

Terraform 1.10 retains inherited `create_before_destroy` settings in state during updates. This avoids a dependency cycle when the resource is removed from configuration immediately after the update.

### Explicit and triggered replacements

*Terraform — `terraform-1.14.0`.*

Terraform 1.14.1 fixes cases where combining `-replace=ADDRESS` with `replace_triggered_by` skipped replacement for some instances.

### Invalid replacement trigger attributes

*Terraform — `terraform-1.15.0-update-2`.*

Terraform 1.15.0 reports an error when `replace_triggered_by` references an attribute that does not exist on the target resource.

### Replacement triggers

*OpenTofu — `opentofu-1.12.0`.*

A resource listed in `replace_triggered_by` now triggers replacement when it is itself replaced. Validation and planning also check that referenced attributes exist.

## Cross-type and cross-provider moves

### Cross-type and cross-provider resource moves

*Terraform — `terraform-1.8.0`.*

A `moved` block can transfer an existing remote object to a resource of a different type when the target resource's provider declares support for converting from the source type. Check the target provider's documentation for supported type pairs.

*Terraform — `terraform-1.8.0-guide`.*

The source and destination of a supported `moved` block can belong to different providers, which lets a migration preserve resource state during a provider rename.

### Move state from `null_resource` to `terraform_data`

*Terraform — `terraform-1.9.0-guide`.*

Terraform 1.9 supports this specific cross-type move. Replace the old resource block with a `terraform_data` resource and use a `moved` block to transfer its state.

```hcl
resource "terraform_data" "example" {}

moved {
  from = null_resource.example
  to   = terraform_data.example
}
```

### Cross-type moves in OpenTofu

*OpenTofu — `opentofu-1.10.0`.*

A `moved` block can now move a remote object to a resource instance of a different type and migrate its state for a supported type pair.

### Reserved resource names in move addresses

*Terraform — `terraform-1.10.0`.*

In a `moved` block, prefix a managed resource address with `resource.` if its type name collides with a top-level keyword, as in `from = resource.module.old`.

## Import targets, iteration, and resource identity

### Iterated imports across module instances

*Terraform — `terraform-1.7.0-guide`.*

An import block can use `for_each` to target the same resource in multiple instances of a child module. If `module.storage` uses the keys in `local.buckets` and defines `aws_s3_bucket.example` in each instance, index the module in `to` and use the map values as import IDs.

```hcl
import {
  for_each = local.buckets
  to       = module.storage[each.key].aws_s3_bucket.example
  id       = each.value
}
```

### Computed import address keys

*OpenTofu — `opentofu-1.7.0`.*

An import target index can use an expression with variables, locals, conditionals, or resource and data source values. For example, with `aws_s3_bucket.logs` indexed by environment, select its instance using `var.environment`.

```hcl
import {
  to = aws_s3_bucket.logs[var.environment]
  id = "example-prod-logs"
}
```

### Single-instance imports into expanded resources

*Terraform — `terraform-1.10.0`.*

Starting in 1.10.1, a plain `import` block can again target a single instance of a resource that uses `for_each`, such as `to = aws_s3_bucket.logs["prod"]`.

### Import by resource identity

*Terraform — `terraform-1.12.0`.*

An `import` block can use a provider-defined identity object for resource types that support identity-based import. Set exactly one of `identity` or `id`.

```hcl
import {
  to       = aws_s3_bucket.logs
  identity = var.logs_bucket_identity
}
```

### Import iteration dependencies

*Terraform — `terraform-1.12.0`.*

An import block's `for_each` expression cannot reference the resource targeted by that block. Build the import collection from an independent input, local value, or data source.

### Provider functions in import IDs

*OpenTofu — `opentofu-1.12.0`.*

Provider-defined functions can compute an `import` block's `id`.

### Import blocks in child modules

*Terraform — `terraform-1.16.0`.*

An `import` block can live in the child module that declares the resource. For example, put this configuration in a child module to adopt an existing S3 bucket.

```hcl
resource "aws_s3_bucket" "logs" {
  bucket = "existing-app-logs"
}

import {
  to = aws_s3_bucket.logs
  id = "existing-app-logs"
}
```

### Provider local names in imports

*Terraform — `terraform-1.16.0`.*

Terraform now respects the local provider names declared by the module when resolving providers for `import` blocks.

### Separate imports for multiple resource instances

*Terraform — `terraform-1.16.1`.*

Use separate `import` blocks to adopt existing objects into different instances of the same resource declared with `for_each` or `count`. Terraform now processes each targeted instance.

### Import targets during upgrade and destroy

*Terraform — `terraform-1.9.0`.*

An `import` block targeting a resource in a nonexistent module now causes an error. Fix or remove these blocks before upgrading. In a destroy operation, an import whose target resource was already deleted no longer blocks destruction.

### Imports during destroy

*OpenTofu — `opentofu-1.9.0`.*

`tofu destroy` skips `import` blocks, so leaving an import block in configuration does not trigger an import during teardown.

### Workspace variable sets during import

*Terraform — `terraform-1.14.0`.*

`terraform import` loads variables inherited from workspace variable sets when the workspace has no override for them.

## Generated import configuration

### JSON in generated import configuration

*Terraform — `terraform-1.8.0`.*

Configuration generated from an `import` block expresses string values containing valid JSON as `jsonencode(...)` calls. You can replace parts of the encoded value with Terraform expressions when adapting the generated configuration.

### Import generation with nested ID attributes

*Terraform — `terraform-1.8.0`.*

Terraform 1.8.4 fixes configuration generation for imports of resources with nested `id` attributes that are both computed and optional.

### Map keys in generated configuration

*Terraform — `terraform-1.9.0`.*

Terraform 1.9.7 quotes map keys containing whitespace in generated import configuration. Terraform 1.9.8 extends quoting to all map keys that require it.

### Primitive strings in generated import configuration

*Terraform — `terraform-1.10.0`.*

`terraform plan -generate-config-out=generated.tf` emits strings such as `"true"` directly when a string attribute contains a JSON primitive.

### Provider-generated import configuration

*Terraform — `terraform-1.14.0`.*

Providers can implement the `GenerateResourceConfig` RPC to produce more precise configuration during import. Starting in 1.14.1, the RPC request includes resource state.

## State compatibility, persistence, and refresh

### Input validation state compatibility

*Terraform — `terraform-1.7.0`.*

Terraform 1.7 records input validation results in state again. When a Terraform 1.3, 1.4, or 1.5 configuration reads that state, including through `terraform_remote_state`, use at least 1.3.10, 1.4.7, or 1.5.7 within the corresponding series.

### Local state after a hard crash

*OpenTofu — `opentofu-1.7.0`.*

After a hard crash mid-apply, the local state file can lack changes from that run.

### State persistence during apply

*OpenTofu — `opentofu-1.8.0`.*

Set `TF_STATE_PERSIST_INTERVAL` in the environment running `tofu apply` to control how often it persists state during the operation.

### Refresh-only output changes

*Terraform — `terraform-1.10.0`.*

Refresh-only plans can now be applied when outputs are the only changes, allowing Terraform to update the outputs recorded in state.

### Refreshed state for orphaned instances

*Terraform — `terraform-1.12.0`.*

With refresh enabled, Terraform uses refreshed values when planning for resource instances left in state after their declarations are removed.

### Resource state after an apply failure

*Terraform — `terraform-1.14.0`.*

Terraform 1.14.2 fixes cases where a failed apply left the affected resource instance with empty state.

## Provider actions and resource triggers

### Provider-defined actions

*Terraform — `terraform-1.14.0`.*

Use a top-level `action` block to configure a provider operation such as invoking a Lambda function. Trigger it through a resource lifecycle or invoke it directly with `-invoke`, as in this example for a configured `aws_lambda_invoke` action named `example`.

```sh
terraform apply -invoke=action.aws_lambda_invoke.example
```

### Action timing and empty modules

*Terraform — `terraform-1.14.0`.*

Starting in 1.14.1, `after_create` and `after_update` actions run after Terraform applies the corresponding resource change. Terraform 1.14.4 fixes planning failures for actions in modules with no instances.

### Failure handling for resource actions

*Terraform — `terraform-1.16.0`.*

Set `on_failure` on a resource action trigger to control what happens when the action fails. The supported modes are `halt`, `taint`, and `continue`.

### Action timing during destroy

*Terraform — `terraform-1.16.0`.*

Resource action triggers support `before_destroy` and `after_destroy` events. Terraform also takes all resource dependencies into account when scheduling actions.

### Selecting an action's calling instance

*Terraform — `terraform-1.16.0`.*

When multiple resource instances trigger the same action, pair `-invoke` with `-target` to select the calling instance. For example, `terraform apply -invoke=action.aws_lambda_invoke.example -target=terraform_data.example` selects `terraform_data.example` as the caller.
