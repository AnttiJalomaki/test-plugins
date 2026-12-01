---
name: chrony-knowledge-patch
description: chrony
version: "4.8"
license: MIT
metadata:
  author: Nevaberry
---


# chrony Knowledge Patch

Load this skill when configuring, upgrading, operating, or diagnosing chronyd,
chronyc, NTS, hardware timestamping, or reference clocks. Use the topic references
for full examples, defaults, platform conditions, and version-specific behavior.

## Reference index

| Reference | Topics |
| --- | --- |
| [Core configuration](references/core-configuration.md) | Upgrade and build behavior, configuration fragments, services, source polling, DNS, access rules, rate limits, drift, local service, smoothing, leap seconds |
| [Hardware timestamping and PTP](references/hardware-timestamping-and-ptp.md) | Transport compatibility, NIC capabilities, receive filters, polling, timestamp compensation, cross-timestamps, interleaved mode |
| [Monitoring and troubleshooting](references/monitoring-and-troubleshooting.md) | Command access, scripting, selection, sample rejection, DNS failures, logs, counters, exporter |
| [Network Time Security](references/network-time-security.md) | Shared keys, source trust, NTS algorithms, certificates, key establishment, persistence, distribution defaults, verification |
| [Reference clocks](references/reference-clocks.md) | SHM and SOCK, RTC, PHC, PPS, GPS, calibration, service ordering, RTC maintenance |

## Breaking changes and deprecations

The SHM driver is deprecated in favor of SOCK: chronyd attaches to an existing
segment regardless of its owner or mode. SHM `perm` applies only at creation and
defaults to `0600`; verify the actual owner and mode with `ipcs -m`.

Chrony 4.0 removes `RMD128`, `RMD160`, `RMD256`, and `RMD320` key types. Update
shared keys on both ends before upgrading an association that uses them.
It also removes non-standard long authentication MACs in NTPv4: set `version 3`
on a chrony 2.x client's source when it uses a non-MD5/SHA1 key.
GNU Readline support for interactive chronyc line editing is also removed in 4.0.

Chrony 4.9's RFC 10030 NTP-over-PTP transport is wire-incompatible with the
experimental transport in 4.2–4.8. For one-step transparent-clock corrections,
use `extfield 10A` with hardware timestamps and a server supporting the Network
Correction extension field; `F324` now selects `10A`.

Chrony 4.7 checks integer configuration values more strictly, so an upgrade can
reject previously accepted values. Building it requires POSIX threads; its
minimum supported NTS libraries are Nettle 3.6 and GnuTLS 3.6.14.

## Monitoring access and compatibility

`opencommands` selects monitoring commands accepted over the network, for
clients permitted by `cmdallow`. In chrony 4.7, the default commands are
`activity`, `manual`, `rtcdata`, `serverstats`, `smoothing`, `sourcename`,
`sources`, and `tracking`. Opt-in `authdata`, `clients`, `ntpdata`, `selectdata`,
and `sourcestats` can fail with `Invalid command` or `Bad reply from daemon`
when chronyc and chronyd use different protocol versions.

Chrony 4.9 enables `sourcestats` by default over UDP and makes `serverstats`
opt-in; `serverstats` can fail with different client and daemon protocol versions.
To expose only tracking to permitted clients:

```conf
opencommands tracking
```

`cmdport 0` closes UDP monitoring, including loopback access for unprivileged
local callers. `bindcmdaddress /` disables the Unix socket. Remote UDP monitoring
requires both a non-loopback bind address and a matching `cmdallow` rule.

Chronyc tries its compiled-in Unix socket, then UDP on `127.0.0.1` and `::1`.
Use a single socket path such as `-h /var/run/chrony/chronyd.sock` for commands
that return `Not authorised` over UDP even from localhost.
For `506 Cannot talk to daemon`, check the daemon and reachability of UDP port
323 by default. For local `501 Not authorised`, check the daemon log for a
missing Unix socket caused by its parent directory's ownership or permissions.

