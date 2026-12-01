# Backends, Encryption, Installation, and Security

## State and plan encryption

### OpenTofu: State and saved plan encryption

Attribution: `opentofu-1.7.0`.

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

### OpenTofu: Encryption key providers

Attribution: `opentofu-1.7.0`.

AES-GCM accepts 16-, 24-, or 32-byte keys. For managed keys, configure `aws_kms` with `kms_key_id`, a region and `key_spec = "AES_256"`, `gcp_kms` with `kms_encryption_key` and `key_length = 32`, or `openbao` with the Transit `key_name`, the server address in `BAO_ADDR`, and the token in `BAO_TOKEN`.

### OpenTofu: Plaintext migration and key rotation

Attribution: `opentofu-1.7.0`.

To migrate existing plaintext state, add the `unencrypted` method and set the `state` block as shown inside `encryption`, keeping the AES-GCM configuration. Run `tofu apply` to rewrite the state, then remove the plaintext fallback and set `enforced = true`.

```hcl
method "unencrypted" "migrate" {}

state {
  method = method.aes_gcm.files
  fallback { method = method.unencrypted.migrate }
}
```

For rotation, select the new method as primary and keep the original method and key provider available through `fallback` until the rewrite succeeds. For rollback to plaintext, clear enforcement and make `unencrypted` primary with the original method as fallback. OpenTofu 1.7.7 fixes automatic migration when the encryption configuration changes.

### OpenTofu: Encrypted remote state

Attribution: `opentofu-1.7.0`.

In the consuming project's `terraform.encryption` block, configure the producer's decryption method and key provider with the same provider type, name, and access to the original key. Inside `remote_state_data_sources`, use `default` for a shared method or a named block matching the `terraform_remote_state` data source.

```hcl
remote_state_data_sources {
  remote_state_data_source "network" {
    method = method.aes_gcm.files
  }
}
```

### OpenTofu: Encryption metadata aliases

Attribution: `opentofu-1.9.0`.

Set `encrypted_metadata_alias = "state-key"` in an encryption `key_provider` block to choose the key used for that provider's metadata in encrypted state.

### OpenTofu: Initialization without encryption keys

Attribution: `opentofu-1.9.0`.

`tofu init -backend=false` skips reading encryption keys, so a job that initializes only for configuration validation can run without access to the keys.

### OpenTofu: External state encryption keys

Attribution: `opentofu-1.10.0`.

An OpenTofu state encryption key provider can invoke an external program to obtain keys.

### OpenTofu: Chained PBKDF2 key derivation

Attribution: `opentofu-1.10.0`.

Set `chain` in a `key_provider "pbkdf2"` block to derive encryption keys from the output of another key provider.

### OpenTofu: Apply-time inputs for encryption

Attribution: `opentofu-1.11.0`.

Supply variables needed to configure state or plan encryption again when applying a saved plan, for example with `tofu apply -var-file=encryption.tfvars tfplan`. Non-ephemeral inputs supplied at apply must match their plan-time values.

### OpenTofu: Azure Key Vault encryption keys

Attribution: `opentofu-1.11.0`.

Use the `azure_vault` key provider in `terraform.encryption` to source keys for state and plan encryption from Azure Key Vault.

### OpenTofu: Encryption references in JSON

Attribution: `opentofu-1.12.0`.

In `.tf.json` encryption configuration, key-provider expressions and encryption method keys accept direct references in quoted strings. For example, an encryption method can use `"keys": "key_provider.pbkdf2.files"`.

### OpenTofu: External encryption helper input

Attribution: `opentofu-1.12.0`.

An external key provider receives the JSON value `null` when OpenTofu requests only an encryption key. Make the helper handle that input.

## S3 backend credentials, endpoints, and locking

### Terraform: S3 backend credential resolution

Attribution: `terraform-1.7.0`.

The deprecated S3 backend setting `use_legacy_workflow` now defaults to `false`, which uses the AWS SDK and CLI credential lookup order. Set `use_legacy_workflow = true` to restore the previous order during migration.

### OpenTofu: S3 backend migration

Attribution: `opentofu-1.7.0`.

With the default credential lookup in 1.7.0, explicit S3 backend configuration takes precedence over environment variables. OpenTofu 1.7.3 restores support for lowercase `http_proxy` and `https_proxy` in the S3 backend.

### OpenTofu: S3 backend credential migration

Attribution: `opentofu-1.8.0`.

