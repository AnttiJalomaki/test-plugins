# Security and Compliance

## Activate FIPS and manage crypto policy

### FIPS activation and detection (10.0)

Set `fips=1` on the kernel command line during installation and read `/proc/sys/crypto/fips_enabled` to check runtime status. The `fips-mode-setup` command and `/etc/system-fips` indicator were removed.

### FIPS for bootable container images (10.0)

In the Containerfile, install `crypto-policies-scripts` and run `update-crypto-policies --no-reload --set FIPS`. Include a file under `/usr/lib/bootc/kargs.d/` containing `kargs = ["fips=1"]` when building a bootable disk image. For Anaconda, also pass `fips=1` at installer boot. The policy command can fail on a FIPS-enabled Podman build host, so perform that build on a host with FIPS mode disabled.

### Legacy TLS and RSA policy defaults (10.0)

`DEFAULT` disables RSA key exchange for TLS, and `LEGACY` also disallows TLS SHA-1 signatures by default. GnuTLS blocks PKCS #1 v1.5 RSA encryption and decryption under `DEFAULT`, `FUTURE`, and `FIPS` through `allow-rsa-pkcs1-encrypt = false`. FIPS-mode TLS 1.2 requires Extended Master Secret, so a RHEL 7 host needs an OS upgrade before enrolling as an IdM client of a FIPS-enabled RHEL 10 server.

### FIPS provider and legacy AD compatibility (10.1)

`openssl-fips-provider` remains the validated provider, and `dnf swap openssl-fips-provider fips-provider-next` switches to the provider submitted for validation. The restored `AD-SUPPORT-LEGACY` subpolicy enables RC4 compatibility with older Active Directory implementations.

### Post-quantum crypto policy preview (10.0)

Install `crypto-policies-pq-preview` and run `update-crypto-policies --set DEFAULT:TEST-PQ`, then reboot. This enables Technology Preview algorithms for the OpenSSL provider, GnuTLS, NSS, and OpenSSH.

### Default post-quantum crypto policy (10.1)

All predefined policies enable post-quantum algorithms, with hybrid ML-KEM key exchange and ML-DSA signatures enabled even in `FIPS`. Run `update-crypto-policies --set DEFAULT:NO-PQ` to opt out under the default policy, use `TEST-PQ` to enable pure ML-KEM in OpenSSL, and use `MLKEM768-X25519` in place of the deprecated `X25519-MLKEM768` policy name.

### Hybrid-only FUTURE policy (10.2)

The `FUTURE` system crypto policy now permits only hybrid ML-KEM key exchange. Hosts on this policy cannot reach the RHEL CDN, and Java clients cannot connect to TLS servers using the policy.

### SSH hybrid key exchange in FIPS mode (10.2)

The `FIPS` crypto policy enables `mlkem768nistp256-sha256` and `mlkem1024nistp384-sha384` in OpenSSH when the peer can negotiate them. The predefined policies also enable those algorithms in libssh, whose highest-priority key exchange is `mlkem768x25519-sha256`.

## Migrate cryptographic providers and keys

### OpenSSL hardware-token migration (10.0)

Install `pkcs11-provider` in place of `openssl-pkcs11`. Installation enables the provider and uses the p11-kit driver with tokens detected by `pcscd`, so compatible applications can load keys by `pkcs11:` URI. For FIPS-mode token loading failures, the documented workaround is `pkcs11-module-assume-fips = true` in the PKCS #11 section of `openssl.cnf`.

### OpenSSL ENGINE compatibility boundaries (10.0)

OpenSSL retains ENGINE symbols for existing binaries, but removes `engine.h` and defines `OPENSSL_NO_ENGINE` for builds. `stunnel` can use `pkcs11-provider` for tokens. Nginx lacks provider-based PKCS #11 and TPM support in 10.0, and `wpa_supplicant` can no longer load PKCS #11 URI certificates or keys for EAP-TLS.

### OpenSSL 3.5 private-key migration (10.1)

OpenSSL 3.5 supplies native ML-KEM and ML-DSA support and replaces the deprecated `oqsprovider` and `liboqs` packages for new deployments. Convert private keys that were generated in the old pre-standard format with `openssl pkcs8 -in old-private.pem -nocrypt -topk8 -out standard-private.pem`.

### OpenSSL XOF and TLS diagnostics (10.1)

OpenSSL 3.5 requires an explicit `xoflen` to finalize SHAKE-128 or SHAKE-256 with `EVP_DigestFinal` or `EVP_DigestFinal_ex`. For controlled TLS debugging, `SSLKEYLOGFILE` records session secrets, so restrict access to the resulting file.

### GnuTLS certificate and provider settings (10.1)

GnuTLS 3.8.10 supports ML-DSA X.509 authentication in TLS 1.3 and the `cert-compression-alg` option in its priority file. The system-wide `[provider]` section can designate a PKCS #11 module by path and PIN as a Technology Preview.

