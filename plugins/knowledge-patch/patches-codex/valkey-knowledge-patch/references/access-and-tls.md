# Access control and TLS

## Database and key permissions

### Database-level ACLs

Source: `9.1.0`.

Add `db=0,1` to an ACL user to restrict its command and key permissions to databases 0 and 1. Once authenticated as that user, `SELECT 2` returns `NOPERM`.

```text
ACL SETUSER app-user on >example-password +select +get ~app:* db=0,1
```

### Database ACL enforcement and output in 9.1.1

Source: `9.1.0`.

Version 9.1.1 enforces database permissions on each `DB` clause of `COPY` and on `CLUSTER FLUSHSLOT`, which spans all databases. `ACL LOG` records the denied database ID for `COPY`. `ACL LIST`, `ACL SAVE`, and `CONFIG REWRITE` omit the implicit `alldbs` rule so older releases can parse their output.

### Source database permissions for MOVE and COPY

Source: `2026-09-valkey-io-valkey-release-notes`.

In 9.1.2, `MOVE` and `COPY` check ACL access to the currently selected database when they read a source key for a transfer.

### Write permission for HGETEX

Source: `2026-09-valkey-io-valkey-release-notes`.

In 9.0.6 and 9.1.2, `HGETEX` requires ACL write permission on the hash key itself.

### Destination key permissions for radius queries

Source: `2026-09-valkey-io-valkey-release-notes`.

The security fixes enforce destination-key ACLs for `GEORADIUS` and `GEORADIUSBYMEMBER` when `STORE` is repeated. The 9.1.2 notes also cover repeated `STOREDIST` in `GEORADIUS`.

### Sentinel failover permissions

Source: `9.0.0`.

Version 9.0.1 removes the unintended `+failover` ACL requirement from Sentinel's failover path.

## Roles and ACL reloads

### ACL roles in 9.2

Source: `2026-11-valkey-io-valkey-release-notes`.

Manage named sets of ACL selectors with `ACL SETROLE`, `ACL GETROLE`, `ACL ROLES`, and `ACL DELROLE`. Assign an existing role with `ACL SETUSER reader role:profile-read`. The same `role:<name>` rule is available in ACL files and `valkey.conf`.

### Verifying loaded ACLs in 9.2

Source: `2026-11-valkey-io-valkey-release-notes`.

Run `ACL DIGEST` after `ACL LOAD` to fingerprint the rules currently in effect. The digest includes role definitions, so editing the rules in a role changes it.

### ACL reloads and Pub/Sub subscriptions

Source: `2026-11-valkey-io-valkey-release-notes`.

The November maintenance releases and 9.2.0 disconnect default-user clients subscribed to channels that a new `ACL LOAD` disallows.

## Certificates, authentication, and randomness

### TLS certificate rotation and authentication

Source: `9.1.0`.

Use `INFO` to inspect TLS certificate expiration dates. The server supports automatic background certificate reloading for live rotation and TLS authentication using a certificate’s Subject Alternative Name URI.

### TLS certificate common-name matching

Source: `2026-09-valkey-io-valkey-release-notes`.

When authenticating with a TLS certificate common name, 9.0.6 and 9.1.2 compare the full CN against the ACL username.

### Alternate TLS server certificate in 9.2

Source: `2026-11-valkey-io-valkey-release-notes`.

Configure a second server certificate using `tls-alt-cert-file` and `tls-alt-key-file`, with `tls-alt-key-file-pass` for a password-protected key. Automatic reload detects alternate key changes, and `tls_server_cert_serial` and the primary expiry fields report the certificate loaded from `tls-cert-file`.

### TLS configuration validation

Source: `2026-11-valkey-io-valkey-release-notes`.

Version 9.2 rejects an empty `tls-ca-cert-dir` at startup and through `CONFIG SET`. Version 9.2.1 restores loading CA bundles containing certificates outside their validity period, such as an expired root in `tls-ca-cert-file`, at startup and when applying TLS configuration.

### OpenSSL randomness provider in 9.2

Source: `2026-11-valkey-io-valkey-release-notes`.

On TLS builds, `ACL GENPASS` and hash seed generation use randomness from the configured OpenSSL 3 provider. Deployments that require a validated cryptographic module can select their provider there.

