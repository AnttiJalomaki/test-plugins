# Backends, distribution, and platforms

## Backend credential and initialization migrations

### S3 credential lookup and legacy workflow removal (1.7.0; 1.8.0)

In 1.7.0, the S3 backend follows the standard SDK credential search order, preferring credentials in backend configuration over environment variables. The deprecated `use_legacy_workflow` defaults to `false`; on that release, set it to `true` to restore the previous search order until removal.

For 1.8.0, remove `use_legacy_workflow` from existing S3 backend configurations before upgrading. The standard SDK credential lookup order is mandatory.

### Backend reinitialization with overrides (1.7.0-update-2)

Starting in 1.7.4, rerunning `tofu init -backend-config=backend.hcl` with identical settings works when the backend configuration references variables or locals. Earlier patches could report that the backend configuration had changed.

### Backend reinitialization with required arguments (1.8.0-update-2)

Version 1.8.4 can report `Backend configuration changed` during `tofu init` in an already initialized directory when the backend schema has required arguments. Upgrade to 1.8.5 or later to resolve the spurious error.

## S3 state storage and module downloads

### S3 workspace prefix permissions (1.7.0)

The S3 backend can operate with an IAM policy that omits access to the default `env:` workspace prefix.

### Native S3 state locking (1.10.0)

The `s3` backend can use the bucket to lock state directly as an alternative to DynamoDB. Use 1.10.2 or later if the lockfile requires the `x-amz-server-side-encryption` request header.

### S3 backend integrity checks (1.10.0)

`skip_s3_checksum = true` now also disables the AWS SDK's default S3 integrity checks. This can help when using an S3-compatible service with incomplete checksum support.

### Lowercase S3 proxy variables (1.7.0-update-2)

The S3 backend accepts lowercase `http_proxy` and `https_proxy` environment variables again starting in 1.7.3.

### S3 backend user agent (1.10.0-update-2)

Use 1.10.1 or later for the `s3` backend to honor `TF_APPEND_USER_AGENT` on remote state requests.

### S3 backend in mx-central-1 (1.10.0-update-2)

Starting in 1.10.0, the `s3` backend accepts `region = "mx-central-1"`.

### S3 backend object tags and region (1.11.0)

