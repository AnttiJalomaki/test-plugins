# Terraform Stacks and HCP Terraform

## Components, deployments, and planning

### Stack components and deployments

*Terraform Stacks / HCP Terraform — `terraform-stacks-and-hcp`.*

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

### Deployment groups and auto-approval

*Terraform Stacks / HCP Terraform — `terraform-stacks-and-hcp`.*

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

### Stacks input validation

*Terraform — `terraform-1.15.0`.*

Stacks support validation rules on input variables.

### Deferred changes in Stack plans

*Terraform Stacks / HCP Terraform — `terraform-stacks-and-hcp`.*

Stacks can produce a partial plan when required values are unknown. For example, put the Kubernetes cluster and its namespaces in separate components of one deployment so the cluster can be created while namespace planning waits for the cluster connection details.

### Stacks deferral with unknown instance counts or keys

*Terraform — `2026-09-hashicorp-terraform-release-notes`.*

Terraform 1.16.4 fixes an erroneous deferral error in Stacks when a provider defers a resource whose `count` or `for_each` is also unknown.

### Stacks policy results for resource replacements

*Terraform — `2026-10-hashicorp-terraform-release-notes`.*

Terraform 1.17.1 reports every policy result for a replaced resource in Stacks.

### Calling resource in Stacks actions

*Terraform — `terraform-1.16.0`.*

In Stacks, an action configuration can read `caller` to access the object value of the resource that triggered the action.

## CLI, component sources, and validation

### Integrated Stacks CLI and hostname discovery

*Terraform — `terraform-1.13.0`.*

The `terraform stacks` command exposes operations supplied by the Stacks plugin. Run `terraform stacks -help` to see which subcommands the plugin provides.

*Terraform Stacks / HCP Terraform — `terraform-stacks-and-hcp`.*

The standalone `terraform-stacks-cli` was merged into the main CLI at GA. The integrated CLI can upload a source bundle without a connected VCS and trigger plan or apply for selected deployments or the entire Stack.

*Terraform — `terraform-1.16.0`.*

When neither `TF_STACKS_HOSTNAME` nor `TF_CLOUD_HOSTNAME` is set, `terraform stacks` infers the target hostname from `credentials.tfrc.json`.

### Provider version validation in Stacks

*Terraform — `terraform-1.16.1`.*

Stacks validation checks that the provider versions selected in the lock file satisfy the version constraints in the configuration. Update the lock file if a constraint change excludes a locked version.

### Registry sources for Stacks components

*Terraform — `terraform-1.14.0`.*

Starting in 1.14.2, a Stacks `component` can use a registry module address as its `source`.

### Relative paths in Stacks

*Terraform — `terraform-1.14.0`.*

Starting in 1.14.3, `path.module` and `path.root` return relative paths in Stacks. Terraform 1.14.5 also fixes resolution of relative module paths in `terraform stacks validate`.

### Migration of nested Stacks resources

*Terraform — `terraform-1.15.0-update-2`.*

Terraform 1.15.3 fixes Stacks resource migration through multiple levels of module nesting when the modules inherit their provider configuration.

## Linked Stacks, execution, and publishing

### Linked Stacks

*Terraform Stacks / HCP Terraform — `terraform-stacks-and-hcp`.*

Declare cross-Stack data dependencies in configuration to trigger downstream updates automatically when upstream changes are detected. [Pass data between Stacks](https://developer.hashicorp.com/terraform/language/stacks/deploy/pass-data)

### Stack execution on self-hosted agents

*Terraform Stacks / HCP Terraform — `terraform-stacks-and-hcp`.*

Scope an agent pool to specific Stacks to run their plan and apply operations inside your own network.

### Stack VCS connections

*Terraform Stacks / HCP Terraform — `terraform-stacks-and-hcp`.*

Stacks support GitHub, GitLab, Azure DevOps Services, and Bitbucket. VCS connections support allowlisting the [published HCP Terraform IP ranges](https://developer.hashicorp.com/terraform/cloud-docs/architectural-details/ip-ranges).

### Stack component configurations in the private registry

*Terraform Stacks / HCP Terraform — `terraform-stacks-and-hcp`.*

Publish versioned component configurations, including connections from one component's outputs to another's inputs. Supply the deployment configuration separately when using the published components. [Publish a component configuration](https://developer.hashicorp.com/terraform/cloud-docs/registry/publish-stack-configuration)

### Private module publishing from a monorepo

*Terraform Stacks / HCP Terraform — `terraform-stacks-and-hcp`.*

In HCP Terraform and Terraform Enterprise, select the VCS repository and module subdirectory when publishing a private module. Set the registry module name and provider independently of the repository name.

### Module tests on self-hosted agents

*Terraform Stacks / HCP Terraform — `terraform-stacks-and-hcp`.*

HCP Terraform Premium and Terraform Enterprise can run Terraform module tests on self-hosted agents, giving tests access to the same private infrastructure as plans and applies.

## Usage, migration, discovery, and encryption

### Stack usage reporting

*Terraform Stacks / HCP Terraform — `terraform-stacks-and-hcp`.*

Stacks are available on all HCP Terraform plans based on resources under management. In **Usage**, **Billable Stacks resources** shows Stack resources and **Billable managed resources** combines Stack and workspace resources.

### Workspace-to-Stack migration

*Terraform Stacks / HCP Terraform — `terraform-stacks-and-hcp`.*

Terraform migrate 2.0 introduced a beta workflow that extracts workspace configuration, generates a Stack configuration from workspace settings, creates and initializes the Stack, and transfers state to its deployment. A dry run lets you validate the migration without affecting existing workspaces. [Workspace-to-Stack migration](https://developer.hashicorp.com/terraform/migrate/stacks)

### HCP Terraform search and import

*Terraform Stacks / HCP Terraform — `terraform-stacks-and-hcp`.*

The GA workspace search workflow supports discovering existing AWS and Azure resources and importing them in bulk by Terraform resource identity. [Search and import](https://developer.hashicorp.com/terraform/cloud-docs/workspaces/import)

### Hold Your Own Key

*Terraform Stacks / HCP Terraform — `terraform-stacks-and-hcp`.*

In HCP Terraform, use the **HYOK encryption** tab to manage customer-controlled keys for encrypting state and plan artifacts before upload.

## Workspaces, variables, and policy results

### Workspaces with HCP resource IDs

*Terraform — `terraform-1.9.0`.*

Starting in 1.9.5, the `cloud` block works with workspaces that have HCP resource IDs.

### Cloud workspace tags with uppercase keys

*Terraform — `2026-10-hashicorp-terraform-release-notes`.*

Starting in Terraform 1.16.6, `terraform init` can find cloud workspaces selected by key/value tags with uppercase letters in their keys.

### Undeclared variables from the cloud backend

*Terraform — `terraform-1.15.0-update-2`.*

Starting in Terraform 1.15.1, Terraform ignores input values from the cloud backend when the configuration has no corresponding variable declaration.

### Policy results in HCP Terraform runs

*Terraform — `terraform-1.16.0`.*

The CLI displays a summary of policy evaluation outcomes for `plan` and `apply` runs against HCP Terraform.

### Policy results from older Terraform Enterprise versions

*Terraform — `2026-09-hashicorp-terraform-release-notes`.*

Terraform 1.16.4 fixes a CLI failure when displaying policy evaluation outcomes from older versions of Terraform Enterprise.

### Credentials for policy plugins

*Terraform — `terraform-1.16.0`.*

During `init`, `plan`, and `apply`, Terraform resolves policy plugin credentials from the configured cloud or remote backend.
