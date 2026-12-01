# Service Migrations

## Database and monitoring services

### Migrate from Redis to Valkey (2025-h1-platform)

Valkey replaces Redis in `[extra]`. The April 17 announcement deprecated and froze updates to the `redis` package and gave users roughly 14 days to migrate to Valkey before `redis` moved to the AUR.

### Migrate custom Zabbix files to the shared account (2025-q3-operations)

Starting with `7.4.1-2`, Arch's Zabbix packages automatically migrate their main configuration files and systemd units to the shared `zabbix` system user provided by the new `zabbix-common` dependency. Reassign custom files such as PSKs and metric or report scripts to `zabbix` where they were owned by `zabbix-server`, `zabbix-proxy`, `zabbix-agent` (also used by `zabbix-agent2`), or `zabbix-web-service`, and update references to those users in custom configuration such as sudoers rules before removing the obsolete accounts.

## Dovecot configuration and replication

### Migrate the configuration before starting Dovecot 2.4 (2.4)

Dovecot 2.4 cannot start with a configuration from 2.3 or earlier. Migrate the configuration before starting the service using the upstream guide *Upgrading Dovecot CE from 2.3 to 2.4*.

### Stay on Dovecot 2.3 for replication or a deferred migration (2.4)

If you rely on replication, which Dovecot 2.4 removes, or need to defer migration, use `dovecot23` from `[extra]` with the matching packages you need (`pigeonhole23`, `dovecot23-fts-elastic`, and `dovecot23-fts-xapian`). Arch announced continued upstream critical security fixes for the 2.3 branch until further notice.

## Firewall, DHCP, and cache services

### Preserve firewall rules when switching iptables packages (2026-h1-platform)

On Arch, `iptables` replaces `iptables-nft` and now uses the nft backend by default. When switching among `iptables-nft`, `iptables`, and `iptables-legacy`, check `/etc/iptables/iptables.rules.pacsave` and `/etc/iptables/ip6tables.rules.pacsave` and restore saved rules as needed. Test rules that use uncommon xtables extensions or legacy-only behavior and use `iptables-legacy` if required.

### Update Kea runtime file ownership after upgrading (2026-h1-platform)

Starting with `kea` version `1:3.0.3-6`, all Kea services run as the dedicated `kea` user. On existing installations, run these commands as root after upgrading to update runtime file ownership and restart running services.

```bash
chown kea: /var/lib/kea/* /var/log/kea/* /run/lock/kea/logger_lockfile
systemctl try-restart kea-ctrl-agent.service kea-dhcp{4,6,-ddns}.service
```

Add accounts that need access to Kea leases, logs, or configuration under `/var/lib/kea`, `/var/log/kea`, or `/etc/kea` to the `kea` group.

### Migrate from Varnish to Vinyl Cache (2026-h1-platform)

Arch replaces `varnish` with `vinyl-cache` and removes `varnish` from `[extra]`. Update references to renamed binaries from `varnish` to `vinyl` and make these changes before starting the new services.

- Move `/etc/varnish` to `/etc/vinyl-cache` and `/var/lib/varnish` to `/var/lib/vinyl-cache`. Fix ownership of the migrated state files.
- Update references to the `varnish` user and group to `vinyl`, and to the `varnishlog` user to `vinyllog`. Keep the `vcache` account.
- Disable `varnish.service` and `varnishncsa.service`. Enable `vinyl-cache.service` and `vinylncsa.service`.
