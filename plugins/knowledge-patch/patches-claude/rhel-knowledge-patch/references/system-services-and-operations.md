# System Services and Operations

## Migrate system services and configuration

### Infrastructure service replacements (10.0)

Migrate ISC DHCP servers to Kea and use NetworkManager's internal DHCP client in place of the removed `dhclient`. The `sendmail` and `redis` packages were removed in favor of Postfix and Valkey. The Grafana PCP data source is now named `PCP Valkey`.

### systemd configuration and cgroup hierarchy (10.0)

Packaged systemd defaults are under `/usr/lib/systemd/`. Put local overrides under `/etc`. RHEL 10 uses cgroup v2 even with `systemd.legacy_systemd_cgroup_controller=yes` on the kernel command line, and System V service scripts are deprecated.

### FTP package deprecations (10.0-update-2)

RHEL 10 deprecates `ftp`, `lftp`, and `vsftpd` for removal in a future major release. Migrate file-transfer workflows to OpenSSH `sftp` or to WebDAV.

## Configure mail and printing

### Postfix database migration (10.0)

Convert Berkeley DB maps such as `hash:` maps to LMDB, the new default backend, before relying on them after an upgrade. The `postfix` system role exports the detected backend as `postfix_default_database_type` for use in configuration values. Ansible 2.9 lacks support for using it in those values.

### Postfix lookup changes (10.0-update-2)

Postfix SMTP and LMTP clients support DNS SRV lookups, and PostgreSQL maps now default to UTF-8. For a lookup that still needs the old encoding, set `encoding = LATIN1` in its PostgreSQL map configuration.

### CUPS system crypto policy (10.0)

`cupsd` and `libcups` now follow the system crypto policy by default. `SSLOptions NoSystem` overrides this behavior in `/etc/cups/cupsd.conf` for the daemon or `/etc/cups/client.conf` for clients.

### Printing with third-party PPD files (10.2)

For new installations using custom PPD values, scan the PPD with `foomatic-hash` and place the approved hashes in `/etc/foomatic/hashes.d/` so `foomatic-rip` accepts them. On existing installations, review automatically allowed values in `/var/tmp/foomatic.*`.

## Manage time synchronization and service logs

### Running ptp4l as an unprivileged user (10.2)

Add `user linuxptp` under `[global]` in `/etc/ptp4l.conf` and point any custom `uds_address` or `uds_ro_address` at sockets under `/run/ptp`. After updating the udev rules, reboot or retrigger udev for the PTP devices so the `clock` group can access them.

### Rsyslog input state and rate-limit counters (10.1)

Enable `deleteStateOnFileMove` at the `imfile` module or per-action level to remove stale state when a monitored file moves. `imuxsock` exposes the `ratelimit.discarded` counter for messages dropped by socket rate limiting.

## Build recovery media

### ReaR recovery media defaults (10.0)

Replace deprecated `OUTPUT=IPL` on s390x with `OUTPUT=RAMDISK`. Adjust automation to use `kernel-$RAMDISK_SUFFIX` and `initramfs-$RAMDISK_SUFFIX.img`, where `RAMDISK_SUFFIX` defaults to the hostname. ISO builds now use the volume label `REAR-ISO`, which is configurable as `ISO_VOLID` in `/etc/rear/local.conf`.

### ReaR recovery output (10.1)

On `s390x`, the deprecated `OUTPUT=IPL` uses `vmlinuz-$kernel_version` and `initrd.cgz` again. On `aarch64`, ReaR supports ISO, USB, and PXE recovery media as a Technology Preview.

## Troubleshoot hosts and inspect metrics

### sos option migration (10.0)

Use hyphens in plugin option names, for example `sos report --plugin-option networking.namespace-pattern=blue`. In `sos collect`, an alternate cluster endpoint can be configured through `--cluster-option ocp.api-url=<url>`.

### sos collection defaults (10.1)

`sos collect` now produces uncompressed tar archives, and the SSH plugin omits user-level configuration by default. Use `sos report -k ssh.userconfs=on` to include it.

### `sos` core dump collection (10.1-update-2)

The `coredump` plugin collects the three most recent core dump files by default. Change the limit with `sos report -k coredump.dumps=5` or filter the `EXE` field from `coredumpctl list` with the case-insensitive regex option `coredump.executable`.

### OpenTelemetry with Performance Co-Pilot (10.2)

`pmdaopentelemetry` ingests OTLP JSON from HTTP endpoints, files, or executable scripts, and `pcp2opentelemetry` exports live or archived metrics. Request `/metrics` from `pmproxy` with `Accept: application/json` to receive OpenTelemetry `resourceMetrics` JSON.

### Model Context Protocol server (10.1-update-2)

The RHEL MCP server is a Developer Preview. It exposes system troubleshooting context, including logs and performance data, to MCP clients.

## Configure the web console

### Cockpit authentication and container TLS (10.2)

Remove `pam_cockpit_cert` from `/etc/pam.d/cockpit` if it is still configured. For containerized deployments, use `cockpit-tls` to terminate TLS and connect to `cockpit-ws`.
