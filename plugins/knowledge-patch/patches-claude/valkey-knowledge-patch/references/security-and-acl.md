# Security, ACLs, and TLS

Batch attributions: `8.1.0`, `7.2.9`, `8.0.3`, `9.0.0`, `9.1.0`, `2026-09-valkey-io-valkey-release-notes`, `2026-10-valkey-io-valkey-release-notes`, `2026-11-valkey-io-valkey-release-notes`.

## Security patch selection

### Client eviction security update

CVE-2026-130822 affects client eviction with `maxmemory-clients` enabled. The fix is in 7.2.16, 8.0.13, 8.1.12, 9.0.8, 9.1.4, and 9.2.0.

### Security updates for all five release lines

Upgrade to 7.2.15, 8.0.12, 8.1.11, 9.0.7, or 9.1.3 on the corresponding release line for the cluster Pub/Sub fix in GHSA-f4q9-j22m-xqq9.

### Security updates for 9.0 and 9.1

Upgrade to 9.0.6 or 9.1.2 on the corresponding release line for GHSA-jcj7-v34w-v9vv, which affects servers built with `USE_RDMA` and configured with an RDMA listener. Version 9.1.2 also fixes GHSA-fq2f-crmw-q97r in Lua scripting.

### Revoked 8.0.8 release

The 8.0.8 tag was revoked because it pointed to a commit outside the 8.0 release branch. Upgrade from 8.0.7 directly to 8.0.9 or later for the intended security fixes.

### Output buffer limit for unauthenticated clients

Version 7.2.9 adds an output buffer limit for unauthenticated clients on the 7.2 release line (CVE-2025-21605).

### Security floors for the 7.2 release line

Use 7.2.14 or later for the security fixes listed below together with the output-buffer fix in 7.2.9. Subsequent fixes shipped in these versions.

- 7.2.10 fixes CVE-2025-27151 in `valkey-check-aof`, CVE-2025-32023, and CVE-2025-48367.
- 7.2.11 fixes CVE-2025-49844, CVE-2025-46817, CVE-2025-46818, and CVE-2025-46819.
- 7.2.12 fixes CVE-2026-21863 and CVE-2025-67733.
- 7.2.13 fixes CVE-2026-23479, CVE-2026-25243, and CVE-2026-23631.
- 7.2.14 fixes CVE-2026-56684 and CVE-2026-63639.

### Security floors for the 8.0 release line

Use 8.0.10 or later for the security fixes in the following list. The individual fixes first shipped in these versions.

- 8.0.3 fixes CVE-2025-21605.
- 8.0.4 fixes CVE-2025-32023 and CVE-2025-48367.
- 8.0.5 fixes CVE-2025-27151 in `valkey-check-aof`.
- 8.0.6 fixes CVE-2025-49844, CVE-2025-46817, CVE-2025-46818, and CVE-2025-46819.
- 8.0.7 fixes CVE-2026-21863 and CVE-2025-67733.
- 8.0.9 fixes CVE-2026-23479, CVE-2026-25243, and CVE-2026-23631.
- 8.0.10 fixes CVE-2026-56684 and CVE-2026-63639.

### Security floors for the 8.1 release line

Use 8.1.9 or later for the security fixes in the following list. The individual fixes first shipped in these versions.

- 8.1.1 fixes CVE-2025-21605 by limiting unauthenticated clients' output buffers.
- 8.1.2 fixes CVE-2025-27151 in `valkey-check-aof`.
- 8.1.3 fixes CVE-2025-32023 and CVE-2025-48367.
- 8.1.4 fixes CVE-2025-49844, CVE-2025-46817, CVE-2025-46818, and CVE-2025-46819.
- 8.1.6 fixes CVE-2026-21863 and CVE-2025-67733.
- 8.1.7 fixes CVE-2026-23479, CVE-2026-25243, and CVE-2026-23631.
- 8.1.9 fixes CVE-2026-56684 and CVE-2026-63639.

### Security floors for the 9.0 release line

Use 9.0.5 or later for the security fixes in the following list.

