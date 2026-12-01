# Compute and images

## Batch and Batch AI

### Automatic OS upgrades for Batch pools

In 2.60.0, `az batch pool create` accepts `--upgrade-policy-mode` and `--enable-auto-os-upgrade` to configure automatic OS upgrades. Use `--use-rolling-upgrade-policy` to apply the rolling policy, `--defer-os-rolling-upgrade` to defer upgrades on nodes running tasks, and `--max-batch-instance-percent` to limit the share of nodes upgraded in each batch.

### Batch AI cluster setup from the command line

In 2.0.31, `az batchai cluster create` can take a node setup task on the command line. The release also adds cluster creation options for a subnet and a custom image.

### Batch AI cluster storage and VM priority

In 2.0.31, `az batchai cluster create --use-auto-storage` lets the CLI manage storage accounts and mount Azure file shares and blob containers on the cluster. In 2.0.32, cluster creation honors the VM priority set in the cluster configuration file.

### Batch AI file server user name

In 2.0.31, replace `--admin-user-name` with `--user-name` on `az batchai file-server create`.

### Batch AI job monitoring

In 2.0.31, move `az batchai job stream-file` and `az batchai job list-files` calls under `az batchai job file`. Streaming stops when the job succeeds, fails, is terminated, or is deleted, and `az batchai job wait` waits for completion and reports the job's exit code.

### Batch AI job output paths

The `2018-03-01` Batch AI API supported by CLI 2.0.31 reports a job-specific path segment and can list files in output subfolders.

### Batch AI job-scoped filesystem mounts

In Azure CLI 2.0.31, Batch AI jobs can mount filesystems at job scope through command-line arguments or a job configuration file. The `2018-03-01` API used by this release also supports secret values for job environment variables.

### Batch AI managed NFS caching

Starting in 2.0.31, Batch AI accepts a cache type on the command line for a managed NFS file server.

### Batch AI short options

In 2.0.21, `az batchai file-server create` accepts `-s` for `--vm-size`, and `az batchai job create` accepts `-r` for `--cluster-name`.

### Batch AI SSH keys at creation

In 2.0.31, `az batchai cluster create` and `az batchai file-server create` both accept `--generate-ssh-keys`, so provisioning can generate keys during resource creation.

### Batch AI storage credentials

In 2.0.31, Batch AI mount configurations can omit credentials for Azure file shares and blob containers. The CLI fills them from a storage account key supplied on the command line or in the environment, or retrieves the key if the account belongs to the current subscription.

### Batch application package uploads

Version 2.78.0 fixes `az batch application package create` so it uploads the package blob when creating an application package.

### Batch authentication and endpoint handling

In 2.0.13, the Batch account endpoint accepts an optional `https://` prefix. In 2.0.25, the Batch login command starts returning authentication details in its output.

### Batch command and option removals

*Azure CLI 2.69.0.*

The `az batch certificate` commands `create`, `list`, `show`, and `delete` and the `az batch node` commands `reimage` and `remote-desktop` were removed. Remove `--application-licenses`, `--certificate-references`, `--os-family`, and `--os-version` from `az batch pool create` calls and `--certificate-references` from `az batch pool set` and `reset` calls.

### Batch Extensions installation

Version 2.0.19 moves Batch Extensions from the component model to the `az extension` model. Update scripts that install Batch Extensions before running Batch extension commands.

### Batch job and schedule options

*Azure CLI 2.69.0.*

Use `--job-manager-task-application-package-references` on both `az batch job create` and `az batch job-schedule create`. Job creation also takes `--on-all-tasks-complete`, schedule creation takes `--job-metadata` and `--job-manager-task-environment-settings`, and schedule `set` and `reset` take `--job-max-task-retry-count` and `--job-max-wall-clock-time`.

### Batch job task count output

Starting in 2.17.0, `az batch job task-counts` nests task counts under `taskCounts` and also returns `taskSlotCounts`. Update queries that read counts at the top level, for example to `--query taskCounts`.

### Batch pool creation flag removal

*2026-11-microsoft-azure-release-notes.*

Azure CLI 2.93.0 stops accepting `--resource-tags` on `az batch pool create`. Version 2.80.0 had listed it as removed while still accepting it.

### Batch pool image resource IDs

In 2.0.19, `az batch pool create --image "$image_id"` accepts an ARM image resource ID for a pool using virtual machine configuration. Marketplace image references in `publisher:offer:sku:version` format remain supported.

### Batch pool node counts

In 2.0.12, `az batch pool create` renames `--target-dedicated` to `--target-dedicated-nodes` and exposes the low-priority node count separately through `--target-low-priority-nodes`.

### Batch pool start tasks and node communication

*Azure CLI 2.69.0.*

`az batch pool create` accepts `--start-task-environment-settings` and `--start-task-max-task-retry-count`. `az batch pool reset` accepts `--start-task-resource-files` and `--target-node-communication-mode`.

