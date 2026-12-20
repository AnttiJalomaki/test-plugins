# Access control and TLS

## Database, command, and key permissions

### Resource sharing and ACL scope
Version boundary: Added in 9.0.0

Numbered databases share cluster resources. Database numbers are outside the scope of ACLs in Valkey 9.0.

Source: <https://valkey.io/blog/numbered-databases>

### Database-level ACLs
Version boundary: Added in 9.1.0

Use `db=` in `ACL SETUSER` to scope a user's permissions to numbered databases. This user can use databases 0 and 1 and receives `NOPERM` on `SELECT 2`.

```text
ACL SETUSER app-user on >example-password +@all ~* db=0,1
```

Source: <https://valkey.io/blog/valkey-9-1-delivers-improvements-in-security-performance-and-more/>

### Database ACL enforcement and logging
Version boundary: Changed in 9.1.1

Valkey checks `db=` permissions for every database clause of `COPY` and enforces database ACLs for `CLUSTER FLUSHSLOT`, which removes keys in the slot across all databases. When `COPY` is denied database access, `ACL LOG` reports the denied database ID.

Source: <https://raw.githubusercontent.com/valkey-io/valkey/9.1.1/00-RELEASENOTES>

### Implicit database permissions in ACL output
Version boundary: Changed in 9.1.1

`ACL LIST`, `ACL SAVE`, and `CONFIG REWRITE` omit the implicit `alldbs` rule so older versions can parse their output.

Source: <https://raw.githubusercontent.com/valkey-io/valkey/9.1.1/00-RELEASENOTES>

### Source database permissions for MOVE and COPY
Version boundary: Changed in 9.1.2

`MOVE` and `COPY` check the user's ACL access to the currently selected database, where the source key resides.

Source: <https://github.com/valkey-io/valkey/releases/tag/9.1.2>

### Write permission for HGETEX
Version boundary: Changed in 9.0.6 and 9.1.2

`HGETEX` requires ACL write permission on the hash key itself. That check applies because the command can change field TTLs or delete fields.

Source: <https://github.com/valkey-io/valkey/releases/tag/9.0.6>, <https://github.com/valkey-io/valkey/releases/tag/9.1.2>

### Destination key permissions for radius queries
Version boundary: Changed in 9.0.6 and 9.1.2

`GEORADIUS` and `GEORADIUSBYMEMBER` enforce write permissions on the destination key even when `STORE` is repeated. The 9.1.2 notes also specify this behavior for `STOREDIST` in `GEORADIUS`.

Source: <https://github.com/valkey-io/valkey/releases/tag/9.0.6>, <https://github.com/valkey-io/valkey/releases/tag/9.1.2>

### Sentinel failover permissions
Version boundary: Changed in 9.0.1

Sentinel removes the extra `+failover` ACL requirement from its failover path.

Source: <https://raw.githubusercontent.com/valkey-io/valkey/9.0.5/00-RELEASENOTES>

## ACL roles and reloads

### ACL roles
Version boundary: Added in 9.2.0

Roles are named, reusable sets of ACL selectors. Manage them with `ACL SETROLE`, `ACL DELROLE`, `ACL GETROLE`, and `ACL ROLES`, and assign them with `role:<name>` in ACL commands, the ACL file, or `valkey.conf`. For example, assign an existing `reader` role to `app` with this command.

```text
ACL SETUSER app role:reader
```

Source: <https://github.com/valkey-io/valkey/releases/tag/9.2.0>

### Verifying loaded ACLs
Version boundary: Added in 9.2.0

`ACL DIGEST` returns a fingerprint of the ACL rules in effect, including role definitions. Use it to verify which rules `ACL LOAD` applied.

Source: <https://github.com/valkey-io/valkey/releases/tag/9.2.0>

### ACL reloads and default-user subscriptions
Version boundary: Changed in 7.2.16, 8.0.13, 8.1.12, 9.0.8, 9.1.4, and 9.2.0

`ACL LOAD` disconnects clients authenticated as the default user if their Pub/Sub subscriptions are disallowed by the reloaded rules.

Source: <https://github.com/valkey-io/valkey/releases/tag/7.2.16>, <https://github.com/valkey-io/valkey/releases/tag/8.0.13>, <https://github.com/valkey-io/valkey/releases/tag/8.1.12>, <https://github.com/valkey-io/valkey/releases/tag/9.0.8>, <https://github.com/valkey-io/valkey/releases/tag/9.1.4>, <https://github.com/valkey-io/valkey/releases/tag/9.2.0>

## TLS certificates and randomness

### TLS certificate rotation and authentication
Version boundary: Added in 9.1.0

`INFO` reports TLS certificate expiration dates, and background reloading lets operators rotate certificates without downtime. TLS authentication supports certificate Subject Alternative Name (SAN) URIs.

Source: <https://valkey.io/blog/valkey-9-1-delivers-improvements-in-security-performance-and-more/>

### TLS certificate common-name matching
Version boundary: Changed in 9.0.6 and 9.1.2

When TLS certificate authentication uses the common name, Valkey compares the full name against the ACL username.

Source: <https://github.com/valkey-io/valkey/releases/tag/9.0.6>, <https://github.com/valkey-io/valkey/releases/tag/9.1.2>

### Alternate TLS server certificate
Version boundary: Added in 9.2.0

Configure a second server certificate with `tls-alt-cert-file`, `tls-alt-key-file`, and, for the key passphrase, `tls-alt-key-file-pass`. TLS `INFO` fields cover the alternate certificate, and certificate auto-reload detects changes to `tls-alt-key-file`.

```conf
tls-alt-cert-file /etc/valkey/alternate.crt
tls-alt-key-file /etc/valkey/alternate.key
```

Source: <https://github.com/valkey-io/valkey/releases/tag/9.2.0>

### TLS configuration validation
Version boundary: Changed in 9.2.0 and 9.2.1

9.2.0 rejects an empty `tls-ca-cert-dir` at startup and through `CONFIG SET`. 9.2.1 restores pre-9.2 startup and configuration loading behavior for certificates outside their validity period, such as expired roots in a `tls-ca-cert-file` bundle.

Source: <https://github.com/valkey-io/valkey/releases/tag/9.2.0>, <https://github.com/valkey-io/valkey/releases/tag/9.2.1>

### OpenSSL randomness provider
Version boundary: Changed in 9.2.0

In builds with TLS, `ACL GENPASS` and the hash function seed draw randomness from the configured OpenSSL 3 provider. This supports deployments that require a validated cryptographic module.

Source: <https://github.com/valkey-io/valkey/releases/tag/9.2.0>