Remove `use_legacy_workflow` from the `s3` backend block and from any `-backend-config` inputs before upgrading. OpenTofu 1.8 removes the setting and uses the SDK credential lookup order.

### Terraform: S3 role assumption settings

Attribution: `terraform-1.10.0`.

Move deprecated top-level role-assumption settings into `assume_role` inside the existing `backend "s3"` configuration. Terraform 1.10 removes the old settings.

```hcl
assume_role = {
  role_arn = "arn:aws:iam::123456789012:role/terraform-state"
}
```

### Terraform: S3 backend login and endpoint flags

Attribution: `terraform-1.15.0`.

The `s3` backend can use credentials from `aws login`. Set `AWS_USE_FIPS_ENDPOINT` and `AWS_USE_DUALSTACK_ENDPOINT` to literal `true` or `false`. A nonempty string such as `1` no longer enables these settings.

### OpenTofu: Backend authentication

Attribution: `opentofu-1.12.0`.

The `s3` backend automatically discovers credentials issued by `aws login`. The `azurerm` backend supports workload identity federation for Azure DevOps and Azure Pipelines.

### Terraform: S3 workspace prefix permissions

Attribution: `terraform-1.7.0`.

Starting in 1.7.2, the S3 backend tolerates denied access to the default workspace prefix `env:`.

### Terraform: Native S3 state locking

Attribution: `terraform-1.10.0`.

Set `use_lockfile = true` in the `s3` backend to enable native locking. With `dynamodb_table` also configured, Terraform acquires both locks. Use 1.10.1 or later for lock files in buckets with S3 Object Lock enabled.

### OpenTofu: Native S3 state locking

Attribution: `opentofu-1.10.0`.

Set `use_lockfile = true` in the `s3` backend to lock state through S3 without a DynamoDB table. OpenTofu 1.10.2 sends the server-side encryption header when creating the lock file.

### OpenTofu: S3-compatible checksum settings

Attribution: `opentofu-1.10.0`.

`skip_s3_checksum = true` in the `s3` backend now also disables the AWS SDK's default S3 integrity checks, which can restore compatibility with third-party S3 endpoints.

### OpenTofu: S3 state and lock objects

Attribution: `opentofu-1.11.0`.

The `s3` backend can apply tags to state snapshots and lock objects. It also supports buckets in the European Sovereign Cloud region `eusc-de-east-1`.

### Terraform: AWS European Sovereign Cloud support

Attribution: `terraform-1.14.0`.

Terraform 1.14 adds compatibility updates for the AWS European Sovereign Cloud partition.

## AzureRM and other state backends

### OpenTofu: AzureRM backend timeout

Attribution: `opentofu-1.9.0`.

Set `timeout_seconds = 600` inside the `azurerm` backend block to allow up to ten minutes. The default is 300 seconds.

### Terraform: AzureRM backend authentication options

Attribution: `terraform-1.11.0`.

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

### OpenTofu: AzureRM backend upgrade

Attribution: `opentofu-1.11.0`.

Remove the ignored `endpoint`, `ARM_ENDPOINT`, and `msi_endpoint` settings, replace `ARM_MSI_ENDPOINT` with `MSI_ENDPOINT`, and choose at most one of `environment` and `metadata_host`. Run `tofu init -reconfigure` in an existing working directory to load the updated backend settings.

### OpenTofu: AzureRM backend authentication

Attribution: `opentofu-1.11.0`.

CLI authentication defaults to enabled and can be disabled with `use_cli = false`. Set `use_aks_workload_identity = true` to opt into AKS workload identity or supply credentials through `client_id_file_path`, `client_secret_file_path`, or `client_certificate`.

### OpenTofu: AzureRM backend token refresh and managed identity

Attribution: `opentofu-1.11.0`.

OpenTofu 1.11.3 refreshes OIDC tokens for Azure DevOps during backend operations. OpenTofu 1.11.5 honors the configured client ID for managed identity authentication.

### OpenTofu: GCS backend universe domain

Attribution: `opentofu-1.11.0`.

Starting in 1.11.5, set `universe_domain` in the `gcs` backend for sovereign cloud services.

### Terraform: OCI Object Storage state backend

Attribution: `terraform-1.12.0`.

Select `backend "oci"` to store Terraform state in Oracle Cloud Infrastructure Object Storage.

### Terraform: OSS backend environment variables

Attribution: `terraform-1.12.0`.

The `oss` state backend recognizes a broader set of environment variables shared with the Alibaba Cloud provider.

### OpenTofu: OSS backend proxy exclusions

