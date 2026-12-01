# Secrets Engines, Sync, and Rotation

## Rotation Manager scheduling and repair

### Automated credential rotation

Source batches: `1.19`.

Enterprise Rotation Manager can schedule root credential rotation for both the auth methods and secrets engines for AWS, Azure, GCP, and LDAP. Database plugins also support scheduled static-role rotation.

### Rotation schedules use UTC

Source batches: `1.19`.

Starting in Enterprise 1.19.11, Rotation Manager interprets schedule strings in UTC. Review schedules written for local time when upgrading from a release where their interpretation could drift after restart.

### Rotation execution across clusters

Source batches: `1.19-changelog`.

In Enterprise 1.19.13, scheduled rotations for shared paths run only on the primary cluster's active node. Rotations for local paths run on the active node of the cluster that owns the path.

### Automated rotation retry policies

Source batches: `2.0`.

Use reusable Enterprise rotation policies to configure retries for failed automated credential rotations. Retries use exponential backoff and handle orphaned rotations, with support for LDAP static roles and engines that support root credential rotation.

### Rotation Manager job creation

Source batches: `change-tracker`.

For Enterprise deployments where Rotation Manager fails to create jobs, upgrade to 1.19.10 or 1.20.14 on the respective release line.

### Namespace-local rotation entries and mount migration

Source batches: `1.19`, `important-changes`, `upgrade-safety`.

Enterprise 1.19.19 fixes incorrect routing of rotation entries for local mounts within namespaces. Mount migration can still cause Rotation Manager to lose track of entries in the 1.19 series.

Before upgrading an affected Enterprise performance primary to 2.0.3, set `disable_automated_rotation=true` on the affected root configuration or static role to remove its misplaced entry from shared storage. After upgrading, set it back to `false` to register the entry in local storage.

The namespace-local rotation entry repair also applies to upgrades to Enterprise 1.19.19, 1.20.13, and 1.21.8. Disable automated rotation on the affected configurations before upgrading to those patches and re-enable it afterward.

On Enterprise 1.20, 1.21, and 2.0, migrating a mount to a different name can deregister its rotation entries. Check the scheduled rotations for the renamed mount after migration.

### Static-role rotation during upgrades

Source batches: `1.19`.

Early 1.19 releases could unexpectedly rotate database and LDAP static roles during upgrades or restarts. 1.19.3 fixes both cases and restores automated rotation after unseal.

## LDAP static roles

### LDAP static-role rotation

Source batches: `2.0`.

LDAP static roles support initial passwords, self-managed rotation, rotation schedules, and retries.

### Migration and retry limits

Source batches: `2.0-changelog`, `important-changes`.

**2.0-changelog:** Enterprise LDAP moves existing static roles from the plugin-managed queue into Rotation Manager. Use the `static-migration` endpoint on the LDAP mount to inspect and manage migration progress.

Migration during LDAP plugin initialization in Enterprise 2.0 can shift an existing static role's rotation time. After migration, failed rotations stop retrying at the role's configured retry limit.

### Manual rotation and schedule reset

Source batches: `change-tracker`, `important-changes`.

Starting in Enterprise 2.0.0, manually rotating an LDAP static role leaves its rotation TTL intact. A scheduled rotation can still occur soon after a manual one.

To reset the rotation schedule in Enterprise 2.0, set `disable_automated_rotation=true` on the LDAP static role, then set it back to `false`. Re-enabling rotation resets the initial rotation time and recalculates `next_vault_rotation`.

### Self-managed mounts and the openldap alias

Source batches: `2.0-changelog`, `change-tracker`, `important-changes`.

A self-managed LDAP secrets engine configuration can omit `bindpass`, since static roles rotate with their own passwords. In 2.0.1, mounts using the `openldap` alias can also access licensed features.

In Enterprise 2.0.0, LDAP self-managed static roles fail on mounts using the built-in `openldap` type alias.

If the `openldap` alias reports a license error for self-managed static roles in Enterprise 2.0.0, enable a new mount using the `ldap` type and set `self_managed=true`.

```sh
vault secrets enable -path=ldap-self ldap
vault write ldap-self/config self_managed=true
```

### LDAP rotations on standby check-in

Source batches: `1.20`.

In 1.20.0, standby node check-in can trigger duplicate LDAP password rotations. The issue is fixed in 1.20.1.

### RACF static-role password phrases

Source batches: `1.20-changelog`.

Enterprise 1.20.3 adds RACF password phrase management for LDAP secrets engine static roles.

