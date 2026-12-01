# Services, HA, observability, and desktop

## Database deployment and upgrades

### Web server and database baselines

*CentOS Stream 10.*

The web server baselines are Apache HTTP Server 2.4.62 and nginx 1.26. The database and data store baselines are PostgreSQL 16, MariaDB 10.11, MySQL 8.4, and Valkey 7.2.

### MariaDB 11.8 package and upgrade

*RHEL 10.2.*

Install `mariadb11.8-server` for the new version, which defaults to `utf8mb4` and drops `innodb_defragment`, and rename script calls to `mariadb`, `mariadb-dump`, and `mariadb-admin` to avoid warnings. Enforcing SELinux blocks Galera replication after an upgrade from 10.11 to 11.8.

### MariaDB 11.8 bulk operations and temporary storage

*RHEL 9.8.*

Use `--dir` and `--parallel` with `mariadb-dump` and `mariadb-import` to process multiple databases concurrently. Set `max_tmp_session_space_usage` and `max_tmp_total_space_usage` to cap on-disk temporary storage per session and per server instance, respectively.

### PostgreSQL 18 checksum default

*RHEL 10.2.*

PostgreSQL 18 enables page checksums by default. When upgrading a cluster without checksums, either enable them on the source first or initialize the upgrade target with checksums disabled to match.

### SQLite sessions

*Enterprise Linux adoption (`enterprise-linux-10-adoption`).*

RHEL 10 enables the SQLite Session extension in its packaged SQLite library. Applications can collect changesets, apply them to another database, and invert them to undo a group of changes.

## Web, mail, and file services

### Apache HTTP Server deployment

*Enterprise Linux adoption (`enterprise-linux-10-adoption`).*

The packaged `httpd.service` defaults to `ProtectHome=read-only`, and `mod_authnz_fcgi` loads by default. Remove `SSLCryptoDevice` and use PKCS #11 URIs via `pkcs11-provider` for hardware-backed keys, and migrate Berkeley DB authentication maps to LMDB or SDBM.

### Apache error-log timestamps

*RHEL 9.8.*

Use `%{m}t` in Apache's `ErrorLogFormat` to log timestamps with millisecond precision.

### Nginx document root in image mode

*Enterprise Linux adoption (`enterprise-linux-10-adoption`).*

The default document root at `/usr/share/nginx/html` is read-only in image mode. Add a drop-in under `/etc/nginx/default.d/` at build time if the document root needs to point to a writable location.

### Postfix maps

*Enterprise Linux adoption (`enterprise-linux-10-adoption`).*

RHEL 10 removes `libdb` and defaults Postfix to LMDB. Convert existing Berkeley DB maps before upgrading, including maps referenced with the `hash:` dictionary type.

### Samba SMB3 and backup changes

*RHEL 9.8.*

Samba 4.23 enables SMB3 UNIX Extensions by default and exposes experimental QUIC through `client smb transports` and `server smb transports`. Pass `--no-secrets` when taking a domain backup with `samba-tool` to omit confidential attributes such as BitLocker recovery data and KDS root keys.

## High-availability migration and administration

### High Availability web console

*Enterprise Linux adoption (`enterprise-linux-10-adoption`).*

Install `cockpit-ha-cluster` for the cluster management UI. RHEL 10 removes the standalone `pcsd` web interface.

### Pacemaker CIB schema

*Enterprise Linux adoption (`enterprise-linux-10-adoption`).*

Inspect the live schema with `pcs cluster cib` and use `pcs cluster cib-upgrade` for configurations with multiple top-level location rules, which the `pacemaker-4.0` schema splits into separate constraints. On upgrade, Pacemaker ignores fence-device action defaults, enables `concurrent-fencing` by default, and defaults clones to `globally-unique=true` when `clone-node-max` exceeds 1.

### PCS command migration

*Enterprise Linux adoption (`enterprise-linux-10-adoption`).*

Use `Promoted` and `Unpromoted` role names, `pcs status pcsd` for daemon status, and `pcs pcsd certkey` for certificate configuration. Use the `config` subcommand for ACL, alert, constraint, property, and tag queries, and add `update` before assignments to resource or fencing defaults.

### Pacemaker port blocking backend

*RHEL 10.2.*

The `portblock` resource agent defaults to nftables. Set the resource parameter `firewall=iptables` if an existing deployment requires the iptables backend.