Attribution: `opentofu-1.10.0`.

The Alibaba Cloud `oss` backend now honors `NO_PROXY` for hosts that should bypass the configured HTTP or HTTPS proxy.

### Terraform: OSS backend proxy support

Attribution: `terraform-1.14.0`.

Terraform now routes `oss` backend operations through the configured proxy.

### OpenTofu: PostgreSQL backend tables and locking

Attribution: `opentofu-1.10.0`.

Set separate `table_name` and `index_name` values for configurations that keep state in different tables in one `pg` database. Upgrade all clients using that database together or move them to separate databases. The 1.10 locking scheme is incompatible with older OpenTofu clients and mixing versions can allow conflicting writes.

### OpenTofu: HTTP backend headers and traces

Attribution: `opentofu-1.7.0`.

The HTTP backend accepts custom request headers. OpenTofu 1.7.2 fixes omitted authorization headers, and 1.7.6 adds request and response bodies to HTTP backend trace logs.

### OpenTofu: HTTP backend force-unlock

Attribution: `opentofu-1.10.0`.

The `http` backend supports `tofu force-unlock LOCK_ID` for a stale state lock.

### Terraform: HTTP backend lock conflicts

Attribution: `terraform-1.15.0-update-2`.

On an HTTP backend lock conflict, Terraform 1.15.0 reports the information for the existing lock returned by the backend.

### OpenTofu: HTTP backend unlock on interrupt

Attribution: `opentofu-1.12.0`.

Interrupting `tofu apply` with Ctrl+C now releases its HTTP backend state lock.

## Backend initialization and workspace compatibility

### OpenTofu: Backend reinitialization with early-evaluated settings

Attribution: `opentofu-1.8.0`.

Use 1.8.5 or later when re-running `tofu init -backend-config=...` on an initialized backend whose configuration references variables or locals. The fix began in 1.8.4, and 1.8.5 corrects a regression for backends with required arguments that could report “Backend configuration changed” with identical settings.

### Terraform: Backend configuration in validation

Attribution: `terraform-1.15.0`.

Terraform 1.15.0 checks the backend type and validates backend attributes, including required arguments, during `terraform validate`. Version 1.15.1 removes attribute validation to support partial backend configurations completed by `terraform init -backend-config=...`.

### Terraform: Remote workspace version constraints

Attribution: `terraform-1.12.0`.

The `remote` backend can read a workspace that specifies a Terraform version constraint without reporting the constraint as a malformed version.

### Terraform: Workspaces with HCP resource IDs

Attribution: `terraform-1.9.0`.

Starting in 1.9.5, the `cloud` block works with workspaces that have HCP resource IDs.

### Terraform: Cloud workspace tags with uppercase keys

Attribution: `2026-10-hashicorp-terraform-release-notes`.

Starting in Terraform 1.16.6, `terraform init` can find cloud workspaces selected by key/value tags with uppercase letters in their keys.

## Provider installation, caches, and checksums

### Terraform: Provider locking with the global plugin cache

Attribution: `terraform-1.8.0`.

Run `terraform providers lock -enable-plugin-cache` to let the lock command use the global provider plugin cache when one is configured.

### OpenTofu: Concurrent global provider cache

Attribution: `opentofu-1.10.0`.

Multiple `tofu init` processes can share `TF_PLUGIN_CACHE_DIR` on a filesystem that supports file locking. OpenTofu 1.10.5 fixes unexpected lock contention and valid `.terraform.lock.hcl` files are still recommended for projects sharing the cache.

### Terraform: Credentials for provider downloads

Attribution: `terraform-1.11.0`.

During `terraform init`, Terraform can use credentials from `.netrc` for the provider package download and checksum URLs returned by a provider registry.

### Terraform: Provider installation on servers that reject HEAD

Attribution: `terraform-1.12.0`.

Terraform 1.12.1 restores support for installing provider packages from servers that reject HTTP `HEAD` requests.

### OpenTofu: OCI provider mirrors

Attribution: `opentofu-1.10.0`.

OpenTofu can also use an OCI registry as a provider installation mirror, so `tofu init` can install provider packages from an internal registry.

### OpenTofu: Provider lock file migration

Attribution: `opentofu-1.10.0`.

During `tofu init`, lock entries for providers rebuilt and republished by OpenTofu can supply the selected version when OpenTofu resolves the corresponding provider on `registry.opentofu.org`. OpenTofu 1.10.2 fixes workflow errors for configurations that explicitly keep `registry.terraform.io` in provider addresses.