### GnuTLS ML-DSA private-key files (10.1-update-2)

`certtool -p` in RHEL 10.1 exports ML-DSA private keys in the standard interoperable formats. Check keys exported on 10.0 before moving them between GnuTLS and other implementations, because 10.0 used a pre-standard serialization.

### OpenCryptoki token mechanisms (10.1)

OpenCryptoki 3.25 adds SHA-3 PKCS #11 mechanisms and opaque key import via `C_CreateObject` to EP11, plus SHAKE derivation and AES-GCM wrapping to ICA and Soft tokens. CCA supports `CKM_AES_GCM` for single-part operations, CCA, Soft, and ICA support `CKM_RSA_AES_KEY_WRAP`, and P11KMIP provides a tool for importing and exporting keys to a KMIP server.

### Remote PKCS #11 client packaging (10.2)

Install `p11-kit-client` for `p11-kit-client.so`, which was previously shipped in `p11-kit-server`. The updated PKCS #11 headers are version 3.2 and include post-quantum definitions.

### NSS 3.112 protocol and validation changes (10.0-update-2)

NSS 3.112 adds DTLS 1.3 support and uses `lib::pkix` as the default certificate validator in RHEL 10.0.

### NSS post-quantum support (10.1-update-2)

NSS 3.112 in RHEL 10.1 supports storing ML-DSA signing keys in the NSS database and adds hybrid ML-KEM-1024 key exchange for TLS.

### NSS password rotation with ML-DSA keys (10.0-update-2)

Apply `RHBA-2026:3809` before changing the NSS database password for a database that contains ML-DSA keys. The update preserves seeds during password changes, and any seeds lost during earlier password changes are unrecoverable.

## Manage certificate bundles and formats

### CA bundle paths for direct consumers (10.0; 10.2)

**10.0:** Migrate direct truststore consumers to `/etc/pki/ca-trust/extracted`. For example, replace `/etc/pki/tls/certs/ca-bundle.crt` with `/etc/pki/ca-trust/extracted/pem/tls-ca-bundle.pem`.

**10.2:** The PEM certificate bundles under `/etc/pki/tls` and `/etc/ssl` are available again. Applications referencing those paths can use them on 10.2.

### PKCS #12 interoperability in FIPS mode (10.0)

OpenSSL and NSS can create RFC 9579 PKCS #12 files with PBMAC1. GnuTLS defaults to PBMAC1 for FIPS-mode export, and NSS retains the older MAC by default outside FIPS mode. Use PBMAC1 explicitly when exporting for FIPS-mode consumers.

### NSS policy scopes for PKCS #12 and S/MIME (10.0)

NSS follows system crypto policy for PKCS #12 and S/MIME. Use scoped settings such as `cipher@pkcs12`, `cipher@pkcs12-import`, `cipher@smime`, and `cipher@smime-import` to control encryption and import compatibility in a custom policy. For example, `cipher@pkcs12 = AES-256-CBC AES-128-CBC` limits PKCS #12 export to those ciphers.

### Classical certificate fallback (10.1)

For ML-DSA deployments that also need a classical certificate chain, use `server-fallback.pem` and `file-fallback.pem` under `/etc/pki/Pegasus/` for `tog-pegasus`. Set `sslCertificateFallbackFilePath` and `sslKeyFallbackFilePath` in `sblim-sfcb`, or `ssl_cert_fallback_file` and `ssl_key_fallback_file` in `openwsman`.

## Sign and verify RPMs

### Sequoia RPM signing preview (10.0)

To use the Sequoia backend for RPM signing as a Technology Preview, install `rpm-sign` and `sequoia-sq` and enable the provided macro file with `cp /usr/share/doc/rpm/macros.rpmsign-sequoia /etc/rpm/`.

### OpenPGP v6 RPM signatures (10.1)

`rpm-sequoia` verifies OpenPGP v6 and post-quantum signatures, and its post-quantum verification stays enabled even when the system crypto policy disables PQ algorithms. Ansible `rpm_key` fails on the 10.1 OpenPGP v6 release key because its GnuPG backend cannot read that key.

## Configure OpenSSH authentication

### OpenSSH host keys and PAM configuration (10.0)

Set private SSH host keys to mode `0600` and remove dependencies on the deleted `ssh_keys` group. `ssh-keygen` defaults to Ed25519 outside FIPS mode and RSA in FIPS mode. `PAMServiceName` in `sshd_config` selects the PAM service and defaults to `sshd`, independent of the executable name.

### Kerberos indicators in sshd (10.1)

Set `GSSAPIIndicators` in an `sshd_config` `Match` block, or configure it through the `sshd` system role, to enforce policy on Kerberos ticket indicators. A policy with any configured indicator also rejects tickets carrying no indicators.

### SSH canonical user matching (10.2)

