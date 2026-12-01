# Data, storage, and Key Vault

Attribution labels identify source sections. Product versions stated in the guidance determine its applicability.

## Backup and recovery

### ASE backup operations

*Attribution: `2.74.0`.*

The `az backup container`, `item`, `policy`, and `protection` command groups support ASE backup operations.

### Azure Files backup registration with managed identity

*Attribution: `2026-11-microsoft-azure-release-notes`.*

In 2.92.0, `az backup container register` supports managed identity for Azure Files backup.

### Azure Files cross-region restore and undelete

*Attribution: `2026-10-microsoft-azure-release-notes`.*

Use `az backup restore restore-azurefileshare` for cross-region restore of a backed-up Azure file share. `az backup protection undelete` also supports soft-deleted Azure file share backup items.

### Azure Files Vault Standard backup policies

*Attribution: `2.69.0`.*

The `az backup` command group supports Vault Standard policies for Azure Files shares.

### Backup cross-region restore in Delos

*Attribution: `2.88.0`.*

`az backup` includes cross-region restore configuration for Delos cloud regions.

### Backup disk restore without a zone

*Attribution: `2.70.0`.*

Use `--target-zone NoZone` on `az backup restore restore-disks` to request a non-zonal restore.

### Backup identifiers

*Attribution: `microsoft-azure-2.69.0-azure-cli-release-notes-part-005`.*

In 2.0.30, Backup commands including `az backup item show`, `az backup recoverypoint show`, and `az backup restore restore-disks` accept resource IDs in `--resource-group` and `--vault-name`. Backup `--name` arguments also accept the name format returned by the corresponding `show` commands.

### Backup item listing across containers

*Attribution: `microsoft-azure-2.68.0-azure-cli-release-notes-part-005`.*

Starting in 2.0.25, `az backup item list` can omit `--container-name`. Its default output includes health status.

### Backup location validation

*Attribution: `microsoft-azure-2.84.0-azure-cli-release-notes-part-005`.*

In 2.0.25, `az backup protection enable-for-vm` compares locations without regard to letter case.

### Backup policy migration prompt

*Attribution: `microsoft-azure-2.69.0-azure-cli-release-notes-part-001`.*

Starting in 2.58.0, `az backup item set-policy` prompts for confirmation when migrating from a Standard policy to an Enhanced policy. Account for the prompt in unattended migrations.

### Backup reconfiguration to an alternate vault

*Attribution: `2.78.0`.*

Use `az backup protection reconfigure` to reconfigure backup protection to an alternate vault.

### Backup recovery point filtering

*Attribution: `2026-11-microsoft-azure-release-notes`.*

In 2.93.0, filter `az backup recoverypoint list` by backup type with `--restore-point-query-type` (`--rp-query-type`). Pass `--get-latest-recovery-point-only` (`--latest-rp-only`) to return only the latest match.

### Backup restores protected by a Resource Guard

*Attribution: `microsoft-azure-2.69.0-azure-cli-release-notes-part-001`.*

In 2.62.0, the `az backup restore` subcommands `restore-disks`, `restore-azurewl`, `restore-azurefiles`, and `restore-azurefileshare` accept `--tenant-id` for cross-tenant Resource Guard authorization.

### Backup Source Scan configuration

*Attribution: `2026-10-microsoft-azure-release-notes`.*

Set the vault's Defender for Cloud Source Scan state with `az backup vault update --source-scan-state`. Use `az backup item source-scan-configuration set` to enable or disable Source Scan on an individual Azure VM backup item.

### Backup vault encryption with multi-user authorization

*Attribution: `microsoft-azure-2.71.0-azure-cli-release-notes-part-001`.*

In 2.62.0, `az backup vault encryption update` supports multi-user authorization for customer-managed key operations.

### Backup vault immutability and cross-tenant Resource Guard

*Attribution: `microsoft-azure-2.76.0-azure-cli-release-notes-part-001`.*

Starting in 2.60.0, `az backup vault update` accepts `--tenant-id` for cross-tenant Resource Guard authorization. Vault immutability updates support Resource Guard protection in the same release.

### Checking VM backup across vaults

*Attribution: `microsoft-azure-2.68.0-azure-cli-release-notes-part-005`.*

Starting in 2.0.30, use `az backup protection isenabled-for-vm` to check whether any vault in the subscription is backing up the VM.

### Confidential VM OS disk restore encryption

*Attribution: `2.76.0`.*

Pass the Disk Encryption Set ID with `--cvm-os-des-id` on `az backup restore restore-disks` to encrypt the restored confidential VM OS disk.

### Cross-subscription VM registration for Backup

*Attribution: `2026-11-microsoft-azure-release-notes`.*

On `az backup container register` in 2.93.0, pass `--container-subscription-id` or `--container-sub-id` to select the source VM subscription independently of the vault subscription.

### Cross-tenant Backup Resource Guard operations

*Attribution: `azure-cli-release-notes-part-002`.*

In 2.37.0, Azure Backup added `--tenant-id` for cross-tenant Resource Guard operations, including `az backup vault resource-guard-mapping`, `az backup vault backup-properties set`, `az backup item set-policy`, `az backup policy set`, and `az backup protection disable`.

### Deleted Backup Vault recovery

*Attribution: `2.79.0`.*

Use `az backup vault deleted-vault list` to find deleted vaults and `az backup vault deleted-vault undelete` to restore one.

### Disk access settings on managed VM restores

*Attribution: `microsoft-azure-2.77.0-azure-cli-release-notes-part-001`.*

In 2.66.0, `az backup restore restore-disks` can enable disk access settings when restoring a managed VM.

### File share restore after source account deletion

*Attribution: `2.77.0`.*

`az backup restore restore-azurefileshare` supplies the required source resource ID even when the original storage account has been deleted.

### HANA Snapshot backups

*Attribution: `2.74.0`.*

`az backup` supports snapshot-based HANA backups.

### Resource Guard protection for stopping backups

*Attribution: `microsoft-azure-2.88.0-azure-cli-release-notes-part-001`.*

Starting in 2.60.0, the stop-protection operation used by `az backup protection disable` supports Resource Guard protection.

### SQL instance snapshot backups

*Attribution: `2026-11-microsoft-azure-release-notes`.*

In 2.93.0, select workload type `SQLInstance` and use a `SnapshotV2` policy with `az backup policy create` or `set`. Pass `--child-database-names` to `az backup protection enable-for-azurewl` to select databases and use `az backup protection backup-now --backup-type SnapshotFull` for an on-demand snapshot.

### SQL instance snapshot log ranges

*Attribution: `2026-11-microsoft-azure-release-notes`.*

In 2.93.0, use `az backup recoverypoint show-log-chain` with `--recovery-mode SnapshotAttachAndRecover` to query database log ranges based on a snapshot. Select the snapshot and data source with `--base-snapshot-recovery-point-id` (`--base-snapshot-rp-id`) and `--base-recovery-point-datasource-id` (`--base-datasource-id`).

### SQL instance snapshot restores

*Attribution: `2026-11-microsoft-azure-release-notes`.*

For SQL snapshot restores, `az backup recoveryconfig show` in 2.93.0 accepts `--recovery-mode SnapshotAttachAndRecover`, `--recovery-mode SnapshotAttach`, or `--no-recovery-mode`, and supports `--identity-arm-id` and `--snapshot-rg`. Use `az backup restore restore-azurewl` for alternate-location, point-in-time, or cross-region recovery.

### Standard backup policies for Trusted Launch VMs

*Attribution: `2.73.0`.*

`az backup protection enable-for-vm` accepts a Standard backup policy for a Trusted Launch VM.

### Storage accounts for VM disk restores

*Attribution: `microsoft-azure-2.76.0-azure-cli-release-notes-part-005`.*

Starting in 2.0.25, `az backup restore restore-disks` can specify a storage account for the restore.

## Cosmos DB

### Cosmos DB cross-region restores

*Attribution: `microsoft-azure-2.71.0-azure-cli-release-notes-part-001`.*

In 2.87.0, `az cosmosdb restore` preserves the source region in the request's top-level `location` when restoring to a different region, fixing cross-region restores.

### Cosmos DB dedicated gateway type

*Attribution: `microsoft-azure-2.89.0-azure-cli-release-notes-part-001`.*

Starting in 2.62.0, `az cosmosdb service create` accepts `--gateway-type` to select the type of dedicated gateway to provision.

### Cosmos DB fleet management

*Attribution: `microsoft-azure-2.82.0-azure-cli-release-notes-part-001`.*

Starting in 2.82.0, use `az cosmosdb fleet` to manage Cosmos DB fleet resources.

### Cosmos DB fleetspaces without pooled throughput

*Attribution: `2026-11-microsoft-azure-release-notes`.*

In 2.93.0, omit the throughput pool configuration or supply a null or empty configuration to create a non-pooled fleetspace with `az cosmosdb fleetspace create`.

### Cosmos DB full-text search policy

*Attribution: `2.74.0`.*

The `az cosmosdb sql container` command group supports Full Text Policy configuration for container-level full-text search.

### Cosmos DB local authentication

*Attribution: `2.82.0`.*

Pass `--disable-local-auth true` to `az cosmosdb create` or `az cosmosdb update` to disable account-key authentication.

### Cosmos DB management API version

*Attribution: `2.89.0`.*

The `az cosmosdb` module reverts from management API version `2026-03-15` to `2025-10-15`.

### Cosmos DB network bypass for Fabric workspaces

*Attribution: `2.84.0`.*

Pass Fabric workspace resource IDs to `az cosmosdb update --network-acl-bypass-resource-ids` to let those workspaces bypass the account's network ACL.

### Cosmos DB partition keys

*Attribution: `azure-cli-release-notes-part-004`.*

Starting in 2.0.76, `az cosmosdb sql container create` and `az cosmosdb gremlin graph create` require `--partition-key-path`. Supply the actual document path, for example `--partition-key-path /tenantId`.

### Cosmos DB PRPP autoscale

*Attribution: `2.68.0`.*

Use `--enable-prpp-autoscale` on `az cosmosdb create` or `az cosmosdb update` to toggle PRPP autoscale for the account.

### Cosmos DB public network access

*Attribution: `azure-cli-release-notes-part-002`.*

Starting in 2.49.0, `az cosmosdb create` and `az cosmosdb update` replace the Boolean `--enable-public-network` with `--public-network-access`, which accepts `ENABLED`, `DISABLED`, or `SECUREDBYPERIMETER`.

### Cosmos DB region offlining

*Attribution: `2.70.0`.*

Use `az cosmosdb offline-region` to take a region offline for an account.

### Cosmos DB restore checks

*Attribution: `2.76.0`.*

`az cosmosdb restore` skips the restore validations that could time out on large restores or return misleading errors.

### Cosmos DB restore polling

*Attribution: `microsoft-azure-2.78.0-azure-cli-release-notes-part-001`.*

Version 2.84.0 fixes the spurious `Database Account does not exist` error that could occur while `az cosmosdb restore` polled the restore operation.

### Cosmos DB restore with TTL disabled

*Attribution: `microsoft-azure-2.68.0-azure-cli-release-notes-part-001`.*

In 2.65.0, `az cosmosdb restore` gains `--disable-ttl` to restore with time to live disabled. Use it when restored data needs to be retained for inspection.

### DocumentDB command group migration

*Attribution: `microsoft-azure-2.74.0-azure-cli-release-notes-part-005`.*

In 2.0.6, replace the `az documentdb` command group with `az cosmosdb`. This release also adds data-plane database and collection management to the command group.

### Same-account Cosmos DB restores

*Attribution: `microsoft-azure-2.72.0-azure-cli-release-notes-part-001`.*

In 2.58.0, Cosmos DB restore commands can restore deleted resources into the same account. This applies to SQL databases and containers, MongoDB databases and collections, Gremlin databases and graphs, and tables.

### Synapse audit policy targets

*Attribution: `azure-cli-release-notes-part-003`.*

Starting in 2.29.0, a Synapse SQL or pool `audit-policy update` must specify at least one of `--blob-storage-target-state`, `--log-analytics-target-state`, and `--event-hub-target-state`. The audit policy commands drop `--blob-auditing-policy-name` in 2.31.0.

## Data services

### Database Migration Service project location

*Attribution: `2.80.0`.*

`--location` is optional on `az dms project create`.

### Lockless database migration consistency

*Attribution: `2.73.0`.*

`az dms project task create` supports a lockless option for ensuring data consistency.

### Python dependencies for Synapse Spark jobs

*Attribution: `microsoft-azure-2.79.0-azure-cli-release-notes-part-001`.*

Starting in 2.63.0, pass `--python-files "$dependency_file"` to `az synapse spark job submit` to supply a Python dependency with the job.

