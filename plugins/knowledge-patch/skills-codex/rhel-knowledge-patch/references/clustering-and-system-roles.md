# Clustering and System Roles

## Resource validation, deletion, and command migration

### pcs resource validation and confirmation flags (10.0)

`pcs` asks resource agents to validate parameters on create and update. Add `--agent-validation` to make invalid parameters fail the command. Use `--yes` for potentially destructive confirmations, `--force` for validation overrides, and `--overwrite` to replace a `pcs cluster report` file.

### Cluster resource deletion checks (10.2)

Stop running unmanaged resources before invoking `pcs resource delete`, which now rejects their deletion. Offline CIB edits with `-f` warn when live cleanup is skipped, and `--no-stop` replaces the deprecated use of `--force` to skip stopping resources.

### pcs command migrations (10.0)

Use `pcs status pcsd` or `pcs pcsd status` in place of `pcs cluster pcsd-status`, and `pcs pcsd certkey` in place of `pcs cluster certkey`. Use `pcs resource defaults update` or `pcs resource op defaults update` to set defaults, and use `config` for commands such as `pcs property config` and `pcs tag config`. Replace `master` and `slave` roles with `Promoted` and `Unpromoted`, and run `pcs cluster cib-upgrade` to split legacy multi-rule location constraints.

## Cluster status, export, and CIB upgrades

### pcs scripting and configuration export (10.0)

Use `pcs status wait` followed by `pcs status query resource` commands to wait for the CIB to settle and check resource state, replacing most uses of per-command `--wait`. The `resource defaults`, `resource op defaults`, `tag config`, and `stonith level config` subcommands accept `--output-format=json` for parsing or `--output-format=cmd` for replayable configuration.

### Pacemaker CIB schema on upgrade (10.0)

Inspect `validate-with` using `pcs cluster cib` before upgrading. The upgrade converts legacy promotable clones and splits location constraints with multiple top-level rules into separate constraints under `pacemaker-4.0`. It removes Nagios and Upstart resources, RKT bundles, and lifetime elements, and translates `stonith-action=poweroff` to `off`. A fencing-device `action` parameter no longer supplies the cluster's default fencing action.

### Cluster resource and CIB management (10.1)

`pcs alert config`, `pcs node attribute`, and `pcs node utilization` support `--output-format=json` for scripts or `--output-format=cmd` for replay. `pcs resource meta` now supports bundles, and `pcs status`, `pcs cluster edit`, and `pcs cluster cib-push` report CIB validation results.

## Fencing, quorum, panic, and remote nodes

### Cluster fencing defaults (10.1)

`pcs` blocks changes that would leave a cluster without fencing unless explicitly overridden. If `devices` is omitted from a `fence_sbd` resource, the agent uses `SBD_DEVICE` from `/etc/sysconfig/sbd`.

### Pacemaker Remote fencing on quorum loss (10.1-update-2)

`fence-remote-without-quorum` defaults to `false`. When a partition loses quorum, Pacemaker avoids fencing a Remote node if its managing resource can recover on a quorate node.

### Pacemaker remote TLS certificates (10.0)

Create a remote connection with `pcs cluster node add-guest` or `pcs cluster node add-remote`. To switch it from a pre-shared key to X.509 authentication, configure `PCMK_ca_file`, `PCMK_cert_file`, `PCMK_key_file`, and optionally `PCMK_crl_file` on every cluster and remote node.

### Pacemaker panic policy (10.0)

In `/etc/sysconfig/pacemaker`, set `PCMK_panic_action=off` or `PCMK_panic_action=sync-off` to leave the node powered off after a panic.

### Pacemaker IPC buffer setting (10.1-update-2)

`PCMK_ipc_buffer` is deprecated. Pacemaker now handles large IPC messages without a fixed buffer limit, so large clusters can drop this manual tuning.

## Resource agents and Booth tickets

### Cluster network resource behavior (10.1)

`IPaddr2` now treats a down link as a resource failure by default, which allows failover. Set `check_link_status=false` to retain the old monitoring behavior.

### Secondary interfaces for awsvip (10.1)

Set `interface` on an `awsvip` resource to place the VIP on a secondary NIC.

### Encrypted volumes in Pacemaker (10.1)

Use the `crypt` resource agent to manage a local or network volume encrypted with `cryptsetup`. It supports unlocking via `key_file` or network-bound unlocking through Clevis and Tang.

### Booth ticket cleanup (10.0)

After running `pcs booth ticket remove` or pulling a configuration with a ticket removed, run `pcs booth ticket cleanup <ticket>` to remove the retained ticket state from the CIB.