### Batch pool startup and auto-user scope

The September 10, 2019 release changes `az batch pool create` to default `--start-task-wait-for-success` to `true`. It also defaults `AutoUserSpecification.Scope` to `Pool` on both Windows and Linux, so specify task scope in the `--json-file` payload if tasks should retain the previous Windows default.

### Batch pool VM sizes without temporary disks

In 2.58.0, `az batch pool create` supports Batch node agent SKUs without temporary disks through `--caching`, `--disk-size-gb`, `--write-accelerator-enabled`, and `--storage-account-type`.

### Batch rolling upgrade limits and rollback

In 2.60.0, `az batch pool create` accepts `--max-unhealthy-instance-percent` for the entire pool and `--max-unhealthy-upgraded-instance-percent` for upgraded VMs. Use `--pause-time-between-batches`, `--enable-cross-zone-upgrade`, and `--prioritize-unhealthy-instances` to control scheduling, `--rollback-failed-instances-on-policy-breach` to revert failed instances on a rolling policy violation, and `--disable-auto-rollback` to disable automatic OS image rollback.

### Batch task lists larger than 100

In 2.0.13, the Batch CLI can add a list of more than 100 tasks to a job. Scripts submitting task lists with the CLI can pass a larger list without splitting it at 100.

### Initial size for autoscaling Batch AI clusters

Starting in 2.0.31, Batch AI cluster creation can set the initial node count for a cluster configured to autoscale.

### JSON request files for Batch operations

*Azure CLI 2.69.0.*

Pass `--json-file` to `az batch job disable`, `az batch node reboot`, `az batch node scheduling disable`, or `az batch pool autoscale evaluate` to supply operation settings from a JSON file.

### Regional Batch AI usage

Starting in 2.0.31, use `az batchai usage show` to check regional resource usage and limits before provisioning a cluster.

### Removed Batch pool arguments

*Azure CLI 2.80.0.*

Azure CLI 2.80.0 removes `--target-communication` from `az batch pool create`, `set`, and `reset`. The `--resource-tags` removal takes effect in 2.93.0 for `az batch pool create`.

### Secret-valued Batch AI environment variables

Azure CLI 2.0.31 supports Batch AI API version 2018-03-01, which accepts environment variables with secret values.

### Trusted Launch for Batch pools

Starting in 2.58.0, `az batch pool create` supports Trusted Launch for VM and scale set deployments. Select the security type with `--security-type` and configure the pool with `--encryption-at-host`, `--secure-boot-enabled`, and `--v-tpm-enabled`.

## Virtual machines, disks, images, and capacity

### Accepting Marketplace VM image terms

In 2.0.26, `az vm image accept-terms` accepts the terms for a Marketplace image with additional charges before creating a VM from that image.

### Access tokens from a VM managed identity

Starting in 2.0.26, `az account get-access-token` works inside a VM signed in with its managed identity. Scripts running under that identity can use the command to obtain an access token.

### Aligned zonal fault domains

*2026-11-microsoft-azure-release-notes.*

In 2.92.0, set `--data-disk-storage-fault-domain-alignment` and `--os-disk-storage-fault-domain-alignment` on `az vm create` or `az vmss create` to configure disk alignment. Scale set creation also accepts `--zonal-platform-fault-domain-align-mode`.

### Asynchronous availability set creation

Starting in 2.0.15, `az vm availability-set create` honors `--no-wait`, so automation can submit creation and check for completion separately.

```sh
az vm availability-set create --resource-group "$resource_group" --name "$availability_set" --no-wait
```

### Asynchronous gallery image version operations

Starting in 2.78.0, `az sig image-version` operations that accept `--no-wait` honor the flag.

### Asynchronous VM Run Command invocation

Starting in 2.85.0, `az vm run-command invoke --no-wait` returns after submitting the command without waiting for it to finish.

### Attaching or detaching multiple VM disks

Starting in 2.67.0, pass multiple disk resource IDs to `--disk-ids` on `az vm disk attach` or `az vm disk detach`.

```sh
az vm disk detach -g "$resource_group" --vm-name "$vm" --disk-ids "$disk_id_1" "$disk_id_2"
```

### Automatic availability zone selection for VM scale sets

*Azure CLI 2.85.0.*

Set `--zone-placement-policy Auto` on `az vmss create` to let the platform select the availability zones. Use `--include-zones` to specify zones to consider, `--exclude-zones` to rule out zones, and `--max-zone-count` to cap the number of zones. You can also change the cap with `az vmss update --max-zone-count`.

```sh
az vmss create -g "$resource_group" -n "$scale_set" --image "$image" \
  --generate-ssh-keys --zone-placement-policy Auto --exclude-zones 3 --max-zone-count 2
```

### Automatic repairs when creating a scale set

