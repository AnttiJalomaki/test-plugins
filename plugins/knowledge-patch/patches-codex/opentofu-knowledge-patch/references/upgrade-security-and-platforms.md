# Upgrade, Security, and Platform Boundaries

## Migrate provisioner and container integrations

### WinRM provisioner deprecation

Batch attribution: `1.12.0`.

The `winrm` connection type for `remote-exec` and `file` emits warnings in 1.12, with errors expected in 1.13. Windows hosts can migrate to OpenSSH, and PowerShell over SSH works again with `remote-exec`.

### SSH bastion host keys

Batch attribution: `2026-11-opentofu-opentofu-release-notes`.

Starting in OpenTofu 1.12.13 and 1.13.11, SSH provisioner connections use `bastion_host_key` to verify the bastion. If your connection previously relied on `host_key` for bastion verification, set `bastion_host_key` to the same value to preserve that check. [1.12.13 release notes](https://github.com/opentofu/opentofu/releases/tag/v1.12.13) · [1.13.11 release notes](https://github.com/opentofu/opentofu/releases/tag/v1.13.11)

### TLS and SSH signature compatibility

Batch attribution: `1.11.0`.

TLS handshakes now reject SHA-1 signatures. The `remote-exec` and `file` provisioners reject SSH certificates signed with a certificate key. Use a plain signing key to issue those certificates.

### Custom container base image

Batch attribution: `1.9.0`.

Using `ghcr.io/opentofu/opentofu` as a base for custom images is deprecated and scheduled for removal in 1.10. See the [custom image build instructions](https://opentofu.org/docs/main/intro/install/docker/).

## Check platform and support boundaries

### End of 1.6 support

Batch attribution: `1.9.0`.

OpenTofu 1.6 stopped receiving security updates when 1.9.0 shipped. Upgrade 1.6 installations to at least 1.7.

### Operating system minimums and 32-bit package retirement

Batch attribution: `1.10.0`.

OpenTofu 1.10 requires Linux kernel 3.2 or later or macOS 11 Big Sur or later on those platforms.

Batch attribution: `1.11.0`.

OpenTofu now requires macOS 12 Monterey or later.

Batch attribution: `1.12.0`.

Version 1.12 is the last series to support macOS 12 Monterey, with macOS 13 Ventura expected to be the minimum for 1.13. Official 32-bit `*_386` and `*_arm` builds are planned through at least 1.13 ahead of their eventual retirement.

Batch attribution: `2026-09-opentofu-opentofu-release-notes`.

OpenTofu 1.13 is the last release series with official 32-bit packages.

### Windows ARM64 packages

Batch attribution: `2026-09-opentofu-opentofu-release-notes`.

OpenTofu publishes official Windows ARM64 (`aarch64`) packages starting with 1.13.0. [1.13.0 release notes](https://github.com/opentofu/opentofu/releases/tag/v1.13.0)

### Windows junctions in temporary paths

Batch attribution: `1.10.0`.

If `TEMP` paths through a directory junction fail after the upgrade, point `TEMP` to a direct path or use a directory symbolic link created with `mklink /d`.

## Apply security fixes

### CVE fixes on older release branches

Batch attribution: `1.8.0-update-2`.

For 1.8 installations, the fixes for CVE-2024-45336, CVE-2024-45341, and CVE-2025-22866 shipped in 1.8.9. The fix for CVE-2024-24790 shipped in 1.8.2, and the fixes for CVE-2024-45337 and CVE-2024-45338 shipped in 1.8.8.

Batch attribution: `1.9.0-update-2`.

Version 1.9.1 is the first 1.9 patch with fixes for CVE-2024-45336, CVE-2024-45341, and CVE-2025-22866.

### Security fixes on the 1.10 branch

Batch attribution: `1.10.0`.

Use 1.10.9 or later for the security fixes listed for this branch. The module tar archive and TLS certificate-chain fixes first shipped in 1.10.7.

### OCI redirect and URL resolution fixes; final 1.11 support

Batch attribution: `1.11.0-update-2`.

Version 1.11.14 fixes credential forwarding across origins during OCI package redirects and excessive resource use during `tofu init` when resolving some registry or state backend URLs. It is the final planned 1.11 patch, and 1.11 support ended August 1, 2026. [1.11 branch changelog](https://github.com/opentofu/opentofu/blob/v1.11/CHANGELOG.md#11114)

Batch attribution: `1.12.0-update-2`.

Use 1.12.6 or later for fixes to credentials being forwarded across origins during OCI package redirects and excessive resource use during URL resolution by `tofu init`. [1.12.6 advisories](https://github.com/opentofu/opentofu/blob/v1.12/CHANGELOG.md#1126)

### Security fixes on the 1.12 branch

Batch attribution: `1.12.0`.

Version 1.12.1 fixes SSH certificate revocation checks. Version 1.12.2 fixes additional SSH issues and an issue affecting OpenBao state encryption with key wrapping, and 1.12.3 fixes an arbitrary file read in Git operations.

### Encrypted Client Hello hostname privacy

Batch attribution: `1.12.0-update-2`.

Version 1.12.5 fixes a TLS issue that could expose the server hostname to a network observer even when Encrypted Client Hello was in use. [1.12.5 advisory](https://github.com/opentofu/opentofu/blob/v1.12/CHANGELOG.md#1125)

### SSH provisioner connections

Batch attribution: `2026-10-opentofu-opentofu-release-notes`.

OpenTofu 1.12.7 fixes a connection deadlock that an SSH server could trigger when contacted by a `remote-exec` or `file` provisioner. [1.12.7 security advisory](https://github.com/opentofu/opentofu/releases/tag/v1.12.7)

### HTTP/2 dependency installation

Batch attribution: `2026-10-opentofu-opentofu-release-notes`.

Versions 1.12.8 and 1.13.2 fix excessive CPU use that an untrusted HTTP/2 server could trigger while `tofu init` installs dependencies. [1.12.8 advisory](https://github.com/opentofu/opentofu/releases/tag/v1.12.8) · [1.13.2 advisory](https://github.com/opentofu/opentofu/releases/tag/v1.13.2)

### Compromised intermediate certificates

Batch attribution: `2026-10-opentofu-opentofu-release-notes`.

OpenTofu filters out compromised intermediate certificates starting in 1.12.9 on the 1.12 branch and 1.13.2 on the 1.13 branch. [1.12.9 advisory](https://github.com/opentofu/opentofu/releases/tag/v1.12.9) · [1.13.2 advisory](https://github.com/opentofu/opentofu/releases/tag/v1.13.2)

### HTTP/1 server crash advisory

Batch attribution: `2026-11-opentofu-opentofu-release-notes`.

OpenTofu 1.12.13 and 1.13.10 include Go toolchain updates that address the HTTP/1 server crash advisory GO-2026-6859. [1.12.13 release notes](https://github.com/opentofu/opentofu/releases/tag/v1.12.13) · [1.13.10 release notes](https://github.com/opentofu/opentofu/releases/tag/v1.13.10)