### Offline cluster deletion

*RHEL 10.2.*

With `pcs -f`, resource and remote-node or Booth deletions warn when live-cluster cleanup is skipped. Use `--no-stop` to skip stopping explicitly and reserve `--force` for validation overrides, while stopping any running unmanaged resource before deleting it from a live cluster.

### Corosync SCTP deprecation

*RHEL 9.8.*

The SCTP transport for Corosync `knet` is deprecated. `pcs cluster setup`, `pcs cluster link add`, and `pcs cluster link update` now warn when SCTP is selected.

### High-availability role exports

*RHEL 9.8.*

The `ha_cluster` role exports `ha_cluster_cluster_properties`, `ha_cluster_resource_defaults`, `ha_cluster_resource_operation_defaults`, and `ha_cluster_constraints_{location,colocation,order,ticket}`.

### Watchdog fencing property names

*RHEL 9.8.*

The `ha_cluster` role preserves both `stonith-watchdog-timeout` and `fencing-watchdog-timeout` when writing cluster configurations, allowing the same automation to handle both property names.

## Metrics and time synchronization

### PCP archives

*Enterprise Linux adoption (`enterprise-linux-10-adoption`).*

PCP 7.x defaults to v3 archives, with 64-bit offsets and nanosecond timestamps. PCP 6.x on RHEL 9 can read both v2 and v3 archives.

### PCP and OpenTelemetry

*RHEL 10.2.*

`pmdaopentelemetry` ingests OTLP JSON into PCP from endpoints, files, or scripts, and `pcp2opentelemetry` exports live or archived PCP metrics. Request `/metrics` from `pmproxy` with `Accept: application/json` to get OpenTelemetry `resourceMetrics`.

### Grafana TLS in the metrics role

*RHEL 9.8.*

Set `metrics_grafana_certificates` to provision certificates on managed nodes with the certificate role, or use `metrics_grafana_cert` and `metrics_grafana_private_key` for files already present there. Use `metrics_grafana_cert_src` and `metrics_grafana_private_key_src` to copy files from the control node.

### Chrony monitoring and reference clocks

*RHEL 9.8.*

`chrony.conf` gains `opencommands` to select remote monitoring commands, `maxunreach` to limit selection of unreachable sources, and `waitsynced` and `waitunsynced` for the `local` directive. The `-u` option lets `chronyc` drop root privileges. Chrony also accepts an RTC reference clock or a network interface name for a PHC reference clock.

### Running ptp4l as a dedicated user

*RHEL 10.2.*

Set `user linuxptp` in the global section of `/etc/ptp4l.conf` after rebooting or retriggering the updated udev rules for `/dev/ptp*`. Move any configured `uds_address` and `uds_ro_address` sockets under `/run/ptp`.

## Console, desktop, printing, and scheduled sessions

### Cockpit migration

*RHEL 10.2.*

Remove any `pam_cockpit_cert` entry from `/etc/pam.d/cockpit` and run `cockpit-tls` in front of `cockpit-ws` for containerized installations. Console-created timers now run directly under `/bin/sh`.

### Cockpit host switcher

*Enterprise Linux adoption (`enterprise-linux-10-adoption`).*

The SSH-based host switcher is deprecated and disabled by default. Use a direct web-console login or the Cockpit Client Flatpak, or set `AllowMultiHost=yes` in `[WebService]` in `cockpit.conf` to retain the host switcher temporarily.

### Removed desktop applications

*CentOS Stream 10.*

GIMP, LibreOffice, and Inkscape were removed from the distribution. Install them from Flathub or request packages through EPEL.

### vi command selection

*RHEL 10.2.*

`vi` now opens the editor from `vim-minimal` even with `vim-enhanced` installed. Invoke `vim` directly for the enhanced editor.

### PPD allowlisting

*RHEL 10.2.*

`foomatic-rip` rejects PPD values outside the hash allowlist. On new installations, scan the PPD with `foomatic-hash` and put approved hashes under `/etc/foomatic/hashes.d/`, or review the auto-allowed values in `/var/tmp/foomatic.*` on existing installations.

### Lightweight cron sessions

*RHEL 10.2.*

Place `XDG_SESSION_CLASS=background-light` in the crontab to have cron open a logind session without starting the per-user `systemd --user` manager.