### Active Directory secrets engine

Source batches: `deprecation-notices`.

The Active Directory secrets engine is listed as removed, with removal targeted for Q1 2025. Replace mounts that still use this engine before upgrading.

## AWS secrets and STS

### Static roles across accounts and listing

Source batches: `1.19`, `1.20-changelog`.

**1.19:** A single AWS secrets-engine mount can manage static-role credentials across multiple AWS accounts using STS AssumeRole.

**1.20-changelog:** The AWS secrets engine supports listing its static roles. For a mount at `aws`, run `vault list aws/static-roles`.

### Configuration updates and STS endpoints

Source batches: `1.19-changelog`, `change-tracker`.

**1.19-changelog:** Writes preserve omitted AWS secrets-engine settings. To clear a stored value, send its zero value explicitly. STS configuration supports a fallback endpoint and region, and `sts_region` in the root configuration selects the region for STS calls.

```sh
vault write aws/config/root sts_region=us-west-2
```

When configuring STS on an affected 1.19 release, supply the endpoint explicitly. AWS STS configuration can fail when endpoints are omitted, and 1.19.4 fixes that failure.

### AWS secrets engine credential precedence

Source batches: `1.20-changelog`.

When workload identity federation is configured for the AWS secrets engine, it takes precedence over credentials from the environment and shared credential providers.

### AWS credential response token

Source batches: `deprecation-notices`.

Read `session_token` from AWS secrets engine AssumeRole and FederationToken credential responses. The previous response field, `security_token`, is deprecated.

## Azure credentials and application cleanup

### Static roles, metadata, and imports

Source batches: `1.21`, `2.0`, `upgrade-safety`.

**1.21:** Use static roles in the Azure secrets engine to manage long-lived Azure credentials. Initialize or import a credential for the role, then rotate it on demand.

**2.0:** Azure roles support metadata, and importing static credentials is a separate operation. The minimum TTL for static roles is 30 days.

Enterprise 1.21.1 fixes Azure static-role operations that fail in 1.21.0 because the engine cannot parse metadata as a map.

### Static credential rotation spacing and cleanup

Source batches: `change-tracker`, `important-changes`.

In Enterprise 1.21.x and 2.x, back-to-back rotations of the same Azure static credential can fail. Leave time between rotation requests. In Enterprise 2.0.0, wait a few minutes between rotations to allow changes to propagate, and remove any credentials orphaned by an earlier rotation directly in Azure.

### Separate the mount service principal from role credentials

Source batches: `change-tracker`, `important-changes`.

The Azure secrets engine allows roles to target the service principal that Vault itself uses for the mount. Use a separate service principal for the role so rotating its credentials cannot affect the mount's own authentication.

For each Azure mount and namespace, check whether any static or dynamic role's `application_object_id` identifies the same application as the mount's `client_id`. Remove matching static roles and revoke their issued credentials in Azure, and revoke active leases under `<mount>/creds/<role>` before deleting matching dynamic roles.

### Dynamic credentials and propagation

Source batches: `1.20`, `release-notes`.

New Azure dynamic credentials for ephemeral service principals can be temporarily rejected as invalid. Enterprise 1.20.13 addresses this provisioning issue.

In 2.0.3, the Azure secrets engine creates the application and initial client secret in one request. This reduces the chance that Azure rejects a newly issued dynamic credential as invalid during propagation.

### Dynamic service principal name collisions

Source batches: `important-changes`, `upgrade-safety`.

Enterprise 2.0.3 fixes intermittent Azure dynamic-role credential requests that failed in 2.0.0 with a service principal name already in use.

For intermittent dynamic credential requests that fail because the service principal name is already in use, the fix was also backported to Enterprise 1.19.19, 1.20.13, and 1.21.8.

### Azure secrets engine password policy

Source batches: `deprecation-notices`.

Remove `password_policy` from Azure secrets engine configuration. The Graph API generates application and service principal passwords and returns them to Vault.

### Azure application purge retries

Source batches: `2026-11-hashicorp-vault-release-notes`.

Retry a purge to finish permanent application cleanup after the active application has already been removed.

### Azure group membership retries

Source batches: `2026-11-hashicorp-vault-release-notes`.

Vault retries transient `403` and `404` responses from the Graph API when adding newly created service principals to Azure groups.

## Database and local account credentials

### Static database account onboarding

Source batches: `1.19`.

Enterprise can onboard existing accounts as static database roles and defer the initial credential rotation.

### Self-managed static-role escaping

Source batches: `1.20-changelog`.

