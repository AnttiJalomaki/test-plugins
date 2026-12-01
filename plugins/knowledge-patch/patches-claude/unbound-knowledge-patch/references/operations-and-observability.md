# Operations and Observability

Parenthetical batch identifiers attribute guidance to its source; explicit versions in the text retain their stated scope.

## Configuration reloads

### Fast configuration reload (batch 1.23.0)

`unbound-control fast_reload` reads the changed configuration while workers continue serving queries. It then pauses workers briefly to apply the changes, with a DNS service interruption of less than a second.

```sh
unbound-control fast_reload
```

### Cache-preserving reload

Starting in 1.17.1, the cache-preserving reload variant of `unbound-control reload` can carry the cache across a configuration reload.

### Dnstap changes on fast reload (batch 1.24.0)

In 1.24.2, workers pick up dnstap configuration changes after `unbound-control fast_reload`.

### Resolver limits on fast reload (batch 1.25.0)

`unbound-control fast_reload` now applies changes to `iter-scrub-ns`, `iter-scrub-cname`, and `max-global-quota`.

### Fast reload error handling (batch 1.26.0)

`unbound-control fast_reload` keeps the server running on key-file configuration errors, configuration-read allocation failures, and certain dnstap or DNS Cookie initialization failures. Pending ZONEMD verification can coexist with a fast reload, and changing or removing an auth zone discards stale primary-host lookup results.

## Inspecting and flushing caches

### Targeted cache inspection (batch 1.24.0)

`unbound-control cache_lookup` prints cached RRsets and messages for the supplied domains, including subnet-cache entries. Use `+t` to allow top-level domains or the root as lookup names.

```sh
unbound-control cache_lookup example.net. example.org.
unbound-control cache_lookup +t com.
```

### Cache dumps during service (batch 1.24.0)

`unbound-control dump_cache` now releases cache locks periodically so the resolver can keep serving queries during a dump.

### Flushing Redis cachedb entries (batch 1.23.0)

`unbound-control` flush commands using `+c` now remove matching entries from Redis `cachedb` as intended.

```sh
unbound-control flush +c example.net.
```

### Negative-cache flush output (batch 1.23.0)

`unbound-control flush_negative` now correctly reports the data it removed.

### Remote control in multiprocess builds

In 1.2.0, most `unbound-control` commands reach all workers in nonthreaded multiprocess builds. `dump_cache` and `load_cache` operate only on the first process.

## Remote-control listeners and setup

### Ports on remote-control interfaces (batch 1.25.0)

`control-interface` now accepts `ip@port` to set the port for a specific listener.

```conf
remote-control:
    control-enable: yes
    control-interface: 127.0.0.1@8954
```

### Remote-control argument checking (batch 1.24.0)

`unbound-control` now rejects extra arguments to commands that take none.

### Unix socket permissions for remote control

When `control-interface` is a Unix socket path, version 1.7.3 uses file and directory permissions for access and ignores `control-use-cert`. On a TCP control listener at `127.0.0.1`, `control-use-cert: no` disables certificates.

### Control-key access (batch 1.23.0)

Members of the `unbound` group can now access the remote-control key.

### Regenerating remote-control certificates

Run `unbound-control-setup -r` to recreate the remote-control certificates (1.11.0). A normal run creates only the missing files.

### OpenSSL check during control setup (batch 1.21.0)

`unbound-control-setup` now checks whether the `openssl` executable is available before starting setup. That check can hang in 1.21.0.

### Control setup on affected OpenSSL versions (batch 1.22.0)

`unbound-control-setup` now completes on OpenSSL versions that could trigger an intermittent hang.

## Dnstap, logs, and DNS error reports

### Dnstap sampling (batch 1.21.0)

The new `dnstap-sample-rate` setting takes a denominator, so a value of 100 selects one in every 100 dnstap messages. Configuration-file parsing for this setting was fixed after 1.21.0.

### Dnstap over TCP and TLS

In 1.11.0, dnstap can connect to a collector over TCP using `dnstap-ip` or over TLS with `dnstap-tls: yes`. Configure server authentication with `dnstap-tls-server-name` and `dnstap-tls-cert-bundle`, and client authentication with `dnstap-tls-client-key-file` and `dnstap-tls-client-cert-file`. Unix socket output reconnects if its peer closes, and dnstap builds no longer require libfstrm.

### ISO 8601 log timestamps

Use `log-time-iso: yes` in the `server:` block to include ISO 8601 timestamps with a time zone in Unbound's logs (1.22.0).

### Encrypted connection types in reply logs (batch 1.23.0)

`log-replies` now shows the correct connection type for DoT and DoH.

### Thread identification (batch 1.25.0)

On Linux, use `log-thread-id` to include system-wide thread IDs in logs for correlation with system tools. Unbound also names spawned threads on systems with a supported `pthread_setname_np` variant.

```conf
server:
    log-thread-id: yes
```

### DNS Error Reporting (batch 1.23.0)

Enable `dns-error-reporting` to send DNS error reports as specified in RFC 9567. The `num.dns_error_reports` statistic counts reports sent.

```conf
server:
    dns-error-reporting: yes
```

### DNS Error Reporting on affected releases

The `dns-error-reporting: yes` setting exposes a crash in 1.23.0 through 1.25.1. Use 1.25.2 for reporting, or set `dns-error-reporting: no` until the fix is installed (CVE-2026-55973).

## Statistics

### DNSSEC validation statistics

Starting in 1.24.0, extended statistics include `num.valops`, the number of signature validation operations.

### Pending reply statistics (batch 1.24.0)

Version 1.24.2 adds `num.queries.replyaddr_limit` for queries that hit the reply-address limit and `requestlist.current.replies` for the current number of pending reply addresses.

### Shared-memory statistics

Use `unbound-control stats_shm` to read stats from shared memory (1.6.2), with read-only access since 1.9.6. Libunbound consumers can use the shared-memory stats structures exported by `unbound.h` starting in 1.6.4.

### External cache hits

In 1.18.0, `num.query.cachedb` counts queries that hit the external cache.

## Configuration validation and process startup

### Quiet configuration validation

Use `unbound-checkconf -q /etc/unbound/unbound.conf` in scripts to suppress the success message while retaining error output (1.20.0).

### Unused `nodefault` warning (batch 1.25.0)

`unbound-checkconf` now warns about unused `nodefault` local-zone entries.

### Config include ordering

Globbed `include:` paths are read in ascending order by 1.9.6. A pattern with no matches is accepted since 1.4.21.

```conf
include: "/etc/unbound/conf.d/*.conf"
```

### Config includes under chroot

For a chrooted daemon on 1.2.0, give `include:` directives absolute paths. Relative paths work when the process starts in the configured working directory.

### Syslog and PID files under chroot

In 1.1.0, the PID file can live outside the chroot, and `unbound -d` shows startup errors such as PID-file and fork failures that may be absent from the log. By 1.2.0, syslog works without a `/dev/log` socket inside the jail.

### Startup without a configuration file

Since 0.10, the daemon can start with built-in defaults when its configuration file is absent. It logs a warning at startup.

## Command-line resolver and build inspection

### Resolver settings for unbound-host

`unbound-host` starts with its own defaults. Use `unbound-host -r example.net.` to read `resolv.conf` (1.0.1), and add `-4` or `-6` to restrict the network transport (1.2.1).

### Build information on the command line

In 1.9.3, `unbound -V` prints the version, build options, linked libraries, and linked modules. Scripts that read those details from `unbound -h` need to switch to `-V`.