### OpenTofu: Archive checksums for unsigned provider packages

Attribution: `opentofu-1.10.0`.

When a provider source supplies a ZIP archive without signed official checksums, OpenTofu records its locally verified `zh:` archive checksum alongside the `h1:` contents checksum in the dependency lock file.

### OpenTofu: Cross-platform provider checksums

Attribution: `opentofu-1.12.0`.

When installing directly from the OpenTofu Registry, `tofu init` now records official `zh:` and `h1:` checksums for all published platforms in `.terraform.lock.hcl`. Use `tofu providers lock` to obtain official hashes from origin registries when initialization uses an alternative installation source.

### OpenTofu: One-time checksum backfill after upgrading

Attribution: `opentofu-whats-new-current`.

The first `tofu init` after upgrading to OpenTofu 1.12 can backfill official `h1:` checksums for providers already tracked in `.terraform.lock.hcl`. Each added `h1:` hash describes the same provider package as a previously recorded `zh:` hash.

### OpenTofu: Network mirror checksum trust

Attribution: `opentofu-1.12.0`.

The CLI's `network_mirror` configuration can opt into trusting all hashes reported by the mirror, allowing a trusted mirror to supply checksums for multiple platforms.

### Terraform: Provider installation through backend aliases

Attribution: `terraform-1.15.0-update-2`.

Terraform 1.15.8 fixes `terraform init` for providers whose source addresses use a service-discovery alias advertised by the configured backend, such as `localterraform.com`.

### Terraform: Symlinked provider installation directories

Attribution: `terraform-1.15.0-update-2`.

Starting in Terraform 1.15.4, `terraform init` blocks installation of provider binaries into symlinked directories. Use a real directory as the installation destination.

### Terraform: Initialization with provider development overrides

Attribution: `terraform-1.15.0`.

`terraform init` skips provider dependencies listed in `dev_overrides` and still installs the other dependencies. This lets a configuration use a local provider build alongside normally installed providers.

### Terraform: Dependency locks with development overrides

Attribution: `terraform-1.16.0`.

`terraform init` now preserves the existing `.terraform.lock.hcl` entries for providers configured with `dev_overrides`.

### Terraform: Unmanaged providers during initialization

Attribution: `terraform-1.16.0`.

`terraform init` now warns when unmanaged providers are in use and may affect provider installation.

## Module downloads and registry settings

### OpenTofu: S3 module download credentials

Attribution: `opentofu-1.11.0`.

Module packages addressed directly in S3 now use the standard CLI and SDK credential lookup, including IAM roles for service accounts. Existing configurations with multiple credential sources may select a different identity after upgrading.

### OpenTofu: Private module download credentials

Attribution: `opentofu-1.12.0`.

A module registry can opt into reusing its API credentials for module package downloads. When the registry serves the packages and enables this behavior, separate `.netrc` credentials for the package downloads are unnecessary.

### OpenTofu: HTTP for S3 module packages

Attribution: `opentofu-1.12.0`.

For custom S3 endpoints, `s3::http://` module sources now use plaintext HTTP. Use `s3::https://` to keep those downloads on HTTPS. Official AWS hostnames continue to use HTTPS.

### OpenTofu: Registry request settings

Attribution: `opentofu-1.11.0`.

The CLI configuration can set the registry protocol retry count and request timeout. The existing environment variables are also supported.

## Provisioner transports and security fixes

### Terraform: SSH transport security

Attribution: `terraform-1.7.0`.

Terraform 1.7.0 includes the mitigation for CVE-2023-48795 in the SSH transport used by provisioners that connect to remote hosts.

### Terraform: Dependency security update

Attribution: `terraform-1.8.0`.

Terraform 1.8.4 updates `golang.org/x/net` to address CVE-2023-45288.

### Terraform: Security updates

Attribution: `terraform-1.9.0`.

Terraform 1.9.1 addresses CVE-2024-6257 in the module installer. Terraform 1.9.3 includes fixes for CVE-2024-6104 and CVE-2024-24791.

### OpenTofu: Security updates across the 1.8 series

Attribution: `opentofu-1.8.0`.

OpenTofu 1.8.0 fixes CVE-2024-6257 in module downloads, and 1.8.2 addresses CVE-2024-24790. OpenTofu 1.8.8 fixes CVE-2024-45337 and CVE-2024-45338, and 1.8.9 addresses CVE-2024-45336, CVE-2024-45341, and CVE-2025-22866.

