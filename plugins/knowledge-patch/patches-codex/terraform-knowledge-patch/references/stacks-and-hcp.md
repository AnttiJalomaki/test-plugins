# Terraform Stacks and HCP Terraform

## Components, deployments, and dependency planning

### Terraform: Stack components and deployments

Attribution: `terraform-stacks-and-hcp`.

Declare each module as a `component` in a `.tfcomponent.hcl` file, using `inputs` for module variables and `providers` for Stack provider references. Each `deployment` in a `.tfdeploy.hcl` file applies the same components with its own inputs and isolated state, so plans for a new Stack version can be approved independently.

```hcl
# components.tfcomponent.hcl, with ./eks and the named providers configured
variable "aws_region" {
  type = string
}

component "cluster" {
  source = "./eks"
  inputs = {
    aws_region          = var.aws_region
    cluster_name_prefix = "app"
    instance_type       = "t2.medium"
  }
  providers = {
    aws       = provider.aws.this
    random    = provider.random.this
    tls       = provider.tls.this
    cloudinit = provider.cloudinit.this
  }
}

# deployments.tfdeploy.hcl
deployment "west" {
  inputs = { aws_region = "us-west-1" }
}
```

### Terraform: Deployment groups and auto-approval

Attribution: `terraform-stacks-and-hcp`.

