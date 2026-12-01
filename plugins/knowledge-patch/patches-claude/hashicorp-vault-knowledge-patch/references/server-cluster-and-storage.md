# Server, Cluster, and Storage

## Listener and server configuration

### Integrated storage requires explicit memory-lock configuration

*Source batches: 1.20.*

Vault 1.20 requires an explicit `disable_mlock` setting when using integrated storage. This server configuration disables memory locking.

```hcl
disable_mlock = true
```

### JSON request limits

*Source batches: 1.19, 1.19-changelog.*

Vault applies size limits to JSON request payloads starting in 1.19.9. Tune them with `max_json_depth`, `max_json_string_value_length`, `max_json_object_entry_count`, and `max_json_array_element_count`. From 1.19.11, rate-limit quotas are evaluated before these limits.

### TCP listener token limits and HTTP 431

*Source batches: 2.0, important-changes.*

`max_token_header_size` defaults to 8192 bytes and caps token values in `X-Vault-Token` and `Authorization: Bearer`. Add a larger value to the existing `listener "tcp"` stanza if JWT or OIDC tokens exceed the default.

```hcl
max_token_header_size = 16384
```

In Enterprise 2.0, requests above the TCP listener's token size limit return HTTP 431 before token validation. Check `max_token_header_size` when requests carrying large JWTs return this status.

### Clearing mount response headers

*Source batches: 1.21-changelog.*

Mount tuning can unset `allowed_response_headers`.

### FIPS build crypto module

*Source batches: 1.20-changelog.*

Enterprise FIPS builds use a FIPS 140-3 cryptographic module.

### Post-quantum TLS key agreement

*Source batches: 1.20-changelog.*

The server's Go TLS stack supports `X25519MLKEM768` key agreement.

### Common Criteria mode

*Source batches: 2.0-changelog.*

Enable `common_criteria_mode` in Enterprise `feature_flags` to restrict listener TLS cipher suites. In this mode, PKI requires a chain of trust for uploaded certificates, validates the full chain with configurable time checks, treats `NotBefore` as zero, and enforces RFC 5280 minimum key usages for each extended key usage when updating roles.

## Quotas, leases, and namespaces

### Rate-limit quota grouping

*Source batches: 1.20, 1.20-changelog.*

Enterprise can apply rate-limit quotas per identity entity ID, allowing clients behind the same IP address to have separate limits. It can also apply a shared rate limit to all matching requests; scope a collective quota globally or to a namespace, mount, or path. Use the `group_by` field in the Enterprise rate-limit quota API to select the quota's grouping mode.

### Automatic cleanup of irrevocable leases

*Source batches: 1.20-changelog.*

Set `remove_irrevocable_lease_after` in Enterprise server configuration to delete irrevocable leases once they have been expired for that duration. The minimum nonzero duration is two days.

```hcl
remove_irrevocable_lease_after = "48h"
```

### Default lease-count quota on legacy upgrades

*Source batches: change-tracker.*

Upgrading from a Vault release earlier than 1.9 to 1.16 enables a default lease-count quota. Review the quota before the upgrade if the cluster issues large numbers of leases.

### Namespace relocking

*Source batches: 1.20-changelog.*

An Enterprise root token can relock a namespace managed by the Namespace API Lock feature.

### Cross-cluster consistent token errors

*Source batches: 2.0.4.*

For invalid cross-cluster Server-Side Consistent Tokens (SSCTs) sent to active nodes of Enterprise performance secondary clusters, Vault prefers HTTP 403 over HTTP 412.

## Storage backend authentication

### PostgreSQL storage cloud authentication

*Source batches: 1.20-changelog.*

The PostgreSQL storage backend can authenticate to the database using AWS IAM, Azure Managed Identity, or GCP IAM.

### MySQL storage credentials from the environment

*Source batches: 1.20-changelog.*

The MySQL storage backend accepts its username and password from `VAULT_MYSQL_USERNAME` and `VAULT_MYSQL_PASSWORD`.

## Raft membership and availability

### HA health checks

*Source batches: 1.19-changelog.*

`/sys/health` returns 530 for a removed node and 474 for a standby that cannot send heartbeats to the active node. Override these codes with `removedcode` and `haunhealthycode`. The health response reports time since the last heartbeat in milliseconds, and `/sys/seal-status` and `vault status` expose `removed_from_cluster`.

### Stale Raft nodes

*Source batches: 1.19.*

With Raft integrated storage, 1.19 prevents stale nodes from serving cluster requests.

### Rejoining removed Raft nodes

*Source batches: 1.19-changelog.*

`sys/storage/raft/join` rejects a removed node that still has its old Raft data on disk. A removed node needs a clean Raft data directory before it can join again.

### Raft auto-join address families

*Source batches: 1.20-changelog.*

From 1.20.4, Raft auto-join can enforce IPv4 in dual-stack networks.

### Raft redundancy zone failover

*Source batches: 1.20-changelog.*

In Enterprise 1.20.3, Autopilot keeps an unavailable former leader in its last known redundancy zone as a non-voter. This avoids counting it as an unzoned voter when determining quorum.

