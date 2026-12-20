# Security and Compliance

## FIPS and system-wide cryptographic policies

### FIPS activation and detection
Version boundary: Removed in 10.0

`fips-mode-setup` and the `/etc/system-fips` marker were removed. For package-based installation in FIPS mode, boot the installer with `fips=1`. Read `/proc/sys/crypto/fips_enabled` to check the running system.

Source: <https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html-single/10.0_release_notes/index>

### Next OpenSSL FIPS provider package
Version boundary: Added in 10.1

`fips-provider-next` contains the next provider version submitted to NIST for validation. The validated `openssl-fips-provider` remains the default. Use `dnf swap` to switch providers.

```sh
dnf swap openssl-fips-provider fips-provider-next
```

Source: <https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html-single/10.1_release_notes/index>

### Post-quantum cryptographic policy preview
Version boundary: Added in 10.0

System-wide post-quantum cryptography is a Technology Preview. Install `crypto-policies-pq-preview`, apply the `TEST-PQ` subpolicy, and restart:

```sh
dnf install crypto-policies-pq-preview
update-crypto-policies --set DEFAULT:TEST-PQ
reboot
```

Source: <https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html-single/10.0_release_notes/index>

### Post-quantum cryptographic policy defaults
Version boundary: Changed in 10.1

All predefined crypto policies enable post-quantum algorithms by default. `LEGACY`, `DEFAULT`, and `FUTURE` give hybrid ML-KEM key exchange and ML-DSA signatures highest priority. `FIPS` enables both as well. The `TEST-PQ` subpolicy now enables pure ML-KEM in OpenSSL instead of opting the system into the earlier preview.

Source: <https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html-single/10.1_release_notes/index>

### Key exchange in the FUTURE policy
Version boundary: Removed in 10.2

The `FUTURE` system-wide cryptographic policy now allows only hybrid ML-KEM key exchange. Under this policy the release notes report that hosts cannot reach `cdn.redhat.com` and Java clients cannot connect to TLS servers running under `FUTURE`.

Source: <https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html-single/10.2_release_notes/index>

## Certificate bundles, providers, and key migration

### CA bundle path for direct consumers
Version boundary: Changed in 10.0

Scripts and applications that read `/etc/pki/tls/certs/ca-bundle.crt` directly should use `/etc/pki/ca-trust/extracted/pem/tls-ca-bundle.pem` because the former directory now uses a different representation.

Source: <https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html-single/10.0_release_notes/index>

### Certificate bundle paths restored
Version boundary: Changed in 10.2

The certificate bundles under `/etc/pki/tls` and `/etc/ssl` are available again to direct consumers. The transition to the directory-hash representation is postponed to a future major release.

Source: <https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html-single/10.2_release_notes/index>

### OpenSSL hardware token provider
Version boundary: Changed in 10.0

`pkcs11-provider` replaces the `openssl-pkcs11` engine. Installing the provider enables it automatically and defaults to loading tokens detected by `pcscd` through `p11-kit`, so supporting applications can reference keys by `pkcs11:` URI.

Source: <https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html-single/10.0_release_notes/index>

### PKCS #11 remote client packaging
Version boundary: Changed in 10.2

Install `p11-kit-client` to get the remote PKCS #11 module `p11-kit-client.so`, which moved out of `p11-kit-server`.

Source: <https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html-single/10.2_release_notes/index>

### Migration of OpenSSL post-quantum private keys
Version boundary: Changed in 10.1

OpenSSL 3.5 provides native ML-KEM and ML-DSA and uses standard private-key formats. Convert keys generated in the old `oqsprovider` format before using them with the updated implementation.

```sh
openssl pkcs8 -in old-private-key.pem -nocrypt -topk8 -out standard-private-key.pem
```

Source: <https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html-single/10.1_release_notes/index>

### NSS password changes with ML-DSA keys
Version boundary: Changed in 10.0

With the `RHBA-2026:3809` update, changing the NSS database password preserves the ML-DSA seed. Seeds lost before the update cannot be recovered.

Source: <https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html-single/10.0_release_notes/index>

## SSH configuration, authentication, and key exchange

### SSH configuration variable in the sshd system role
Version boundary: Deprecated in 10.1