## Validate configuration and run an offset probe

Print and validate configuration, expanding `include` and `confdir`:

```sh
chronyd -p -f /etc/chrony.conf
```

Command-line configuration directives bypass the configuration file. `-Q`
prints the offset, leaves the system clock untouched, and disables server ports,
permitting an unprivileged run with this configuration:

```sh
chronyd -Q -t 10 'pool pool.ntp.org iburst'
```

`maxsamples 1`, globally or on a source, makes it eligible after one measurement
and disables frequency tracking; this can shorten `chronyd -q` or `chronyd -Q`.
An offset from the following probe confirms NTS key establishment and an
authenticated NTP response:

```sh
chronyd -Q -t 3 'server ntp.example.net iburst nts maxsamples 1'
```

## Source polling, DNS, and freshness

`maxdelayquant 0.2` replaces the source's `maxdelaydevratio` test with a long-term
20th-percentile delay estimate and rejects samples above it. Use 0.05–0.95 and
allow convergence on a stable, frequently polled LAN. Negative poll exponents
request intervals down to `minpoll -7`; subsecond polling is used only while
the server is reachable and round-trip delay is below 10 ms.

`maxunreach` limits selection after a source becomes unreachable. It applies
to `server`, `pool`, `peer`, and `refclock`, defaulting to 100000 polls after
eight NTP requests without a valid reply or eight refclock polls without a
valid sample. If any sources are reachable, an unreachable source can stay
selected only with a sample newer than the oldest sample across reachable sources.

`refresh` periodically re-resolves source hostnames one at a time; the default
is 1,209,600 seconds, and `refresh 0` disables it. It can replace a healthy
server whose address disappears from DNS. `chronyc refresh` refreshes all
sources immediately; it can also replace pool members that still belong to
the pool when DNS returns partial answers or more than 16 addresses.

Run `chronyc online` when DNS becomes available to trigger an immediate lookup.
With `auto_offline`, two unanswered requests stop polling; run `chronyc online`
when connectivity returns. A request send failure can also take a source offline.

## Configuration reloads, history, and local service

`confdir` reads `.conf` files lexicographically; the first directory on a
multi-directory directive wins for duplicate filenames. `sourcedir` applies
the same precedence to `.sources` files containing only `server`, `pool`, or
`peer`, requires a newline after every line, and supports `chronyc reload sources`.
Changing a source's options on reload removes and re-adds it, losing measurement
history and resetting selection state.

`dumpdir` saves source histories on exit or `chronyc dump`; `chronyd -r` loads
them. Startup removes dump files even without `-r`. `chronyd -R -r` reloads
measurements while ignoring `initstepslew` and `makestep` with a positive limit.
`driftfile`'s `interval` is in seconds, defaults to a minimum of 3600, and can
be exceeded because writes occur only when chronyd updates the local clock.

`local activate` requires root distance to fall below its threshold at least
once before local service is eligible. `waitsynced` applies after loss of
synchronization; `waitunsynced` applies before synchronization and when source
selection lacks a majority. `waitsynced` defaults to 0 seconds from the last
clock update; `waitunsynced` defaults to 300 with `orphan`, otherwise 0.
Set `waitsynced` at least as long as the longest expected poll interval to
avoid local activation between normal updates.

## NTS trust, certificates, and persistence

With default `authselectmode mix` and both authenticated and unauthenticated
NTP sources, authenticated NTP sources and refclocks gain effective `trust`
and `require`. `authselectmode require` excludes unauthenticated NTP selection.

`ntsaeads` defaults to `30 15`, skips algorithms unsupported by the crypto
library, and should include `15` on servers for RFC 8915 compliance. Clients
offer algorithms in list order; servers select the first enabled ID in the
client's offer. `chronyc authdata` reports the algorithm ID.