### Synapse managed private endpoint definitions

*Attribution: `azure-cli-release-notes-part-003`.*

Starting in 2.32.0, supply the endpoint definition through `--file` on `az synapse managed private endpoints create`. This replaces the `--resource-id` and `--group-id` arguments.

### Synapse role assignment lookup

*Attribution: `azure-cli-release-notes-part-003`.*

Starting in 2.22.0, `az synapse role assignment create` fails when `--assignee` cannot uniquely identify the principal. Pass `--assignee-object-id` to `create`, `list`, or `delete` to identify the principal directly and bypass Graph lookup.

## HDInsight and Data Lake

### Customer-managed keys for Data Lake Store

*Attribution: `microsoft-azure-2.77.0-azure-cli-release-notes-part-005`.*

In 2.0.12, `az dls enable-key-vault` can enable a customer-provided vault for account encryption. `az dls account update` supports rotating the customer-managed key.

### Data Lake Analytics compute policies

*Attribution: `microsoft-azure-2.84.0-azure-cli-release-notes-part-005`.*

Starting in 2.0.12, use `az dla account compute-policy` to manage the policies that govern job compute usage for a Data Lake Analytics account.

### Database-wide Data Lake Analytics catalog listings

*Attribution: `microsoft-azure-2.80.0-azure-cli-release-notes-part-005`.*

Starting in 2.0.6, Data Lake Analytics can list tables, table-valued functions, views, and table statistics across a database with the schema omitted. To narrow table statistics to a schema, pass the schema and omit the table name.

### HDInsight Azure Monitor Agent integration

*Attribution: `microsoft-azure-2.78.0-azure-cli-release-notes-part-001`.*

Starting in 2.64.0, use `az hdinsight azure-monitor-agent enable` or `az hdinsight azure-monitor-agent disable` to toggle the cluster's log integration. `az hdinsight azure-monitor-agent show` can retrieve the cluster's managed identity.

### HDInsight cluster and app arguments

*Attribution: `azure-cli-release-notes-part-004`.*

In 2.0.71, `az hdinsight create` renames `--storage-default-container` and `--storage-default-filesystem` to `--storage-container` and `--storage-filesystem`, and `az hdinsight resize` replaces `--target-instance-count` with `--workernode-count`, required from 2.0.74 onward. For `az hdinsight application create`, pass `--cluster-name "$cluster" --name "$app"` and use `--type`, `--marketplace-id`, `--access-mode`, and `--destination-port` for the renamed options.

### HDInsight cluster credentials

*Attribution: `2.79.0`.*

Use `az hdinsight credentials show` to inspect current cluster credentials and `az hdinsight credentials update` to change them.

### HDInsight cluster identity at creation

*Attribution: `2.79.0`.*

`az hdinsight create` supports Entra-enabled clusters and clusters that use WASB storage with a managed identity.

### HDInsight script action arguments

*Attribution: `azure-cli-release-notes-part-004`.*

Starting in 2.0.71, `az hdinsight script-action` takes the cluster through `--cluster-name` and the action name through `--name`. Use `show-execution-details --execution-id "$id"` in place of `show --script-execution-id "$id"`, and pass `execute --roles` a space-separated list such as `headnode workernode`.

### HDInsight system-assigned identity on update

*Attribution: `microsoft-azure-2.74.0-azure-cli-release-notes-part-001`.*

Starting in 2.65.0, an existing HDInsight cluster can be updated to a system-assigned identity with `--assign-identity-type SystemAssigned`.

```sh
az hdinsight update -g "$resource_group" -n "$cluster" --assign-identity-type SystemAssigned
```

### Kusto and Data Lake command groups

*Attribution: `microsoft-azure-2.68.0-azure-cli-release-notes-part-001`.*

In 2.67.0, `az kusto` moves to a CLI extension. The deprecated `az dla` module and the unsupported `az dls account network-rule` group are removed.

## Key Vault and Managed HSM

### AES key size in Key Vault output

*Attribution: `2.88.0`.*

`az keyvault key show` and `az keyvault key list` report the size of AES keys.

### Azure PowerShell version for Key Vault management

*Attribution: `key-vault-rbac-default`.*

Use Azure PowerShell `16.3.0` or later for Key Vault management commands that need API version `2026-02-01` or later.

### Creating a vault with access policies

*Attribution: `key-vault-api-and-access-control`.*

Set the Boolean `properties.enableRbacAuthorization` to `false` when creating a `Microsoft.KeyVault/vaults` resource with API version `2026-02-01` or later. The dedicated CLI and PowerShell commands expose this setting with the following flags.

```sh
az keyvault create --name "$vault_name" --resource-group "$resource_group" \
  --location "$location" --enable-rbac-authorization false
```

```powershell
New-AzKeyVault -Name $vaultName -ResourceGroupName $resourceGroupName `
    -Location $location -DisableRbacAuthorization
```

### Data-plane SDKs and the management API retirement

*Attribution: `key-vault-whats-new`.*

Keep your current Key Vault data-plane SDK versions for key, secret, and certificate operations when upgrading SDKs for the February 27, 2027 management API retirement. [Control plane SDK releases](https://learn.microsoft.com/en-us/azure/key-vault/general/whats-new#control-plane-sdk-releases)

### Default Key Vault certificate policy output

*Attribution: `microsoft-azure-2.74.0-azure-cli-release-notes-part-005`.*

In 2.0.6, `az keyvault certificate get-default-policy` exposes `validity_in_months` in place of `expires` and `not_before`. Update consumers of the default policy to read the validity period in months.

### External keys in Managed HSM

*Attribution: `2.88.0`.*

Use the preview `az keyvault ekm-connection` command group to manage External Key Manager connections. Set `--external-key-id` on `az keyvault key create` to create an EKM-backed key in Managed HSM.

### Inspecting the vault access model

*Attribution: `key-vault-api-and-access-control`.*

An existing vault uses access policies when `properties.enableRbacAuthorization` is `false` or `null`, and uses Azure RBAC when it is `true`. In PowerShell, fetch the full vault with `Get-AzKeyVault -ResourceGroupName $resourceGroupName -VaultName $vaultName` and read its `EnableRbacAuthorization` property.

```sh
az keyvault show --name "$vault_name" --resource-group "$resource_group" \
  --query '{name:name, rbacEnabled:properties.enableRbacAuthorization}' --output json
```

### Key rotation policy auditing

*Attribution: `key-vault-whats-new`.*

Use the built-in Azure Policy for Key Vault key rotation to audit whether keys have rotation configured according to your organization's requirements. [Key rotation governance](https://learn.microsoft.com/en-us/azure/key-vault/keys/how-to-configure-key-rotation#configure-key-rotation-policy-governance)

### Key Vault access policy permission casing

*Attribution: `microsoft-azure-2.76.0-azure-cli-release-notes-part-005`.*

Starting in 2.0.17, `az keyvault set-policy` accepts permission names regardless of letter case.

### Key Vault authentication on Azure Stack with AD FS

*Attribution: `microsoft-azure-2.77.0-azure-cli-release-notes-part-005`.*

Version 2.0.19 fixes Key Vault command authentication when Azure Stack uses AD FS.

### Key Vault authorization default in the CLI

*Attribution: `microsoft-azure-2.68.0-azure-cli-release-notes-part-001`.*

Starting in 2.61.0, `az keyvault create` defaults `--enable-rbac-authorization` to `true`. This CLI default applies independently of the later control plane API default.

### Key Vault certificate encoding and validity

*Attribution: `azure-cli-release-notes-part-005`.*

In 2.0.6, pass `-e PEM` or `-e DER` to `az keyvault certificate download` in place of the old encoding values. On `az keyvault certificate create`, remove `--expires` and `--not-before`, and use `--validity 12` to override the policy's validity period to 12 months.

### Key Vault commands behind a proxy

*Attribution: `microsoft-azure-2.81.0-azure-cli-release-notes-part-005`.*

Azure CLI 2.0.18 adds proxy support for `az keyvault` commands, allowing them to run from environments that route outbound requests through a proxy.

### Key Vault control plane API versions

*Attribution: `1.4.0`.*

Use `2026-02-01` for production Key Vault management calls. This stable version and `2026-03-01-preview` are available in public Azure regions and in the Mooncake and Fairfax clouds.

### Key Vault creation retries

*Attribution: `azure-cli-release-notes-part-003`.*

Starting in 2.27.0, `az keyvault create` fails if the vault already exists. For rerunnable scripts, check for the vault before creating it and use `az keyvault update` for changes to an existing vault.

### Key Vault creation under soft-delete policies

*Attribution: `microsoft-azure-2.76.0-azure-cli-release-notes-part-001`.*

In 2.87.0, `az keyvault create` explicitly sends `enableSoftDelete` in the request body. This fixes `RequestDisallowedByPolicy` errors from policies that require the property to be present in the request.

### Key Vault management API in the CLI

*Attribution: `azure-cli-release-notes-part-001`.*

Azure CLI 2.90.0 supports Key Vault control plane API version `2026-02-01` through its bundled `azure-mgmt-keyvault` 14.0.1.

### Key Vault management SDK upgrades

*Attribution: `1.4.0`.*

Management SDKs using the retiring control plane API versions will stop working on February 27, 2027. Upgrade to `Azure.ResourceManager.KeyVault` 1.4.0 or later for .NET, `armkeyvault/v2` for Go, and the latest releases of `@azure/arm-keyvault` for JavaScript, `azure-mgmt-keyvault` for Python, and `azure-resourcemanager-keyvault` for Java.

### Key Vault network bypass preservation

*Attribution: `2.69.0`.*

`az keyvault update` and `az keyvault update-hsm` preserve the existing network bypass setting when you pass `--default-action Deny` and omit `--bypass`.

### Key Vault preview API deprecation

*Attribution: `1.4.0`.*

`2026-04-01-preview` is the sole exception to the planned deprecation of Key Vault control plane preview versions with 90 days' notice. Migrate preview callers to stable `2026-02-01` or to `2026-04-01-preview` once available.

### Key Vault private endpoint limits

*Attribution: `1.4.0`.*

Key Vault now enforces its private endpoint limit per vault. If a vault exceeds the limit, reduce its private endpoint count or request an exception through Azure support. [Key Vault service limits](https://learn.microsoft.com/en-us/azure/key-vault/general/service-limits)

### Key Vault recovery and secret backups

*Attribution: `microsoft-azure-2.88.0-azure-cli-release-notes-part-005`.*

In 2.0.12, `az keyvault` adds `list-deleted`, `recover`, and `purge` for vaults. The same operations are available on the `key`, `certificate`, and `secret` command groups for individual objects, and `az keyvault secret` also adds `backup` and `restore`.

```sh
az keyvault secret backup --vault-name "$vault" --name "$secret" --file "$backup_file"
```

### Key Vault secret encoding detection

*Attribution: `microsoft-azure-2.79.0-azure-cli-release-notes-part-005`.*

Version 2.0.16 fixes automatic encoding resolution in `az keyvault secret download` when the caller lets the CLI determine the encoding.

### Key Vault signing and verification digests

*Attribution: `2.68.0`.*

Pass a base64-encoded digest to `--digest` on `az keyvault key sign` or `az keyvault key verify`.

### Key Vault soft-delete defaults

*Attribution: `azure-cli-release-notes-part-004`.*

In 2.2.0, `az keyvault create` enables soft delete by default. Starting in 2.3.0, pass `--retention-days` on `az keyvault create` or `update` to specify the retention period.

### Managed HSM backup and restore

*Attribution: `azure-cli-release-notes-part-002`.*

Use `--use-managed-identity` with `az keyvault backup start` or `az keyvault restore start` to authorize storage access without a SAS token. The flag arrived in 2.54.0 and became generally available in 2.56.0. Since 2.49.0, backup returns only `folderUrl` and successful restore returns an empty response.

### Managed HSM C-family SKUs

*Attribution: `2.71.0`.*

`az keyvault create` accepts C-family SKUs when creating a Managed HSM.

### Managed HSM IP network rules

*Attribution: `2.78.0`.*

Pass `--network-acls-ips` to `az keyvault create` when creating a Managed HSM. The `add`, `remove`, `list`, and `wait` operations under `az keyvault network-rule` also support Managed HSM IP rules.

### Managed HSM key attestation

*Attribution: `2.73.0`.*

`az keyvault key get-attestation` can retrieve a Managed HSM key's attestation.

### Managed HSM SKUs

*Attribution: `2026-11-microsoft-azure-release-notes`.*

In 2.93.0, `az keyvault create` accepts Managed HSM SKUs `Standard_B1v2`, `Standard_B5v2`, `Standard_B10v2`, `Standard_B15v2`, and `Standard_B20v2`.

### Managed HSM soft delete

*Attribution: `azure-cli-release-notes-part-003`.*

Starting in 2.23.0, `az keyvault delete --hsm-name` soft-deletes the Managed HSM. Plan cleanup and recovery around a retained deleted resource.

### Managed storage account keys deprecation

*Attribution: `key-vault-whats-new`.*

Replace Key Vault managed storage account keys with Entra ID authorization for Azure Storage. [Azure Storage authorization](https://learn.microsoft.com/en-us/azure/storage/common/authorize-data-access)

### Minimum TLS version

*Attribution: `key-vault-whats-new`.*

Key Vault requires TLS 1.2 or later. Use the sample Kusto queries in the monitoring guide to identify the TLS versions your clients use. [Key Vault monitoring queries](https://learn.microsoft.com/en-us/azure/key-vault/general/monitor-key-vault#sample-kusto-queries)

### Overwriting a downloaded secret file

*Attribution: `microsoft-azure-2.76.0-azure-cli-release-notes-part-001`.*

Starting in 2.75.0, pass `--overwrite` to `az keyvault secret download` to replace the destination file if it already exists.

```sh
az keyvault secret download --vault-name "$vault" --name "$secret" \
  --file "$output_file" --overwrite