Starting in 2.76.0, set `--enable-automatic-repairs` on `az vmss create` to configure the automatic repairs policy at creation.

### Automatic upgrades for VM applications

*Azure CLI 2.81.0.*

Use `--enable-automatic-upgrade` on `az vm application set` or `az vmss application set` to enable automatic upgrades for the applications being assigned.

### Automatic upgrades on new Flexible scale sets

Starting in 2.62.0, `az vmss create` accepts `--upgrade-policy-mode Automatic` when creating a scale set with Flexible orchestration.

### Automatic VM scale set zone rebalancing

*Azure CLI 2.73.0.*

Use `--enable-automatic-zone-balancing` with `az vmss create` or `update` to enable automatic rebalancing across zones. Set the policy with `--automatic-zone-balancing-strategy` and `--automatic-zone-balancing-behavior`.

### Auxiliary authorization for VM creation

Starting in 2.73.0, `az vm create` and `az vmss create` supply the auxiliary tokens required by deployments that use auxiliary authorization.

### Auxiliary authorization for VPN connections and gallery images

In 2.71.0, `az network vpn-connection create` sends an auxiliary authorization header for referenced resource IDs. `az sig image-version create` also supplies previously missing auxiliary tokens.

### Availability set domain counts

In 2.0.6, the update and fault domain counts become optional on `az vm availability-set create`. Version 2.0.13 adds a fault domain count option to `az vm availability-set convert`.

### Availability set migration to VM scale sets

*Azure CLI 2.78.0.*

The `az vm availability-set` group supports validating, starting, and canceling a migration, as well as converting an availability set to a VM scale set. Use `az vm migrate-to-vmss` to migrate a VM to a scale set.

### Availability set scheduled event policies

*Azure CLI 2.70.0.*

`az vm availability-set create` and `az vm availability-set update` accept `--additional-scheduled-events`, `--enable-user-reboot-scheduled-events`, and `--enable-user-redeploy-scheduled-events` to configure the scheduled event policy on the availability set.

### Availability set scheduled event settings

*Azure CLI 2.79.0.*

`az vm availability-set update` accepts `--enable-all-instance-down` and `--scheduled-events-api-version` for the availability set's scheduled events profile.

```sh
az vm availability-set update -g "$resource_group" -n "$availability_set" \
  --enable-all-instance-down true --scheduled-events-api-version "$scheduled_events_api_version"
```

### Availability zones in VM SKU listings

Starting in 2.0.22, `az vm list-skus` includes availability zone information. Use the listing to inspect zone support when selecting a VM SKU.

### Capacity reservation group ID output

In 2.60.0, `az capacity reservation group list --resource-ids-only` retrieves just the resource IDs.

### Claiming any available DevTest Labs VM

Starting in 2.0.12, omit the VM name from `az lab vm claim` to claim an available VM in the lab.

```sh
az lab vm claim --resource-group "$resource_group" --lab-name "$lab"
```

### Compute Fleet Launch mode

*Azure CLI 2.88.0.*

`az compute-fleet` supports Launch mode in public preview.

### Compute Fleet managed identities

*2026-11-microsoft-azure-release-notes.*

Azure CLI 2.92.0 supports Compute Fleet API version `2026-08-01` and adds `assign`, `remove`, `show`, and `wait` under `az compute-fleet identity` for managing fleet identities.

### Compute Gallery image definition defaults

Azure CLI 2.61.0 starts applying defaults for Hyper-V generation and security type on `az sig image-definition create`, and 2.62.0 corrects security type default selection. Set both explicitly when provisioning a definition that requires a particular combination.

```sh
az sig image-definition create -g "$resource_group" --gallery-name "$gallery" \
  --gallery-image-definition "$image_definition" --publisher "$publisher" \
  --offer "$offer" --sku "$sku" --os-type Linux --hyper-v-generation V2 \
  --features SecurityType=TrustedLaunchSupported
```

### Compute Gallery image version soft delete

*2026-10-microsoft-azure-release-notes.*

Set the gallery policy with `--soft-delete`, `--soft-delete-retention-period`, and `--soft-delete-grace-period` on `az sig create` or `az sig update`. Use `az sig image-version list-soft-deleted` to list recoverable versions and `az sig image-version delete --bypass-soft-delete` to skip soft delete for a version.

### Compute output and option changes

*Azure CLI 2.69.0.*

Update JSON queries for `az sig gallery-application create` and `update` to use `supportedOSType` in place of `supportedOsType`. `az vm list-sizes` no longer accepts `--ids`.

### Confidential VM guest attestation

*Azure CLI 2.69.0.*

`az vm create` and `az vmss create` install the guest attestation extension when given `--security-type ConfidentialVM`.

### Confidential VM OS disks

*Azure CLI 2.77.0.*

`az disk create` and `az disk grant-access` support Confidential VM OS disks.

### Data disk LUNs in VM images

