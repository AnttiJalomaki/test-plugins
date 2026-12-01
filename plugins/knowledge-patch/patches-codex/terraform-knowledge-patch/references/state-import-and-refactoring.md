# State, Import, and Refactoring

## State compatibility, persistence, and plan/apply inputs

### Terraform: Input validation state compatibility

Attribution: `terraform-1.7.0`.

Terraform 1.7 records input validation results in state again. When a Terraform 1.3, 1.4, or 1.5 configuration reads that state, including through `terraform_remote_state`, use at least 1.3.10, 1.4.7, or 1.5.7 within the corresponding series.

### OpenTofu: Local state after a hard crash

Attribution: `opentofu-1.7.0`.

After a hard crash mid-apply, the local state file can lack changes from that run.

### OpenTofu: State persistence during apply

Attribution: `opentofu-1.8.0`.

Set `TF_STATE_PERSIST_INTERVAL` in the environment running `tofu apply` to control how often it persists state during the operation.

### Terraform: Remote version checks during force-unlock

Attribution: `terraform-1.7.0`.

`terraform force-unlock` now proceeds when the local and remote Terraform versions differ.

### Terraform: Local state file selection

Attribution: `terraform-1.10.0`.

The `-state` flag now emits a deprecation warning with `plan`, `apply`, and `refresh`. Set `path` in the `local` backend to select the state file.

```hcl
terraform {
  backend "local" {
    path = "environment.tfstate"
  }
}
```

### Terraform: Refresh-only output changes

Attribution: `terraform-1.10.0`.

Refresh-only plans can now be applied when outputs are the only changes, allowing Terraform to update the outputs recorded in state.

### Terraform: Refreshed state for orphaned instances

Attribution: `terraform-1.12.0`.

With refresh enabled, Terraform uses refreshed values when planning for resource instances left in state after their declarations are removed.

### Terraform: Resource state after an apply failure

Attribution: `terraform-1.14.0`.

Terraform 1.14.2 fixes cases where a failed apply left the affected resource instance with empty state.

### Terraform: Apply-time variable inputs

Attribution: `terraform-1.10.0`.

Terraform 1.10.1 fixes parsing complex `TF_VAR_*` values during apply. Terraform 1.10.2 fixes spurious change reports for values from auto-loaded `.tfvars` files that were overridden during planning.

### Terraform: Apply-time environment variable overrides

Attribution: `terraform-1.11.0`.

When a `TF_VAR_*` environment variable attempts to change an input already recorded in a saved plan, `terraform apply` warns and uses the planned value.

### Terraform: Saved plans and workspace selection

Attribution: `terraform-1.15.0-update-2`.

Terraform 1.15.0 reports an explicit error if you apply a saved plan in a different workspace from the one where it was created.

## Imports by instance and identity

### Terraform: Import by resource identity

Attribution: `terraform-1.12.0`.

An `import` block can use a provider-defined identity object for resource types that support identity-based import. Set exactly one of `identity` or `id`.

```hcl
import {
  to       = aws_s3_bucket.logs
  identity = var.logs_bucket_identity
}
```

### Terraform: Iterated imports across module instances

Attribution: `terraform-1.7.0-guide`.

An import block can use `for_each` to target the same resource in multiple instances of a child module. If `module.storage` uses the keys in `local.buckets` and defines `aws_s3_bucket.example` in each instance, index the module in `to` and use the map values as import IDs.

```hcl
import {
  for_each = local.buckets
  to       = module.storage[each.key].aws_s3_bucket.example
  id       = each.value
}
```

### OpenTofu: Computed import address keys

Attribution: `opentofu-1.7.0`.

An import target index can use an expression with variables, locals, conditionals, or resource and data source values. For example, with `aws_s3_bucket.logs` indexed by environment, select its instance using `var.environment`.

```hcl
import {
  to = aws_s3_bucket.logs[var.environment]
  id = "example-prod-logs"
}
```

### Terraform: Import iteration dependencies

Attribution: `terraform-1.12.0`.

An import block's `for_each` expression cannot reference the resource targeted by that block. Build the import collection from an independent input, local value, or data source.

### Terraform: Single-instance imports into expanded resources

Attribution: `terraform-1.10.0`.

Starting in 1.10.1, a plain `import` block can again target a single instance of a resource that uses `for_each`, such as `to = aws_s3_bucket.logs["prod"]`.

### Terraform: Separate imports for multiple resource instances

Attribution: `terraform-1.16.1`.

Use separate `import` blocks to adopt existing objects into different instances of the same resource declared with `for_each` or `count`. Terraform now processes each targeted instance.

### OpenTofu: Provider functions in import IDs

Attribution: `opentofu-1.12.0`.

Provider-defined functions can compute an `import` block's `id`.

### Terraform: Import blocks in child modules

Attribution: `terraform-1.16.0`.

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

### Terraform: Provider local names in imports

Attribution: `terraform-1.16.0`.

Terraform now respects the local provider names declared by the module when resolving providers for `import` blocks.

### Terraform: Import targets during upgrade and destroy

Attribution: `terraform-1.9.0`.

An `import` block targeting a resource in a nonexistent module now causes an error. Fix or remove these blocks before upgrading. In a destroy operation, an import whose target resource was already deleted no longer blocks destruction.

### OpenTofu: Imports during destroy

Attribution: `opentofu-1.9.0`.

`tofu destroy` skips `import` blocks, so leaving an import block in configuration does not trigger an import during teardown.

### Terraform: Workspace variable sets during import

Attribution: `terraform-1.14.0`.

`terraform import` loads variables inherited from workspace variable sets when the workspace has no override for them.

## Generating import configuration

