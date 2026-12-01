# Backends, Encryption, Installation, and Security

## S3 credentials, endpoints, and locking

### S3 backend credential resolution

*Terraform — `terraform-1.7.0`.*

The deprecated S3 backend setting `use_legacy_workflow` now defaults to `false`, which uses the AWS SDK and CLI credential lookup order. Set `use_legacy_workflow = true` to restore the previous order during migration.

### S3 backend migration

*OpenTofu — `opentofu-1.7.0`.*

With the default credential lookup in 1.7.0, explicit S3 backend configuration takes precedence over environment variables. OpenTofu 1.7.3 restores support for lowercase `http_proxy` and `https_proxy` in the S3 backend.

### S3 backend credential migration

*OpenTofu — `opentofu-1.8.0`.*

Remove `use_legacy_workflow` from the `s3` backend block and from any `-backend-config` inputs before upgrading. OpenTofu 1.8 removes the setting and uses the SDK credential lookup order.

### S3 role assumption settings

*Terraform — `terraform-1.10.0`.*

Move deprecated top-level role-assumption settings into `assume_role` inside the existing `backend "s3"` configuration. Terraform 1.10 removes the old settings.

```hcl
assume_role = {
  role_arn = "arn:aws:iam::123456789012:role/terraform-state"
}
```

### S3 backend login and endpoint flags

*Terraform — `terraform-1.15.0`.*

The `s3` backend can use credentials from `aws login`. Set `AWS_USE_FIPS_ENDPOINT` and `AWS_USE_DUALSTACK_ENDPOINT` to literal `true` or `false`. A nonempty string such as `1` no longer enables these settings.

### Native S3 state locking

*Terraform — `terraform-1.10.0`.*

Set `use_lockfile = true` in the `s3` backend to enable native locking. With `dynamodb_table` also configured, Terraform acquires both locks. Use 1.10.1 or later for lock files in buckets with S3 Object Lock enabled.

### Native S3 state locking

*OpenTofu — `opentofu-1.10.0`.*

Set `use_lockfile = true` in the `s3` backend to lock state through S3 without a DynamoDB table. OpenTofu 1.10.2 sends the server-side encryption header when creating the lock file.

### S3 workspace prefix permissions

*Terraform — `terraform-1.7.0`.*

Starting in 1.7.2, the S3 backend tolerates denied access to the default workspace prefix `env:`.

### S3-compatible checksum settings

*OpenTofu — `opentofu-1.10.0`.*

`skip_s3_checksum = true` in the `s3` backend now also disables the AWS SDK's default S3 integrity checks, which can restore compatibility with third-party S3 endpoints.

### S3 state and lock objects

*OpenTofu — `opentofu-1.11.0`.*

The `s3` backend can apply tags to state snapshots and lock objects. It also supports buckets in the European Sovereign Cloud region `eusc-de-east-1`.

### AWS European Sovereign Cloud support

*Terraform — `terraform-1.14.0`.*

Terraform 1.14 adds compatibility updates for the AWS European Sovereign Cloud partition.

## AzureRM authentication and migration

### AzureRM backend upgrade

*OpenTofu — `opentofu-1.11.0`.*

Remove the ignored `endpoint`, `ARM_ENDPOINT`, and `msi_endpoint` settings, replace `ARM_MSI_ENDPOINT` with `MSI_ENDPOINT`, and choose at most one of `environment` and `metadata_host`. Run `tofu init -reconfigure` in an existing working directory to load the updated backend settings.

### AzureRM backend authentication

*OpenTofu — `opentofu-1.11.0`.*

CLI authentication defaults to enabled and can be disabled with `use_cli = false`. Set `use_aks_workload_identity = true` to opt into AKS workload identity or supply credentials through `client_id_file_path`, `client_secret_file_path`, or `client_certificate`.

### AzureRM backend authentication options

*Terraform — `terraform-1.11.0`.*

The `azurerm` backend adds `use_cli` for Azure CLI authentication, `use_aks_workload_identity` for AKS workload identity, and the credential inputs `client_id_file_path`, `client_secret_file_path`, and `client_certificate`. This backend uses the current Azure CLI login to authenticate to Azure Blob Storage.