Starting in 2.0.12, `az vm image create` numbers data disk LUNs starting at `0`. Account for the zero-based numbering when matching data disks to the image output.

### Data disk throughput and IOPS at VM creation

*Azure CLI 2.84.0.*

Use `--data-disk-mbps` and `--data-disk-iops` on `az vm create` to configure the data disks' throughput and IOPS.

### Dedicated host redeployment

Starting in 2.58.0, use `az vm host redeploy` to redeploy an Azure Dedicated Host.

### DevTest Labs VM hibernation

In 2.69.0, the CLI exposes hibernation for DevTest Labs VMs under `az lab vm hibernate`.

### Disk and snapshot generation

Starting in 2.54.0, `az disk create` supports Gen2 and Trusted Launch defaults, and omitting `--hyper-v-generation` on `az disk create` or `az snapshot create` leaves the generation unspecified. Pass `--hyper-v-generation V1` when a script relies on the old V1 default.

### Disk and snapshot output fields

*Azure CLI 2.68.0.*

The `az disk` and `az snapshot` command groups now return fields aligned with the service responses. Recheck JSON field paths in scripts and `--query` expressions after upgrading.

### Disks on individual scale set instances

In 2.0.28, the CLI adds support for attaching and detaching disks on a single VM scale set instance.

### Ed25519 SSH keys for VMs and scale sets

In 2.65.0, `az vm create` and `az vmss create` add `--ssh-key-type` for generating Ed25519 SSH keys during provisioning.

### Ephemeral OS disk full caching

*Azure CLI 2.87.0.*

Use `--ephemeral-os-disk-enable-full-caching` on `az vm create` or `az vmss create` to enable full caching for an ephemeral OS disk.

### Existing load balancers for new scale sets

In 2.0.12, `az vmss create` can reuse an existing load balancer without requiring an explicit `--backend-pool-name`.

### Expanding availability zones on a scale set

Starting in 2.62.0, `az vmss update --zones` can expand an existing scale set's zone placement.

```sh
az vmss update -g "$resource_group" -n "$scale_set" --zones 1 2 3
```

### Exporting DevTest Labs formula artifacts

Starting in 2.0.6, `az lab formula export-artifacts` can export the artifacts configured in a DevTest Labs formula.

### Filtering DevTest Labs VMs by environment

In 2.0.6, `az lab vm list` accepts `--environment` to scope the results to VMs in a lab environment.

```sh
az lab vm list --resource-group "$resource_group" --lab-name "$lab" --environment "$environment"
```

### Forced VM deallocation

*Azure CLI 2.87.0.*

Use `az vm deallocate --force-deallocate` to request forced deallocation.

### Formatting VM secrets from Key Vault

In 2.0.21, `az vm format-secret` moves to `az vm secret format`, and 2.0.31 removes the old command. In 2.0.31, supply the vault name and resource group when the command cannot resolve the vault ID.

```sh
az vm secret format --secrets "$secret_id" --keyvault "$vault" --resource-group "$vault_rg"
```

### Gallery applications on scale sets with purchase plans

Azure CLI 2.58.0 fixes `az vmss application set` failures caused by purchase-plan update errors when assigning gallery applications to an existing scale set.

### Gallery applications on VM scale sets

*Azure CLI 2.89.0.*

`az vmss application set` now applies the specified gallery applications to the scale set in cases where it previously failed silently.

### Gallery image definition start version

*Azure CLI 2.87.0.*

`az sig image-definition update` can change the start version of an existing gallery image definition.

### Gallery image deletion protection alias

*Azure CLI 2.72.0.*

The short alias for `--block-deletion-before-end-of-life` changed on `az sig image-version create` and `az sig image-version update`. Use the full flag in scripts that relied on the previous alias.

### Gallery image target region storage types

In 2.90.0, `az sig image-version create` normalizes storage type casing when validating target regions, so casing differences no longer cause that validation to fail.

### Gallery image version deletion protection

*Azure CLI 2.71.0.*

Set `--block-deletion-before-end-of-life` on `az sig image-version create` or `az sig image-version update` to block deletion until the image version reaches its end-of-life date.

### In-VM access control profiles

*Azure CLI 2.76.0.*

Use `az sig in-vm-access-control-profile` to manage profiles and `az sig in-vm-access-control-profile-version` to manage their versions.

### Instance views across a scale set

In 2.0.2, `az vmss get-instance-view` accepts a literal `*` as the instance ID to retrieve views across the scale set. Quote `*` to prevent shell expansion.

```sh
az vmss get-instance-view -g "$resource_group" -n "$scale_set" --instance-id '*'
```

### Instant access for VM restore points

*Azure CLI 2.85.0.*

Configure instant access with `--instant-access` on `az restore-point collection create` or `az restore-point collection update`. Set the access window for an individual restore point with `az restore-point create --instant-access-duration`.