```

### Permissions for changing the vault access model

*Attribution: `key-vault-api-and-access-control`.*

Changing `enableRbacAuthorization` requires `Microsoft.KeyVault/vaults/write`. Making that change through the Azure portal also requires `Microsoft.Authorization/roleAssignments/write`.

### PowerShell inventory of vault authorization

*Attribution: `key-vault-rbac-default`.*

`Get-AzKeyVault` lists vault summaries in the current subscription, or in one resource group with `-ResourceGroupName`. To audit `EnableRbacAuthorization`, use each summary's `VaultName` and `ResourceGroupName` to fetch the full vault before classifying it.

### PowerShell soft-delete flags and secret output

*Attribution: `key-vault-whats-new`.*

The `DisableSoftDelete` and `EnableSoftDelete` parameters of `Update-AzKeyVault` are deprecated. Update scripts that read `SecretValueText` from `Get-AzKeyVaultSecret` output because that property was removed. [October 2020 PowerShell changes](https://learn.microsoft.com/en-us/azure/key-vault/general/whats-new#october-2020)

### RBAC default for new Key Vaults

*Attribution: `1.4.0`.*

API version `2026-02-01` defaults new vaults to Azure RBAC, so explicitly select access policies for deployments that require them. Changing the access model on an existing vault requires an explicit update.

### RBAC migration policy

*Attribution: `key-vault-whats-new`.*

Use the built-in Azure Policy for Key Vault RBAC migration to audit existing vaults and require new vaults to use the Azure RBAC permission model. [RBAC migration governance](https://learn.microsoft.com/en-us/azure/key-vault/general/rbac-migration#migration-governance-with-azure-policy)

### Retirement of older management APIs

*Attribution: `key-vault-api-and-access-control`.*

Key Vault control plane API versions earlier than `2026-02-01` retire on February 27, 2027, so update the versions used by ARM, Bicep, Terraform, and direct REST management calls. Cloud Shell uses the latest API version, so verify that scripts running there work with `2026-02-01` or later.

### Secure key release policy for data disks

*Attribution: `2.82.0`.*

Use `--default-data-disk-policy` on `az keyvault key create` or `az keyvault key import` to use the default secure key release policy for data disks.

## Messaging and IoT

### Event Grid subscription commands and endpoint URLs

*Attribution: `azure-cli-release-notes-part-005`.*

In 2.0.25, move scripts using `az eventgrid topic event-subscription` or `az eventgrid resource event-subscription` to `az eventgrid event-subscription`. Replace `show-endpoint-url` with `show --include-full-endpoint-url`.

### Event Grid subscription source and event filters

*Attribution: `azure-cli-release-notes-part-004`.*

Starting in 2.0.56, use `--source-resource-id "$source_id"` on `az eventgrid event-subscription` in place of the older source-specific arguments. Starting in 2.0.67, replace `--included-event-types All` on `create` or `update` with explicit event types when filtering.

### Event Hubs and Service Bus entity status

*Attribution: `azure-cli-release-notes-part-004`.*

In 2.0.79, `az eventhubs eventhub create` and `update` remove `ReceiveDisabled` as an accepted status. The same restriction applies to `az servicebus queue` and `az servicebus topic` creation and updates.

### Event Hubs and Service Bus namespace replicas

*Attribution: `microsoft-azure-2.68.0-azure-cli-release-notes-part-001`.*

Use `az eventhubs namespace replica` to add or remove Event Hubs namespace replicas starting in 2.67.0. Service Bus namespace replica management is available under `az servicebus namespace replica` starting in 2.66.0.

### Event Hubs network security perimeter configuration

*Attribution: `2.76.0`.*

Use `az eventhubs namespace nsp-configuration show` or `az eventhubs namespace nsp-configuration list` to inspect a namespace's network security perimeter configurations.

### Event Hubs retention units

*Attribution: `azure-cli-release-notes-part-002`.*

Starting in 2.49.0, `az eventhubs eventhub create` and `az eventhubs eventhub update` replace `--message-retention` in days with `--retention-time-in-hours`. For example, migrate `--message-retention 7` to `--retention-time-in-hours 168`.

### Event Hubs timestamps and compaction lag

*Attribution: `microsoft-azure-2.68.0-azure-cli-release-notes-part-001`.*

Starting in 2.67.0, the `az eventhubs eventhub` commands accept `--timestamp-type` and `--min-compaction-lag-in-mins` for timestamp handling and the minimum compaction lag.

### IoT Device Provisioning Service update results

*Attribution: `microsoft-azure-2.71.0-azure-cli-release-notes-part-005`.*

In 2.0.27, successful creates and updates for DPS access policies and linked hubs stop returning a false `not found` error. The `az iot dps access policy` and `az iot dps linked-hub` create and update commands also accept `--no-wait`.

### IoT Hub device streams extension

*Attribution: `2.77.0`.*

The `az iot hub devicestream` command group moved to the `azure-iot` extension. Install it with `az extension add --name azure-iot` where scripts use this group.

### IoT Hub manual failover destination

*Attribution: `azure-cli-release-notes-part-004`.*

Starting in 2.0.78, remove `--failover-region` from IoT Hub manual failover calls. The command uses the assigned geo-paired secondary region.

### IoT Hub minimum TLS version

*Attribution: `2.70.0`.*

Set `--min-tls-version` on `az iot hub update` to change the minimum TLS version for an existing hub.

### IoT Hub partition count

*Attribution: `microsoft-azure-2.82.0-azure-cli-release-notes-part-005`.*

Starting in 2.0.27, `az iot hub create` lets you set the event partition count when provisioning a hub.

### IoT Hub policy creation

*Attribution: `microsoft-azure-2.71.0-azure-cli-release-notes-part-005`.*

In 2.0.15, creating an IoT Hub policy preserves existing policies. On affected earlier releases, creating one could clear other policies.

### SignalR IP network rules

*Attribution: `microsoft-azure-2.83.0-azure-cli-release-notes-part-001`.*

Starting in 2.66.0, use `az signalr network-rule ip-rule add` and `az signalr network-rule ip-rule remove` to change IP rules on an existing SignalR service.

### SignalR service and replica settings

*Attribution: `microsoft-azure-2.82.0-azure-cli-release-notes-part-001`.*

In 2.66.0, `az signalr update` can set `clientCertificate`, `disableLocalAuth`, and `enableRegionEndpoint`. Use `az signalr replica update` to set `enableRegionEndpoint` or change `unitCount` on a replica.

## MySQL and MariaDB

### Asynchronous MySQL Flexible Server restore

*Attribution: `2.84.0`.*

`az mysql flexible-server restore --no-wait` returns without waiting for the restore to finish.

### Cross-subscription MySQL restore and replica creation

*Attribution: `2.83.0`.*

`az mysql flexible-server restore`, `geo-restore`, and `replica create` can create the destination server in a different subscription from the source.

### MySQL Accelerated Logs on General Purpose

*Attribution: `2.78.0`.*

`az mysql flexible-server create` and `az mysql flexible-server update` support Accelerated Logs on the `GeneralPurpose` tier.

### MySQL Business Critical Accelerated Logs

*Attribution: `microsoft-azure-2.74.0-azure-cli-release-notes-part-001`.*

In 2.65.0, `az mysql flexible-server create` and `az mysql flexible-server update` accept `--accelerated-logs` for Business Critical servers.

### MySQL Business Critical storage redundancy

*Attribution: `2.74.0`.*

`az mysql flexible-server create` defaults to locally redundant storage for the Business Critical SKU. Set `--storage-redundancy` explicitly when provisioning requires a different redundancy option.

### MySQL custom maintenance batches

*Attribution: `2.89.0`.*

Set `--maintenance-batch` on `az mysql flexible-server update` to `Default`, `Batch1`, or `Batch2` for a custom-managed maintenance window. Omitting the option preserves the existing batch.

```sh
az mysql flexible-server update -g "$resource_group" -n "$server" --maintenance-batch Batch1
```

### MySQL Fabric Mirroring

*Attribution: `2.89.0`.*

Use `az mysql flexible-server mirroring enable` and `az mysql flexible-server mirroring disable` to control Fabric Mirroring for a server.

### MySQL Flexible Server advanced threat protection

*Attribution: `microsoft-azure-2.80.0-azure-cli-release-notes-part-001`.*

Starting in 2.59.0, use `az mysql flexible-server advanced-threat-protection-setting show` to read the setting and `update --state Enabled` or `update --state Disabled` to change it.

```sh
az mysql flexible-server advanced-threat-protection-setting update \
  --resource-group "$resource_group" --server-name "$server" --state Enabled