GA deployment groups replace the beta orchestration rules. Default groups are available on all plans, while custom groups with auto-approval checks require HCP Terraform Premium. [Update beta configurations](https://developer.hashicorp.com/terraform/language/stacks/update-GA)

```hcl
# deployments.tfdeploy.hcl
deployment "canary" {
  inputs           = { aws_region = "us-east-1" }
  deployment_group = deployment_group.canary
}

deployment_group "canary" {
  auto_approve_checks = [deployment_auto_approve.no_deletes]
}

deployment_auto_approve "no_deletes" {
  check {
    condition = context.plan.changes.remove == 0
    reason    = "Plan removes ${context.plan.changes.remove} resources."
  }
}
```

### Terraform: Deferred changes in Stack plans

Attribution: `terraform-stacks-and-hcp`.

Stacks can produce a partial plan when required values are unknown. For example, put the Kubernetes cluster and its namespaces in separate components of one deployment so the cluster can be created while namespace planning waits for the cluster connection details.

### Terraform: Stacks deferral with unknown instance counts or keys

Attribution: `2026-09-hashicorp-terraform-release-notes`.

Terraform 1.16.4 fixes an erroneous deferral error in Stacks when a provider defers a resource whose `count` or `for_each` is also unknown.

### Terraform: Linked Stacks

Attribution: `terraform-stacks-and-hcp`.

Declare cross-Stack data dependencies in configuration to trigger downstream updates automatically when upstream changes are detected. [Pass data between Stacks](https://developer.hashicorp.com/terraform/language/stacks/deploy/pass-data)

### Terraform: Registry sources for Stacks components

Attribution: `terraform-1.14.0`.

Starting in 1.14.2, a Stacks `component` can use a registry module address as its `source`.

### Terraform: Relative paths in Stacks

Attribution: `terraform-1.14.0`.

Starting in 1.14.3, `path.module` and `path.root` return relative paths in Stacks. Terraform 1.14.5 also fixes resolution of relative module paths in `terraform stacks validate`.

### Terraform: Stacks input validation

Attribution: `terraform-1.15.0`.

Stacks support validation rules on input variables.

### Terraform: Provider version validation in Stacks

Attribution: `terraform-1.16.1`.

Stacks validation checks that the provider versions selected in the lock file satisfy the version constraints in the configuration. Update the lock file if a constraint change excludes a locked version.

### Terraform: Calling resource in Stacks actions

Attribution: `terraform-1.16.0`.

In Stacks, an action configuration can read `caller` to access the object value of the resource that triggered the action.

## CLI, source delivery, and execution

### Terraform: Stacks CLI and CLI-managed sources

Attribution: `terraform-1.13.0`.

The `terraform stacks` command exposes operations supplied by the Stacks plugin. Run `terraform stacks -help` to see which subcommands the plugin provides.

Attribution: `terraform-stacks-and-hcp`.

The standalone `terraform-stacks-cli` was merged into the main CLI at GA. The integrated CLI can upload a source bundle without a connected VCS and trigger plan or apply for selected deployments or the entire Stack.

### Terraform: Stacks hostname discovery

Attribution: `terraform-1.16.0`.

When neither `TF_STACKS_HOSTNAME` nor `TF_CLOUD_HOSTNAME` is set, `terraform stacks` infers the target hostname from `credentials.tfrc.json`.

### Terraform: Stack execution on self-hosted agents

Attribution: `terraform-stacks-and-hcp`.

Scope an agent pool to specific Stacks to run their plan and apply operations inside your own network.

### Terraform: Stack VCS connections

Attribution: `terraform-stacks-and-hcp`.

Stacks support GitHub, GitLab, Azure DevOps Services, and Bitbucket. VCS connections support allowlisting the [published HCP Terraform IP ranges](https://developer.hashicorp.com/terraform/cloud-docs/architectural-details/ip-ranges).

## Registries and module tests

### Terraform: Stack component configurations in the private registry

Attribution: `terraform-stacks-and-hcp`.

Publish versioned component configurations, including connections from one component's outputs to another's inputs. Supply the deployment configuration separately when using the published components. [Publish a component configuration](https://developer.hashicorp.com/terraform/cloud-docs/registry/publish-stack-configuration)

### Terraform: Private module publishing from a monorepo

Attribution: `terraform-stacks-and-hcp`.

In HCP Terraform and Terraform Enterprise, select the VCS repository and module subdirectory when publishing a private module. Set the registry module name and provider independently of the repository name.

### Terraform: Module tests on self-hosted agents

Attribution: `terraform-stacks-and-hcp`.

HCP Terraform Premium and Terraform Enterprise can run Terraform module tests on self-hosted agents, giving tests access to the same private infrastructure as plans and applies.

## Workspace migration, import, and usage

### Terraform: Workspace-to-Stack migration

Attribution: `terraform-stacks-and-hcp`.

Terraform migrate 2.0 introduced a beta workflow that extracts workspace configuration, generates a Stack configuration from workspace settings, creates and initializes the Stack, and transfers state to its deployment. A dry run lets you validate the migration without affecting existing workspaces. [Workspace-to-Stack migration](https://developer.hashicorp.com/terraform/migrate/stacks)

### Terraform: Migration of nested Stacks resources

Attribution: `terraform-1.15.0-update-2`.

Terraform 1.15.3 fixes Stacks resource migration through multiple levels of module nesting when the modules inherit their provider configuration.

### Terraform: HCP Terraform search and import

Attribution: `terraform-stacks-and-hcp`.

The GA workspace search workflow supports discovering existing AWS and Azure resources and importing them in bulk by Terraform resource identity. [Search and import](https://developer.hashicorp.com/terraform/cloud-docs/workspaces/import)

### Terraform: Stack usage reporting

Attribution: `terraform-stacks-and-hcp`.

Stacks are available on all HCP Terraform plans based on resources under management. In **Usage**, **Billable Stacks resources** shows Stack resources and **Billable managed resources** combines Stack and workspace resources.

## Policies and artifact encryption

### Terraform: Policy results in HCP Terraform runs

Attribution: `terraform-1.16.0`.

The CLI displays a summary of policy evaluation outcomes for `plan` and `apply` runs against HCP Terraform.

### Terraform: Credentials for policy plugins

Attribution: `terraform-1.16.0`.

During `init`, `plan`, and `apply`, Terraform resolves policy plugin credentials from the configured cloud or remote backend.

### Terraform: Policy results from older Terraform Enterprise versions

Attribution: `2026-09-hashicorp-terraform-release-notes`.

Terraform 1.16.4 fixes a CLI failure when displaying policy evaluation outcomes from older versions of Terraform Enterprise.

### Terraform: Stacks policy results for resource replacements

Attribution: `2026-10-hashicorp-terraform-release-notes`.

Terraform 1.17.1 reports every policy result for a replaced resource in Stacks.

### Terraform: Hold Your Own Key

Attribution: `terraform-stacks-and-hcp`.

In HCP Terraform, use the **HYOK encryption** tab to manage customer-controlled keys for encrypting state and plan artifacts before upload.