### Instant-access disk snapshots

*Azure CLI 2.77.0.*

Pass `--instant-access-duration-minutes` to `az snapshot create` to set the instant-access window for a Premium SSD v2 or Ultra Disk snapshot.

```sh
az snapshot create -g "$resource_group" -n "$snapshot" --source "$disk_id" \
  --incremental true --instant-access-duration-minutes "$duration_minutes"
```

### License type for Windows scale sets

Starting in 2.0.19, `az vmss create` accepts `--license-type` for Windows scale sets.

### Managed disk availability policy

*Azure CLI 2.78.0.*

Set `--action-on-disk-delay` on `az disk create` or `az disk update` to configure the disk availability policy.

### Managed disk creation defaults

In 2.0.13, the compute commands stop supplying default values for the OS disk name and storage SKU when using managed disks. Set the values explicitly if provisioning depends on them.

### Managed disk download with SAS and OAuth

Starting in 2.35.0, `az storage blob download` can send both a managed disk SAS URL and an OAuth token.

```sh
az storage blob download --blob-url "$disk_sas_url" --auth-mode login --file disk.vhd
```

### Managed disk security options

*Azure CLI 2.78.0.*

Set `--supported-security-option` on `az disk create` or `az disk update` to configure the disk's supported security option.

### Managed disk size updates

*Azure CLI 2.71.0.*

Use `az disk config update` to change a managed disk's size in GB with a PATCH request.

### Managed identity isolation scope

*Azure CLI 2.82.0.*

Set `--isolation-scope` on `az identity create` to configure the managed identity's isolation scope. Use `az identity update` to modify an existing identity.

### Marketplace plan arguments for compute

In 2.0.25, `az vm create` and `az vmss create` accept `--plan-name`, `--plan-product`, `--plan-promotion-code`, and `--plan-publisher` to specify plan metadata.

### Names for disks created during attachment

*Azure CLI 2.78.0.*

On `az vm disk attach`, pair `--source-snapshots-or-disks` with `--new-names-of-source-snapshots-or-disks` or `--source-disk-restore-point` with `--new-names-of-source-disk-restore-point` to name the newly created disks.

### Newline-separated VM secret IDs

In 2.0.17, the legacy `az vm format-secret` command accepts newline-separated IDs in `--secrets`. This lets a script pass IDs from multiline TSV output.

```sh
az vm format-secret --secrets "$secret_ids"
```

### NVMe placement for ephemeral OS disks

In 2.61.0, `az vm create`, `az vm update`, `az vmss create`, and `az vmss update` accept `--ephemeral-os-disk-placement NvmeDisk`.

### On-demand maintenance for VMs and scale sets

In 2.0.18, use `az vm perform-maintenance` to start platform maintenance on a VM. Starting in 2.0.32, use `az vmss perform-maintenance` for scale set instances.

### Open Capacity Reservation assignment

In 2.90.0, `az capacity reservation group create` and `update` accept `--reservation-type` for Open Capacity Reservation. Use `--disable-capacity-reservation-assignment` on `az vm create`, `az vm update`, `az vmss create`, or `az vmss update` to opt out of assignment.

### Per-zone instance limit for VM scale sets

*Azure CLI 2.85.0.*

On `az vmss create` or `az vmss update`, use `--instance-percent-policy` to control whether the per-zone limit applies. Set `--value-max-instance-percent-per-zone` to cap the percentage of instances that can be allocated to one zone.

### Preview OS disk swaps

CLI 2.0.25 adds preview support for swapping the OS disk on an existing VM.

### Proxy Agent extension installation

*Azure CLI 2.80.0.*

Pass `--add-proxy-agent-extension` to `az vm create`, `az vm update`, `az vmss create`, or `az vmss update` to control automatic installation of the Proxy Agent extension.

### Reimaging ephemeral scale set OS disks

In 2.62.0, `az vmss reimage` accepts `--force-update-os-disk-for-ephemeral` to update the base OS disk for instances with ephemeral OS disks.

### Removed VM scale set scheduled event option

*Azure CLI 2.75.0.*

Remove `--scheduled-event-additional-publishing-target-event-grid-and-resource-graph` from scripts calling `az vmss create` or `az vmss update`. The CLI drops this argument.

### Repeating a VM resize

Starting in 2.0.32, `az vm resize` issues an update only when the requested size differs from the current size.

### SAS for VHDX snapshots

In 2.59.0, `az snapshot grant-access` accepts `--file-format` to specify the format when requesting a SAS for a VHDX snapshot.

### Scale set disk encryption identity

*Azure CLI 2.69.0.*

Use `--encryption-identity` on `az vmss create` or `az vmss encryption enable` to set the managed identity used for Azure Disk Encryption.

### Scale set fault domain count

In 2.0.31, `az vmss create` gains `--platform-fault-domain-count` to set the number of platform fault domains at provisioning.