```

### MySQL Flexible Server backup interval

*Attribution: `2.72.0`.*

Set `--backup-interval` on `az mysql flexible-server create` to configure the backup interval.

### MySQL Flexible Server backup interval and storage redundancy

*Attribution: `2.76.0`.*

Use `--backup-interval` and `--storage-redundancy` with `az mysql flexible-server update` to configure backup frequency and storage redundancy on an existing server.

### MySQL Flexible Server connections through private endpoints

*Attribution: `microsoft-azure-2.73.0-azure-cli-release-notes-part-001`.*

In 2.67.0, `az connection create mysql-flexible` adds `--private-endpoint` for configuring a connection through a private endpoint.

### MySQL Flexible Server creation defaults

*Attribution: `2.71.0`.*

`az mysql flexible-server create` changes the defaults for `--auto-scale-iops` and `--version`. Set both explicitly in provisioning scripts that depend on the previous values.

### MySQL Flexible Server database port

*Attribution: `microsoft-azure-2.68.0-azure-cli-release-notes-part-001`.*

In 2.66.0, `az mysql flexible-server create`, `restore`, and `replica create` accept `--database-port` to set the server port during provisioning.

### MySQL Flexible Server firewall rule creation

*Attribution: `microsoft-azure-2.88.0-azure-cli-release-notes-part-001`.*

Azure CLI 2.90.0 fixes malformed requests from `az mysql flexible-server firewall-rule create` that could prevent the rule from being created.

### MySQL Flexible Server high availability modes

*Attribution: `azure-cli-release-notes-part-003`.*

Starting in 2.28.0, replace `--high-availability Enabled` on `az mysql flexible-server create` and `update` with `--high-availability ZoneRedundant` or `--high-availability SameZone`, according to the required placement.

### MySQL Flexible Server maintenance commands

*Attribution: `microsoft-azure-2.83.0-azure-cli-release-notes-part-001`.*

Starting in 2.64.0, use the `az mysql flexible-server maintenance` command group to manage server maintenance.

### MySQL Flexible Server patch strategy

*Attribution: `microsoft-azure-2.72.0-azure-cli-release-notes-part-001`.*

Starting in 2.66.0, `az mysql flexible-server create` and `az mysql flexible-server update` accept `--maintenance-policy-patch-strategy` to set the maintenance patch strategy.

### MySQL Flexible Server restore and replica acceleration

*Attribution: `2.72.0`.*

`az mysql flexible-server restore --faster-restore` and `az mysql flexible-server replica create --faster-provisioning` turn on automatic IOPS scaling for the respective operation.

### MySQL Flexible Server SKU discovery

*Attribution: `microsoft-azure-2.78.0-azure-cli-release-notes-part-001`.*

Version 2.90.0 fixes `az mysql flexible-server list-skus` returning an empty list for every region. Upgrade before relying on the command for regional SKU discovery if you encounter this behavior.

### MySQL Flexible Server upgrade to 8.4

*Attribution: `2.77.0`.*

`az mysql flexible-server upgrade` accepts `--version 8.4`.

```sh
az mysql flexible-server upgrade -g "$resource_group" -n "$server" --version 8.4
```

### MySQL Flexible Server VNet detachment

*Attribution: `microsoft-azure-2.68.0-azure-cli-release-notes-part-001`.*

Starting in 2.62.0, use `az mysql flexible-server detach-vnet` to convert a VNet-integrated server to a non-VNet server.

### MySQL geo-restore storage redundancy

*Attribution: `azure-cli-release-notes-part-001`.*

In 2.90.0, `az mysql flexible-server geo-restore` stops forcing the source server's storage redundancy onto the target. This lets a zone-redundant source be restored to a region without zone-redundant storage.

### MySQL replicas in a separate resource group

*Attribution: `microsoft-azure-2.78.0-azure-cli-release-notes-part-001`.*

Starting in 2.62.0, `az mysql flexible-server update` supports replicas whose resource group differs from their primary server's resource group.

### MySQL storage redundancy

*Attribution: `2.68.0`.*

The `az mysql flexible-server` commands for server creation, restore, replica creation, and geo-restore accept `--storage-redundancy` to select zone-redundant storage.

### MySQL storage redundancy flag removal

*Attribution: `2.87.0`.*

Remove `--storage-redundancy` from `az mysql flexible-server` backup creation, restore, geo-restore, and replica creation calls.

### On-demand MySQL backup deletion

*Attribution: `2.82.0`.*

Use `az mysql flexible-server backup delete` to remove an on-demand backup.

### Online migration to MySQL Flexible Server

*Attribution: `microsoft-azure-2.72.0-azure-cli-release-notes-part-001`.*

In 2.59.0, `az mysql flexible-server import create` supports online migration from MySQL Single Server to Flexible Server.

### Stopping MySQL import replication

*Attribution: `microsoft-azure-2.89.0-azure-cli-release-notes-part-001`.*

Starting in 2.63.0, use `az mysql flexible-server import stop-replication` to stop replication from the source MySQL Single Server to the target Flexible Server after an online import.

## NetApp Files

### Availability zones for NetApp Files volume groups

*Attribution: `microsoft-azure-2.84.0-azure-cli-release-notes-part-001`.*

Starting in 2.60.0, pass `--zones` to `az netappfiles volume-group create` to set the availability zones of volumes in the group.

### Azure NetApp Files backup commands

*Attribution: `microsoft-azure-2.68.0-azure-cli-release-notes-part-001`.*

In 2.61.0, account-level backup management moves to `az netappfiles account backup-vault`. For volume backup status, replace `az netappfiles volume backup status` with `az netappfiles volume latest-backup-status show`. Use `az netappfiles volume latest-restore-status show` for restore status.

### Azure NetApp Files clone splitting

*Attribution: `2.78.0`.*

Use `az netappfiles volume splitclonefromparent` to split a clone from its parent volume. `az netappfiles volume create` accepts `--grow-pool-clone-split` to configure pool growth for a clone split.

### Azure NetApp Files external replication

*Attribution: `microsoft-azure-2.68.0-azure-cli-release-notes-part-001`.*

Starting in 2.66.0, use `az netappfiles volume replication` with `peer-external-cluster`, `authorize-external-replication`, `perform-replication-transfer`, or `finalize-external-replication` for external replication. Volume creation and updates accept `--external-host-name`, `--external-server-name`, and `--external-volume-name`.

### Azure NetApp Files Flexible service level

*Attribution: `2.78.0`.*

`az netappfiles pool create` and `az netappfiles volume create` accept the `Flexible` service level. Set a pool's custom throughput with `--custom-throughput-mibps` on `az netappfiles pool create`.

### Azure NetApp Files KDC address

*Attribution: `microsoft-azure-2.68.0-azure-cli-release-notes-part-001`.*

In 2.66.0, `--kdc-ip` changes from a list to a single IP address on `az netappfiles account create` and `update` and on `az netappfiles account ad add` and `update`.

### Filtering deleted volume replications

*Attribution: `2.81.0`.*

Use the `--exclude` option on `az netappfiles volume replication list` to omit deleted replications from the results.

### NetApp Files account settings

*Attribution: `2.73.0`.*

`az netappfiles account create` and `update` accept `--federated-client-id` for customer-managed encryption keys in another tenant and `--nfs-v4-id-domain` for NFSv4 user ID mapping.

### NetApp Files allowed clients at volume creation

*Attribution: `microsoft-azure-2.72.0-azure-cli-release-notes-part-001`.*

Starting in 2.66.0, `az netappfiles volume create` forwards `--allowed-clients` in the create request. Earlier affected versions could accept the argument and silently omit it from the request.

### NetApp Files Breakthrough Mode

*Attribution: `2.89.0`.*

Use `--breakthrough-mode` on `az netappfiles volume create` to control whether the volume operates in Breakthrough Mode.

### NetApp Files cache resources

*Attribution: `2.87.0`.*

Manage cache resources under `az netappfiles cache`.

### NetApp Files cool access tiering

*Attribution: `2.70.0`.*

Set `--cool-access-tiering-policy` on `az netappfiles volume create` or `az netappfiles volume update` to configure cool access tiering for a volume.

### NetApp Files LDAP configuration and password refresh

*Attribution: `2026-11-microsoft-azure-release-notes`.*

In 2.93.0, use `az netappfiles account ldap-configuration` with `create`, `update`, `show`, or `delete` to manage LDAP configuration. Run `az netappfiles account refresh-ldap-bind-password` to fetch the latest bind DN password from Key Vault.

### NetApp Files network sibling sets

*Attribution: `microsoft-azure-2.82.0-azure-cli-release-notes-part-001`.*

Starting in 2.59.0, use `az netappfiles query-network-sibling-set` to inspect a network sibling set and `az netappfiles update-network-sibling-set` to change its network features.

### NetApp Files NFS and volume fields

*Attribution: `azure-cli-release-notes-part-004`.*

Starting in 2.0.76, volume creation takes `--protocol-types NFSv4.1` in place of `NFSv4`, and `--file-path` replaces `--creation-token`. Update scripts to read the export policy's `nfsv41` property and the snapshot timestamp's `created` property.

### NetApp Files path availability by zone

*Attribution: `microsoft-azure-2.74.0-azure-cli-release-notes-part-001`.*

In 2.66.0, `az netappfiles check-file-path-availability` accepts `--availability-zone` to check availability in the intended zone before creating a volume.

### NetApp Files quota checks and limits

*Attribution: `microsoft-azure-2.83.0-azure-cli-release-notes-part-001`.*

Starting in 2.59.0, use `az netappfiles check-quota-availability` to check quota availability and `az netappfiles quota-limit` to manage quota limits.

### NetApp Files ransomware reports

*Attribution: `2.85.0`.*

Set `--desired-ransomware-protection-state` on `az netappfiles volume create` or `az netappfiles volume update` to configure the volume's ransomware protection for advanced reporting. Use `az netappfiles volume ransomware-report` to work with those reports.

### NetApp Files regional placement information

*Attribution: `microsoft-azure-2.73.0-azure-cli-release-notes-part-001`.*

In 2.61.0, `az netappfiles resource region-info list` lists regional information. Use `az netappfiles resource region-info default show` to inspect storage-to-network proximity and logical zone mappings.

### NetApp Files remote volume option

*Attribution: `2.87.0`.*

`az netappfiles volume update --remote-volume-resource-id` is deprecated.

### NetApp Files resource name availability

*Attribution: `microsoft-azure-2.89.1-azure-cli-release-notes-part-001`.*

Starting in 2.59.0, use `az netappfiles check-name-availability` to check a proposed resource name before provisioning.

### NetApp Files restore resource IDs

*Attribution: `azure-cli-release-notes-part-001`.*

Starting in 2.66.0, `az netappfiles volume create` and `update` require full Azure resource IDs for `--backup-id` and `--snapshot-id`. Replace bare GUIDs in restore scripts.

### NetApp Files subscription usage

*Attribution: `microsoft-azure-2.73.0-azure-cli-release-notes-part-001`.*

In 2.73.0, use `az netappfiles usage list` and `az netappfiles usage show` to inspect usage for the current subscription.

### NetApp Files subvolume deprecation

*Attribution: `2.88.0`.*

The `az netappfiles subvolume` command group and the `--enable-subvolumes` option on `az netappfiles volume create` and `update` are deprecated and slated for removal.

### NetApp Files subvolume removal

*Attribution: `2026-11-microsoft-azure-release-notes`.*

Azure CLI 2.93.0 removes the `az netappfiles subvolume` command group and the `--enable-subvolumes` option from `az netappfiles volume create` and `update`.

### NetApp Files volume buckets

*Attribution: `2.87.0`.*

Manage buckets under `az netappfiles volume bucket`.

### NetApp Files volume encryption key sources

*Attribution: `2.70.0`.*

Under `az netappfiles account`, use `change-key-vault` to change the Key Vault or Managed HSM used for volume encryption, and `get-key-vault-status` to retrieve vault information for a key transition. Use `transitiontocmk` to switch the encryption key source for all volumes in a virtual network between platform-managed keys and Key Vault, with the transition failing if targeted volumes share an encryption sibling set with volumes from another account.

### NetApp Files volume endpoint type

*Attribution: `2.80.0`.*

`az netappfiles volume create` and `az netappfiles volume update` no longer accept `--endpoint-type`. The endpoint type is read-only.

### NetApp Files volume group placement

*Attribution: `2.73.0`.*

`--proximity-placement-group` is optional when creating a volume group.

### NetApp Files volume network features default

*Attribution: `2.87.0`.*

`az netappfiles volume create` now defaults `--network-features` to `Standard`. Set the option explicitly when provisioning requires a different value.

### NetApp Files volume quota reports

*Attribution: `2.85.0`.*

Use `az netappfiles volume list-quota-report` to list quota reports for a volume.

### Optional key vault ID for NetApp Files accounts

*Attribution: `microsoft-azure-2.75.0-azure-cli-release-notes-part-001`.*

Starting in 2.63.0, `az netappfiles account create` accepts requests that omit `--key-vault-resource-id`.

### Oracle volume groups

*Attribution: `2.74.0`.*

`az netappfiles volume-group create` supports creating volume groups for Oracle workloads.

### Populating a NetApp Files volume availability zone

*Attribution: `microsoft-azure-2.86.0-azure-cli-release-notes-part-001`.*

Starting in 2.59.0, use `az netappfiles volume populate-availability-zone` to populate availability zone information for an existing volume.

### Re-establishing NetApp Files replication

*Attribution: `microsoft-azure-2.73.0-azure-cli-release-notes-part-001`.*

Starting in 2.59.0, use `az netappfiles volume replication re-initialize` to re-establish deleted replication between volumes that share an ad hoc or policy-based snapshot.

### Volume group network features

*Attribution: `2.81.0`.*

Use `--network-features` on `az netappfiles volume-group create` to select the network features when provisioning a volume group.

## PostgreSQL

### Aurora as a PostgreSQL migration source

*Attribution: `microsoft-azure-2.70.0-azure-cli-release-notes-part-001`.*

In 2.65.0, `az postgres flexible-server migration create` accepts `AWS_AURORA` as the PostgreSQL migration source type. Set `"sourceType": "AWS_AURORA"` in the migration properties JSON.

### Changing PostgreSQL Flexible Server public access

*Attribution: `microsoft-azure-2.76.0-azure-cli-release-notes-part-001`.*

Starting in 2.62.0, `az postgres flexible-server update` can enable or disable public network access on an existing server.

### Compute selection during PostgreSQL point-in-time restore

*Attribution: `2026-10-microsoft-azure-release-notes`.*

Pass `--sku-name` and `--tier` to `az postgres flexible-server restore` to choose the restored server's compute during point-in-time restore.

### High availability updates on PostgreSQL 11 and 12

*Attribution: `2.77.0`.*

`az postgres flexible-server update` skips Fabric mirroring validation when changing high availability on PostgreSQL 11 or 12.

### Neon Postgres connections

*Attribution: `2.71.0`.*

Use the `neon-postgres` target under Service Connector's `connection create` commands to connect to Neon Postgres Serverless.

### PostgreSQL 11 end-of-life handling

*Attribution: `2.75.0`.*

`az postgres flexible-server create` now also treats PostgreSQL 11 as end of life. Select a supported major version when provisioning a server.

### PostgreSQL 16 as the creation default

*Attribution: `microsoft-azure-2.71.0-azure-cli-release-notes-part-001`.*

Azure CLI 2.63.0 changes the default major version of `az postgres flexible-server create` to 16. Pin `--version` in provisioning scripts that rely on a specific major version.

### PostgreSQL 18 major upgrade

*Attribution: `2.82.0`.*

`az postgres flexible-server upgrade` accepts `--version 18` for a major version upgrade.

### PostgreSQL authentication at server creation

*Attribution: `2.71.0`.*

`az postgres flexible-server create` supports adding an administrator during creation with `--active-directory-auth Enabled`. With `--password-auth Disabled`, the command skips password generation.

### PostgreSQL automatic backup names

*Attribution: `2.87.0`.*

`az postgres flexible-server backup create` generates a backup name when none is supplied.

### PostgreSQL autonomous tuning

*Attribution: `2.82.0`.*

Replace the deprecated `az postgres flexible-server index-tuning` command group with `az postgres flexible-server autonomous-tuning`. The latter provides `list-index-recommendations` and `list-table-recommendations`.

### PostgreSQL backup name collisions

*Attribution: `2.89.0`.*

`az postgres flexible-server backup create` avoids auto-generated name collisions after backups have been deleted.

### PostgreSQL Burstable storage restriction

*Attribution: `2.77.0`.*

`az postgres flexible-server create`, `update`, and `restore` no longer support Premium SSD v2 with the Burstable compute tier.

### PostgreSQL cluster option removal

*Attribution: `2.87.0`.*

`az postgres flexible-server create` and `az postgres flexible-server update` no longer accept `--cluster-option`.

### PostgreSQL database name validation

*Attribution: `microsoft-azure-2.73.0-azure-cli-release-notes-part-001`.*

Starting in 2.73.0, `az postgres flexible-server create` and `az postgres flexible-server db create` validate the database name supplied to the command.

### PostgreSQL elastic cluster creation flag deprecation

*Attribution: `2.86.0`.*

The CLI announces the upcoming deprecation of `--cluster-option` on `az postgres flexible-server create`.

### PostgreSQL elastic cluster database name

*Attribution: `2.82.0`.*

`az postgres flexible-server create` accepts a database name when creating an elastic cluster. The name defaults to unset.

### PostgreSQL Elastic Cluster upgrades

*Attribution: `2026-11-microsoft-azure-release-notes`.*

In 2.93.0, `az postgres flexible-server upgrade` supports Elastic Clusters.

### PostgreSQL Fabric mirroring database lists

*Attribution: `2.71.0`.*

Pass database names as space-separated arguments to `az postgres flexible-server fabric-mirroring start` and `az postgres flexible-server fabric-mirroring update-databases`, for example `db1 db2`.

### PostgreSQL Fabric mirroring with high availability

*Attribution: `2.69.0`.*

On servers with high availability enabled, `az postgres flexible-server fabric-mirroring` blocks `start`, `stop`, and `update-databases`.

*Attribution: `2.82.0`.*

On PostgreSQL 17 and later, `az postgres flexible-server fabric-mirroring start` can start mirroring with high availability enabled.

### PostgreSQL Flexible Server creation arguments

*Attribution: `2.80.0`.*

Pass `--version` explicitly on `az postgres flexible-server create` to select a major version. The CLI no longer supplies a default version and removes `--create-default-database` and `--database-name` from server creation, so provision any required database separately.

### PostgreSQL Flexible Server creation defaults

*Attribution: `2.73.0`.*

`az postgres flexible-server create` defaults to PostgreSQL 17 and selects the default SKU from the location capabilities API. `--create-default-database` defaults to `Disabled`, so scripts that need the default database must opt in explicitly.

### PostgreSQL Flexible Server elastic cluster replicas

*Attribution: `2.76.0`.*

`az postgres flexible-server replica create` and `az postgres flexible-server replica promote` support elastic clusters.

### PostgreSQL Flexible Server elastic clusters

*Attribution: `2.68.0`.*

Create an elastic cluster with `az postgres flexible-server create --cluster-option ElasticCluster`. Use `--show-cluster` on `az postgres flexible-server list` to list elastic clusters and `--node-count` on `az postgres flexible-server update` to scale a cluster up.

### PostgreSQL Flexible Server identity and Fabric mirroring

*Attribution: `2.68.0`.*

Use the `az postgres flexible-server identity` command group to manage the server's system-assigned managed identity and `az postgres flexible-server fabric-mirroring` to configure database mirroring to Fabric.

### PostgreSQL Flexible Server log file listings

*Attribution: `microsoft-azure-2.80.0-azure-cli-release-notes-part-001`.*

Version 2.86.0 fixes an `AttributeError` that could prevent `az postgres flexible-server server-logs list` from listing log files.

### PostgreSQL Flexible Server long-term retention command removal

*Attribution: `2.85.0`.*

The `az postgres flexible-server long-term-retention` command group is scheduled for removal.

### PostgreSQL Flexible Server major version upgrades

*Attribution: `2.72.0`.*

`az postgres flexible-server upgrade` checks server capabilities for the requested version. Use `--version 17` where the server capabilities report that the upgrade is available.

### PostgreSQL Flexible Server migration arguments

*Attribution: `azure-cli-release-notes-part-003`.*

In 2.28.0, `az postgres flexible-server migration` renames `--migration-id` to `--migration-name`. Starting in 2.29.0, pass a plain file path such as `--properties migration.json` in place of `--properties @migration.json`.

### PostgreSQL Flexible Server network mode migration

*Attribution: `2.84.0`.*

Use `az postgres flexible-server migrate-network` to change the network mode of an existing flexible server.

### PostgreSQL Flexible Server provisioning options

*Attribution: `2026-11-microsoft-azure-release-notes`.*

In 2.93.0, `az postgres flexible-server create` supports immutable backups. Both `create` and `update` accept `--fips-mode` and support storage autogrow for Premium SSD v2.

### PostgreSQL Flexible Server public network access

*Attribution: `2.73.0`.*

Passing `--public-access None` to `az postgres flexible-server create` disables public network access.

### PostgreSQL Flexible Server replication and version support

*Attribution: `2.73.0`.*

Replace the removed `az postgres flexible-server stop-replication` with `az postgres flexible-server replica promote`. The `create` and `upgrade` commands drop PostgreSQL 12 from their supported versions.

### PostgreSQL Flexible Server SKU selection

*Attribution: `microsoft-azure-2.69.0-azure-cli-release-notes-part-001`.*

In 2.90.0, PostgreSQL Flexible Server changes how a default SKU is selected when `--sku-name` is omitted. Supply `--sku-name` explicitly if provisioning depends on a specific SKU.

### PostgreSQL Flexible Server update confirmation

*Attribution: `2.73.0`.*

Some operations in `az postgres flexible-server update` now prompt for confirmation. Account for these prompts in unattended scripts.

### PostgreSQL geo-restore time

*Attribution: `2.69.0`.*

Use `--restore-time` on `az postgres flexible-server geo-restore` to select the restore point.

### PostgreSQL high availability storage and standby placement

*Attribution: `2.82.0`.*

`az postgres flexible-server create` and `az postgres flexible-server update` support high availability on servers using `PremiumV2_LRS` storage. When enabling high availability on an existing server, `update` honors `--standby-zone`.

### PostgreSQL index tuning command removal

*Attribution: `2.87.0`.*

The `az postgres flexible-server index-tuning` command group has been removed.

### PostgreSQL index tuning options

*Attribution: `2.70.0`.*

Use the `az postgres flexible-server index-tuning` command group to manage index tuning options.

### PostgreSQL list commands accept server resource IDs

*Attribution: `2.82.0`.*

Pass the server resource ID with `--ids` on `az postgres flexible-server` list commands under `backup`, `db`, `firewall-rule`, `identity`, `long-term-retention`, `microsoft-entra-admin`, `migration`, `parameter`, and `replica`.

### PostgreSQL long-term retention command removal

*Attribution: `2.87.0`.*

The `az postgres flexible-server long-term-retention` command group has been removed.

### PostgreSQL maintenance event listings

*Attribution: `microsoft-azure-2.79.0-azure-cli-release-notes-part-001`.*

Version 2.90.0 fixes a `TypeError` in `az postgres flexible-server maintenance-event list` caused by handling the unsupported `--ids` argument. Target the server by name and resource group.

### PostgreSQL maintenance events

*Attribution: `2.88.0`.*

Under `az postgres flexible-server maintenance-event`, use `list` and `show` to inspect maintenance events. Use `apply-now` to start maintenance or `reschedule` to change its timing.

### PostgreSQL major upgrades on Burstable

*Attribution: `microsoft-azure-2.82.0-azure-cli-release-notes-part-001`.*

Starting in 2.62.0, `az postgres flexible-server upgrade` can request a major version upgrade for a server on the Burstable compute tier.

### PostgreSQL migration validation

*Attribution: `azure-cli-release-notes-part-002`.*

In 2.56.0, `az postgres flexible-server migration create` accepts `--migration-option Migrate`, `Validate`, or `ValidateAndMigrate`. The migration configuration JSON supports fields such as `sourceType` and `sslMode`.

### PostgreSQL multi-tenant application registration

*Attribution: `2.88.0`.*

`az postgres flexible-server create`, `restore`, `geo-restore`, and `replica create` accept `--federated-client-id` and `--backup-federated-client-id` for multi-tenant application registration.

### PostgreSQL name flags

*Attribution: `2.87.0`.*

The CLI standardizes `--name` and `--server-name` across `az postgres flexible-server` backup, database, firewall-rule, migration, and replica creation commands. Check those arguments when updating scripts that use these operations.

### PostgreSQL networking for new, restored, and replica servers

*Attribution: `2.87.0`.*

`az postgres flexible-server create`, `geo-restore`, `restore`, `revive-dropped`, and `replica create` no longer create or modify virtual networks, subnets, or private DNS zones. Provision the required network resources separately and remove `--address-prefixes` and `--subnet-prefixes` from these calls.

### PostgreSQL planned replica switchover

*Attribution: `microsoft-azure-2.69.0-azure-cli-release-notes-part-001`.*

In 2.90.0, `az postgres flexible-server replica promote` supplies the source server resource ID for planned switchovers, fixing the `MissingRequiredParameter` failure on that path.

### PostgreSQL Premium SSD v2 storage scaling

*Attribution: `2.86.0`.*

`az postgres flexible-server update` can increase the storage size of a Premium SSD v2 server without a restart.

### PostgreSQL private endpoint migration configuration

*Attribution: `microsoft-azure-2.68.0-azure-cli-release-notes-part-001`.*

Azure CLI 2.61.0 adds private endpoint support to `az postgres flexible-server migration create` through a migration runtime resource ID. Starting in 2.62.0, put that ID in the migration properties JSON file in place of passing it as a separate CLI argument.

### PostgreSQL read replica name

*Attribution: `2.82.0`.*

On `az postgres flexible-server replica create`, use `--name` to name the new read replica.

### PostgreSQL read replica storage selection

*Attribution: `2.86.0`.*

Select Premium SSD v2 for a new read replica with `az postgres flexible-server replica create --storage-type PremiumV2_LRS`.

### PostgreSQL replicas and geo-restore on SSD v2

*Attribution: `2.83.0`.*

PostgreSQL Flexible Servers using SSD v2 storage now support read replica creation and geo-restore.

### PostgreSQL replicas of servers with storage autogrow

*Attribution: `microsoft-azure-2.77.0-azure-cli-release-notes-part-001`.*

Starting in 2.66.0, `az postgres flexible-server replica create` accepts a primary server with storage autogrow enabled.

### PostgreSQL restore from a source resource ID

*Attribution: `microsoft-azure-2.77.0-azure-cli-release-notes-part-001`.*

Starting in 2.63.0, `az postgres flexible-server restore` accepts a full server resource ID in `--source-server`.

```sh
az postgres flexible-server restore -g "$resource_group" -n "$restored_server" \
  --source-server "$source_server_id" --restore-time "$restore_time"
