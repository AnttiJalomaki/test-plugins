# Operations and observability

## Reloading a running resolver

### Cache-preserving reload

Starting in 1.17.1, the cache-preserving reload variant of `unbound-control reload` can carry the cache across a configuration reload.

### Fast reload behavior and supported changes

**1.23.0.** `unbound-control fast_reload` reads the changed configuration while workers continue serving queries. It then pauses workers briefly to apply the changes, with a DNS service interruption of less than a second.

```sh
unbound-control fast_reload
```

In 1.24.2, workers pick up dnstap configuration changes after `unbound-control fast_reload`.

**1.25.0.** `unbound-control fast_reload` now applies changes to `iter-scrub-ns`, `iter-scrub-cname`, and `max-global-quota`.

**1.26.0.** `unbound-control fast_reload` keeps the server running on key-file configuration errors, configuration-read allocation failures, and certain dnstap or DNS Cookie initialization failures. Pending ZONEMD verification can coexist with a fast reload, and changing or removing an auth zone discards stale primary-host lookup results.

## Remote-control listeners, credentials, and arguments

### Ports on remote-control interfaces

**1.25.0.** `control-interface` now accepts `ip@port` to set the port for a specific listener.

```conf
remote-control:
    control-enable: yes
    control-interface: 127.0.0.1@8954
```

### Unix socket permissions for remote control

When `control-interface` is a Unix socket path, version 1.7.3 uses file and directory permissions for access and ignores `control-use-cert`. On a TCP control listener at `127.0.0.1`, `control-use-cert: no` disables certificates.

### Control-key access

**1.23.0.** Members of the `unbound` group can now access the remote-control key.

### Control setup and OpenSSL checks

**1.21.0.** `unbound-control-setup` now checks whether the `openssl` executable is available before starting setup. That check can hang in 1.21.0.

**1.22.0.** `unbound-control-setup` now completes on OpenSSL versions that could trigger an intermittent hang.

### Regenerating remote-control certificates

Run `unbound-control-setup -r` to recreate the remote-control certificates (1.11.0). A normal run creates only the missing files.

### Remote-control argument checking

**1.24.0.** `unbound-control` now rejects extra arguments to commands that take none.

### Remote control in multiprocess builds

In 1.2.0, most `unbound-control` commands reach all workers in nonthreaded multiprocess builds. `dump_cache` and `load_cache` operate only on the first process.

## Inspecting and changing caches and forwarding

### Targeted cache inspection

**1.24.0.** `unbound-control cache_lookup` prints cached RRsets and messages for the supplied domains, including subnet-cache entries. Use `+t` to allow top-level domains or the root as lookup names.

```sh
unbound-control cache_lookup example.net. example.org.
unbound-control cache_lookup +t com.
```

### Cache dumps during service

**1.24.0.** `unbound-control dump_cache` now releases cache locks periodically so the resolver can keep serving queries during a dump.

### Flushing Redis cachedb entries

**1.23.0.** `unbound-control` flush commands using `+c` now remove matching entries from Redis `cachedb` as intended.

```sh
unbound-control flush +c example.net.
```

### Negative-cache flush output

**1.23.0.** `unbound-control flush_negative` now correctly reports the data it removed.

### Changing forward and stub zones at runtime

Starting in 1.4.17, `unbound-control` supports `forward_add`, `forward_remove`, `stub_add`, and `stub_remove` for updating live zones and their `domain-insecure` entries. Since 1.5.0, `list_forwards` and `list_stubs` annotate insecure entries with `+i`.

### Changing root forwarders at runtime

In 1.3.0, `unbound-control forward 192.0.2.53` changes the active root forwarders without a reload. Use `unbound-control status` to see whether root forwarding is active.

### Authoritative zone refresh on demand

`unbound-control auth_zone_transfer example.net.` probes the configured transfer sources and fetches the zone if a newer version is available (1.8.0). Use it to check for an update without waiting for the next scheduled refresh.

## Logging, dnstap, and statistics

### ISO 8601 log timestamps

Use `log-time-iso: yes` in the `server:` block to include ISO 8601 timestamps with a time zone in Unbound's logs (1.22.0).

### Thread identification

**1.25.0.** On Linux, use `log-thread-id` to include system-wide thread IDs in logs for correlation with system tools. Unbound also names spawned threads on systems with a supported `pthread_setname_np` variant.

```conf
server:
    log-thread-id: yes
```

### Encrypted connection types in reply logs

**1.23.0.** `log-replies` now shows the correct connection type for DoT and DoH.

### Dnstap over TCP and TLS

In 1.11.0, dnstap can connect to a collector over TCP using `dnstap-ip` or over TLS with `dnstap-tls: yes`. Configure server authentication with `dnstap-tls-server-name` and `dnstap-tls-cert-bundle`, and client authentication with `dnstap-tls-client-key-file` and `dnstap-tls-client-cert-file`. Unix socket output reconnects if its peer closes, and dnstap builds no longer require libfstrm.