### Terraform: JSON in generated import configuration

Attribution: `terraform-1.8.0`.

Configuration generated from an `import` block expresses string values containing valid JSON as `jsonencode(...)` calls. You can replace parts of the encoded value with Terraform expressions when adapting the generated configuration.

### Terraform: Import generation with nested ID attributes

Attribution: `terraform-1.8.0`.

Terraform 1.8.4 fixes configuration generation for imports of resources with nested `id` attributes that are both computed and optional.

### Terraform: Map keys in generated configuration

Attribution: `terraform-1.9.0`.

Terraform 1.9.7 quotes map keys containing whitespace in generated import configuration. Terraform 1.9.8 extends quoting to all map keys that require it.

### Terraform: Primitive strings in generated import configuration

Attribution: `terraform-1.10.0`.

`terraform plan -generate-config-out=generated.tf` emits strings such as `"true"` directly when a string attribute contains a JSON primitive.

### Terraform: Provider-generated import configuration

Attribution: `terraform-1.14.0`.

Providers can implement the `GenerateResourceConfig` RPC to produce more precise configuration during import. Starting in 1.14.1, the RPC request includes resource state.

## Moving resource state

### Terraform: Cross-type resource moves across providers

Attribution: `terraform-1.8.0`.

A `moved` block can transfer an existing remote object to a resource of a different type when the target resource's provider declares support for converting from the source type. Check the target provider's documentation for supported type pairs.

Attribution: `terraform-1.8.0-guide`.

The source and destination of a supported `moved` block can belong to different providers, which lets a migration preserve resource state during a provider rename.

### Terraform: Move state from `null_resource` to `terraform_data`

Attribution: `terraform-1.9.0-guide`.

Terraform 1.9 supports this specific cross-type move. Replace the old resource block with a `terraform_data` resource and use a `moved` block to transfer its state.

```hcl
resource "terraform_data" "example" {}

moved {
  from = null_resource.example
  to   = terraform_data.example
}
```

### Terraform: Reserved resource names in move addresses

Attribution: `terraform-1.10.0`.

In a `moved` block, prefix a managed resource address with `resource.` if its type name collides with a top-level keyword, as in `from = resource.module.old`.

### OpenTofu: Cross-type moves in OpenTofu

Attribution: `opentofu-1.10.0`.

A `moved` block can now move a remote object to a resource instance of a different type and migrate its state for a supported type pair.

## Removal, retention, and destroy protection

### Terraform: Plannable removal of a module from state

Attribution: `terraform-1.7.0-guide`.

Replace a module block with a `removed` block and set `destroy = false` to drop the module's resources from state while keeping its infrastructure. Review the removal in the plan before applying it, including in VCS-driven workspaces.

```hcl
removed {
  from = module.legacy

  lifecycle {
    destroy = false
  }
}
```

### Terraform: Destroy-time provisioners in `removed` blocks

Attribution: `terraform-1.9.0`.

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

### OpenTofu: Cleanup configuration for removed resources

Attribution: `opentofu-1.10.0`.

OpenTofu `removed` blocks accept `lifecycle` and `provisioner` blocks so you can control destruction and run cleanup for a resource whose declaration was removed.

### OpenTofu: Dynamic `prevent_destroy`

Attribution: `opentofu-1.12.0`.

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

### OpenTofu: Forget managed resources during destroy

Attribution: `opentofu-1.12.0`.

Set `destroy = false` in a managed resource's `lifecycle` block to have OpenTofu drop the object from state and leave the remote object in place. Use `tofu destroy -suppress-forget-errors` when intentionally forgetting resources should allow the destroy command to exit successfully.

```hcl
resource "terraform_data" "retained" {
  lifecycle {
    destroy = false
  }
}
```

### Terraform: Resource destroy protection

Attribution: `terraform-1.16.0`.

Set `destroy = false` in a resource's `lifecycle` block to prevent Terraform from destroying the resource.

```hcl
resource "terraform_data" "retained" {
  lifecycle {
    destroy = false
  }
}
```

### Terraform: Destroy protection with create-before-destroy

Attribution: `2026-09-hashicorp-terraform-release-notes`.

Terraform 1.16.3 corrects how `lifecycle.destroy = false` applies to instances with `create_before_destroy`.

### Terraform: Provider dependency cycles with `destroy = false`

Attribution: `2026-11-hashicorp-terraform-release-notes`.

Terraform 1.17.2 fixes a dependency cycle that could occur when a provider configuration references a managed resource with `lifecycle.destroy = false`.

## Replacement ordering and triggers

### Terraform: Replacement ordering with refresh disabled

Attribution: `terraform-1.9.0`.

Terraform 1.9.0 fixes replacement ordering when `create_before_destroy` changes and you run `terraform apply -refresh=false`.

### Terraform: Persisted replacement order

Attribution: `terraform-1.10.0`.

Terraform 1.10 retains inherited `create_before_destroy` settings in state during updates. This avoids a dependency cycle when the resource is removed from configuration immediately after the update.

### Terraform: Explicit and triggered replacements

Attribution: `terraform-1.14.0`.

Terraform 1.14.1 fixes cases where combining `-replace=ADDRESS` with `replace_triggered_by` skipped replacement for some instances.

### Terraform: Invalid replacement trigger attributes

Attribution: `terraform-1.15.0-update-2`.

Terraform 1.15.0 reports an error when `replace_triggered_by` references an attribute that does not exist on the target resource.

### OpenTofu: Replacement triggers

Attribution: `opentofu-1.12.0`.

A resource listed in `replace_triggered_by` now triggers replacement when it is itself replaced. Validation and planning also check that referenced attributes exist.