```

### PostgreSQL restore to Premium SSD v2

*Attribution: `microsoft-azure-2.69.0-azure-cli-release-notes-part-001`.*

In 2.62.0, `az postgres flexible-server restore` can provision the restored server on Premium SSD v2 by setting its storage type to `PremiumV2_LRS`.

### PostgreSQL Single Server commands removed

*Attribution: `2.80.0`.*

`az postgres server`, `az postgres db`, and `az postgres server-logs` are removed. Use the `az postgres flexible-server` command group for Flexible Server resources.

### PostgreSQL update value casing

*Attribution: `microsoft-azure-2.74.0-azure-cli-release-notes-part-001`.*

Starting in 2.65.0, `az postgres flexible-server update` accepts case-insensitive values for `--tier`, `--performance-tier`, `--sku`, and `--maintenance-window`.

### PostgreSQL upgrade target validation

*Attribution: `2.87.0`.*

`az postgres flexible-server upgrade --version` now accepts target versions without checking them against a fixed CLI enum.

### PostgreSQL upgrade validation

*Attribution: `2.89.0`.*

Pass `--validate-only` to `az postgres flexible-server upgrade` to run the pre-upgrade checks as a separate step.

```sh
az postgres flexible-server upgrade -g "$resource_group" -n "$server" --version 18 --validate-only
```

### PostgreSQL version requirement for Premium SSD v2

*Attribution: `2.86.0`.*

`az postgres flexible-server create` and `az postgres flexible-server upgrade` enforce PostgreSQL 14 as the minimum version for Premium SSD v2.

### PostgreSQL zonal resiliency option

*Attribution: `2.87.0`.*

Replace `--high-availability` with `--zonal-resiliency` on `az postgres flexible-server create` and `az postgres flexible-server update`.

## Redis

### Redis access key authentication

*Attribution: `microsoft-azure-2.68.0-azure-cli-release-notes-part-001`.*

Starting in 2.64.0, `az redis create` and `az redis update` accept `--disable-access-keys` to disable access key authentication for the cache.

### Redis command deprecations

*Attribution: `microsoft-azure-2.68.0-azure-cli-release-notes-part-005`.*

In 2.0.32, replace `az redis list-all` with `az redis list`, `az redis import-method` with `az redis import`, and `az redis patch-schedule patch-schedule show` with `az redis patch-schedule show`.

### Redis import confirmation

*Attribution: `azure-cli-release-notes-part-001`.*

Starting in 2.90.0, `az redis import` prompts for confirmation. Pass `--yes` for unattended imports.

### Redis settings command migration

*Attribution: `microsoft-azure-2.74.0-azure-cli-release-notes-part-005`.*

In 2.0.6, `az redis update` supersedes `az redis update-settings` and adds support for scaling the cache.

### Redis zone allocation

*Attribution: `2.69.0`.*

Use `--zonal-allocation-policy` on `az redis create` or `az redis update` to control how zones are selected for the cache.

## Relational database management

### Legacy relational database API version

*Attribution: `microsoft-azure-2.74.0-azure-cli-release-notes-part-005`.*

In Azure CLI 2.0.29, the relational database server commands switch to API version `2017-12-01-preview`. Version 2.0.30 adds the GA `2017-12-01` API for the server business model.

### Legacy relational database geo-restore and creation

*Attribution: `microsoft-azure-2.74.0-azure-cli-release-notes-part-005`.*

Azure CLI 2.0.31 adds `georestore` to the relational database server commands for recovery from a geo-redundant backup. The same release removes the CLI's storage size restriction on server creation.

## SQL databases and managed instances

### Asynchronous SQL database operations

*Attribution: `microsoft-azure-2.75.0-azure-cli-release-notes-part-005`.*

In 2.0.18, `--no-wait` lets `az sql db create`, `copy`, `restore`, `update`, and `replica create` return before the operation finishes. The legacy `az sql dw create` and `update` commands also accept it.

### Cross-subscription SQL geo-replication

*Attribution: `2.75.0`.*

Supply the partner server's subscription ID to `az sql db replica create` when creating a geo-replica in a different subscription.

### Cross-subscription SQL managed database moves and copies

*Attribution: `microsoft-azure-2.72.0-azure-cli-release-notes-part-001`.*

In 2.63.0, `az sql midb move` and `az sql midb copy` accept a destination subscription ID. This lets a managed database move or copy target an instance in another subscription.

### Discontinued SQL management operation groups

*Attribution: `service-retirement-calendar`.*

Database connection policies, elastic-pool activities, elastic-pool database activities, queries, query statistics, query texts, recommended elastic pools, and service-tier advisors have no newer stable equivalent. Rework any workflow that calls these groups as part of the migration.

### Listing and canceling SQL operations

*Attribution: `microsoft-azure-2.71.0-azure-cli-release-notes-part-005`.*

In 2.0.19, `az sql db op list` and `az sql db op cancel` expose in-progress database operations. In 2.0.31, `az sql elastic-pool op list` and `az sql elastic-pool op cancel` add the corresponding controls for elastic pools.

### Location for deleted SQL servers

*Attribution: `microsoft-azure-2.85.0-azure-cli-release-notes-part-001`.*

Azure CLI 2.90.0 makes the location argument optional for deleted SQL servers.

### Manual SQL Database cutover

*Attribution: `microsoft-azure-2.69.0-azure-cli-release-notes-part-001`.*

In 2.62.0, `az sql db update` adds `--manual-cutover` to control when an update cuts over and `--perform-cutover` to trigger the cutover.

### Next-gen General Purpose and IOPS on SQL Managed Instance

*Attribution: `microsoft-azure-2.88.0-azure-cli-release-notes-part-001`.*

Starting in 2.65.0, `az sql mi create` and `az sql mi update` accept `--gpv2` to select Next-gen General Purpose and `--iops` to set provisioned IOPS.

```sh
az sql mi update -g "$resource_group" -n "$instance" --iops "$iops"
```

### Restoring deleted SQL databases

*Attribution: `microsoft-azure-2.68.0-azure-cli-release-notes-part-005`.*

In 2.0.19, `az sql db list-deleted` can find deleted databases. Pass the deletion timestamp with `--deleted-time` on `az sql db restore` to restore one.

### Server table auditing policy replacement

*Attribution: `sql-rest-api-retirement`.*

Move SQL server calls from the `2014-04-01` Server Table Auditing Policies operation group to Server Blob Auditing Policies in `2021-11-01`. [Server Blob Auditing Policies](https://learn.microsoft.com/en-us/rest/api/sql/2021-11-01/server-blob-auditing-policies)

### SQL database and data warehouse response fields

*Attribution: `azure-cli-release-notes-part-004`.*

Starting in 2.0.33, queries against `az sql db` and `az sql dw` responses use `currentServiceObjectiveName` in place of `serviceLevelObjective`, and `maxSizeBytes` is an integer. The `currentServiceObjectiveId` and `requestedServiceObjectiveId` fields are removed.

### SQL database and elastic pool editions

*Attribution: `microsoft-azure-2.86.0-azure-cli-release-notes-part-005`.*

Azure CLI 2.0.12 adds `az sql db list-editions` and `az sql elastic-pool list-editions` to query available editions before provisioning.

### SQL database and elastic pool zone redundancy

*Attribution: `microsoft-azure-2.81.0-azure-cli-release-notes-part-005`.*

Azure CLI 2.0.28 adds zone redundancy support to both create and update operations for SQL databases and elastic pools. This lets you configure zone redundancy when provisioning a resource or updating an existing one.

### SQL Database REST API `2014-04-01` retirement

*Attribution: `service-retirement-calendar`.*

The retirement deadline moved from June 30, 2026 to June 30, 2027 for every operation on this control-plane API version, including servers, databases, elastic pools, and managed instances. Migrate management requests to the primary stable replacement, `2021-11-01`. [SQL REST API retirement notice](https://learn.microsoft.com/en-us/rest/api/sql/retirement)

### SQL elastic pool minimum capacity

*Attribution: `microsoft-azure-2.77.0-azure-cli-release-notes-part-001`.*

Starting in 2.65.0, `az sql elastic-pool create` leaves `min_capacity` unset for non-serverless SKUs.

### SQL failover group defaults

*Attribution: `azure-cli-release-notes-part-001`.*

Starting in 2.67.0, `az sql failover-group create` defaults to manual failover. Select automatic failover explicitly when your deployment requires it.

### SQL failover group secondary type

*Attribution: `microsoft-azure-2.69.0-azure-cli-release-notes-part-001`.*

In 2.66.0, `az sql failover-group create` and `az sql failover-group update` accept `--secondary-type` to select a geo or standby replica on the partner server.

### SQL failover groups with multiple partners

*Attribution: `2.76.0`.*

`az sql failover-group create` supports configurations with multiple partner failover groups.

### SQL long-term retention access tier option removed

*Attribution: `2.76.0`.*

Remove `--access-tier` from scripts calling `az sql ltr-policy set`.

### SQL long-term retention backup immutability

*Attribution: `2.78.0`.*

The `az sql db ltr-backup` group now supports operations for long-term retention backup immutability.

### SQL Managed Instance authentication metadata

*Attribution: `microsoft-azure-2.81.0-azure-cli-release-notes-part-001`.*

Starting in 2.64.0, pass `--authentication-metadata` to `az sql mi create` or `az sql mi update` to configure the instance's authentication metadata.

### SQL Managed Instance backup redundancy output

*Attribution: `azure-cli-release-notes-part-003`.*

Starting in 2.35.0, `az sql mi show`, `create`, `update`, and `list` return `currentBackupsStorageRedundancy` and `requestedBackupStorageRedundancy` in place of `backupStorageRedundancy`. Update JSON queries to select the effective or requested setting as needed.

### SQL Managed Instance DNS zone partner

*Attribution: `microsoft-azure-2.74.0-azure-cli-release-notes-part-001`.*

Starting in 2.63.0, specify the DNS zone partner at provisioning with `az sql mi create --dns-zone-partner`.

### SQL Managed Instance link argument changes

*Attribution: `azure-cli-release-notes-part-001`.*

In 2.67.0, `az sql mi link create` replaces `--source-endpoint` with `--partner-endpoint`, `--primary-availability-group-name` with `--partner-availability-group-name`, `--secondary-availability-group-name` with `--instance-availability-group-name`, and `--target-database` with `--databases`. Link output uses `partnerEndpoint`, `partnerAvailabilityGroupName`, `instanceAvailabilityGroupName`, and `databases` for those fields.

### SQL Managed Instance link failover types

*Attribution: `microsoft-azure-2.89.1-azure-cli-release-notes-part-001`.*

Starting in 2.67.0, `az sql mi link failover` supports choosing the failover type for a Managed Instance link.

### SQL Managed Instance link roles and modes in responses

*Attribution: `microsoft-azure-2.76.0-azure-cli-release-notes-part-001`.*

In 2.67.0, the `az sql mi link` `create`, `show`, `list`, and `update` responses expose `distributedAvailabilityGroupName`, `instanceLinkRole`, `partnerLinkRole`, `failoverMode`, and `seedingMode`. Update scripts that read `sourceReplicaId`, `targetReplicaId`, `linkState`, or `lastHardenedLsn` from the previous response schema.

### SQL Managed Instance memory sizing

*Attribution: `2.82.0`.*

`az sql mi create` and `az sql mi update` accept a memory size in GB.

### SQL Managed Instance multi-database links

*Attribution: `azure-cli-release-notes-part-001`.*

In 2.90.0, `az sql mi link create` supports multi-database links. Use `az sql mi link update` to change database membership on an existing multi-database link.

### SQL management operation-group replacements

*Attribution: `service-retirement-calendar`.*

When migrating to `2021-11-01`, update calls that use these operation groups.

- Database table auditing policies → Database blob auditing policies
- Database threat detection policies → Database advanced threat protection settings
- Disaster recovery configurations → Failover groups
- Extensions → Database extensions
- Restorable dropped databases → Restorable dropped managed databases
- Service objectives → Capabilities
- Transparent data encryption activities and configurations → Transparent data encryptions

### SQL server arguments and output

*Attribution: `microsoft-azure-2.69.0-azure-cli-release-notes-part-005`.*

In 2.0.12, `az sql server create` removes the `--identity` argument. Both `az sql server create` and `az sql server update` stop returning password values.

### SQL server connection policy

*Attribution: `microsoft-azure-2.72.0-azure-cli-release-notes-part-005`.*

In 2.0.22, use `az sql server conn-policy show` and `az sql server conn-policy update` to read or set the logical server's connection policy.

```sh
az sql server conn-policy show -g "$resource_group" -s "$server"
```

### SQL server DNS aliases

*Attribution: `microsoft-azure-2.82.0-azure-cli-release-notes-part-005`.*

Starting in 2.0.27, use `az sql server dns-alias` to manage DNS aliases that clients can use as the hostname of a logical SQL server.

### SQL server minimum TLS version

*Attribution: `microsoft-azure-2.68.0-azure-cli-release-notes-part-001`.*

Starting in 2.60.0, `az sql server create` and `az sql server update` accept TLS 1.3 as a minimum, and the CLI default minimum TLS version is 1.2.

### SQL server name availability

*Attribution: `sql-rest-api-retirement`.*

In `2021-11-01`, the replacement for Servers Name Availability is the Check Name Availability operation in the Servers group. [Servers Check Name Availability](https://learn.microsoft.com/en-us/rest/api/sql/2021-11-01/servers/check-name-availability)

### SQL server soft-delete retention and recovery

*Attribution: `2.84.0`.*

Set the retention period with `--soft-delete-retention-days` on `az sql server create` or `az sql server update`. Find recoverable servers with `az sql server deleted-server list` or inspect one with `az sql server deleted-server show`, then recover it with `az sql server restore`.

### SQL service-level objective on compute tier changes

*Attribution: `2.79.0`.*

When switching a database from serverless to provisioned compute, `az sql db update` honors the requested service-level objective.

### SQL short-term backup immutability

*Attribution: `2026-11-microsoft-azure-release-notes`.*

In 2.92.0, `az sql db str-policy` can lock short-term backup immutability with confirmation and report its status. Use `az sql midb short-term-retention-policy` to lock immutability for live managed instance databases and inspect status for live or dropped databases.

### SQL time-based immutability preview label

*Attribution: `2.79.0`.*

The SQL `ltr-backup` and `ltr-policy` command groups drop the preview label for time-based immutability.

### SQL virtual network rules before endpoint setup

*Attribution: `microsoft-azure-2.68.0-azure-cli-release-notes-part-005`.*

Starting in 2.0.21, `az sql server vnet-rule create` and `update` accept `--ignore-missing-vnet-service-endpoint true` so the rule can be configured before the subnet's service endpoint.

### Subscription-wide SQL server listing

*Attribution: `microsoft-azure-2.81.0-azure-cli-release-notes-part-005`.*

Starting in 2.0.18, `az sql server list` returns all SQL servers in the selected subscription when `--resource-group` is omitted. Pass `--resource-group` to limit the results to one group.

### Versionless SQL TDE keys

*Attribution: `2.84.0`.*

The `az sql server` and `az sql db` command groups accept versionless TDE key identifiers. Omit the version segment from the Key Vault key URI to supply a versionless key.

## Storage accounts, blobs, files, and tables

### ADLS Gen2 downloads with content encoding

*Attribution: `microsoft-azure-2.69.0-azure-cli-release-notes-part-001`.*

In 2.90.0, `az storage fs file download` handles content-encoded files that previously failed with decoding errors.

### Assigning an identity to an existing storage account

*Attribution: `microsoft-azure-2.74.0-azure-cli-release-notes-part-005`.*

Starting in 2.0.13, `az storage account update` supports assigning a system-managed identity to an existing storage account.

### AzCopy download source

*Attribution: `microsoft-azure-2.81.0-azure-cli-release-notes-part-001`.*

Starting in 2.85.0, `az storage copy` uses GitHub Releases URLs when it downloads AzCopy. Environments that restrict outbound traffic need access to those downloads if AzCopy is fetched at runtime.

### Azure Files batch transfer authentication

*Attribution: `2.75.0`.*

`az storage file upload-batch` and `az storage file download-batch` support OAuth login.

### Azure Files OAuth backup intent

*Attribution: `azure-cli-release-notes-part-002`.*

Starting in 2.48.0, pair `--auth-mode login` with `--backup-intent` on `az storage file` and `az storage directory` data operations that use OAuth backup access.

### Azure Tables login and removed flags

*Attribution: `azure-cli-release-notes-part-003`.*

In 2.35.0, `az storage table` and `az storage entity` accept `--auth-mode login` for RBAC authorization and drop `--timeout`. `az storage entity query` and `show` also drop `--accept`.

```sh
az storage table list --account-name "$account" --auth-mode login
```

### Batch blob download dry-run output

*Attribution: `microsoft-azure-2.74.0-azure-cli-release-notes-part-005`.*

In 2.0.12, the dry run for `az storage blob download-batch` returns the planned downloads as a list.

### Batch blob precondition failures

*Attribution: `microsoft-azure-2.68.0-azure-cli-release-notes-part-005`.*

Starting in 2.0.29, precondition failures no longer raise an error in `az storage blob delete-batch`, `download-batch`, or `upload-batch`. A successful command exit alone no longer confirms that every blob met the requested conditions.

### Blob Access Point configuration

*Attribution: `2026-11-microsoft-azure-release-notes`.*

In 2.93.0, use `az storage account blob-access-point-configuration` to manage configurations and test connections. Attach a configuration during `az storage container-rm create`.

### Blob batch download destination boundary

*Attribution: `2026-10-microsoft-azure-release-notes`.*

`az storage blob download-batch` confines downloaded files to the destination directory.

### Blob batch transfer paths

*Attribution: `microsoft-azure-2.74.0-azure-cli-release-notes-part-005`.*

Starting in 2.0.28, `az storage blob upload-batch` and `az storage blob download-batch` support specifying a destination path or prefix for the transfer.

```sh
az storage blob upload-batch --account-name "$account" --source ./files \
  --destination "$container" --destination-path release/v1