### Raft performance multiplier validation

*Source batches: 1.21-changelog.*

Enterprise 1.21.8 requires a positive `performance_multiplier` in Raft storage configuration.

## Seals and replication

### Primary root tokens on DR secondaries

*Source batches: 1.19.*

Starting in Enterprise 1.19.17, disaster recovery secondaries accept root tokens issued by the primary cluster.

### Duplicate HSM keys

*Source batches: 1.19.*

Enterprise 1.19 can encounter duplicate HSM keys used for unsealing and seal wrapping.

### Multi-seal failover

*Source batches: 1.19.*

Before Enterprise 1.19.11, a disaster or performance replication failover with multiple seals enabled could trigger a full seal rewrap.

### Seal HA keyring writes and cluster join

*Source batches: 1.20-changelog.*

Enterprise 1.20.3 rejects writes to the barrier keyring while any Seal HA seal is unhealthy. Enterprise 1.20.11 allows new nodes to join clusters configured with Seal HA.

### Seal migration status

*Source batches: 1.20-changelog.*

Enterprise 1.20.11 adds `migration_done_at_epoch` to `/sys/seal-status`.

### Seal wrapping, quorum loss, and deadlock diagnostics

*Source batches: 1.19, 1.19-changelog, important-changes.*

Seal wrapping can cause Raft quorum failures starting in Enterprise 1.19.18.

In Enterprise 1.19.19, include `sealwrap` in the server's `detect_deadlocks` setting to enable detection for seal wrapping.

If quorum issues follow a restart or leadership change, check whether seal-wrap deadlock detection is enabled, since its `POTENTIAL DEADLOCK` logs can indicate waits over 30 seconds. On releases where the detector is optional, omit `sealwrap` from `detect_deadlocks` during normal operation.

## Diagnostics

### Post-unseal diagnostics

*Source batches: 1.19.*

Use the `post_unseal_trace_directory` server setting to specify where Vault writes post-unseal diagnostics for investigating slow cluster startup.

### Vault state scan

*Source batches: 1.21-changelog.*

In 1.21.1, the `sys/reporting/scan` endpoint requires `sudo` and writes files describing Vault state to the server directory set by `reporting_scan_directory`, for example `reporting_scan_directory = "/var/lib/vault/reports"`.

### Namespace IDs in mount diagnostics

*Source batches: 2026-11-hashicorp-vault-release-notes.*

Mount setup failure logs now include the namespace ID.

## Snapshot loading and secret recovery

### Supported snapshot data and recovery destinations

*Source batches: 1.20, 1.20-changelog, 1.21, 2.0.4.*

Enterprise operators can recover an individual changed or deleted secret from a snapshot on a running cluster.

Enterprise 1.20.0 supports reading, listing, and recovering KV v1 and cubbyhole secrets from a loaded integrated-storage snapshot. In 1.20.4, the database engine adds read, list, and recovery support for static roles and read support for static credentials, and the SSH engine adds CA recovery.

The GUI, CLI, and API can automatically load snapshots and recover a secret to a copy, preserving the original. SSH recovery also covers managed-key configuration.

Enterprise supports reading KV v2 secrets from a loaded snapshot and recovering them in place or copying them from a different path in the same mount and namespace.

### Snapshot recovery requests

*Source batches: 1.21-changelog.*

Enterprise recovery requests can use `RECOVER` alongside `POST` and `PUT`. Use `X-Vault-Recover-Snapshot-Id` to pass the snapshot ID, or keep using the deprecated `recover_snapshot_id` query parameter for compatibility.

```sh
curl --request RECOVER \
  --header "X-Vault-Token: $VAULT_TOKEN" \
  --header "X-Vault-Recover-Snapshot-Id: $snapshot_id" \
  "$VAULT_ADDR/v1/secret/example"
```

### Snapshot recovery source path

*Source batches: 1.21-changelog.*

For `vault recover`, use `-from=secret/old-path` to specify the source path inside the snapshot when recovering to a different live path.

### Automatic Raft snapshot loading

*Source batches: 1.21-changelog.*

Set `autoload_enabled` to `true` in an Enterprise Raft automated snapshot configuration so Vault loads the snapshots for recovery.

### Forced snapshot unload

*Source batches: 1.21-changelog.*

Use `vault operator raft snapshot unload -force` or `DELETE /v1/sys/storage/raft/snapshot-load/{snapshot_id}?force=true` to unload an Enterprise snapshot that is still loading or otherwise cannot be unloaded normally.

### Loaded snapshot requests on performance standbys

*Source batches: 2.0.4.*

Enterprise performance standbys can serve the snapshot-load list and individual snapshot read and delete requests. They forward these requests to the active node when necessary, so clients can handle these operations without following an active-node redirect.

### Snapshot read and list metrics

*Source batches: 1.20-changelog.*

Enterprise 1.20.5 tracks reads and lists against loaded snapshots with `vault.route.read-snapshot.{mount_point}` and `vault.route.list-snapshot.{mount_point}`.