The `s3` backend can attach tags to state snapshot objects and lock objects. It also supports `region = "eusc-de-east-1"` for the European Sovereign Cloud partition. [Object tagging options](https://github.com/opentofu/opentofu/pull/3038)

### S3 backend credentials from AWS CLI login (1.12.0)

The `s3` backend automatically discovers credentials issued by `aws login`.

### S3 module credentials (1.11.0)

S3 module downloads now use the SDK credential search order, including IAM roles for service accounts. Check which identity is selected after upgrading if more than one credential source is configured.

### HTTP for S3 module downloads (1.12.0)

Module sources starting with `s3::http://` now use plaintext HTTP for custom endpoints. Use `s3::https://` to keep HTTPS for such endpoints. Official AWS hostnames continue to use HTTPS.

## AzureRM state storage and authentication

### AzureRM backend migration (1.11.0)

The `azurerm` backend ignores `endpoint` and `ARM_ENDPOINT`. Replace `msi_endpoint` or `ARM_MSI_ENDPOINT` with the `MSI_ENDPOINT` environment variable, and set at most one of `environment` and `metadata_host`. Run `tofu init -reconfigure` in an initialized directory to reload these settings at the existing state location.

### AzureRM backend authentication (1.11.0)

`use_cli` defaults to `true` and can be set to `false` to disable CLI authentication. Set `use_aks_workload_identity = true` for AKS Workload Identity Federation. Use `client_id_file_path` or `client_secret_file_path` to load those credentials from files, or `client_certificate` to supply a certificate directly. OIDC token refresh in Azure DevOps works from 1.11.3, and managed identity authentication honors the configured client ID from 1.11.5.

### AzureRM backend timeout (1.9.0)

Set `timeout_seconds = 600` inside `backend "azurerm"` to allow a longer timeout. The default is 300 seconds.

### AzureRM workspace listing (1.10.0-update-2)

Starting in 1.10.0, the `azurerm` backend honors `timeout_seconds` when listing workspaces and handles containers with large numbers of blobs.

### AzureRM workload identity federation (1.12.0)

The `azurerm` state backend supports workload identity federation from Azure DevOps and Azure Pipelines.

### AzureRM server-side encryption keys (1.12.0)

The `azurerm` backend supports customer-provided keys (CPK) as well as customer-managed keys (CMK) for server-side encryption.

## HTTP, PostgreSQL, OSS, and GCS backends

### Custom HTTP backend headers (1.7.0)

The `http` backend accepts custom request headers in its backend configuration.

### HTTP backend trace bodies (1.7.0-update-2)

Starting in 1.7.6, the HTTP backend includes request and response bodies in trace logs. For example, `TF_LOG=TRACE tofu plan` can log the state returned by the backend.

### HTTP backend force-unlock (1.10.0)

`tofu force-unlock LOCK_ID` now works with the `http` state backend.

### HTTP backend unlock on interrupted apply (1.11.0-update-2)

Starting in 1.11.3, the `http` backend releases the state lock when `tofu apply` is interrupted with Ctrl+C. [Unlock fix](https://github.com/opentofu/opentofu/issues/3624)

### PostgreSQL backend tables and locks (1.10.0)

Use distinct `table_name` and `index_name` values in each configuration's `backend "pg"` block to store independent states in one PostgreSQL database. Upgrade every OpenTofu client that uses the database together because older clients use incompatible locks and can make conflicting writes.

### OSS backend proxy exceptions (1.10.0)

The `oss` backend now honors `NO_PROXY`, so requests to listed hosts can bypass the configured HTTP or HTTPS proxy.

### GCS backend sovereign services (1.11.0)

Starting in 1.11.5, set `universe_domain` in the `gcs` backend when connecting to a sovereign service.

## Local state persistence and lock recovery

### Local state after a hard crash (1.7.0)

After a hard crash mid-apply, local `terraform.tfstate` can still contain the last persisted snapshot even if the apply already changed resources.

### Local state on the first apply (2026-11-opentofu-opentofu-release-notes)

OpenTofu 1.12.12 and 1.13.9 fix local backend state persistence when the first `tofu apply` crashes. [State persistence fix](https://github.com/opentofu/opentofu/pull/4811)

### State persistence interval (1.8.0)

Set `TF_STATE_PERSIST_INTERVAL=60 tofu apply` to configure the minimum interval between state persistence attempts during an apply, in seconds.

### Local state file formatting (1.12.0-update-2)

The `local` backend now writes indented JSON state files. The first state write after upgrading can introduce whitespace changes in line-oriented diffs. [Local state formatting](https://github.com/opentofu/opentofu/issues/1947)

### Force-unlock across version conflicts (1.7.0)

`tofu force-unlock LOCK_ID` skips the version conflict check, allowing lock recovery across version mismatches.

## Provider installation, caches, mirrors, and checksums

### Provider versions during registry migration (1.10.0)

During `tofu init`, a provider version locked under `registry.terraform.io` can carry over to `registry.opentofu.org` for providers rebuilt and republished by OpenTofu. If you explicitly keep a `registry.terraform.io` source address, use 1.10.2 or later for the corresponding plan and apply compatibility fix.

### Missing provider signing keys (1.8.0)

If `tofu init` reports that signature validation was skipped because the registry lacks a provider's GPG key, ask the provider author to submit the key to the registry.

### Concurrent provider cache use (1.10.0)

Multiple OpenTofu processes can share `TF_PLUGIN_CACHE_DIR` when the cache filesystem supports file locking. Keep valid `.terraform.lock.hcl` files in participating projects and use 1.10.5 or later for the cache lock contention fix.

### Provider installation with a shared cache on Unix (1.12.0)

Version 1.12.2 fixes provider installation failures from spurious deadlock reports when concurrent OpenTofu processes use the global plugin cache on Unix.

### Provider cache checksum conflicts (1.10.0-update-2; 1.11.0-update-2)

Provider installation fails when an existing local cache entry has a different checksum from the expected package, starting in 1.10.10 on the 1.10 branch and 1.11.7 on the 1.11 branch. Correct the conflicting entry before retrying `tofu init`. [Provider cache change](https://github.com/opentofu/opentofu/pull/4082)

### Checksums for unsigned provider ZIP archives (1.10.0)

When the source supplies a provider ZIP without signed checksums, installation records both a locally verified ZIP checksum (`zh:`) and the package contents checksum (`h1:`) in the dependency lock file. This helps verify a later reinstall of the same package from another source.

### Cross-platform provider lock hashes (1.12.0)

When the registry supplies cross-platform checksums, `tofu init` records them for all supported platforms in `.terraform.lock.hcl`, including `h1:` hashes. This can replace a separate `tofu providers lock` step in mixed-platform workflows.

### Provider network mirror hashes (1.12.0)

CLI configuration for a `network_mirror` can opt in to trusting all hashes reported by that mirror, allowing it to populate checksums for multiple platforms.

### Origin checksums for mirror-based installs (1.12.0-update-2)

When CLI configuration routes provider installation exclusively through a mirror or another alternative source, use `tofu providers lock` to fetch official checksums from the origin registries. [Provider checksum improvements](https://opentofu.org/blog/opentofu-1-12-0/#provider-checksum-improvements)

### Checksums for cached providers (1.12.0-update-2)

Checksum verification of locally cached providers is now scoped to the providers the command will use. [Checksum verification change](https://github.com/opentofu/opentofu/pull/2730)

### Provider network mirror metadata length (2026-11-opentofu-opentofu-release-notes)

OpenTofu 1.12.13 and 1.13.11 use the response's `Content-Length` header to bound reads of provider metadata from a network mirror. Ensure the header matches the metadata response body when serving a mirror. [1.12 fix](https://github.com/opentofu/opentofu/pull/4882) · [1.13 fix](https://github.com/opentofu/opentofu/pull/4881)

## Module distribution and registry downloads

### OCI module sources and provider mirrors (1.10.0)

A module's `source` can use the `oci:` scheme, for example `source = "oci://registry.example.com/infra/network:1.2.3"`. OCI registries can also serve as provider installation mirrors. [OCI distribution](https://github.com/opentofu/opentofu/issues/2540)

### Slashes in module branch names (1.7.0-update-2)

Starting in 1.7.8, module downloads from `github.com` support branch names containing slashes, such as `?ref=feature/network`.

### Custom module registry download responses (1.7.0-update-2; 1.8.0-update-2)

Starting in 1.7.4, a custom module registry can return HTTP `200 OK` with an `X-Terraform-Get` header to specify the module download location. On the 1.8 branch, use 1.8.4 or later for this response: earlier 1.8 releases could miss the download header.

### Module registry download credentials (1.12.0)

A module registry serving its own packages can direct OpenTofu to reuse the credentials from registry API calls for package downloads, removing the need for separate `.netrc` credentials for those downloads.

### Sparse files in module archives (1.11.0-update-2)

Starting in 1.11.6, module installation limits the number of sparse file entries accepted in a tar archive. [Module archive change](https://github.com/opentofu/opentofu/pull/3966)

## Operating systems, packages, and container images

### Operating system minimums (1.10.0)

OpenTofu 1.10 requires Linux kernel 3.2 or later or macOS 11 Big Sur or later on those platforms.

### macOS minimum version (1.11.0)

OpenTofu now requires macOS 12 Monterey or later.

### macOS and 32-bit package retirement (1.12.0; 2026-09-opentofu-opentofu-release-notes)

Version 1.12 is the last series to support macOS 12 Monterey, with macOS 13 Ventura expected to be the minimum for 1.13. The 1.12 guidance planned official 32-bit `*_386` and `*_arm` builds through at least 1.13 ahead of their eventual retirement. OpenTofu 1.13 is the last release series with official 32-bit packages.

### Windows ARM64 packages (2026-09-opentofu-opentofu-release-notes)

OpenTofu publishes official Windows ARM64 (`aarch64`) packages starting with 1.13.0. [1.13.0 release notes](https://github.com/opentofu/opentofu/releases/tag/v1.13.0)

### Windows junctions in temporary paths (1.10.0)

If `TEMP` paths through a directory junction fail after the upgrade, point `TEMP` to a direct path or use a directory symbolic link created with `mklink /d`.

### Custom container base image (1.9.0)

Using `ghcr.io/opentofu/opentofu` as a base for custom images is deprecated and scheduled for removal in 1.10. See the [custom image build instructions](https://opentofu.org/docs/main/intro/install/docker/).

### End of 1.6 support (1.9.0)

OpenTofu 1.6 stopped receiving security updates when 1.9.0 shipped. Upgrade 1.6 installations to at least 1.7.

## Provisioner transport compatibility

### WinRM provisioner deprecation (1.12.0)

The `winrm` connection type for `remote-exec` and `file` emits warnings in 1.12, with errors expected in 1.13. Windows hosts can migrate to OpenSSH, and PowerShell over SSH works again with `remote-exec`.

### TLS and SSH signature compatibility (1.11.0)

TLS handshakes now reject SHA-1 signatures. The `remote-exec` and `file` provisioners reject SSH certificates signed with a certificate key. Use a plain signing key to issue those certificates.

### SSH bastion host keys (2026-11-opentofu-opentofu-release-notes)

Starting in OpenTofu 1.12.13 and 1.13.11, SSH provisioner connections use `bastion_host_key` to verify the bastion. If your connection previously relied on `host_key` for bastion verification, set `bastion_host_key` to the same value to preserve that check. [1.12.13 release notes](https://github.com/opentofu/opentofu/releases/tag/v1.12.13) · [1.13.11 release notes](https://github.com/opentofu/opentofu/releases/tag/v1.13.11)

### SSH provisioner connections (2026-10-opentofu-opentofu-release-notes)

OpenTofu 1.12.7 fixes a connection deadlock that an SSH server could trigger when contacted by a `remote-exec` or `file` provisioner. [1.12.7 security advisory](https://github.com/opentofu/opentofu/releases/tag/v1.12.7)

## Security patches for archives, encryption, and network operations

### Security fixes identified by CVE (1.8.0-update-2; 1.9.0-update-2)

Fixes for CVE-2024-45336, CVE-2024-45341, and CVE-2025-22866 shipped in 1.8.9 on the 1.8 branch; 1.9.1 is the first 1.9 patch with these fixes. For 1.8 installations, the fix for CVE-2024-24790 shipped in 1.8.2, and the fixes for CVE-2024-45337 and CVE-2024-45338 shipped in 1.8.8.

### Security fixes on the 1.10 branch (1.10.0)

Use 1.10.9 or later for the security fixes listed for this branch. The module tar archive and TLS certificate-chain fixes first shipped in 1.10.7.

### Security fixes on the 1.12 branch (1.12.0)

Version 1.12.1 fixes SSH certificate revocation checks. Version 1.12.2 fixes additional SSH issues and an issue affecting OpenBao state encryption with key wrapping, and 1.12.3 fixes an arbitrary file read in Git operations.

### OCI redirect credentials, URL resolution, and support status (1.11.0-update-2; 1.12.0-update-2)

Version 1.11.14 fixes credential forwarding across origins during OCI package redirects and excessive resource use during `tofu init` when resolving some registry or state backend URLs. It is the final planned 1.11 patch, and 1.11 support ended August 1, 2026. On the 1.12 branch, use 1.12.6 or later for fixes to credentials being forwarded across origins during OCI package redirects and excessive resource use during URL resolution by `tofu init`. [1.11 branch changelog](https://github.com/opentofu/opentofu/blob/v1.11/CHANGELOG.md#11114) · [1.12.6 advisories](https://github.com/opentofu/opentofu/blob/v1.12/CHANGELOG.md#1126)

### Encrypted Client Hello hostname privacy (1.12.0-update-2)

Version 1.12.5 fixes a TLS issue that could expose the server hostname to a network observer even when Encrypted Client Hello was in use. [1.12.5 advisory](https://github.com/opentofu/opentofu/blob/v1.12/CHANGELOG.md#1125)

### HTTP/2 dependency installation (2026-10-opentofu-opentofu-release-notes)

Versions 1.12.8 and 1.13.2 fix excessive CPU use that an untrusted HTTP/2 server could trigger while `tofu init` installs dependencies. [1.12.8 advisory](https://github.com/opentofu/opentofu/releases/tag/v1.12.8) · [1.13.2 advisory](https://github.com/opentofu/opentofu/releases/tag/v1.13.2)

### Compromised intermediate certificates (2026-10-opentofu-opentofu-release-notes)

OpenTofu filters out compromised intermediate certificates starting in 1.12.9 on the 1.12 branch and 1.13.2 on the 1.13 branch. [1.12.9 advisory](https://github.com/opentofu/opentofu/releases/tag/v1.12.9) · [1.13.2 advisory](https://github.com/opentofu/opentofu/releases/tag/v1.13.2)

### HTTP/1 server crash advisory (2026-11-opentofu-opentofu-release-notes)

OpenTofu 1.12.13 and 1.13.10 include Go toolchain updates that address the HTTP/1 server crash advisory GO-2026-6859. [1.12.13 release notes](https://github.com/opentofu/opentofu/releases/tag/v1.12.13) · [1.13.10 release notes](https://github.com/opentofu/opentofu/releases/tag/v1.13.10)