```

### Blob copies in other Azure clouds

*Attribution: `microsoft-azure-2.71.0-azure-cli-release-notes-part-005`.*

Starting in 2.0.29, `az storage blob copy` supports Azure clouds outside the public cloud.

### Blob geo-priority replication

*Attribution: `2.79.0`.*

Set `--enable-blob-geo-priority-replication` on `az storage account create` or `az storage account update` to enable blob geo-priority replication for the geo-replication SLA.

```sh
az storage account update -g "$resource_group" -n "$account" --enable-blob-geo-priority-replication true
```

### Blob snapshot column in table output

*Attribution: `microsoft-azure-2.83.0-azure-cli-release-notes-part-005`.*

Azure CLI 2.0.26 adds a snapshot column to the table output of `az storage blob list` and `az storage blob show`. Update any scripts that expect the earlier table layout.

### Blob soft delete and recovery

*Attribution: `microsoft-azure-2.81.0-azure-cli-release-notes-part-005`.*

Starting in 2.0.27, configure blob soft delete with `az storage blob service-properties delete-policy`. Use `az storage blob undelete` to restore a blob within its retention period.

### Blob transfer socket timeout

*Attribution: `microsoft-azure-2.68.0-azure-cli-release-notes-part-005`.*

In 2.0.32, `az storage blob upload` and `az storage blob download` expose `--socket-timeout` for the network socket.

### Blob upload overwrite and failure handling

*Attribution: `azure-cli-release-notes-part-003`.*

Starting in 2.34.1, `az storage blob upload` and `upload-batch` require `--overwrite true` to replace existing blobs. In 2.35.0, `--content-md5` applies to single uploads and is ignored by batch uploads, which now continue after an individual upload fails.

### Block size for large blob uploads

*Attribution: `microsoft-azure-2.85.0-azure-cli-release-notes-part-005`.*

Azure CLI 2.0.6 uses 100 MB blocks when uploading a block blob from a file larger than 200 GB.

### CLI sign-in for blob copies

*Attribution: `microsoft-azure-2.77.0-azure-cli-release-notes-part-001`.*

In 2.66.0, `az storage blob copy start` and `az storage blob copy start-batch` work with `--auth-mode login`.

### Closing handles on files pending deletion

*Attribution: `2.84.0`.*

`az storage share close-handle` can close a file handle while the file is in the delete-pending state.

### Cold access tier at storage account scope

*Attribution: `microsoft-azure-2.82.0-azure-cli-release-notes-part-001`.*

Starting in 2.64.0, `az storage account create` and `az storage account update` support selecting Cold as the account access tier.

### Conditional append blob uploads

*Attribution: `microsoft-azure-2.69.0-azure-cli-release-notes-part-005`.*

Starting in 2.0.30, append blob uploads honor the supplied condition parameters. An upload that violates a condition can fail on this version even if the same call previously succeeded.

### Configured storage endpoints

*Attribution: `2026-11-microsoft-azure-release-notes`.*

Azure CLI 2.92.0 makes `az storage blob list` honor the configured storage service endpoint. `az storage copy` and `az storage fs directory upload` or `download` validate configured account endpoints before attaching SAS credentials.

### Content headers for storage uploads

*Attribution: `microsoft-azure-2.69.0-azure-cli-release-notes-part-005`.*

Starting in 2.0.16, blob and file uploads infer content type and content encoding when both are omitted. Supply explicit values when the uploaded object's metadata must match a specific type and encoding.

### Cross-tenant user-delegation SAS

*Attribution: `2.86.0`.*

Pass the delegated user's tenant ID with `--user-delegation-tid` when generating a cross-tenant user-delegation SAS. The option is available for blob, container, share, file, queue, and filesystem SAS generation.

```sh
az storage blob generate-sas --account-name "$account" --container-name "$container" \
  --name "$blob" --permissions r --expiry "$expiry_utc" --auth-mode login --as-user \
  --user-delegation-oid "$user_object_id" --user-delegation-tid "$user_tenant_id"