### Scale set load balancer defaults

In 2.0.31, `az vmss create` defaults to a Standard load balancer for zonal scale sets, large scale sets, and scale sets with single placement groups disabled. Set `--lb-sku` explicitly when a script depends on a particular SKU.

### Scale set low priority and eviction policy

Azure CLI 2.0.26 adds preview support for low-priority VM scale sets. Version 2.0.32 adds support for specifying their eviction policy.

### Scale set OS disk conversion

In 2.61.0, `az vmss update` adds `--ephemeral-os-disk` to switch an existing scale set between ephemeral and non-ephemeral OS disks in place. Use `--ephemeral-option` to configure the ephemeral disk settings.

### Scale set reboot and redeploy events

Starting in 2.62.0, `az vmss create` and `az vmss update` can enable scheduled events for user-initiated reboots and redeployments independently.

```sh
az vmss update -g "$resource_group" -n "$scale_set"   --enable-user-reboot-scheduled-events true   --enable-user-redeploy-scheduled-events true
```

### Scale sets in a Compute Fleet

Use `az compute-fleet list-vmss` to list the scale sets associated with a fleet. The command is available starting in 2.67.0.

### Scheduled capacity reservations

*2026-10-microsoft-azure-release-notes.*

`az capacity reservation create` accepts `--schedule-profile-start` for a future reservation start and `--minimum-commitment-days` for the minimum commitment.

### Scheduled events profiles

*Azure CLI 2.88.0.*

`az vm create`, `az vm update`, `az vmss create`, `az vmss update`, and `az vm availability-set create` accept `--scheduled-events-api-version` and `--enable-all-instance-down`. Inspect the profile with the corresponding `show` command.

### Secure key release policy for data disks

*Azure CLI 2.82.0.*

Use `--default-data-disk-policy` on `az keyvault key create` or `az keyvault key import` to use the default secure key release policy for data disks.

### Shared and community gallery pagination

*Azure CLI 2.71.0.*

`--marker` and `--show-next-marker` are deprecated for `list-shared` and `list-community` under both `az sig image-definition` and `az sig image-version`.

*Azure CLI 2.73.0.*

Use `--max-items` to cap the result count and pass the continuation token to `--next-token` to fetch the next page. These replace the old pagination options on `list-community` and `list-shared` under both `az sig image-definition` and `az sig image-version`.

### Shared Image Gallery managed identity

*Azure CLI 2.86.0.*

Configure a gallery's managed identity at creation with `az sig create` or manage it later through `az sig identity`. Inspect the configured identity in the output of `az sig show`.

### Shared Image Gallery source storage account properties

*Azure CLI 2.72.0.*

`az sig image-version` maps `--os-vhd-storage-account` to `properties.storageProfile.osDiskImage.source.storageAccountId`. `--data-vhds-storage-accounts` maps to `properties.storageProfile.dataDiskImages.source.storageAccountId` on the individual data disk entries.

### Sharing capacity reservation groups

In 2.59.0, `az capacity reservation group create` and `update` accept `--sharing-profile` for sharing the group across subscriptions. In 2.60.0, `az capacity reservation group create` also supports unsharing subscriptions by passing the option without subscription values.

### Snapshot copy speed

Azure CLI 2.59.0 adds `--bandwidth-copy-speed` to `az snapshot create` to select the speed of the snapshot copy.

```sh
az snapshot create -g "$resource_group" -n "$snapshot" --source "$source_id" \
  --bandwidth-copy-speed "$copy_speed"
```

### Spot placement score command

*Azure CLI 2.76.0.*

Use `az compute-recommender spot-placement-score` in place of `az compute-recommender spot-placement-recommender`.

### SpotPlus VM priority

*2026-10-microsoft-azure-release-notes.*

`az vm create` and `az vmss create` accept `--priority SpotPlus`.

### Standard security type

*Azure CLI 2.71.0.*

`az vm create`, `az vm update`, `az vmss create`, and `az vmss update` accept `--security-type Standard`.

*Azure CLI 2.72.0.*

The `az vm` and `az vmss` create and update commands set the security type to `Standard` only when passed `--security-type Standard`.

### Storage SKU for data disks supplied by an image

In 2.0.17, `az vm create` and `az vmss create` apply the requested storage SKU to data disks supplied by the image. Earlier affected versions could ignore the SKU for those disks.

### Storage SKU on data disk attachment

Starting in 2.0.13, the compute commands apply the supplied storage SKU when attaching data disks.

### Trusted Launch upgrades for Generation 1 VMs

Starting in 2.64.0, `az vm update` supports upgrading an eligible Generation 1 VM to Trusted Launch.

### Unmanaged data disks at VM creation

Starting in 2.0.29, `az vm create` and `az vmss create` support attaching unmanaged data disks and configuring their caching mode at provisioning.