Enterprise 1.20.5 applies the configured `disable_escaping` behavior to self-managed database static roles.

### Snowflake authentication and credential rotation

Source batches: `1.20`, `1.21`, `1.19`, `1.19-changelog`.

Snowflake database password authentication is deprecated in 1.20. The database secrets engine supports key-pair authentication in Community as well as Enterprise.

The Snowflake database plugin retires password authentication in 1.21.x. Move password-based connections to key-pair authentication before upgrading.

Snowflake database mounts using key-pair authentication can encounter credential refresh failures. The issue dates to 1.18.4 and remains open in the 1.19 release notes.

Enterprise 1.19.11 supports root credential rotation for Snowflake database connections using key-pair authentication.

### SQL Server lease revocation

Source batches: `1.19-changelog`, `2.0`.

In 1.19.17, SQL Server lease revocation can use the `VIEW ANY DEFINITION` server permission in place of `sysadmin`. Vault sends custom revocation statements to SQL Server as one batch.

For least-privilege MSSQL lease revocation in 2.0.1, the metadata lookup uses `VIEW SERVER STATE` alongside `VIEW ANY DEFINITION`.

### PostgreSQL rotation SQL

Source batches: `1.20-changelog`.

Starting in 1.20.3, the PostgreSQL database plugin accepts multiline SQL in `rotation_statements`.

### Private database connections

Source batches: `1.21-changelog`.

The database secrets engine supports Private Service Connect for both Cloud SQL MySQL and Cloud SQL PostgreSQL. The MySQL database plugin also supports private-IP connections.

### Linux local account rotation

Source batches: `2.0`.

The Enterprise OS secrets engine manages and rotates Linux local account credentials. Vault 2.0.2 fixes a rotation failure that could return `context deadline exceeded` during account updates.

## Secret Sync destinations and lifecycle

### Activation and follower nodes

Source batches: `change-tracker`, `upgrade-safety`.

Starting in 1.16.0, Enterprise Secret Sync requires a one-time activation flag. Perform activation outside a chroot namespace.

Follower nodes can retain a stale Secret Sync activation flag. If activation does not take effect on follower nodes, the fixes are 1.16.3 and 1.17.6 on those release lines.

### Secret Sync private endpoints

Source batches: `change-tracker`.

Secret Sync's SSRF protection introduced in 1.17.3 can block private destination endpoints. For the Enterprise issue affecting private endpoints, the fixes are 1.16.16, 1.17.12, and 1.18.5 on their respective release lines.

### Workload identity federation for Secret Sync

Source batches: `2.0`.

Configure workload identity federation for Secret Sync to publish secrets to external systems without storing static destination credentials.

### Secret Sync workload identity federation in the GUI

Source batches: `2.0-changelog`.

In 2.0.1, the GUI can configure workload identity federation for AWS, Azure, and GCP Secret Sync destinations.

### Forced Secret Sync destination deletion

Source batches: `1.19-changelog`.

Enterprise 1.19.13 adds `force_delete` to delete a destination even when its associations cannot be unsynced. The flag defaults to `false`. Secrets left at the provider require manual cleanup.

### Secret Sync fallback after KV deletion

Source batches: `1.19-changelog`.

From Enterprise 1.19.13, deleting the latest KV v2 version causes Secret Sync to publish the highest remaining active version when one exists.

### Unsyncing when a source mount is removed

Source batches: `2.0-changelog`.

Enterprise Secret Sync immediately unsyncs external secrets when their source mount is disabled or deleted. A destination that is already gone is treated as a successful unsync.

### Secret Sync with self-hosted GitHub

Source batches: `1.21-changelog`.

For a GitHub Enterprise Server destination, set `enterprise_url` to the server's base URL, such as `https://github.example.com`.

### GCP Secret Sync encryption

Source batches: `2.0.4`.

GCP Secret Manager destinations retain their per-region KMS key settings across Vault restarts. Enterprise validation failures for customer-controlled encryption return HTTP 400 in place of HTTP 500.

## KV, cloud import, and Terraform Cloud

### KV v2 version attribution

Source batches: `1.21`.

Query the key's KV v2 metadata to get the human-readable name of the user who created a specific secret version.

### Cloud secrets import

Source batches: `1.20`.

The Enterprise beta can import KV-compatible secrets from AWS, Azure, and GCP into Vault.

### Dynamic Terraform Cloud team tokens

Source batches: `1.20`.

The Terraform Cloud secrets engine can issue dynamic team tokens in Community as well as Enterprise.