```hcl
terraform {
  backend "azurerm" {
    storage_account_name = "examplestate"
    container_name       = "tfstate"
    key                  = "production.tfstate"
    use_azuread_auth     = true
    use_cli              = true
  }
}
```

### AzureRM backend timeout

*OpenTofu — `opentofu-1.9.0`.*

Set `timeout_seconds = 600` inside the `azurerm` backend block to allow up to ten minutes. The default is 300 seconds.

### AzureRM backend token refresh and managed identity

*OpenTofu — `opentofu-1.11.0`.*

OpenTofu 1.11.3 refreshes OIDC tokens for Azure DevOps during backend operations. OpenTofu 1.11.5 honors the configured client ID for managed identity authentication.

### Backend authentication

*OpenTofu — `opentofu-1.12.0`.*

The `s3` backend automatically discovers credentials issued by `aws login`. The `azurerm` backend supports workload identity federation for Azure DevOps and Azure Pipelines.

## Other backends and lock handling

### OCI Object Storage state backend

*Terraform — `terraform-1.12.0`.*

Select `backend "oci"` to store Terraform state in Oracle Cloud Infrastructure Object Storage.

### OSS backend environment variables

*Terraform — `terraform-1.12.0`.*

The `oss` state backend recognizes a broader set of environment variables shared with the Alibaba Cloud provider.

### OSS backend proxy exclusions

*OpenTofu — `opentofu-1.10.0`.*

The Alibaba Cloud `oss` backend now honors `NO_PROXY` for hosts that should bypass the configured HTTP or HTTPS proxy.

### OSS backend proxy support

*Terraform — `terraform-1.14.0`.*

Terraform now routes `oss` backend operations through the configured proxy.

### PostgreSQL backend tables and locking

*OpenTofu — `opentofu-1.10.0`.*

Set separate `table_name` and `index_name` values for configurations that keep state in different tables in one `pg` database. Upgrade all clients using that database together or move them to separate databases. The 1.10 locking scheme is incompatible with older OpenTofu clients and mixing versions can allow conflicting writes.

### GCS backend universe domain

*OpenTofu — `opentofu-1.11.0`.*

Starting in 1.11.5, set `universe_domain` in the `gcs` backend for sovereign cloud services.

### Remote workspace version constraints

*Terraform — `terraform-1.12.0`.*

The `remote` backend can read a workspace that specifies a Terraform version constraint without reporting the constraint as a malformed version.

### HTTP backend headers and traces

*OpenTofu — `opentofu-1.7.0`.*

The HTTP backend accepts custom request headers. OpenTofu 1.7.2 fixes omitted authorization headers, and 1.7.6 adds request and response bodies to HTTP backend trace logs.

### HTTP backend lock conflicts

*Terraform — `terraform-1.15.0-update-2`.*

On an HTTP backend lock conflict, Terraform 1.15.0 reports the information for the existing lock returned by the backend.

### HTTP backend force-unlock

*OpenTofu — `opentofu-1.10.0`.*

The `http` backend supports `tofu force-unlock LOCK_ID` for a stale state lock.

### HTTP backend unlock on interrupt

*OpenTofu — `opentofu-1.12.0`.*

Interrupting `tofu apply` with Ctrl+C now releases its HTTP backend state lock.

### Remote version checks during force-unlock

*Terraform — `terraform-1.7.0`.*

`terraform force-unlock` now proceeds when the local and remote Terraform versions differ.

## Backend configuration and local state selection

### Local state file selection

*Terraform — `terraform-1.10.0`.*

The `-state` flag now emits a deprecation warning with `plan`, `apply`, and `refresh`. Set `path` in the `local` backend to select the state file.

```hcl
terraform {
  backend "local" {
    path = "environment.tfstate"
  }
}
```

### Backend reinitialization with early-evaluated settings

*OpenTofu — `opentofu-1.8.0`.*

Use 1.8.5 or later when re-running `tofu init -backend-config=...` on an initialized backend whose configuration references variables or locals. The fix began in 1.8.4, and 1.8.5 corrects a regression for backends with required arguments that could report “Backend configuration changed” with identical settings.

### Backend configuration in validation

*Terraform — `terraform-1.15.0`.*

Terraform 1.15.0 checks the backend type and validates backend attributes, including required arguments, during `terraform validate`. Version 1.15.1 removes attribute validation to support partial backend configurations completed by `terraform init -backend-config=...`.

