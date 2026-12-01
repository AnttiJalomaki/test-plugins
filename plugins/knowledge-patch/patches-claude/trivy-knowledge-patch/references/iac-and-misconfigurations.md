# IaC and Misconfigurations

## Check configuration, metadata, and ignores

### Misconfiguration provider mapping IDs (0.69.0)

Update misconfiguration provider mappings to use `ID` in place of `AVDID`.

### Deprecated misconfiguration checks

Trivy 0.56.0 disables deprecated misconfiguration checks by default. Check whether a rule has been deprecated if it stops producing findings after an upgrade.

### Disabling misconfiguration checks by ID

Trivy 0.56.0 lets you disable individual misconfiguration checks by their check IDs.

### Check metadata examples (0.59.0)

Misconfiguration check authors can supply examples in the `examples` metadata field.

### Minimum Trivy version for checks (0.63.0)

Misconfiguration checks can declare a minimum Trivy version for running the check.

### Misconfiguration audit attribute (0.66.0)

Misconfiguration scanning supports a configuration attribute named `audit`.

### Misconfiguration metadata and ignore markers (0.68.0)

Misconfiguration checks evaluate boolean metadata values as booleans. An ignore marker takes effect only when its value is known and non-null.

### Misconfiguration aliases in ignore files (0.70.0)

A check alias in `.trivyignore` can suppress the corresponding misconfiguration finding.

### Case-insensitive misconfiguration ignores (0.71.0)

Misconfiguration ignore rules match check identifiers without regard to case.

### Inline misconfiguration ignores (0.59.0)

Dockerfile and Helm misconfiguration scans honor inline ignore comments, so suppressions can be recorded in the source files.

### Helm chart ignore paths (0.66.0)

Path-scoped misconfiguration ignores honor the subdirectory path of a Helm chart.

### Check metadata in client/server scans (0.74.0)

Misconfiguration data uploaded to the server preserves each check's aliases and query.

## Rego integration and finding filters

### Rego scanner injection (0.62.0)

Code that constructs the infrastructure-as-code scanner can pass in a Rego scanner.

### Raw Terraform data in Rego (0.63.0)

Rego policies can access raw Terraform data during misconfiguration scans.

### Rego finding filters (0.68.0)

Rego ignore policies can filter findings by type.

### Rego error limit (0.68.0)

The Rego error limit for misconfiguration scans is configurable.

## Document discovery and diagnostics

### Skip filters for included modules

In misconfiguration scans, the `--skip-*` path filters apply to included modules as well as the root configuration starting in 0.56.0.

### Misconfiguration documents in subdirectories (0.61.0)

Misconfiguration scans load documents from subdirectories of the scan input.

### JSONC input (0.63.0)

Trivy accepts comments and trailing commas in JSONC input.

```jsonc
{
  // Enable the feature.
  "enabled": true,
}
```

### Null nodes in JSON manifests (0.62.0)

The misconfiguration scanner skips null nodes when parsing JSON manifests.

### YAML tags in Kubernetes templates (0.59.0)

Misconfiguration analysis handles YAML tags in Kubernetes templates.

### Missing variables in misconfiguration scans (0.62.0)

Misconfiguration analysis treats missing variables as unknown values.

### Terraform finding causes (0.60.0)

Terraform misconfiguration reports show the causes of findings so you can trace them to the configuration that triggered the check.

### Manifest diagnostics (0.68.0)

Manifest snippets in misconfiguration diagnostics include the map key, helping locate the flagged entry.

## Terraform modules and expression evaluation

### Terraform module authentication (0.59.0)

Git disables terminal prompts when loading Terraform modules. Supply credentials for private modules through a noninteractive Git authentication method.

### Terraform submodule parser options (0.60.0)

Terraform misconfiguration scans apply the configured parser options to submodules as well as to the root module.

### Terraform parser working directory (0.63.0)

Code that configures the Terraform parser can set its current working directory.

### Terraform random resources (0.59.0)

Terraform misconfiguration scans generate placeholder values for resources from the `random` provider, allowing checks to evaluate references to those resources.

### Terraform null values (0.59.0)

Terraform misconfiguration analysis allows null values only for variables.

### Terraform instance evaluation (0.62.0)

Terraform analysis evaluates expressions in the context of each module instance and each instance of a repeated block.

### Terraform object expression references (0.62.0)