### Terraform: Module download security fix

Attribution: `terraform-1.10.0`.

Terraform 1.10.5 includes the fix for CVE-2025-0377 in the module package dependency.

### OpenTofu: Module download and HTTPS fixes

Attribution: `opentofu-1.10.0`.

OpenTofu 1.10.7 fixes excessive memory use during initialization with malformed module tar archives and memory or crash failures when verifying certain HTTPS certificate chains.

### OpenTofu: TLS and SSH signature requirements

Attribution: `opentofu-1.11.0`.

OpenTofu rejects SHA-1 signatures in TLS handshakes. The `remote-exec` and `file` provisioners reject SSH certificates signed with a certificate key.

### Terraform: PowerShell over SSH

Attribution: `terraform-1.15.0`.

The `file` and `remote-exec` provisioners again support PowerShell when using an SSH connection.

### Terraform: Bastion host key verification

Attribution: `terraform-1.16.0`.

Provisioners now honor `bastion_host_key` in SSH connections. Verify that the configured key matches the bastion's host key before upgrading.

### OpenTofu: WinRM provisioner deprecation

Attribution: `opentofu-1.12.0`.

The `file` and `remote-exec` provisioners warn on `type = "winrm"` in 1.12. WinRM removal is planned for 1.13. Migrate those connections to OpenSSH for Windows.

### Terraform: Unicode filenames in remote run uploads

Attribution: `terraform-1.15.0-update-2`.

Terraform 1.15.9 mitigates CVE-2026-14978. Upgrade if you rely on `.terraformignore` to exclude files from uploads to HCP Terraform or Terraform Enterprise. Unicode normalization could cause excluded files to be uploaded.

### Terraform: TLS certificate trust changes

Attribution: `2026-10-hashicorp-terraform-release-notes`.

Terraform 1.16.7 and 1.17.0 drop trust for TLS certificates chaining through the compromised intermediate CAs identified in CVE-2026-111943. Endpoints using one of those chains need a trusted replacement chain.

## Archives, containers, and platform requirements

### Terraform: Release archive contents

Attribution: `terraform-1.8.0`.

Terraform release archives include the license file starting in 1.8.2. To extract just the executable from a ZIP archive, specify the member name.

```sh
unzip terraform_1.8.2_linux_amd64.zip terraform
```

### OpenTofu: Custom container base images

Attribution: `opentofu-1.9.0`.

Using `ghcr.io/opentofu/opentofu` as the base for a custom image is deprecated in 1.9 and scheduled for removal in 1.10. Build a dedicated image for the upgrade.

### Terraform: CA certificates in the container image

Attribution: `terraform-1.11.0`.

The official Terraform Docker image includes the `ca-certificates` package, so downstream images can use its bundled CA certificates.

### OpenTofu: OpenTofu 1.6 support

Attribution: `opentofu-1.9.0`.

OpenTofu 1.6 stopped receiving security updates when 1.9 was released. Upgrade installations on 1.6 to at least 1.7 for security updates.

### Terraform: Linux kernel requirement

Attribution: `terraform-1.12.0`.

Terraform 1.12 requires Linux kernel 3.2 or later.

### OpenTofu: Supported operating system versions

Attribution: `opentofu-1.10.0`.

OpenTofu 1.10 requires Linux kernel 3.2 or later or macOS 11 Big Sur or later. On Windows, if `TEMP` traverses a junction, use a path without junctions or replace the junction with a directory symlink created with `mklink /d`.

### OpenTofu: macOS upgrade requirement

Attribution: `opentofu-1.11.0`.

OpenTofu 1.11 requires macOS 12 Monterey or later.

### OpenTofu: macOS upgrade boundary

Attribution: `opentofu-1.12.0`.

OpenTofu 1.12 is the last series to support macOS 12 Monterey. Version 1.13 is expected to require macOS 13 Ventura or later.

### OpenTofu: 32-bit build phase-out

Attribution: `opentofu-1.12.0`.

Official `386` and `arm` builds continue in 1.12 and are expected to warn in 1.13. Plan to migrate to `amd64` or `arm64` before a later release drops 32-bit builds.

### Terraform: macOS build requirement

Attribution: `terraform-1.14.0`.

Building Terraform 1.14 on macOS requires Monterey (12) or later.

### Terraform: Platform builds

Attribution: `terraform-1.15.0`.

Terraform 1.15.0 adds Windows ARM64 builds. Terraform 1.15.4 adds Linux s390x builds.