## OpenTofu state and plan encryption

### State and saved plan encryption

*OpenTofu — `opentofu-1.7.0`.*

Configure OpenTofu encryption at rest under `terraform.encryption` for local or backend state and saved plans. Supply a passphrase of at least 16 characters through `TF_VAR_state_passphrase` for this configuration.

```hcl
variable "state_passphrase" {
  type      = string
  sensitive = true
}

terraform {
  encryption {
    key_provider "pbkdf2" "files" {
      passphrase = var.state_passphrase
    }

    method "aes_gcm" "files" {
      keys = key_provider.pbkdf2.files
    }

    state { method = method.aes_gcm.files }
    plan { method = method.aes_gcm.files }
  }
}
```

`TF_ENCRYPTION` takes the contents of the `encryption` block and overrides corresponding settings in the file. Set `enforced = true` in the `state` or `plan` block to require encryption even if the environment setting is absent. Referenced variables and locals must resolve at init time, before state and provider-defined functions are available.

### Encryption key providers

*OpenTofu — `opentofu-1.7.0`.*

AES-GCM accepts 16-, 24-, or 32-byte keys. For managed keys, configure `aws_kms` with `kms_key_id`, a region and `key_spec = "AES_256"`, `gcp_kms` with `kms_encryption_key` and `key_length = 32`, or `openbao` with the Transit `key_name`, the server address in `BAO_ADDR`, and the token in `BAO_TOKEN`.

### Plaintext migration and key rotation

*OpenTofu — `opentofu-1.7.0`.*

To migrate existing plaintext state, add the `unencrypted` method and set the `state` block as shown inside `encryption`, keeping the AES-GCM configuration. Run `tofu apply` to rewrite the state, then remove the plaintext fallback and set `enforced = true`.

```hcl
method "unencrypted" "migrate" {}

state {
  method = method.aes_gcm.files
  fallback { method = method.unencrypted.migrate }
}
```

For rotation, select the new method as primary and keep the original method and key provider available through `fallback` until the rewrite succeeds. For rollback to plaintext, clear enforcement and make `unencrypted` primary with the original method as fallback. OpenTofu 1.7.7 fixes automatic migration when the encryption configuration changes.

### Encrypted remote state

*OpenTofu — `opentofu-1.7.0`.*

In the consuming project's `terraform.encryption` block, configure the producer's decryption method and key provider with the same provider type, name, and access to the original key. Inside `remote_state_data_sources`, use `default` for a shared method or a named block matching the `terraform_remote_state` data source.

```hcl
remote_state_data_sources {
  remote_state_data_source "network" {
    method = method.aes_gcm.files
  }
}
```

### Encryption metadata aliases

*OpenTofu — `opentofu-1.9.0`.*

Set `encrypted_metadata_alias = "state-key"` in an encryption `key_provider` block to choose the key used for that provider's metadata in encrypted state.

### External state encryption keys

*OpenTofu — `opentofu-1.10.0`.*

An OpenTofu state encryption key provider can invoke an external program to obtain keys.

### Chained PBKDF2 key derivation

*OpenTofu — `opentofu-1.10.0`.*

Set `chain` in a `key_provider "pbkdf2"` block to derive encryption keys from the output of another key provider.

### Azure Key Vault encryption keys

*OpenTofu — `opentofu-1.11.0`.*

Use the `azure_vault` key provider in `terraform.encryption` to source keys for state and plan encryption from Azure Key Vault.

### Apply-time inputs for encryption

*OpenTofu — `opentofu-1.11.0`.*

Supply variables needed to configure state or plan encryption again when applying a saved plan, for example with `tofu apply -var-file=encryption.tfvars tfplan`. Non-ephemeral inputs supplied at apply must match their plan-time values.

### Initialization without encryption keys

*OpenTofu — `opentofu-1.9.0`.*

`tofu init -backend=false` skips reading encryption keys, so a job that initializes only for configuration validation can run without access to the keys.

### Encryption references in JSON

*OpenTofu — `opentofu-1.12.0`.*

In `.tf.json` encryption configuration, key-provider expressions and encryption method keys accept direct references in quoted strings. For example, an encryption method can use `"keys": "key_provider.pbkdf2.files"`.