Terraform analysis resolves references inside HCL object expressions.

### Terraform map expansion (0.65.0)

Terraform misconfiguration scans evaluate one resource instance per key when `for_each` iterates over a map.

### Terraform dynamic block iterators

Terraform misconfiguration scans honor an explicit `iterator` in a `dynamic` block starting in 0.55.0. Checks can evaluate content that refers to the custom iterator name.

### Terraform dynamic blocks with unknown values (0.63.0)

Terraform misconfiguration analysis skips expansion of a `dynamic` block when its `for_each` value is unknown.

### Terraform policy templates (0.64.0)

Terraform misconfiguration analysis can evaluate the known parts of a policy template when some inputs are still unresolved.

### Terraform filesystem function limits (0.71.0)

During Terraform misconfiguration scans, filesystem functions reject paths that would escape the permitted filesystem scope.

## Terraform plans and language blocks

### Terraform plan variables

Trivy 0.55.0 supports evaluating variables when scanning Terraform plans for misconfigurations.

### Cached remote modules in Terraform plans (0.66.0)

Terraform plan scans can load remote modules from the `.terraform` cache. Trivy preserves the original paths of remote submodules it loads from that cache.

### Terraform plan schema recovery (0.69.0)

Terraform plan scans can use the configuration embedded in the plan to recover part of the schema for misconfiguration checks.

### Nested values in Terraform plan lists (0.71.0)

Terraform plan misconfiguration analysis renders nested values in lists.

### Terraform plan resources without an after value (0.71.0)

Terraform plan scans skip resource changes that have no `after` value.

### Terraform removed blocks

Trivy 0.52.0 recognizes Terraform `removed` blocks during misconfiguration analysis.

### Terraform ephemeral blocks (0.61.0)

Terraform misconfiguration scans recognize `ephemeral` blocks.

### Terraform action blocks (0.69.0)

The Terraform misconfiguration schema recognizes `action` blocks.

## OpenTofu modules and language support

### OpenTofu module registries

Trivy 0.52.0 can resolve modules from an OpenTofu-compatible registry during Terraform misconfiguration scans.

### OpenTofu file extensions (0.64.0)

Trivy recognizes OpenTofu file extensions during misconfiguration scans, so you can scan OpenTofu configurations using their native filenames.

### OpenTofu module detection (0.67.0)

Misconfiguration scans recognize `.tofu` files when detecting modules.

### OpenTofu language blocks (0.74.0)

Trivy recognizes OpenTofu language blocks during misconfiguration scans.

## Helm charts and Ansible content

### Helm chart detection (0.61.0)

Helm misconfiguration scans identify chart metadata by the exact filename `Chart.yaml`.

### Helm chart YAML files (0.69.0)

Once Trivy detects a Helm chart, its misconfiguration scan includes `.yml` files in the chart.

### Helm archives with symlinks

Misconfiguration scans can follow symlinks inside Helm chart archives starting in 0.52.0.

### Helm certificate directory (0.69.0)

Use the Helm `sslCertDir` parameter to supply a directory of SSL certificates.

### Ansible misconfiguration scanning (0.69.0)

Trivy adds initial support for misconfiguration scans of Ansible content.

## Dockerfiles and image history

### Dockerfile heredocs (0.59.0)

Dockerfile misconfiguration analysis handles instructions that use heredocs.

### Dockerfile misconfiguration parsing (0.68.0)

Trivy can analyze Dockerfiles containing unsupported experimental flags. Health check parsing reads the start period from `HEALTHCHECK --start-period`.

### Buildah and legacy Docker image history (0.64.0)

Image misconfiguration scans normalize the `CreatedBy` entries written by Buildah and the legacy Docker builder so checks can interpret their image history.

### RUN instructions from non-BuildKit images (0.71.0)

Image misconfiguration scans reconstruct `RUN` instructions from the history of images built without BuildKit.

### Image-history build metadata (0.67.0)

Image misconfiguration scans strip build metadata suffixes from image-history commands before evaluating them.

### Spaces in legacy Docker environment variables (0.67.0)

Image misconfiguration scans preserve spaces in values from legacy `ENV` instructions.

### Effective image user (0.64.0)

Image misconfiguration checks give `.Config.User` precedence over `USER` instructions recorded in `.History`.

### Image history check coverage (0.60.0)

