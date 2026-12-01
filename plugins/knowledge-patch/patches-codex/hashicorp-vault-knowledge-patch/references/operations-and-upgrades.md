# Operations and Upgrades

## Upgrade planning and removed features

### Enterprise upgrade path analyzer

Source batches: `2026-11-hashicorp-vault-release-notes`.

In Vault Enterprise 2.2.2, use the GUI upgrade path analyzer to plan a move between Enterprise versions. It shows version-specific breaking changes, behavior changes, and known issues, along with ordered upgrade steps and rollback guidance. [Upgrade path analyzer](https://developer.hashicorp.com/vault/docs/ui/upgrade-path-analyzer)

### Enterprise long-term support

Source batches: `1.19`.

1.19 becomes the current Enterprise LTS release, with 1.16.x moving to long-term support.

### Deprecation warnings and plugin status

Source batches: `deprecation-notices`.

Newly deprecated built-in auth and secrets plugins log warnings on unseal, and affected `POST`, `GET`, and `LIST` responses include warnings. Inspect built-in plugin status via `/sys/plugins/catalog` or with `vault plugin info auth <name>` or `vault plugin info secret <name>`.

### Pending-removal mounts

Source batches: `deprecation-notices`.

Features pending removal fail and log errors, and affected built-in auth and secrets plugins cause an immediate Vault core shutdown. In an emergency, setting `VAULT_ALLOW_PENDING_REMOVAL_MOUNTS` in the server environment can temporarily restore deprecated behavior for eligible mounts.

### Upgrades blocked by removed features

Source batches: `deprecation-notices`.

If an upgrade fails because a removed feature is still in use, downgrade to a version that can load it if needed, replace the feature, and retry the upgrade.

### Beta request limiter removed

Source batches: `change-tracker`.

Vault deprecated the beta request limiter in 1.17.0 and removed it in 1.18.0. Remove its configuration when upgrading to 1.18 or later.

### Default lease-count quota on legacy upgrades

Source batches: `change-tracker`.

Upgrading from a Vault release earlier than 1.9 to 1.16 enables a default lease-count quota. Review the quota before the upgrade if the cluster issues large numbers of leases.

## Operator requests and server configuration

### Operator endpoint authentication

Source batches: `1.19`, `1.19-changelog`, `upgrade-safety`.

In 1.19.17, `sys/generate-root`, `sys/replication/dr/secondary/generate-operation-token`, and `sys/rekey` require authentication by default. To retain unauthenticated access to a specific operation, include its corresponding value in the server's `enable_unauthenticated_access` setting: `generate-root`, `generate-operation-token`, or `rekey`.

Update affected automation to send a token.

Vault 2.0.0 requires a valid Vault token alongside seal or recovery key fragments for rekey, root-token generation, and DR operation-token generation. Update clients that submit fragments without a token before upgrading.

### Cancelling an in-progress rekey

Source batches: `1.19`, `upgrade-safety`.

Starting in 1.19.6, include the in-progress rekey operation's nonce when cancelling it.

Include the in-progress operation's nonce when cancelling a rekey after upgrading to 1.16.21, 1.17.18, 1.18.11, or 1.20.0 on those release lines.

### Canonical request paths and redirects

Source batches: `1.19`, `1.19-changelog`, `upgrade-safety`, `1.21-changelog`, `important-changes`, `2.0.4`.

Starting in 1.19.16, Vault rejects uncleaned request paths. Send canonical paths when calling the API.

In 1.19.19, Vault redirects paths containing repeated slashes or dot segments to their canonical form. Clients that send these paths can see a redirect during an upgrade from 1.19.16.

Vault 1.20.10 rejects noncanonical request paths. Normalize dot segments and repeated slashes in API clients before upgrading to that patch.

Enterprise 1.21.5 rejects noncanonical paths, including URL-encoded paths that fail canonical validation. Enterprise 1.21.8 restores redirects to cleaned paths for requests containing dot segments or repeated slashes.

Vault 2.0.0 rejects requests with path components such as `/../`, `/./`, or `//`. Normalize paths in callers that relied on redirects from patched 1.x releases.

**2.0.4:** API redirects that clean up repeated slashes now preserve query parameters such as `?list=true`.

### Duplicate HCL attributes

Source batches: `1.19-changelog`, `1.21-changelog`, `2.0.4`, `upgrade-safety`.

1.19.6 deprecates repeated attributes in HCL server configuration and ACL policy definitions. Consolidate assignments to the same attribute within a block.

1.21 rejects duplicate attributes in HCL server configuration and ACL policy definitions. During migration, set `VAULT_ALLOW_PENDING_REMOVAL_DUPLICATE_HCL_ATTRIBUTES` in the Vault server environment to downgrade these errors to warnings.

**2.0.4:** `VAULT_ALLOW_PENDING_REMOVAL_DUPLICATE_HCL_ATTRIBUTES` has been removed. Duplicate attributes in HCL server configuration or policies are now unconditional parse errors.

Before upgrading, search Vault server logs for `policy contains duplicate attributes` and correct the affected policies. Once the upgrade enforces unique attributes, creating or using a token that references an affected policy can fail.

### JSON request limits

Source batches: `1.19`, `1.19-changelog`.

Vault applies size limits to JSON request payloads starting in 1.19.9.

Tune JSON request limits with `max_json_depth`, `max_json_string_value_length`, `max_json_object_entry_count`, and `max_json_array_element_count`. From 1.19.11, rate-limit quotas are evaluated before these limits.

### TCP listener token header limit

Source batches: `2.0`, `important-changes`.

**2.0:** `max_token_header_size` defaults to 8192 bytes and caps token values in `X-Vault-Token` and `Authorization: Bearer`. Add a larger value to the existing `listener "tcp"` stanza if JWT or OIDC tokens exceed the default.

```hcl
max_token_header_size = 16384
```

In Enterprise 2.0, requests above the TCP listener's token size limit return HTTP 431 before token validation. Check `max_token_header_size` when requests carrying large JWTs return this status.

### Automatic cleanup of irrevocable leases

Source batches: `1.20-changelog`.

Set `remove_irrevocable_lease_after` in Enterprise server configuration to delete irrevocable leases once they have been expired for that duration. The minimum nonzero duration is two days.

```hcl
remove_irrevocable_lease_after = "48h"
```

### PostgreSQL storage cloud authentication

Source batches: `1.20-changelog`.

The PostgreSQL storage backend can authenticate to the database using AWS IAM, Azure Managed Identity, or GCP IAM.

### MySQL storage credentials from the environment

Source batches: `1.20-changelog`.

The MySQL storage backend accepts its username and password from `VAULT_MYSQL_USERNAME` and `VAULT_MYSQL_PASSWORD`.

### Namespace relocking

Source batches: `1.20-changelog`.

An Enterprise root token can relock a namespace managed by the Namespace API Lock feature.

## Containers and distribution

### Vault Docker Hub image

Source batches: `deprecation-notices`.

From Vault 1.12 onward, use the `hashicorp/vault` repository with an explicit release tag when replacing images from the discontinued `vault` repository.

```sh
docker pull hashicorp/vault:1.12.0
```

### Integrated storage requires explicit memory-lock configuration

Source batches: `1.20`.

Vault 1.20 requires an explicit `disable_mlock` setting when using integrated storage. This server configuration disables memory locking.

```hcl
disable_mlock = true
```

### Memory-lock capabilities and runtime user

Source batches: `1.19-changelog`, `1.19`, `1.20-changelog`, `change-tracker`, `2.0-changelog`, `2.0`.

In 1.19.16, the container image defaults to the `vault` user. Bind-mounted files and directories need permissions that allow that user to access them.

The 1.19.17 Docker image requires the `IPC_LOCK` capability. The 1.19.18 Enterprise image removes that requirement.

The Enterprise 1.20.11 container requires `IPC_LOCK`. Enterprise 1.20.12 removes the binary's memory-lock capability, so set `disable_mlock = true` for that image and disable swapping on the host if memory must stay out of swap.

Grant `IPC_LOCK` to containers running the 1.21.6 Docker image or the Community 1.20.11 image. Enterprise 1.21.7 removes the requirement.

When running the 2.0.1 container image, grant `IPC_LOCK` to the container. That release sets the capability on the Vault binary at build time.

The official 2.0.2 OCI images run as the non-root `vault` user with the `IPC_LOCK` capability removed.

### Container startup capability failures

Source batches: `change-tracker`, `important-changes`, `upgrade-safety`.

Docker images for 2.0.0, 1.21.5, 1.20.10, and 1.19.16 can fail to start at the `setfcap` step.

If the Enterprise 2.0.0 image fails at startup with `unable to set CAP_SETFCAP effective capability`, set `SKIP_SETCAP=1` in the container environment to bypass the entrypoint capability check.

The `SKIP_SETCAP=1` container environment setting also addresses the startup capability error in Enterprise 1.19.16, 1.20.10, and 1.21.5 images.

### Image packaging and removed packages

Source batches: `1.20-changelog`, `2.0.4`, `change-tracker`.

Enterprise 1.20.7 exports container images in a compressed OCI layout and builds UBI images on UBI 10 Minimal.

**2.0.4:** UBI-based Vault images remove `gnupg`, `openssl`, and `procps`. Install any of these packages explicitly in derived images that use them.

The 1.16.0 and 1.18.0 Docker images omit `curl`. Supply it explicitly if a health check or script invokes it inside the container.

### Community build availability

Source batches: `2.0`.

Community 2.0.1 omits `darwin_amd64`, `darwin_arm64`, `freebsd_386`, `freebsd_amd64`, `linux_386`, `windows_386`, and `windows_amd64` artifacts. Use 2.0.2 for those targets.

## Raft, high availability, and replication

### HA health checks

Source batches: `1.19-changelog`.

`/sys/health` returns 530 for a removed node and 474 for a standby that cannot send heartbeats to the active node. Override these codes with `removedcode` and `haunhealthycode`. The health response reports time since the last heartbeat in milliseconds, and `/sys/seal-status` and `vault status` expose `removed_from_cluster`.

### Stale and removed Raft nodes

Source batches: `1.19`, `1.19-changelog`.

With Raft integrated storage, 1.19 prevents stale nodes from serving cluster requests.

**1.19-changelog:** `sys/storage/raft/join` rejects a removed node that still has its old Raft data on disk. A removed node needs a clean Raft data directory before it can join again.

### Auto-join

Source batches: `1.20`, `1.20-changelog`.

AWS auto-join can fail at startup in 1.20.0. The failure is fixed in 1.20.3.

From 1.20.4, Raft auto-join can enforce IPv4 in dual-stack networks.

### Autopilot upgrades and redundancy zones

Source batches: `upgrade-safety`, `1.20-changelog`.

In 1.16.0, Autopilot upgrades can provision added nodes with the wrong Vault version. The fix is in 1.16.4.

In Enterprise 1.20.3, Autopilot keeps an unavailable former leader in its last known redundancy zone as a non-voter. This avoids counting it as an unzoned voter when determining quorum.

### Raft performance multiplier validation

Source batches: `1.21-changelog`.

Enterprise 1.21.8 requires a positive `performance_multiplier` in Raft storage configuration.

### Primary root tokens on DR secondaries

Source batches: `1.19`.

Starting in Enterprise 1.19.17, disaster recovery secondaries accept root tokens issued by the primary cluster.

### Cross-cluster consistent token errors

Source batches: `2.0.4`.

For invalid cross-cluster Server-Side Consistent Tokens (SSCTs) sent to active nodes of Enterprise performance secondary clusters, Vault prefers HTTP 403 over HTTP 412.

## Seals and startup diagnostics

### Post-unseal diagnostics

Source batches: `1.19`.

Use the `post_unseal_trace_directory` server setting to specify where Vault writes post-unseal diagnostics for investigating slow cluster startup.

### Duplicate HSM keys

Source batches: `1.19`.

Enterprise 1.19 can encounter duplicate HSM keys used for unsealing and seal wrapping.

### Multi-seal failover

Source batches: `1.19`.

Before Enterprise 1.19.11, a disaster or performance replication failover with multiple seals enabled could trigger a full seal rewrap.

### Seal HA keyring writes and cluster join

Source batches: `1.20-changelog`.

Enterprise 1.20.3 rejects writes to the barrier keyring while any Seal HA seal is unhealthy. Enterprise 1.20.11 allows new nodes to join clusters configured with Seal HA.

### Seal migration status

Source batches: `1.20-changelog`.

Enterprise 1.20.11 adds `migration_done_at_epoch` to `/sys/seal-status`.

### Seal wrapping, quorum, and deadlock diagnostics

Source batches: `1.19`, `1.19-changelog`, `important-changes`.

Seal wrapping can cause Raft quorum failures starting in Enterprise 1.19.18.

In Enterprise 1.19.19, include `sealwrap` in the server's `detect_deadlocks` setting to enable detection for seal wrapping.

If quorum issues follow a restart or leadership change, check whether seal-wrap deadlock detection is enabled, since its `POTENTIAL DEADLOCK` logs can indicate waits over 30 seconds. On releases where the detector is optional, omit `sealwrap` from `detect_deadlocks` during normal operation.

## Snapshot recovery

### Recovering individual secrets and copies

Source batches: `1.20`, `1.20-changelog`, `1.21`, `2.0.4`.

**1.20:** Enterprise operators can recover an individual changed or deleted secret from a snapshot on a running cluster.

Enterprise 1.20.0 supports reading, listing, and recovering KV v1 and cubbyhole secrets from a loaded integrated-storage snapshot. In 1.20.4, the database engine adds read, list, and recovery support for static roles and read support for static credentials, and the SSH engine adds CA recovery.

**1.21:** The GUI, CLI, and API can automatically load snapshots and recover a secret to a copy, preserving the original. SSH recovery also covers managed-key configuration.

**2.0.4:** Enterprise supports reading KV v2 secrets from a loaded snapshot and recovering them in place or copying them from a different path in the same mount and namespace.

### Snapshot recovery requests

Source batches: `1.21-changelog`.

Enterprise recovery requests can use `RECOVER` alongside `POST` and `PUT`. Use `X-Vault-Recover-Snapshot-Id` to pass the snapshot ID, or keep using the deprecated `recover_snapshot_id` query parameter for compatibility.

```sh
curl --request RECOVER \
  --header "X-Vault-Token: $VAULT_TOKEN" \
  --header "X-Vault-Recover-Snapshot-Id: $snapshot_id" \
  "$VAULT_ADDR/v1/secret/example"
```

### Snapshot recovery source path

Source batches: `1.21-changelog`.

For `vault recover`, use `-from=secret/old-path` to specify the source path inside the snapshot when recovering to a different live path.

### Automatic Raft snapshot loading

Source batches: `1.21-changelog`.

Set `autoload_enabled` to `true` in an Enterprise Raft automated snapshot configuration so Vault loads the snapshots for recovery.

### Forced snapshot unload

Source batches: `1.21-changelog`.

Use `vault operator raft snapshot unload -force` or `DELETE /v1/sys/storage/raft/snapshot-load/{snapshot_id}?force=true` to unload an Enterprise snapshot that is still loading or otherwise cannot be unloaded normally.

### Loaded snapshot requests on performance standbys

Source batches: `2.0.4`.

Enterprise performance standbys can serve the snapshot-load list and individual snapshot read and delete requests. They forward these requests to the active node when necessary, so clients can handle these operations without following an active-node redirect.

### Snapshot read and list metrics

Source batches: `1.20-changelog`.

Enterprise 1.20.5 tracks reads and lists against loaded snapshots with `vault.route.read-snapshot.{mount_point}` and `vault.route.list-snapshot.{mount_point}`.