### External encryption helper input

*OpenTofu — `opentofu-1.12.0`.*

An external key provider receives the JSON value `null` when OpenTofu requests only an encryption key. Make the helper handle that input.

## Package installation and download credentials

### Release archive contents

*Terraform — `terraform-1.8.0`.*

Terraform release archives include the license file starting in 1.8.2. To extract just the executable from a ZIP archive, specify the member name.

```sh
unzip terraform_1.8.2_linux_amd64.zip terraform
```

### Custom container base images

*OpenTofu — `opentofu-1.9.0`.*

Using `ghcr.io/opentofu/opentofu` as the base for a custom image is deprecated in 1.9 and scheduled for removal in 1.10. Build a dedicated image for the upgrade.

### CA certificates in the container image

*Terraform — `terraform-1.11.0`.*

The official Terraform Docker image includes the `ca-certificates` package, so downstream images can use its bundled CA certificates.

### Credentials for provider downloads

*Terraform — `terraform-1.11.0`.*

During `terraform init`, Terraform can use credentials from `.netrc` for the provider package download and checksum URLs returned by a provider registry.

### Provider installation on servers that reject HEAD

*Terraform — `terraform-1.12.0`.*

Terraform 1.12.1 restores support for installing provider packages from servers that reject HTTP `HEAD` requests.

### Symlinked provider installation directories

*Terraform — `terraform-1.15.0-update-2`.*

Starting in Terraform 1.15.4, `terraform init` blocks installation of provider binaries into symlinked directories. Use a real directory as the installation destination.

### Provider installation through backend aliases

*Terraform — `terraform-1.15.0-update-2`.*

Terraform 1.15.8 fixes `terraform init` for providers whose source addresses use a service-discovery alias advertised by the configured backend, such as `localterraform.com`.

### OCI provider mirrors

*OpenTofu — `opentofu-1.10.0`.*

OpenTofu can also use an OCI registry as a provider installation mirror, so `tofu init` can install provider packages from an internal registry.

### Network mirror checksum trust

*OpenTofu — `opentofu-1.12.0`.*

The CLI's `network_mirror` configuration can opt into trusting all hashes reported by the mirror, allowing a trusted mirror to supply checksums for multiple platforms.

### Private module download credentials

*OpenTofu — `opentofu-1.12.0`.*

A module registry can opt into reusing its API credentials for module package downloads. When the registry serves the packages and enables this behavior, separate `.netrc` credentials for the package downloads are unnecessary.

### S3 module download credentials

*OpenTofu — `opentofu-1.11.0`.*

Module packages addressed directly in S3 now use the standard CLI and SDK credential lookup, including IAM roles for service accounts. Existing configurations with multiple credential sources may select a different identity after upgrading.

### HTTP for S3 module packages

*OpenTofu — `opentofu-1.12.0`.*

For custom S3 endpoints, `s3::http://` module sources now use plaintext HTTP. Use `s3::https://` to keep those downloads on HTTPS. Official AWS hostnames continue to use HTTPS.

### Registry request settings

*OpenTofu — `opentofu-1.11.0`.*

The CLI configuration can set the registry protocol retry count and request timeout. The existing environment variables are also supported.

### HTTP user agent and browser settings

*OpenTofu — `opentofu-1.12.0`.*

Remove `OPENTOFU_USER_AGENT` from wrappers that set the HTTP User-Agent because OpenTofu no longer reads it. On Unix, `tofu login` honors `BROWSER` when it names a command that accepts the URL as its sole argument. Unset `BROWSER` to use the platform default.

## Platforms, containers, and support boundaries

### Linux kernel requirement

*Terraform — `terraform-1.12.0`.*

Terraform 1.12 requires Linux kernel 3.2 or later.

### Supported operating system versions

*OpenTofu — `opentofu-1.10.0`.*

OpenTofu 1.10 requires Linux kernel 3.2 or later or macOS 11 Big Sur or later. On Windows, if `TEMP` traverses a junction, use a path without junctions or replace the junction with a directory symlink created with `mklink /d`.

### macOS upgrade requirement

*OpenTofu — `opentofu-1.11.0`.*

OpenTofu 1.11 requires macOS 12 Monterey or later.