Image history scans skip check `AVD-DS-0007`.

## AWS and CloudFormation resources

### AWS misconfiguration resource coverage (0.61.0)

Terraform misconfiguration checks cover `aws_default_security_group`, `aws_opensearch_domain`, and `aws_ami`. CloudFormation checks cover `AWS::DynamoDB::Table` and `AWS::EC2::VPC`.

### Enhanced ECS Container Insights (0.60.0)

ECS misconfiguration checks recognize the enhanced Container Insights setting.

### CloudFormation EKS VPC defaults (0.61.0)

CloudFormation misconfiguration scans apply defaults for omitted values in `AWS::EKS::Cluster.ResourcesVpcConfig`.

### AWS managed policy documents (0.62.0)

The infrastructure-as-code scanner converts AWS managed IAM policies into policy documents so misconfiguration checks can evaluate them.

### CloudFormation map lookups (0.67.0)

CloudFormation misconfiguration scans support list-valued results from `Fn::FindInMap` and honor the optional `DefaultValue` when a lookup misses. This template falls back to the development origin list.

```yaml
Transform: AWS::LanguageExtensions
Mappings:
  CorsByStage:
    production:
      Origins: [https://app.example.com]
Resources:
  Assets:
    Type: AWS::S3::Bucket
    Properties:
      CorsConfiguration:
        CorsRules:
          - AllowedMethods: [GET]
            AllowedOrigins:
              Fn::FindInMap:
                - CorsByStage
                - development
                - Origins
                - DefaultValue: [https://dev.example.com]
```

### CloudFormation loops (0.69.0)

CloudFormation misconfiguration scans handle `Fn::ForEach`, so checks can evaluate resources generated by a loop.

### CloudFormation EC2 metadata options (0.71.0)

CloudFormation misconfiguration checks can evaluate the `MetadataOptions` configured on `AWS::EC2::Instance` resources.

### CloudFront standard logging v2 (0.72.0)

The CloudFront logging check `AVD-AWS-0010` recognizes standard logging v2.

## GCP, DigitalOcean, and GitHub resources

### GKE auto-provisioning defaults (0.62.0)

Terraform misconfiguration analysis recognizes `auto_provisioning_defaults` in `google_container_cluster` resources.

### Private Google Access on subnetworks (0.65.0)

Misconfiguration checks can evaluate the `private_ip_google_access` setting on GCP subnetworks.

### GCP storage bucket settings (0.65.0)

Misconfiguration checks can evaluate logging and versioning settings on GCP storage buckets.

### GCP storage bucket logging (0.66.0)

Misconfiguration checks read the logging destination for a GCP storage bucket from `log_bucket`.

### Empty GCP firewall port ranges (0.65.0)

Misconfiguration analysis accepts empty port ranges in `google_compute_firewall` resources.

### Default ACL for Spaces buckets

When a `digitalocean_spaces_bucket` resource omits its ACL, Trivy 0.57.0 evaluates the bucket as `private`.

### GitHub repository vulnerability alerts (0.72.0)

Terraform misconfiguration scans recognize the `github_repository_vulnerability_alerts` resource.

## Azure and ARM resources

### Azure UI definitions (0.61.0)

Azure misconfiguration scans skip `CreateUiDefinition` documents.

### Azure misconfiguration schemas (0.68.0)

Misconfiguration checks use updated schemas for App Service, Compute, Container, Network, Storage, and Security Center. The container schema includes `agentpools`, storage account checks recognize `https_traffic_only_enabled`, and misconfiguration inputs include a `RoleAssignments` attribute.

### Object-form ARM resources (0.69.0)

Azure Resource Manager misconfiguration scans accept templates whose `resources` field is an object.

### Kubernetes clusters in ARM templates (0.70.0)

Azure Resource Manager misconfiguration scans can evaluate Kubernetes cluster resources declared in ARM templates.

### Azure resource references (0.70.0)

Azure misconfiguration analysis can resolve references between resources using `resource_id`.

### Azure Web App resources (0.69.0)

Terraform misconfiguration scans cover `azurerm_*_web_app` resources.

### Azure network interface security groups (0.70.0)

Terraform misconfiguration scans recognize `azurerm_network_interface_security_group_association` when evaluating network interface security groups.

### Azure flexible server parameters (0.74.0)

Azure misconfiguration scans parse each flexible server parameter under its own name.