```

### Data Box Edge device resource commands

*Attribution: `microsoft-azure-2.86.0-azure-cli-release-notes-part-001`.*

Starting in 2.59.0, `az databoxedge device` exposes the `share`, `user`, `storage-account`, and `storage-account-credential` groups for device resources. Use `az databoxedge device get-extended-information` to retrieve extended device information.

### Deleting leased file share snapshots

*Attribution: `microsoft-azure-2.68.0-azure-cli-release-notes-part-001`.*

Starting in 2.64.0, `az storage share delete` accepts `--delete-snapshots include-leased` for deletions that must include leased snapshots.

### Disabling a storage static website

*Attribution: `2.68.0`.*

`az storage blob service-properties update --static-website false` can now disable the site when index and 404 document names are already configured.

### Empty blob data

*Attribution: `microsoft-azure-2.90.0-azure-cli-release-notes-part-001`.*

Azure CLI 2.90.0 allows explicitly supplied empty data in `az storage blob` operations.

### Explicit unplanned storage account failover

*Attribution: `2.80.0`.*

Pass `--failover-type Unplanned` to request an unplanned storage account failover.

```sh
az storage account failover -g "$resource_group" -n "$account" --failover-type Unplanned
```

### File listing with an unset share protocol

*Attribution: `2.80.0`.*

`az storage file list` returns additional file information even when the share's protocol is unset.

### File share bursting and provisioned throughput

*Attribution: `2.70.0`.*

On `az storage share-rm create` and `az storage share-rm update`, configure paid bursting for provisioned v1 with `--paid-bursting-enabled`, `--paid-bursting-max-bandwidth-mibps`, and `--paid-bursting-max-iops`. For provisioned v2, set `--provisioned-bandwidth-mibps` and `--provisioned-iops`.

### File share deletion with snapshots

*Attribution: `azure-cli-release-notes-part-003`.*

Starting in 2.24.0, `az storage share-rm delete` fails if the share has snapshots. Use `--include` when the deletion should also remove the snapshots.

### File share snapshot directory access

*Attribution: `2.71.0`.*

`az storage share create` accepts `--enable-snapshot-virtual-directory-access` to control access to the snapshot virtual directory.

### Glob deletion for file shares and blob containers

*Attribution: `microsoft-azure-2.76.0-azure-cli-release-notes-part-005`.*

Starting in 2.0.21, `az storage file delete-batch` and `az storage blob delete-batch` can delete multiple objects matching a glob pattern.

### Incremental blob copies

*Attribution: `microsoft-azure-2.82.0-azure-cli-release-notes-part-005`.*

Azure CLI 2.0.6 adds support for incremental blob copies, so successive copies can transfer only the changes since the preceding copy.

### Large files in batch blob uploads

*Attribution: `microsoft-azure-2.77.0-azure-cli-release-notes-part-005`.*

Version 2.0.21 fixes `az storage blob upload-batch` for files larger than 200 GB, which could fail in earlier releases.

### Leading separators in blob paths

*Attribution: `microsoft-azure-2.70.0-azure-cli-release-notes-part-005`.*

In Azure CLI 2.0.32, blob names that start with a path separator are treated as relative paths.

### Managed disk download with SAS and OAuth

*Attribution: `azure-cli-release-notes-part-003`.*

Starting in 2.35.0, `az storage blob download` can send both a managed disk SAS URL and an OAuth token.

```sh
az storage blob download --blob-url "$disk_sas_url" --auth-mode login --file disk.vhd
```

### Managed identity OAuth for SMB shares

*Attribution: `2.78.0`.*

Set `--enable-smb-oauth` on `az storage account create` or `az storage account update` to let managed identities access SMB shares using OAuth.

### NFS file listing

*Attribution: `2.79.0`.*

Omit `--include` when running `az storage file list` against an NFS share.

### NFS file share operations

*Attribution: `2.71.0`.*

`az storage share`, `az storage directory`, and `az storage file` support NFS file shares. Use `az storage file hard-link create` to create hard links on an NFS share.

### NFS file share symbolic links

*Attribution: `2.78.0`.*

The `az storage file` group includes symbolic link creation and inspection operations for NFS file shares.

### OAuth file listing without Reader access

*Attribution: `2.83.0`.*

`az storage file list` can now list files with OAuth credentials that lack Reader access.

### Object replication policy updates from a file

*Attribution: `microsoft-azure-2.74.0-azure-cli-release-notes-part-001`.*

Starting in 2.58.0, `az storage account or-policy update` accepts a JSON policy file passed as `-p @policy.json`.

```sh
az storage account or-policy update -g "$resource_group" --account-name "$account" -p @policy.json
```

### Object replication priority

*Attribution: `2.79.0`.*

Set `--priority-replication` on `az storage account or-policy create` or `az storage account or-policy update` to configure priority replication for the object replication SLA.

### Provisioned v2 storage account SKUs

*Attribution: `2.70.0`.*

`az storage account create --sku` accepts `StandardV2_LRS`, `StandardV2_ZRS`, `PremiumV2_LRS`, and `PremiumV2_ZRS` for provisioned v2 storage.

### SAS-only blob synchronization

*Attribution: `2026-11-microsoft-azure-release-notes`.*

In 2.92.0, `az storage blob sync` can run using `--sas-token` without an Azure CLI login.

### SMB and NFS encryption in transit

*Attribution: `2.83.0`.*

Set `--require-smb-encryption-in-transit` or `--require-nfs-encryption-in-transit` on `az storage account file-service-properties update` to require encryption in transit for the corresponding protocol.

### Source SAS for blob copies

*Attribution: `azure-cli-release-notes-part-005`.*

In 2.0.32, blob copy can reuse the destination SAS for the source when both the source SAS and account key are omitted. An explicit `--source-sas` can also include the leading `?`.

### Source URLs for batch storage copies

*Attribution: `microsoft-azure-2.72.0-azure-cli-release-notes-part-005`.*

Azure CLI 2.0.21 fixes `--source-uri` on both `az storage blob copy start-batch` and `az storage file copy start-batch`, allowing scripts to specify the source by URI.

### Storage account access controls

*Attribution: `2026-11-microsoft-azure-release-notes`.*

In 2.93.0, `az storage account create` and `update` support per-service Shared Key controls, delegation SAS, and Blob Access Point enablement.

### Storage account access defaults

*Attribution: `azure-cli-release-notes-part-002`.*

Starting in 2.56.0, new storage accounts default both `--allow-blob-public-access` and `--allow-cross-tenant-replication` to `false`. Set the relevant flag explicitly on `az storage account create` when a deployment requires either capability.

### Storage account access tier and upgrade

*Attribution: `microsoft-azure-2.68.0-azure-cli-release-notes-part-001`.*

Starting in 2.61.0, `az storage account update` can prompt about possible charge increases when changing `--access-tier`. The update command also adds `--upgrade-to-storagev2`.

### Storage account encryption argument

*Attribution: `azure-cli-release-notes-part-005`.*

In 2.0.15, replace `--encryption` with `--encryption-services` on `az storage account create` and `update`.

### Storage account file-service usage

*Attribution: `2.70.0`.*

Use the `az storage account file-service-usage` command group to retrieve file-service usage for a storage account.

### Storage account firewall arguments

*Attribution: `microsoft-azure-2.71.0-azure-cli-release-notes-part-005`.*

In 2.0.21, `az storage account create` and `update` start honoring `--bypass` and `--default-action`. Earlier versions with these flags could accept them without applying the requested firewall settings.

### Storage account IPv6 endpoints and network rules

*Attribution: `2.83.0`.*

Set `--publish-ipv6-endpoint` on `az storage account create` or `update` to publish an IPv6 endpoint. Use `--ipv6-address` with `az storage account network-rule add` or `remove` to manage IPv6 network rules.

```sh
az storage account network-rule add -g "$resource_group" --account-name "$account" --ipv6-address "$ipv6_address"
```

### Storage account kind

*Attribution: `azure-cli-release-notes-part-004`.*

Starting in 2.1.0, `az storage account create` defaults to `StorageV2`. Set `--kind` explicitly in scripts that depend on another account kind.

### Storage account minimum TLS configuration

*Attribution: `microsoft-azure-2.77.0-azure-cli-release-notes-part-001`.*

The 2.86.0 help for `az storage account create` and `update` clarifies that TLS 1.3 is unavailable as a configurable account minimum. Set `--min-tls-version tls1_2` to pin the minimum to TLS 1.2.

### Storage account minimum TLS version

*Attribution: `2.83.0`.*

`az storage account create` and `az storage account update` set the minimum TLS version to `tls1_2` when `--min-tls-version` is set to `tls1_0` or `tls1_1`.

### Storage account name check short option

*Attribution: `microsoft-azure-2.89.0-azure-cli-release-notes-part-005`.*

Azure CLI 2.0.26 fixes the short option in `az storage account check-name -n "$account"`.

### Storage account network security perimeter configurations

*Attribution: `2.79.0`.*

Use `list` and `show` under `az storage account network-security-perimeter-configuration` to inspect a storage account's perimeter configurations. Use `reconcile` in the same group to reconcile a configuration.

### Storage account SKU default

*Attribution: `azure-cli-release-notes-part-005`.*

In 2.0.21, `az storage account create` defaults to `Standard_RAGRS`. Specify `--sku` when a script depends on a different replication configuration.

### Storage account static website configuration

*Attribution: `2.87.0`.*

`az storage account blob-service-properties update` supports configuring static websites with `--enable-static-website`, `--index-document`, `--default-index-document-path`, and `--error-document-404-path`.

### Storage account TLS deprecation warning

*Attribution: `microsoft-azure-2.86.0-azure-cli-release-notes-part-001`.*

In 2.86.0, `az storage account create` and `az storage account update` remove the CLI warning about a planned breaking change for TLS 1.0 and 1.1. The release note describes a change to the warning.

### Storage account zone placement

*Attribution: `2.78.0`.*

`az storage account create` and `az storage account update` accept `--zones` to specify availability zones and `--zone-placement-policy` to configure zone pinning.

### Storage accounts in regions without network ACL support

*Attribution: `microsoft-azure-2.79.0-azure-cli-release-notes-part-005`.*

Version 2.0.16 fixes `az storage account create` in regions that lack the `NetworkACLs` feature. Earlier releases could fail to create the account in those regions.

### Storage advanced platform metrics

*Attribution: `2.86.0`.*

Use `az storage advanced-platform-metric` to manage Advanced Platform Metrics via its `create`, `update`, `show`, `list`, and `delete` commands.

### Storage blob sync with an account key

*Attribution: `2.78.0`.*

`az storage blob sync` can use AzCopy with an account key without an Azure CLI login.

### Storage container access policy authentication

*Attribution: `azure-cli-release-notes-part-001`.*

Starting in 2.61.0, `az storage container set-permission`, `az storage container get-permission`, and `az storage container policy` drop `--auth-mode login` and `--sas-token`. Use Shared Key authorization for those operations.

### Storage container encryption scope

*Attribution: `azure-cli-release-notes-part-002`.*

Starting in 2.54.0, set `--default-encryption-scope` and `--deny-encryption-scope-override` at container creation. `az storage container-rm update` no longer accepts either flag.

### Storage container listing dependency error

*Attribution: `microsoft-azure-2.80.0-azure-cli-release-notes-part-001`.*

Version 2.90.0 fixes a `ModuleNotFoundError` that prevented `az storage container list` from returning containers.

### Storage context caches

*Attribution: `2026-11-microsoft-azure-release-notes`.*

Azure CLI 2.93.0 adds `az storage context-cache` for cache and container operations, managed identities, and name availability checks.

### Storage copy scope

*Attribution: `2.87.0`.*

Set the allowed copy scope with `--allowed-copy-scope` on `az storage account create` or `az storage account update`.

### Storage data listing pagination

*Attribution: `azure-cli-release-notes-part-004`.*

Starting in 2.0.55, `az storage blob`, `file`, `container`, and `share` list commands default to 5,000 results. The continuation marker is logged to stderr and can be passed as `--marker` for the next page, or use `--num-results '*'` to request all results.

```sh
az storage blob list --account-name "$account" --container-name "$container" --num-results '*'
```

### Storage data transfers with CLI sign-in

*Attribution: `microsoft-azure-2.68.0-azure-cli-release-notes-part-001`.*

In 2.63.0, `az storage fs directory upload`, `az storage fs directory download`, and `az storage blob sync` regain `--auth-mode login`. In 2.64.0, `az storage copy` and `az storage remove` also accept it.

### Storage listing marker removal

*Attribution: `microsoft-azure-2.69.0-azure-cli-release-notes-part-005`.*

In 2.0.12, `az storage blob list`, `az storage container list`, and `az storage share list` drop the `--marker` option. Pagination scripts targeting this release cannot pass that flag.

### Storage management API for the legacy hybrid profile

*Attribution: `microsoft-azure-2.73.0-azure-cli-release-notes-part-005`.*

In 2.0.20, selecting the `2017-03-09-profile` cloud API profile uses `2016-01-01` for storage management operations.

### Storage object replication metrics

*Attribution: `2.78.0`.*

Use `--enable-metrics` on `az storage account or-policy create` or `az storage account or-policy update` to enable object replication metrics.

### Storage object replication of tags

*Attribution: `2.87.0`.*

Control tag replication with `--tags-replication` on `az storage account or-policy create` or `az storage account or-policy update`.

### Storage redundancy migration confirmation

*Attribution: `2.73.0`.*

`az storage account migration start` prompts for confirmation when migrating between redundancy options.

### Storage SAS expiration actions

*Attribution: `2.75.0`.*

Use `--sas-expiration-action` with `az storage account create` or `az storage account update` to set how the account responds to a SAS outside its expiration policy.

### Storage SAS for a delegated user

*Attribution: `2.82.0`.*

Pass the delegated user's object ID as `--user-delegation-oid` to `az storage blob generate-sas`, `az storage container generate-sas`, or `az storage fs generate-sas`. The new `az storage fs file generate-sas` and `az storage fs directory generate-sas` commands also accept it. For `az storage share generate-sas`, `az storage file generate-sas`, and `az storage queue generate-sas`, use `--as-user` with `--user-delegation-oid`.

```sh
az storage blob generate-sas --account-name "$account" --container-name "$container" \
  --name "$blob" --permissions r --expiry "$expiry_utc" --auth-mode login \
  --as-user --user-delegation-oid "$user_object_id"