Set `CanonicalMatchUser yes` in `sshd_config` to apply `Match User` rules to the account name returned by the password database, including when a client supplies a differently capitalized AD username. The `sshd` system role exposes `sshd_CanonicalMatchUser`.

### SSH GSSAPI behavior (10.2)

Set `GSSAPIDelegatedCredentials no` in `sshd_config` to refuse delegated credentials, which are accepted by default. In FIPS mode, OpenSSH now permits GSSAPI key exchange using `gss-group14-sha256`, `gss-group16-sha512`, and `gss-nistp256-sha256`.

## Migrate and inspect SELinux policy

### SELinux policy migrations (10.0)

Use `/run` in custom module file contexts because the equivalence now maps `/var/run` to `/run`. Install `selinux-policy-epel` for policy modules moved out of the base package. Rebuild policy to regenerate any binary `file_contexts.bin` files in the old format, and use `audit2allow -C` to generate CIL output.

### SELinux policy packaging and enforcement (10.1)

EPEL policy modules moved from `selinux-policy-epel` to `selinux-policy-targeted-extra` and `selinux-policy-mls-extra` in CRB. The `gnome_remote_desktop_t`, `pcmsensor_t`, and `samba_bgqd_t` domains now enforce policy, and `switcheroo-control` and `tuned-ppd` run confined.

### SELinux local configuration behavior (10.0)

`semanage` can modify an existing record on `add` and no longer sorts local `fcontext` definitions. `checkpolicy` accepts CIDR notation for `nodecon` statements.

### SELinux relabel counts (10.2)

Run `restorecon -c /path` to relabel and print the number of files changed. The command returns zero only if it relabeled at least one file.

## Filter Audit events and application execution

### Audit dispatcher filters (10.0)

The `audisp-filter` plugin forwards events to downstream Audit plugins using per-plugin allowlist or blocklist rules expressed as `ausearch` predicates. This lets a syslog plugin receive a filtered subset of the Audit stream.

### Time-based Audit rotation (10.1)

The `audit` package ships an `auditd.cron` example for scheduling log rotation by time.

### fapolicyd trust database checks (10.2)

Use `fapolicyd-cli --check-ignore_mounts --verbose` to inspect mount exclusions. Set `db_max_size = auto` to let the daemon size its trust database.

### Container startup with `fapolicyd` (10.1-update-2)

If `fapolicyd` blocks container startup, add the following rules to `/etc/fapolicyd/rules.d/25-runc.rules`. Run `fagenrules` followed by `fapolicyd-cli --reload-rules` to apply them.

```text
allow perm=any pattern=ld_so exe=/usr/bin/runc : all
allow perm=any uid=0 pattern=ld_so exe=/runc : trust=1
```

## Unlock volumes and attest hosts

### Clevis smart-card unlocking (10.0)

The `clevis-pin-pkcs11` subpackage supplies the `pkcs11` pin for unlocking LUKS volumes with a PKCS #11 device such as a smart card.

### Clevis unlocking through Trustee (10.2)

Install `clevis-pin-trustee` and bind a volume with `clevis luks bind -d <device> trustee '<config>'` to release its encryption key through a Trustee Key Broker Service after attestation. The package includes the `60clevis-pin-trustee` dracut module for early-boot root-volume unlocking.

### Keylime agent identity and log paths (10.0)

Enable device identity with `enable_iak_idevid = true`. The IAK and IDevID certificate paths default to `/var/lib/keylime/iak-cert.crt` and `/var/lib/keylime/idevid-cert.crt` and can be overridden with `iak_cert` and `idevid_cert`. Set `ima_ml_path` or `measuredboot_ml_path` for nondefault measurement log locations.

### Keylime policy and revocation migration (10.0)

Use `keylime-policy` in place of the old runtime-policy and measured-boot scripts, including `keylime_create_policy` and `create_mb_refstate`. Send revocation webhooks over HTTPS and configure the verifier's `trusted_server_ca` or system truststore with the webhook server's CA certificate.

### Keylime agent-initiated attestation (10.2)

Keylime 7.14.1 and agent 0.2.9 support push attestation, where monitored hosts initiate connections to the verifier and require no inbound listener for attestation. The agent also supports TPM-generated ECC keys and ECC-signed TLS certificates.

### FIDO Device Onboarding packages (10.2)

The fully supported Go implementation uses `go-fdo-client` and the `go-fdo-server` RPMs, including the `-manufacturer`, `-owner`, and `-rendezvous` variants. Deploy the Go components together because they are incompatible with the preview `fdo-*` RPMs and container images.

## Assess compliance and vulnerability data

### Compliance tooling and vulnerability feeds (10.0)

Use `oscap` or `oscap-ssh` after removal of `scap-workbench`, and Image Builder's OpenSCAP integration after removal of `oscap-anaconda-addon`. The RHEL 10 vulnerability feed is CSAF/VEX. OpenSCAP can still consume OVAL data from other sources.
