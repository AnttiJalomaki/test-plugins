# Clustering and System Roles

## Pacemaker upgrade and fencing

### Pacemaker CIB schema on upgrade
Version boundary: Changed in 10.0

Ensure the CIB has a supported `validate-with` value before upgrading. Migration sets it to `pacemaker-4.0`, converts legacy `master` resources to promotable clones, and splits location constraints with multiple top-level rules. It also ignores a fence device’s `action` parameter as a default fencing action and defaults `concurrent-fencing` to `true`.

Source: <https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html-single/10.0_release_notes/index>

### Pacemaker Remote certificate authentication
Version boundary: Added in 10.0

New Pacemaker Remote connections start with pre-shared keys. To use X.509 certificates, set `PCMK_ca_file`, `PCMK_cert_file`, `PCMK_key_file`, and optionally `PCMK_crl_file` on every cluster node and Pacemaker Remote node.

Source: <https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html-single/10.0_release_notes/index>

### SBD device selection by the fence agent
Version boundary: Changed in 10.1

When a `fence_sbd` resource omits its `devices` parameter, the agent takes the device from `SBD_DEVICE` in `/etc/sysconfig/sbd`.

Source: <https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html-single/10.1_release_notes/index>

### Protection against removing the last fencing mechanism
Version boundary: Changed in 10.1

`pcs` blocks changes that would leave a cluster without any fencing by default. For example, removing the last STONITH resource fails if SBD is disabled.

Source: <https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html-single/10.1_release_notes/index>

### Pacemaker Remote fencing on quorum loss
Version boundary: Changed in 10.1

With the new default `fence-remote-without-quorum=false`, Pacemaker skips fencing a remote node after its partition loses quorum if the resource that manages it can recover on a quorate node.

Source: <https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html-single/10.1_release_notes/index>

## pcs validation, cleanup, and queries

### pcs resource validation and confirmation
Version boundary: Changed in 10.0

Resource creation and updates ask the resource agent to validate parameters. Validation warns by default, and `--agent-validation` turns invalid parameters into errors. Use `--yes` to confirm destructive actions and `--force` to override validation errors.

Source: <https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html-single/10.0_release_notes/index>

### Cluster configuration validation in pcs
Version boundary: Changed in 10.1

`pcs status`, `pcs cluster edit`, and `pcs cluster cib-push` now run Pacemaker’s CIB validation and display the results.

Source: <https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html-single/10.1_release_notes/index>

### pcs validation of resource meta attributes
Version boundary: Added in 10.2

`pcs` warns when a resource or fencing-device meta attribute name is unknown. The check applies when creating resources or fencing devices, setting their `meta` attributes, or creating or updating their defaults.

Source: <https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html-single/10.2_release_notes/index>

### pcs deletion and offline cleanup
Version boundary: Changed in 10.2

When `-f` skips live cleanup for `pcs resource delete`, `pcs cluster node remove-remote`, or `pcs booth remove`, `pcs` warns that you must finish cleanup on the active cluster. Use `--no-stop` to explicitly skip resource stopping before deletion. Using `--force` for that purpose is deprecated. Stop running unmanaged resources before deleting them, as `pcs resource delete` now rejects those requests.

Source: <https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html-single/10.2_release_notes/index>

### pcs waits and resource queries
Version boundary: Added in 10.0

`pcs status wait` waits for Pacemaker to finish applying Cluster Information Base (CIB) changes. Use `pcs status query resource` commands to check resource state, type, or placement from scripts. The older `--wait` option is deprecated on most resource commands, with `restart` and `move` excepted, and on `pcs cluster node add-guest` and `add-remote`.

Source: <https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html-single/10.0_release_notes/index>

### Machine-readable pcs configuration output
Version boundary: Added in 10.1

`pcs alert config`, `pcs node attribute`, and `pcs node utilization` accept `--output-format` with `text` (the default), `json`, or `cmd`. The `cmd` format emits commands that recreate the configuration.

Source: <https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html-single/10.1_release_notes/index>

## Pacemaker resource agents

### IPaddr2 checks link state by default
Version boundary: Changed in 10.1

The Pacemaker `IPaddr2` agent now reports resource failure when its interface enters `DOWN` or `LOWERLAYERDOWN`, allowing the cluster to fail over. Set the resource parameter `check_link_status=false` to disable this check.

Source: <https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html-single/10.1_release_notes/index>