### Dnstap sampling

**1.21.0.** The new `dnstap-sample-rate` setting takes a denominator, so a value of 100 selects one in every 100 dnstap messages. Configuration-file parsing for this setting was fixed after 1.21.0.

### DNSSEC validation statistics

Starting in 1.24.0, extended statistics include `num.valops`, the number of signature validation operations.

### Pending reply statistics

Version 1.24.2 adds `num.queries.replyaddr_limit` for queries that hit the reply-address limit and `requestlist.current.replies` for the current number of pending reply addresses.

### External cache hits

In 1.18.0, `num.query.cachedb` counts queries that hit the external cache.

### Shared-memory statistics

Use `unbound-control stats_shm` to read stats from shared memory (1.6.2), with read-only access since 1.9.6. Libunbound consumers can use the shared-memory stats structures exported by `unbound.h` starting in 1.6.4.

## DNS Error Reporting

### Reporting configuration and affected releases

The `dns-error-reporting: yes` setting exposes a crash in 1.23.0 through 1.25.1. Use 1.25.2 for reporting, or set `dns-error-reporting: no` until the fix is installed (CVE-2026-55973).

**1.23.0.** Enable `dns-error-reporting` to send DNS error reports as specified in RFC 9567. The `num.dns_error_reports` statistic counts reports sent.

```conf
server:
    dns-error-reporting: yes
```

## Trust-anchor installation, maintenance, and inspection

### 2024 DNSSEC root key

**1.21.0.** `unbound-anchor` now ships with the 2024 root key, key tag 38696. Run `unbound-anchor -l` to see the built-in keys.

### Root anchor certificate bundle

**1.26.0.** The `icannbundle.pem` certificates built into `unbound-anchor` cover 2009–2029 and 2025–2045. Use `-c` to supply a separately maintained certificate bundle in place of the built-in certificates.

```sh
unbound-anchor -c /etc/unbound/icannbundle.pem
```

### Direct fallback for trust-anchor refresh

Run `unbound-anchor -f /etc/resolv.conf -R` to permit direct queries if the resolv.conf path fails, for example when its resolver cannot provide DNSSEC data (1.8.0).

### Trust-anchor file permissions

Starting in 1.5.4, a configured `auto-trust-anchor-file` that cannot be written is fatal, and automatic rollover requires Unbound to be able to write to both the file and its directory. Use `trust-anchor-file` for a read-only anchor.

### Trust-anchor file globs

Unbound 1.2.0 accepts wildcard paths in `trusted-keys-file` to load a set of key files.

```conf
server:
    trusted-keys-file: "/etc/keys/*.key"
```

### Trust-anchor signaling default

`trust-anchor-signaling` sends key-tag queries and defaults to `yes` in 1.6.7.

### Inspecting loaded DNSSEC trust anchors

Query `trustanchor.unbound` in class CHAOS for TXT records listing loaded trust anchors and their key tags (1.6.2).

```sh
dig @127.0.0.1 trustanchor.unbound CH TXT
```

### DNSSEC date checks during time bootstrap

In 1.4.11, `val-override-date: -1` skips DNSSEC signature date checks during tasks such as bootstrapping NTP. Starting in 1.6.0, `unbound-control set_option -- val-override-date: -1` applies it immediately, and setting the value back to `0` restores date checks.

### Restarting after a trust-anchor update

The 1.1.0 contribution `update-anchor.sh` exits zero when keys change and the resolver needs a restart. Use `-b` for BIND mode. The 1.3.0 contribution `update-itar.sh` fetches anchors from ITAR using `wget` and `gpg` and accepts a custom repository and PGP key.

```sh
update-anchor.sh -d mydir && /etc/rc.d/unbound restart
```

## Configuration checks, diagnostics, and release verification

### Quiet configuration validation

Use `unbound-checkconf -q /etc/unbound/unbound.conf` in scripts to suppress the success message while retaining error output (1.20.0).

### Build information on the command line

In 1.9.3, `unbound -V` prints the version, build options, linked libraries, and linked modules. Scripts that read those details from `unbound -h` need to switch to `-V`.

### Resolver settings for unbound-host

`unbound-host` starts with its own defaults. Use `unbound-host -r example.net.` to read `resolv.conf` (1.0.1), and add `-4` or `-6` to restrict the network transport (1.2.1).

### Release signing key

**1.26.0.** Verify this release against the OpenPGP signing key in use since January 1, 2026. Its fingerprint is `2310 1869 0C4D 903E F419 146A A144 323D EAAC DF45`.

### Combined security patches

For source builds that cannot upgrade, the 1.25.1 security fixes are available in `patch_combined-1.25.1_v3.diff` and the 1.25.2 fixes in `patch_combined_autoconf-1.25.2.diff`. Each bundle covers the advisories for its release, including the 1.25.1 DNSSEC validator fix for possible code execution (CVE-2026-33278).