```

### Storage SKU discovery

*Attribution: `microsoft-azure-2.89.1-azure-cli-release-notes-part-001`.*

Starting in 2.78.0, list available Storage SKUs for the selected subscription with:

```sh
az storage sku list
```

### Storage Smart access tier

*Attribution: `2.87.0`.*

`az storage account create` and `az storage account update` accept `Smart` for `--access-tier`.

```sh
az storage account update -g "$resource_group" -n "$storage_account" --access-tier Smart
```

### Storage snapshot responses

*Attribution: `azure-cli-release-notes-part-002`.*

Starting in 2.37.0, `az storage blob snapshot` returns only version information. Starting in 2.38.0, `az storage share snapshot` returns only version, ETag, and last-modified information. Fetch other properties separately when scripts need them.

### Storage transfer filters

*Attribution: `azure-cli-release-notes-part-004`.*

In 2.0.81, `az storage copy` and `az storage remove` accept `--include-path`, `--exclude-path`, `--include-pattern`, and `--exclude-pattern`, superseding `--include` and `--exclude` on `remove`. Pass filename glob patterns as quoted arguments, such as `--include-pattern '*.csv'`, and use `--follow-symlinks` with `az storage copy` starting in 2.7.0 when the transfer should follow symbolic links.

### Storage V2 account migration

*Attribution: `microsoft-azure-2.89.0-azure-cli-release-notes-part-005`.*

Azure CLI 2.0.23 adds support for Storage V2 accounts. Version 2.0.26 fixes failures when migrating a Storage V1 account to Storage V2.

### Table entity continuation markers

*Attribution: `microsoft-azure-2.69.0-azure-cli-release-notes-part-005`.*

In 2.0.32, `az storage entity query` accepts its continuation marker as a space-separated list of key-value pairs. Pass the returned keys and values as `--marker "$first_key=$first_value" "$second_key=$second_value"`.

### Tags on batch blob uploads

*Attribution: `microsoft-azure-2.74.0-azure-cli-release-notes-part-001`.*

Starting in 2.58.0, `az storage blob upload-batch` accepts `--tags` for the uploaded blobs.

```sh
az storage blob upload-batch --account-name "$account" --source ./files   --destination "$container" --tags purpose=archive
```

### Wildcards in storage copy source paths

*Attribution: `microsoft-azure-2.79.0-azure-cli-release-notes-part-001`.*

Version 2.68.0 fixes `az storage copy` for wildcard source file paths. Quote the pattern so the CLI receives it, for example `--source-file-path 'reports/*'`.