### Updating existing VM encryption settings

Starting in 2.0.19, `az vm encryption enable` can update a VM's existing encryption settings.

### Updating WireServer and IMDS profiles

In 2.78.0, `az vm update` and `az vmss update` fix updates made with `--wire-server-profile-id` and `--imds-profile-id`.

### VM and scale set creation defaults

In 2.54.0, `az vm create` and `az vmss create` default eligible deployments to Trusted Launch and disable integrity monitoring by default. `az vmss create` also defaults to Flexible orchestration. Specify `--orchestration-mode Uniform` when a script depends on the earlier default.

### VM and scale set endpoint settings

*Azure CLI 2.72.0.*

`az vm create`, `az vm update`, `az vmss create`, and `az vmss update` accept `--wire-server-mode` and `--wire-server-access-control-profile-reference-id` for WireServer, and `--imds-mode` and `--imds-access-control-profile-reference-id` for the Instance Metadata Service. These commands also accept `--key-incarnation-id`.

### VM and scale set processor mode

*2026-10-microsoft-azure-release-notes.*

The `az vm` and `az vmss` command groups expose `--processor-mode` for configuring processor mode.

### VM and scale set roles at creation

Starting in 2.35.0, `az vm create` and `az vmss create` drop the `Contributor` default for `--role`. Specify `--role` and `--scope` when creation should grant the managed identity access.

### VM and scale set WireServer rules

*2026-10-microsoft-azure-release-notes.*

Set `--wire-server-use-local-file-rules` on `az vm` or `az vmss` `create` and `update` to configure use of local file rules for WireServer.

### VM and VM scale set size defaults

*Azure CLI 2.87.0.*

`az vm create --size` and `az vmss create --vm-sku` now default to `Standard_D2s_v5`. Pass `Standard_DS1_v2` explicitly to keep the previous size.

### VM boot logs in custom storage

In 2.90.0, `az vm boot-diagnostics get-boot-log` retrieves logs from a custom boot diagnostics storage account in cases that previously raised `TypeError: 'method' object is not subscriptable`.

### VM creation output

In 2.0.17, `az vm create` and `az vmss create` drop the top-level `subscription` output field. Update scripts that read the subscription from the create response.

### VM data disks from existing disks, snapshots, or restore points

Starting in 2.61.0, `az vm create` can provision a disk from an existing disk or snapshot with `--source-snapshots-or-disks`, or from a disk restore point with `--source-disk-restore-point`. Set the new disk size with `--source-snapshots-or-disks-size-gb` or `--source-disk-restore-point-size-gb`, respectively.

```sh
az vm create -g "$resource_group" -n "$vm" --image "$image" --generate-ssh-keys \
  --source-snapshots-or-disks "$snapshot_id" --source-snapshots-or-disks-size-gb "$disk_size_gb"
```

### VM details without a private IP

Starting in 2.0.19, `az vm show -d` can return details for a VM that has no private IP address. Scripts reading the detailed response should allow for a missing address.

### VM diagnostics OS detection

Version 2.0.32 fixes OS detection in `az vm diagnostics set`, so the command can apply diagnostics for the VM's operating system reliably.

### VM disk creation during attachment

*Azure CLI 2.76.0.*

On `az vm disk attach`, use `--source-snapshots-or-disks` for a snapshot or disk source, or `--source-disk-restore-point` for a disk restore point. The attach operation can create the new disk and set its size and SKU.

### VM disk encryption identity

*Azure CLI 2.68.0.*

Use `--encryption-identity` with `az vm create` to select the managed identity for disk encryption. Use the same option with `az vm encryption enable` to set or change the encryption identity for an existing VM.

### VM disk encryption with formatting

In Azure CLI 2.0.21, `az vm encryption enable` adds `--encrypt format` to select the encryption mode that formats the volume.

### VM disk encryption without service principal credentials

Starting in 2.0.32, `az vm encryption enable` supports enabling disk encryption without a caller-supplied service principal.

### VM disks in sovereign clouds on 2.0.6

For sovereign-cloud deployments with Azure CLI 2.0.6, pass `--use-unmanaged-disk` to `az vm create` and `az vmss create`.

### VM extension deletion output

Starting in 2.0.30, `az vm extension delete` returns no output. Use its exit status in automation that previously read the response body.

### VM extension image release metadata

*2026-10-microsoft-azure-release-notes.*

Pass `--expand` to the VM or scale set extension image `list-versions` operation to request release metadata.

### VM FlexProfile preferred size

*2026-11-microsoft-azure-release-notes.*

Use `--preferred-size` on `az vm create` or `az vm update` in 2.92.0 to set a preferred VM size through FlexProfile.

### VM identity assignment and role grants

Azure CLI 2.0.13 supports assigning a VM identity without creating a role assignment. In 2.0.17, the VM identity workflow grants access only when `--scope` is supplied.