### macOS upgrade boundary

*OpenTofu — `opentofu-1.12.0`.*

OpenTofu 1.12 is the last series to support macOS 12 Monterey. Version 1.13 is expected to require macOS 13 Ventura or later.

### 32-bit build phase-out

*OpenTofu — `opentofu-1.12.0`.*

Official `386` and `arm` builds continue in 1.12 and are expected to warn in 1.13. Plan to migrate to `amd64` or `arm64` before a later release drops 32-bit builds.

### macOS build requirement

*Terraform — `terraform-1.14.0`.*

Building Terraform 1.14 on macOS requires Monterey (12) or later.

### Platform builds

*Terraform — `terraform-1.15.0`.*

Terraform 1.15.0 adds Windows ARM64 builds. Terraform 1.15.4 adds Linux s390x builds.

### Container CPU limits

*Terraform — `terraform-1.14.0`.*

Terraform 1.14 may run fewer operations in parallel inside a container, depending on the container's CPU bandwidth limit.

### OpenTofu 1.6 support

*OpenTofu — `opentofu-1.9.0`.*

OpenTofu 1.6 stopped receiving security updates when 1.9 was released. Upgrade installations on 1.6 to at least 1.7 for security updates.

## Transport, provisioners, and security fixes

### SSH transport security

*Terraform — `terraform-1.7.0`.*

Terraform 1.7.0 includes the mitigation for CVE-2023-48795 in the SSH transport used by provisioners that connect to remote hosts.

### Dependency security update

*Terraform — `terraform-1.8.0`.*

Terraform 1.8.4 updates `golang.org/x/net` to address CVE-2023-45288.

### Security updates

*Terraform — `terraform-1.9.0`.*

Terraform 1.9.1 addresses CVE-2024-6257 in the module installer. Terraform 1.9.3 includes fixes for CVE-2024-6104 and CVE-2024-24791.

### Security updates across the 1.8 series

*OpenTofu — `opentofu-1.8.0`.*

OpenTofu 1.8.0 fixes CVE-2024-6257 in module downloads, and 1.8.2 addresses CVE-2024-24790. OpenTofu 1.8.8 fixes CVE-2024-45337 and CVE-2024-45338, and 1.8.9 addresses CVE-2024-45336, CVE-2024-45341, and CVE-2025-22866.

### Module download security fix

*Terraform — `terraform-1.10.0`.*

Terraform 1.10.5 includes the fix for CVE-2025-0377 in the module package dependency.

### Module download and HTTPS fixes

*OpenTofu — `opentofu-1.10.0`.*

OpenTofu 1.10.7 fixes excessive memory use during initialization with malformed module tar archives and memory or crash failures when verifying certain HTTPS certificate chains.

### Unicode filenames in remote run uploads

*Terraform — `terraform-1.15.0-update-2`.*

Terraform 1.15.9 mitigates CVE-2026-14978. Upgrade if you rely on `.terraformignore` to exclude files from uploads to HCP Terraform or Terraform Enterprise. Unicode normalization could cause excluded files to be uploaded.

### TLS and SSH signature requirements

*OpenTofu — `opentofu-1.11.0`.*

OpenTofu rejects SHA-1 signatures in TLS handshakes. The `remote-exec` and `file` provisioners reject SSH certificates signed with a certificate key.

### Bastion host key verification

*Terraform — `terraform-1.16.0`.*

Provisioners now honor `bastion_host_key` in SSH connections. Verify that the configured key matches the bastion's host key before upgrading.

### PowerShell over SSH

*Terraform — `terraform-1.15.0`.*

The `file` and `remote-exec` provisioners again support PowerShell when using an SSH connection.

### WinRM provisioner deprecation

*OpenTofu — `opentofu-1.12.0`.*

The `file` and `remote-exec` provisioners warn on `type = "winrm"` in 1.12. WinRM removal is planned for 1.13. Migrate those connections to OpenSSH for Windows.

### TLS certificate trust changes

*Terraform — `2026-10-hashicorp-terraform-release-notes`.*

Terraform 1.16.7 and 1.17.0 drop trust for TLS certificates chaining through the compromised intermediate CAs identified in CVE-2026-111943. Endpoints using one of those chains need a trusted replacement chain.