### Pacemaker agent for encrypted volumes
Version boundary: Added in 10.1

The `crypt` resource agent manages local or network volumes through `cryptsetup`. It can unlock the volume using a `key_file` or network-bound unlocking with Tang and Clevis.

Source: <https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html-single/10.1_release_notes/index>

### Firewall backend for the portblock resource agent
Version boundary: Changed in 10.2

`portblock` uses nftables by default. Set the agent's `firewall` parameter to `iptables` where the older backend is required.

Source: <https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html-single/10.2_release_notes/index>

## Cluster exports and ostree support

### Cluster configuration exported by the ha_cluster role
Version boundary: Changed in 10.1

Export now includes resource primitives, groups, clones, and bundles in the role's input format. It also picks up repository, firewall, SELinux, cloud-agent, and pcsd permission settings from the source cluster, so the exported variables can recreate more of the deployment.

Source: <https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html-single/10.1_release_notes/index>

### Additional ha_cluster exports
Version boundary: Added in 10.2

The role exports the `ha_cluster_constraints_location`, `ha_cluster_constraints_colocation`, `ha_cluster_constraints_order`, and `ha_cluster_constraints_ticket` variables. It also exports `ha_cluster_cluster_properties`, `ha_cluster_resource_defaults`, and `ha_cluster_resource_operation_defaults`.

Source: <https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html-single/10.2_release_notes/index>

### RHEL system roles on ostree systems
Version boundary: Added in 10.2

RHEL system roles can build and manage immutable systems using `ostree`. This support currently excludes the `nbde_client` role.

Source: <https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html-single/10.2_release_notes/index>

## Network, firewall, and bootloader roles

### Activation checks in the network system role
Version boundary: Added in 10.0

Set `network_connections[].ip.wait_ip` to `any`, `ipv4`, `ipv6`, or `ipv4+ipv6` to declare which stacks must be configured before the connection counts as activated. Set `autoconnect_retries` on the connection to control NetworkManager’s automatic retries.

Source: <https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html-single/10.0_release_notes/index>

### IPv6 ipsets in the firewall system role
Version boundary: Added in 10.2

Use IPv6 addresses in `ipset_entries` for `hash:ip` or `hash:net` sets, with additional options in `ipset_options`. Keep IPv4, IPv6, and MAC addresses in separate `ipset_entries` lists.

Source: <https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html-single/10.2_release_notes/index>

### Kernel argument values in the bootloader role
Version boundary: Changed in 10.1

The `bootloader` system role rejects Boolean and null values for kernel arguments. Quote a literal value such as `value: "on"` so YAML passes it as a string.

Source: <https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html-single/10.1_release_notes/index>

## SSH and AD integration roles

### SSH configuration variable in the sshd system role
Version boundary: Deprecated in 10.1

Use `sshd_config` to pass OpenSSH configuration to the role. The old `sshd` variable is deprecated and might be removed in a future major release.

Source: <https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html-single/10.1_release_notes/index>

### AD integration role domain section names
Version boundary: Added in 10.1

The `ad_integration` role defaults to the lowercase spelling of `ad_integration_realm` when naming the SSSD section. Set `ad_integration_sssd_realm_preserve_case: true` to retain the supplied case, and use `ad_integration_sssd_remove_duplicate_sections` to consolidate settings from duplicate sections into the selected section.

Source: <https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html-single/10.1_release_notes/index>

### Package installation in the AD integration role
Version boundary: Added in 10.1

Set `ad_integration_manage_packages: false` when the required packages are already provisioned and the `ad_integration` role only needs to join the domain. The default `true` lets the role install those packages.

Source: <https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html-single/10.1_release_notes/index>

## Podman and mssql system roles

### TOML formatter in the podman system role
Version boundary: Added in 10.1

Set `podman_use_new_toml_formatter: true` to opt in to a formatter that can generate TOML tables and inline tables for Podman configuration. The role keeps the old formatter by default.

Source: <https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html-single/10.1_release_notes/index>

### ODBC license variable in the mssql system role
Version boundary: Deprecated in 10.1

Use `mssql_accept_microsoft_odbc_driver_for_sql_server_eula` for ODBC driver versions 17 and 18. The older `mssql_accept_microsoft_odbc_driver_17_for_sql_server_eula` variable still works and prompts you to use the replacement.

Source: <https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html-single/10.1_release_notes/index>