### VM image aliases for custom clouds

Azure CLI 2.0.12 exposes the `endpoint_vm_image_alias_doc` setting. Set it to the URL of the VM image alias document for the custom cloud.

### VM image deprecation status

Starting in 2.65.0, `az vm image list` exposes image deprecation status in its output so image selection scripts can check it.

### VM images from another subscription

Starting in 2.0.25, VM creation supports images in another subscription. Pass the source image's resource ID as `--image`.

```sh
az vm create -g "$resource_group" -n "$vm" --image "$source_image_id"
```

### VM managed identity commands

In 2.0.29, `az vm identity` and `az vmss identity` gain `assign`, `remove`, and `show`, replacing the older `assign-identity` and `remove-identity` commands. Version 2.0.32 stops using `ManagedIdentityExtension` to enable VM managed identity.

### VM managed identity principal ID

Starting in 2.0.27, the response from enabling a VM's managed identity includes its principal ID.

### VM managed identity role assignment

Starting in 2.54.0, `az vm identity assign` and `az vmss identity assign` no longer default `--role` to `Contributor`. Pass `--role` and `--scope` together when the command should also grant access.

### VM patch publication cutoff

In 2.62.0, `az vm install-patches` accepts `--max-patch-publish-date` to set the latest eligible patch publication date.

### VM scale set Instance Mix

In 2.66.0, `az vmss create` and `az vmss update` accept `--skuprofile-vmsizes` for the list of VM sizes in an instance mix and `--skuprofile-allocation-strategy` for the strategy used to select among them.

### VM scale set instance mix ranking

*Azure CLI 2.73.0.*

Pass a list of ranks for the VM sizes in an instance mix with `--skuprofile-rank` on `az vmss create` or `update`.

### VM scale set instance resiliency

*Azure CLI 2.82.0.*

Add `--resiliency-view` to `az vmss list-instances` to include each instance's resiliency status. Use `az vmss get-resiliency-view` to query that status directly.

### VM scale set lifecycle hooks

Azure CLI 2.90.0 adds two command groups for scale set lifecycle hooks. Manage hooks with `az vmss lifecycle-hook` and interact with their events through `az vmss lifecycle-hook-event`.

### VM scale set placement and scaling

*Azure CLI 2.69.0.*

Use `--zone-balance` on `az vmss create` or `az vmss update` to control balancing across availability zones. `az vmss scale` supports scale sets in edge zones.

### VM scale set placement groups

In 2.0.70, `az vmss create` defaults `--single-placement-group` to `false`. Pass `--single-placement-group true` when the scale set specifically requires a single placement group.

### VM scale set priority

In 2.0.29, `az vmss create` leaves priority unset by default. Supply `--priority` explicitly when a deployment requires a specific priority.

### VM scale set resiliency policy

In 2.61.0, `az vmss create` and `az vmss update` accept `--enable-resilient-creation` and `--enable-resilient-deletion` to control resiliency for the two operations independently.

### VM scale set security posture

*Azure CLI 2.68.0.*

On `az vmss create` and `az vmss update`, `--security-posture-reference-exclude-extensions` takes a list of strings. Use `--security-posture-reference-is-overridable` to control whether the security posture reference can be overridden.

### VM scale set upgrade policy

In 2.63.0, `az vmss update` adds `--enable-auto-os-upgrade` and `--upgrade-policy-mode` to configure automatic OS upgrades and change the upgrade policy mode. From 2.60.0, the command also accepts `--max-surge` for the rolling upgrade policy.

### VM scale set zone placement updates

*Azure CLI 2.88.0.*

`az vmss update` now accepts `--zone-placement-policy`, `--include-zones`, and `--exclude-zones`, so scripts can set the placement policy and candidate zones on an existing scale set.

### VM scheduled events policy

*Azure CLI 2.68.0.*

Both `az vm create` and `az vm update` accept `--additional-scheduled-events`, `--enable-user-reboot-scheduled-events`, and `--enable-user-redeploy-scheduled-events` to configure scheduled event policy.

### VM size listing deprecation

*Azure CLI 2.71.0.*

`az vm list-sizes` is deprecated.

### VM zone movement

*Azure CLI 2.87.0.*

`az vm create` and `az vm update` accept `--zone-movement` to configure zone resilience. `az vm update` also supports moving a VM across zones.

### VM zone placement and disk alignment

*Azure CLI 2.72.0.*

`az vm create` accepts `--zone-placement-policy` for zonal placement and `--include-zones` or `--exclude-zones` to constrain the candidate zones. On `az vm create` or `az vm update`, set `--align-regional-disks-to-vm-zone` to convert attached regional disks to zonal disks aligned with the VM's zone.

### Zone-resilient snapshots and images

Starting in 2.0.30, the Compute CLI supports zone-resilient snapshots and images for deployments that need those artifacts to remain available during a zone outage.
