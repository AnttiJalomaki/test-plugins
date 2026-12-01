# State, Backends, Locking, and Installation

## Persist local state and recover locks

### Local state persistence after crashes

Batch attribution: `1.7.0`.

After a hard crash mid-apply, local `terraform.tfstate` can still contain the last persisted snapshot even if the apply already changed resources.

Batch attribution: `2026-11-opentofu-opentofu-release-notes`.

OpenTofu 1.12.12 and 1.13.9 fix local backend state persistence when the first `tofu apply` crashes. [State persistence fix](https://github.com/opentofu/opentofu/pull/4811)

### State persistence interval

Batch attribution: `1.8.0`.

Set `TF_STATE_PERSIST_INTERVAL=60 tofu apply` to configure the minimum interval between state persistence attempts during an apply, in seconds.

### Local state file formatting

Batch attribution: `1.12.0-update-2`.

The `local` backend now writes indented JSON state files. The first state write after upgrading can introduce whitespace changes in line-oriented diffs. [Local state formatting](https://github.com/opentofu/opentofu/issues/1947)

### Force-unlock across version conflicts

Batch attribution: `1.7.0`.

`tofu force-unlock LOCK_ID` skips the version conflict check, allowing lock recovery across version mismatches.

## Configure the S3 backend

### S3 credential lookup and legacy workflow removal

Batch attribution: `1.7.0`.

The S3 backend now follows the standard SDK credential search order, preferring credentials in backend configuration over environment variables. The deprecated `use_legacy_workflow` defaults to `false`. Set it to `true` to restore the previous search order until the option is removed.

Batch attribution: `1.8.0`.

Remove `use_legacy_workflow` from existing S3 backend configurations before upgrading. The standard SDK credential lookup order is now mandatory.

### S3 workspace prefix permissions

Batch attribution: `1.7.0`.

The S3 backend can operate with an IAM policy that omits access to the default `env:` workspace prefix.

### Lowercase S3 proxy variables

Batch attribution: `1.7.0-update-2`.

The S3 backend accepts lowercase `http_proxy` and `https_proxy` environment variables again starting in 1.7.3.

### Native S3 state locking

Batch attribution: `1.10.0`.

The `s3` backend can use the bucket to lock state directly as an alternative to DynamoDB. Use 1.10.2 or later if the lockfile requires the `x-amz-server-side-encryption` request header.

### S3 backend integrity checks

Batch attribution: `1.10.0`.

`skip_s3_checksum = true` now also disables the AWS SDK's default S3 integrity checks. This can help when using an S3-compatible service with incomplete checksum support.

### S3 backend user agent

Batch attribution: `1.10.0-update-2`.

Use 1.10.1 or later for the `s3` backend to honor `TF_APPEND_USER_AGENT` on remote state requests.

### S3 backend in mx-central-1

Batch attribution: `1.10.0-update-2`.

Starting in 1.10.0, the `s3` backend accepts `region = "mx-central-1"`.

### S3 backend object tags and region

Batch attribution: `1.11.0`.

The `s3` backend can attach tags to state snapshot objects and lock objects. It also supports `region = "eusc-de-east-1"` for the European Sovereign Cloud partition. [Object tagging options](https://github.com/opentofu/opentofu/pull/3038)

### S3 backend credentials from AWS CLI login

Batch attribution: `1.12.0`.

The `s3` backend automatically discovers credentials issued by `aws login`.

## Configure the AzureRM backend

### AzureRM backend migration

Batch attribution: `1.11.0`.

The `azurerm` backend ignores `endpoint` and `ARM_ENDPOINT`. Replace `msi_endpoint` or `ARM_MSI_ENDPOINT` with the `MSI_ENDPOINT` environment variable, and set at most one of `environment` and `metadata_host`. Run `tofu init -reconfigure` in an initialized directory to reload these settings at the existing state location.

### AzureRM backend authentication

Batch attribution: `1.11.0`.

`use_cli` defaults to `true` and can be set to `false` to disable CLI authentication. Set `use_aks_workload_identity = true` for AKS Workload Identity Federation. Use `client_id_file_path` or `client_secret_file_path` to load those credentials from files, or `client_certificate` to supply a certificate directly. OIDC token refresh in Azure DevOps works from 1.11.3, and managed identity authentication honors the configured client ID from 1.11.5.

### AzureRM timeouts and workspace listing

Batch attribution: `1.9.0`.

Set `timeout_seconds = 600` inside `backend "azurerm"` to allow a longer timeout. The default is 300 seconds.

Batch attribution: `1.10.0-update-2`.

Starting in 1.10.0, the `azurerm` backend honors `timeout_seconds` when listing workspaces and handles containers with large numbers of blobs.

### AzureRM workload identity federation

Batch attribution: `1.12.0`.

The `azurerm` state backend supports workload identity federation from Azure DevOps and Azure Pipelines.

### AzureRM server-side encryption keys

Batch attribution: `1.12.0`.

The `azurerm` backend supports customer-provided keys (CPK) as well as customer-managed keys (CMK) for server-side encryption.

## Configure HTTP, PostgreSQL, GCS, and OSS backends

### HTTP backend headers and unlocking

Batch attribution: `1.7.0`.

The `http` backend accepts custom request headers in its backend configuration.

Batch attribution: `1.10.0`.

`tofu force-unlock LOCK_ID` now works with the `http` state backend.

Batch attribution: `1.11.0-update-2`.

Starting in 1.11.3, the `http` backend releases the state lock when `tofu apply` is interrupted with Ctrl+C. [Unlock fix](https://github.com/opentofu/opentofu/issues/3624)

### PostgreSQL backend tables and locks

Batch attribution: `1.10.0`.

Use distinct `table_name` and `index_name` values in each configuration's `backend "pg"` block to store independent states in one PostgreSQL database. Upgrade every OpenTofu client that uses the database together because older clients use incompatible locks and can make conflicting writes.

### GCS backend sovereign services

Batch attribution: `1.11.0`.

Starting in 1.11.5, set `universe_domain` in the `gcs` backend when connecting to a sovereign service.

### OSS backend proxy exceptions

Batch attribution: `1.10.0`.

The `oss` backend now honors `NO_PROXY`, so requests to listed hosts can bypass the configured HTTP or HTTPS proxy.

## Reinitialize backends

### Backend reinitialization fixes

Batch attribution: `1.7.0-update-2`.

Starting in 1.7.4, rerunning `tofu init -backend-config=backend.hcl` with identical settings works when the backend configuration references variables or locals. Earlier patches could report that the backend configuration had changed.

Batch attribution: `1.8.0-update-2`.

Version 1.8.4 can report `Backend configuration changed` during `tofu init` in an already initialized directory when the backend schema has required arguments. Upgrade to 1.8.5 or later to resolve the spurious error.

## Download modules and configure registries

### Slashes in module branch names

Batch attribution: `1.7.0-update-2`.

Starting in 1.7.8, module downloads from `github.com` support branch names containing slashes, such as `?ref=feature/network`.

### OCI module sources and provider mirrors

Batch attribution: `1.10.0`.

A module's `source` can use the `oci:` scheme, for example `source = "oci://registry.example.com/infra/network:1.2.3"`. OCI registries can also serve as provider installation mirrors. [OCI distribution](https://github.com/opentofu/opentofu/issues/2540)

### Custom module registry download responses

Batch attribution: `1.7.0-update-2`, `1.8.0-update-2`.

Starting in 1.7.4, a custom module registry can return an HTTP `200 OK` response with an `X-Terraform-Get` header to specify the module download location. On the 1.8 branch, use 1.8.4 or later; earlier 1.8 releases could miss the download header on that response.

### Module registry download credentials

Batch attribution: `1.12.0`.

A module registry serving its own packages can direct OpenTofu to reuse the credentials from registry API calls for package downloads, removing the need for separate `.netrc` credentials for those downloads.

### S3 module credentials

Batch attribution: `1.11.0`.

S3 module downloads now use the SDK credential search order, including IAM roles for service accounts. Check which identity is selected after upgrading if more than one credential source is configured.

### HTTP for S3 module downloads

Batch attribution: `1.12.0`.

Module sources starting with `s3::http://` now use plaintext HTTP for custom endpoints. Use `s3::https://` to keep HTTPS for such endpoints. Official AWS hostnames continue to use HTTPS.

### Sparse files in module archives

Batch attribution: `1.11.0-update-2`.

Starting in 1.11.6, module installation limits the number of sparse file entries accepted in a tar archive. [Module archive change](https://github.com/opentofu/opentofu/pull/3966)

### Registry retry and timeout configuration

Batch attribution: `1.11.0`.

Registry protocol retry counts and request timeouts can now be set in the CLI configuration file. [Retry and timeout settings](https://github.com/opentofu/opentofu/pull/3256) · [Configuration follow-up](https://github.com/opentofu/opentofu/pull/3368)

## Install providers and manage checksums

### Missing provider signing keys

Batch attribution: `1.8.0`.

If `tofu init` reports that signature validation was skipped because the registry lacks a provider's GPG key, ask the provider author to submit the key to the registry.

### Provider versions during registry migration

Batch attribution: `1.10.0`.

During `tofu init`, a provider version locked under `registry.terraform.io` can carry over to `registry.opentofu.org` for providers rebuilt and republished by OpenTofu. If you explicitly keep a `registry.terraform.io` source address, use 1.10.2 or later for the corresponding plan and apply compatibility fix.

### Concurrent provider cache use

Batch attribution: `1.10.0`.

Multiple OpenTofu processes can share `TF_PLUGIN_CACHE_DIR` when the cache filesystem supports file locking. Keep valid `.terraform.lock.hcl` files in participating projects and use 1.10.5 or later for the cache lock contention fix.

Batch attribution: `1.12.0`.

Version 1.12.2 fixes provider installation failures from spurious deadlock reports when concurrent OpenTofu processes use the global plugin cache on Unix.

### Provider cache checksum conflicts

Batch attribution: `1.10.0-update-2`, `1.11.0-update-2`.

Provider installation fails when an existing local cache entry has a different checksum from the expected package, starting in 1.10.10 on the 1.10 branch and 1.11.7 on the 1.11 branch. Correct the conflicting entry before retrying `tofu init`. [Provider cache change](https://github.com/opentofu/opentofu/pull/4082)

### Checksums for unsigned provider ZIP archives

Batch attribution: `1.10.0`.

When the source supplies a provider ZIP without signed checksums, installation records both a locally verified ZIP checksum (`zh:`) and the package contents checksum (`h1:`) in the dependency lock file. This helps verify a later reinstall of the same package from another source.

### Cross-platform provider lock hashes

Batch attribution: `1.12.0`.

When the registry supplies cross-platform checksums, `tofu init` records them for all supported platforms in `.terraform.lock.hcl`, including `h1:` hashes. This can replace a separate `tofu providers lock` step in mixed-platform workflows.

### Provider network mirror hashes

Batch attribution: `1.12.0`.

CLI configuration for a `network_mirror` can opt in to trusting all hashes reported by that mirror, allowing it to populate checksums for multiple platforms.

### Origin checksums for mirror-based installs

Batch attribution: `1.12.0-update-2`.

When CLI configuration routes provider installation exclusively through a mirror or another alternative source, use `tofu providers lock` to fetch official checksums from the origin registries. [Provider checksum improvements](https://opentofu.org/blog/opentofu-1-12-0/#provider-checksum-improvements)

### Checksums for cached providers

Batch attribution: `1.12.0-update-2`.

Checksum verification of locally cached providers is now scoped to the providers the command will use. [Checksum verification change](https://github.com/opentofu/opentofu/pull/2730)

### Provider network mirror metadata length

Batch attribution: `2026-11-opentofu-opentofu-release-notes`.

OpenTofu 1.12.13 and 1.13.11 use the response's `Content-Length` header to bound reads of provider metadata from a network mirror. Ensure the header matches the metadata response body when serving a mirror. [1.12 fix](https://github.com/opentofu/opentofu/pull/4882) · [1.13 fix](https://github.com/opentofu/opentofu/pull/4881)