`certset` selects a numbered trust set; system CAs are in set 0 unless
`nosystemcert` is configured. Client trust-file changes need no restart;
renewed `ntsservercert` certificates load on restart. A numeric NTS endpoint
works when its certificate includes that address as a Subject Alternative Name.

`nocerttimecheck 1` skips certificate activation and expiration checks until
the first clock update; default 0 keeps checks enabled. A bootstrap exception
is best paired with a narrowly scoped set of trusted certificates.
Keep `ntsrefresh` longer than every NTS source's polling interval; it uses
seconds and defaults to four weeks.

`ntsdumpdir` persists client cookies under NTS-KE server IP filenames and server
cookie-encryption keys in `ntskeys`. `chronyc dump` also saves this NTS state.
For separate NTS-KE and NTP hosts, set `ntsntpserver` and `ntsrotate 0` on the
NTS-KE host, copy `ntskeys` there from the NTP server that rotates keys, and
run `chronyc rekey` on the NTS-KE host after copying updates.

## Hardware timestamps and reference clocks

`hwtimestamp` assumes a free-running physical NIC clock. On Linux 5.14 or newer,
create a virtual PHC via `/sys/class/ptp/ptpX/n_vclocks` for applications needing
a synchronized clock. Match hardware-clock polling to NTP polling for a
hardware-timestamped LAN client.

`txcomp` adds seconds to transmit timestamps; `rxcomp` subtracts seconds from
receive timestamps. Leave both unset for the I210's built-in Linux `igb`
correction. `hwtstimeout` can raise the default 1 ms wait up to the NTP polling
interval when valid replies arrive before hardware transmit timestamps.

Use `rxfilter ptp` only if `ethtool -T` lists `ptpv2-event`; omit it on an I226
listing only `none` and `all`. `noclientlog` also disables serving interleaved
timestamps. With `peer`, enabling `xleave` on only one side allows synchronization
in one direction only; authenticated peers must use the same key and key ID.

Chrony 4.6 refclock filters of length four or more need at least four samples
per source poll; shorter filters must fill. In 4.7 a refclock poll can produce
a filtered measurement from one sample, and excessive-delay rejection leaves
the refclock reachable. In 4.8 samples are validated before counting toward
reachability, so a device sending invalid samples can appear unreachable.

For SOCK, start chronyd before gpsd so the socket exists; restart gpsd after
restarting chronyd. For direct serial PPS on Alpine, adjust ordering so gpsd
initializes the PPS device before chronyd opens it. These are distinct startup
requirements for the two configurations.

The `RTC` refclock assumes local time unless the device path has `:utc`, and
is incompatible with `rtcfile` and `rtcsync`. Those two directives are also
mutually exclusive. With `rtcfile`, disable shutdown `hwclock` writes that
would invalidate drift estimates used by `chronyd -s` on the next boot.

## Diagnose acceptance and interpret monitoring

`Reach` at `377` does not ensure a recent accepted sample: `LastRx` measures
time since acceptance. In `ntpdata`, `Total valid RX` passes the first two test
groups; `Total good RX` passes all three. In `selectdata`, `S` means stale
measurements or exceeded `maxunreach`, `s` means unsynchronized, and `D` means
root distance is or recently was too large to combine.

`chronyc reset sources` drops all measurements and marks the daemon
unsynchronized; use it after a network move or an unexpected clock jump that
chronyd missed. Raising `minsamples` can make `tracking` and `sourcestats`
offsets substantially smaller than actual offsets.

`log rawmeasurements selection` records per-packet tests and source-selection
decisions. `selection.log` includes effective authentication flags and uses
`w` for too few measurements versus `W` for a `minsources` or `require` wait.

The system-clock error bound is the absolute tracking `System time` correction
plus root dispersion and half the root delay, assuming the stratum-1 clock is
correct. The exporter example instead uses `chrony_tracking_last_offset_seconds`,
which estimates the last update and can differ during a slew.