- 9.0.3 fixes CVE-2025-67733, CVE-2026-21863, and CVE-2026-27623.
- 9.0.4 fixes CVE-2026-23479, CVE-2026-25243, and CVE-2026-23631.
- 9.0.5 fixes CVE-2026-56684 and CVE-2026-63639.

### Security floor for the 9.1 release line

Version 9.1.0 fixes CVE-2026-23479, CVE-2026-25243, and CVE-2026-23631. Use 9.1.1 or later for the additional fixes for CVE-2026-56684 and CVE-2026-63639.

## Database and key authorization

### Database-level ACLs (9.1.0)

Add `db=0,1` to an ACL user to restrict its command and key permissions to databases 0 and 1. Once authenticated as that user, `SELECT 2` returns `NOPERM`.

```text
ACL SETUSER app-user on >example-password +select +get ~app:* db=0,1
```

### Database ACL enforcement and output in 9.1.1

Version 9.1.1 enforces database permissions on each `DB` clause of `COPY` and on `CLUSTER FLUSHSLOT`, which spans all databases. `ACL LOG` records the denied database ID for `COPY`. `ACL LIST`, `ACL SAVE`, and `CONFIG REWRITE` omit the implicit `alldbs` rule so older releases can parse their output.

### Source database permissions for MOVE and COPY

In 9.1.2, `MOVE` and `COPY` check ACL access to the currently selected database when they read a source key for a transfer.

### Write permission for HGETEX

In 9.0.6 and 9.1.2, `HGETEX` requires ACL write permission on the hash key itself.

### Destination key permissions for radius queries

In 9.0.6 and 9.1.2, the security fixes enforce destination-key ACLs for `GEORADIUS` and `GEORADIUSBYMEMBER` when `STORE` is repeated. The 9.1.2 notes also cover repeated `STOREDIST` in `GEORADIUS`.

Version 7.2.15 backports `GEORADIUS` destination-key ACL enforcement.

## Roles and ACL reloads

### ACL roles in 9.2

Manage named sets of ACL selectors with `ACL SETROLE`, `ACL GETROLE`, `ACL ROLES`, and `ACL DELROLE`. Assign an existing role with `ACL SETUSER reader role:profile-read`. The same `role:<name>` rule is available in ACL files and `valkey.conf`.

### Verifying loaded ACLs in 9.2

Run `ACL DIGEST` after `ACL LOAD` to fingerprint the rules currently in effect. The digest includes role definitions, so editing the rules in a role changes it.

### ACL reloads and Pub/Sub subscriptions

Versions 7.2.16, 8.0.13, 8.1.12, 9.0.8, 9.1.4, and 9.2.0 disconnect default-user clients subscribed to channels that a new `ACL LOAD` disallows.

## TLS certificates and randomness

### TLS certificate rotation and authentication (9.1.0)

Use `INFO` to inspect TLS certificate expiration dates. The server supports automatic background certificate reloading for live rotation and TLS authentication using a certificate’s Subject Alternative Name URI.

### Alternate TLS server certificate in 9.2

Configure a second server certificate using `tls-alt-cert-file` and `tls-alt-key-file`, with `tls-alt-key-file-pass` for a password-protected key. Automatic reload detects alternate key changes, and `tls_server_cert_serial` and the primary expiry fields report the certificate loaded from `tls-cert-file`.

### TLS configuration validation

Version 9.2 rejects an empty `tls-ca-cert-dir` at startup and through `CONFIG SET`. Version 9.2.1 restores loading CA bundles containing certificates outside their validity period, such as an expired root in `tls-ca-cert-file`, at startup and when applying TLS configuration.

### TLS certificate common-name matching

When authenticating with a TLS certificate common name, 9.0.6 and 9.1.2 compare the full CN against the ACL username.

### OpenSSL randomness provider in 9.2

On TLS builds, `ACL GENPASS` and hash seed generation use randomness from the configured OpenSSL 3 provider. Deployments that require a validated cryptographic module can select their provider there.