## HA cluster role configuration and export

### HA cluster role node settings and export (10.0)

Use `ha_cluster_node_options` for node addresses and SBD options. These values take precedence when merged with `ha_cluster`. The role can export an existing Corosync configuration into a format suitable for recreating the cluster.

### HA cluster and Podman system role updates (10.1)

The `ha_cluster` export now includes primitives, groups, clones, bundles, and repository, firewall, SELinux, and `pcsd` settings. To use the Podman role's TOML formatter for all configurations, set `podman_use_new_toml_formatter: true`.

### HA cluster role exports (10.2)

The `ha_cluster` role now exports `ha_cluster_constraints_location`, `ha_cluster_constraints_colocation`, `ha_cluster_constraints_order`, and `ha_cluster_constraints_ticket`. It also exports `ha_cluster_cluster_properties`, `ha_cluster_resource_defaults`, and `ha_cluster_resource_operation_defaults`.

## Storage, bootloader, and systemd roles

### Storage system role volume growth (10.0)

Set `grow_to_fill: true` on an LVM pool to have the `storage` role resize its physical volumes after the underlying devices are expanded. The `snapshot` role also supports LVM thin-pool snapshots and detects the pool type automatically.

### Bootloader system role defaults (10.1)

Set `default: true` on a single kernel entry to select it for boot. Quote boot option values such as `value: "on"`, since the role rejects YAML boolean and null values for boot options.

### systemd system role user units (10.0)

Use the `systemd_units_user` mapping, keyed by existing account names, to specify per-user units. The reserved `root` entry describes system units. An unknown account produces an error.

## Network, SSH, and Active Directory roles

### Network system role activation and route selection (10.0)

Within `network_connections`, `autoconnect_retries` controls retries after autoconnection failure. Under `ip`, set `wait_ip` to `any`, `ipv4`, `ipv6`, or `ipv4+ipv6`, and use `src` under a route entry to set its preferred source address.

### sshd system role configuration and restart (10.0)

Move values from the deprecated `sshd` variable to `sshd_config`. `sshd_allow_restart` defaults to `true` so the role can restart the service when changes to environment or `/etc/sysconfig/` files require it.

### Active Directory integration role (10.1)

The role lowercases the SSSD realm section by default. Set `ad_integration_sssd_realm_preserve_case: true` to retain inventory case, `ad_integration_sssd_remove_duplicate_sections: true` to merge duplicate sections, or `ad_integration_manage_packages: false` when packages are provisioned separately.

### SSH password authentication with Ansible (10.1-update-2)

For Ansible connections that authenticate with an SSH password, install `sshpass` explicitly on the control node. The `ansible-core` RPM does not pull it in.

## Logging, journal, and metrics roles

### Logging system role custom formats (10.0)

Define formats under `logging_custom_templates` and reference one by `template` in a `files` or `forwards` output. Set `logging_files_template_format` or `logging_forwards_template_format` to apply a template by default. Use `logging_custom_config_files` to copy whole configuration snippets to the service's configuration directory.

### Journal and metrics system role inputs (10.1)

Use `journald_system_keep_free` to reserve disk space for other uses, in megabytes. Use `metrics_optional_domains` to enable additional PCP PMDAs, and `metrics_from_spark: true` or `metrics_into_spark: true` to collect or export Spark metrics.

### Grafana TLS through the metrics role (10.2)

Use `metrics_grafana_certificates` to have the certificate role provision TLS credentials on managed nodes. Use `metrics_grafana_cert` and `metrics_grafana_private_key` for existing managed-node files, or the corresponding `_src` variables to copy them from the controller.

## Podman registry credentials

### Podman system role registry configuration (10.0)

Set `podman_registry_username` and `podman_registry_password` together for role-managed pulls. Use `podman_credential_files` to deploy auth files for unattended pulls. The role also accepts registry TLS material in `podman_registry_certificates` and per-specification `validate_certs` overrides.

## SQL Server tools, certificates, and licenses

### SQL Server role tools and self-signed TLS (10.0)

`mssql_tools_versions` defaults to version 18 and can select both 17 and 18. When `mssql_tls_enable: true` uses a self-signed certificate with tools 18, set `mssql_tls_self_sign: true` so the role passes `-C` to `sqlcmd`.

### SQL Server ODBC license variable (10.1-update-2)

Set `mssql_accept_microsoft_odbc_driver_for_sql_server_eula: true` when accepting the ODBC driver license through the `mssql` role. It applies to drivers 17 and 18, and the old variable with `_17_` in its name is deprecated.