Use `sshd_config` to pass OpenSSH configuration to the role. The old `sshd` variable is deprecated and might be removed in a future major release.

Source: <https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html-single/10.1_release_notes/index>

### Kerberos authentication indicators in sshd
Version boundary: Added in 10.1

Use `GSSAPIIndicators` in an `sshd_config` `Match` block to evaluate Kerberos tickets against an authentication-indicator policy. Configuring any indicator, for access or denial, rejects tickets that carry no indicators. Tickets that carry indicators must match the policy. The `sshd` system role accepts this setting as well.

Source: <https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html-single/10.1_release_notes/index>

### Canonical usernames in sshd match rules
Version boundary: Added in 10.2

Enable `CanonicalMatchUser` in `sshd_config` to match `Match User` conditions against the username resolved through the account database. The `sshd` system role exposes `sshd_CanonicalMatchUser` for this setting.

Source: <https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html-single/10.2_release_notes/index>

### Hybrid ML-KEM for SSH
Version boundary: Changed in 10.2

All predefined crypto policies enable `mlkem768nistp256-sha256`, `mlkem1024nistp384-sha384`, and the highest-priority `mlkem768x25519-sha256` for `libssh`. OpenSSH supports the two NIST-curve hybrids with FIPS mode and the `FIPS` policy when the peer also supports and prefers them.

Source: <https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html-single/10.2_release_notes/index>

## SELinux, audit, and compliance

### SELinux file contexts for custom policy
Version boundary: Changed in 10.0

SELinux now treats `/var/run` as equivalent to `/run`, so change file specifications under `/var/run` in custom modules to `/run`. Old-format `file_contexts.bin` files are ignored. Rebuild the policy to generate the new architecture-independent format.

Source: <https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html-single/10.0_release_notes/index>

### SELinux policy packages for EPEL
Version boundary: Changed in 10.1

Policy modules for EPEL packages moved from `selinux-policy-epel` to `selinux-policy-targeted-extra` and `selinux-policy-mls-extra` in CodeReady Linux Builder. The move enables automatic installation of the relevant extra policy when EPEL is enabled.

Source: <https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html-single/10.1_release_notes/index>

### Counting relabeled files with restorecon
Version boundary: Added in 10.2

`restorecon -c` still relabels files and prints how many labels changed. It exits with status 0 only when at least one file is relabeled.

Source: <https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html-single/10.2_release_notes/index>

### Audit filtering before forwarding
Version boundary: Added in 10.0

The `audisp-filter` plugin uses `ausearch` expressions to allowlist or blocklist Audit events passed to downstream plugins. Each downstream plugin can have its own match configuration.

Source: <https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html-single/10.0_release_notes/index>

### fapolicyd trust database and ignored mounts
Version boundary: Added in 10.2

Set `db_max_size = auto` in the daemon configuration for automatic trust database sizing. Use `fapolicyd-cli --check-ignore_mounts --verbose` to check the ignored-mount configuration.

Source: <https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html-single/10.2_release_notes/index>

### CVE data for OpenSCAP workflows
Version boundary: Removed in 10.0

The RHEL 10 CVE OVALv2 feed is unavailable. CSAF and VEX files replace the feed, and OpenSCAP retains its ability to read OVAL data.

Source: <https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html-single/10.0_release_notes/index>

## Attested volume unlocking

### Clevis unlocking through Trustee attestation
Version boundary: Added in 10.2

The `clevis-pin-trustee` package adds the `trustee` pin for binding LUKS volumes to a Trustee Key Broker Service that releases the key when attestation meets its policy. Use `clevis luks bind -d <device> trustee '<config>'` with the deployment's Trustee configuration. The package includes the `60clevis-pin-trustee` Dracut module for unlocking root volumes early in boot.

Source: <https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html-single/10.2_release_notes/index>

## Related tasks

- [Encrypted DNS during installation](installation-and-image-mode.md#encrypted-dns-during-installation), [FIPS boot menu on installation ISOs](installation-and-image-mode.md#fips-boot-menu-on-installation-isos), [Encrypted DNS in Ansible-managed IdM deployments](identity-and-directory-services.md#encrypted-dns-in-ansible-managed-idm-deployments), [IdM DNS over TLS from the command line](identity-and-directory-services.md#idm-dns-over-tls-from-the-command-line)
