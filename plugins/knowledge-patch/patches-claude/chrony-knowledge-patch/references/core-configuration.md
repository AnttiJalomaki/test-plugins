# Core Configuration and Upgrade Behavior

## Upgrade and build constraints

### Stricter integer configuration checks (4.7)

In chrony 4.7, chronyd checks integer configuration values more strictly, so an upgrade can reject values that an older release accepted.

### POSIX threads required for builds (4.7)

In chrony 4.7, building chrony now requires POSIX threads.

### illumos platform support

Chrony 4.2 switched its Solaris platform support to illumos.

### NTP era window

Chrony maps NTP timestamps to a default window from 50 years before to 86 years after its build date. The build date matters when interpreting timestamps far from the current NTP era.

### Gentoo build-time feature gates

For `net-misc/chrony`, `cmdmon` enables command and monitoring support, `nts` uses GnuTLS, and `phc` and `refclock` enable PHC reference clocks. The separate `pps` flag enables the Linux PPS interface, and `debug` enables debug log output with `chronyd -dd`.

## Configuration files and daemon instances

### Configuration fragments, reloads, and source history (chrony-4.6-configuration-reference)

`confdir` reads `.conf` files in lexicographic order, and with multiple directories on the same directive the first directory wins for duplicate filenames. `sourcedir` applies the same precedence to `.sources` files containing only `server`, `pool`, or `peer` directives, requires a newline after every line, and supports `chronyc reload sources`.

```conf
confdir /etc/chrony.d /usr/lib/chrony.d
sourcedir /run/chrony-dhcp
```

If an existing source's options change in a `.sources` file, `chronyc reload sources` removes and re-adds that source, dropping its measurement history and resetting its selection state.

Chrony 4.7 fixes a bug that could multiply sources when `chronyc reload sources` reloads definitions from `sourcedir`.

### Printing the expanded daemon configuration

Use `chronyd -p -f /etc/chrony.conf` to validate and print the configuration with directives expanded from `include` and `confdir`.

### PID files for multiple chronyd instances (chrony-4.8-configuration-reference)

Set a distinct `pidfile` for each instance that should retain its startup check for an existing daemon. The special setting `pidfile /` disables both writing and checking the PID file.

```conf
pidfile /run/chronyd-secondary.pid
```

### Multiple server instances sharing an NTP port

On Linux, chronyd 4.0 and later can run multiple server instances on the same port. Keep packets from a given client IP on the same instance for interleaved mode and per-client rate limiting to work reliably.

## Source polling and one-shot checks

### Delay quantile filtering (chrony-4.6-configuration-reference)

`maxdelayquant 0.2` replaces the source's `maxdelaydevratio` test with a long-term estimate of the 20th percentile of round-trip delay, rejecting samples above that estimate. Use a quantile from 0.05 to 0.95 and allow time for it to converge on a stable, frequently polled LAN.

```conf
server ntp1.example.net minpoll 0 maxpoll 0 maxdelayquant 0.2
```

### Subsecond source polling (chrony-4.6-configuration-reference)

Negative poll exponents can request subsecond intervals down to `minpoll -7` (1/128 s). Chronyd uses a subsecond interval only while the server is reachable and the round-trip delay is below 10 ms.

### Immediate selection and isolated offset checks (chrony-4.6-configuration-reference)

Set `maxsamples 1` globally or on an individual source to make it eligible after one measurement and disable frequency tracking. This can shorten one-shot runs with `chronyd -q` or `chronyd -Q`.

Passing configuration directives on the chronyd command line bypasses the configuration file. Use `-Q` to print the offset with the system clock untouched and server ports disabled, which permits an unprivileged run with a configuration like this one.

```sh
chronyd -Q -t 10 'pool pool.ntp.org iburst'
```

### Symmetric peer option restrictions (chrony-4.6-configuration-reference)

A `peer` association cannot use `iburst`, `burst`, `nts`, `presend`, or `copy`. If just one peer enables `xleave`, synchronization works in one direction only. Authenticated peers must use the same key and key ID.

### Copying upstream reference identity and status (chrony-4.6-configuration-reference)

`copy` lets a client advertise its upstream server's stratum and reference ID, for example when a secondary instance running with `-x` serves time from a primary instance. Use it only where the configuration rules out a synchronization loop.

```conf
server 127.0.0.1 copy
```

With the `copy` server option, chrony 4.6 accepts an upstream server's unsynchronized status immediately.

## DNS resolution and connectivity

### Periodic DNS refresh and partial pool answers (chrony-4.6-configuration-reference)

`refresh` sets the interval in seconds for resolving source hostnames again, one at a time, and can replace a healthy server if its current address disappears from DNS. The default is 1,209,600 seconds (two weeks), `refresh 0` disables the periodic refresh, and `chronyc refresh` refreshes all sources immediately.

`chronyc refresh` can replace current members of a pool that returns more than 16 addresses or spreads its addresses across DNS responses. A replaced address can still belong to the pool.

### DNS address replacement after source failures (chrony-4.8-configuration-reference)

Chronyd can re-resolve a server hostname and replace its address when the server becomes unreachable, loses synchronization, is classified as a falseticker, or exceeds `maxdistance`. This replaces at most one server address per 30 minutes.

### Duplicate server addresses (chrony-4.8-configuration-reference)

Each configured NTP server needs a distinct IP address. If a hostname resolves exclusively to addresses already in use by other sources, `chronyc activity` counts it as a source with an unknown address.

### Unresolved source names

Chronyd retries unresolved `server`, `pool`, and `peer` names at increasing intervals. Run `chronyc online` when DNS becomes available to trigger an immediate lookup.

Chronyd 4.9 warns when none of the hostnames configured for online sources can be resolved.

### Bootstrapping DNSSEC with a wrong clock

A badly wrong startup clock can cause DNSSEC validation to fail before chronyd can resolve its time sources. When chronyd uses `nss-resolve`, this systemd service override disables DNSSEC validation for its lookups.

```ini
[Service]
Environment=SYSTEMD_NSS_RESOLVE_VALIDATE=0
```

### Automatic offline state

With `auto_offline` on a source, two unanswered requests cause chronyd to stop polling it. Run `chronyc online` when connectivity returns.

```conf
pool pool.ntp.org iburst auto_offline
```

Starting in chrony 3.4, `auto_offline` takes a source offline when sending its request fails, for example when the system has no route to the source.

### Startup bursts when sources return online

Starting in chrony 4.0, a source configured with `iburst` repeats its burst when it switches from offline to online.

## Client networking

### Client source-port reuse (chrony-4.6-configuration-reference)

By default chronyd uses a new client socket for each NTP request. `acquisitionport 1123` fixes the client source port and reuses a socket per address family, while `acquisitionport 0` keeps socket reuse with an OS-assigned port.

### Marking outgoing NTP packets (chrony-4.6-configuration-reference)

`dscp` sets the DSCP on outgoing NTP traffic, with a default of 0 and a maximum of 63. For Expedited Forwarding on a network configured to honor it, use `dscp 46`.

### Binding clients to a network interface (chrony-4.8-configuration-reference)

On Linux, `bindacqdevice` binds client sockets to a single interface by name. This works with dynamic local addresses and lets chronyd use an IPv6 link-local NTP source on that interface.

```conf
bindacqdevice eth0
server fe80::1 iburst
```

### Per-source address family

Chrony 4.6 adds `ipv4` and `ipv6` to `server`, `pool`, and `peer` to restrict the address family for an individual source.

```conf
pool pool.ntp.org iburst ipv6
```

## Local reference, drift, and holdover

### Local-reference eligibility and activation timers (chrony-4.6-configuration-reference; 4.7; chrony-4.7-configuration-reference)

`local activate` requires the root distance to drop below its threshold at least once before the local reference becomes eligible, which prevents a never-synchronized server from advertising local time. After synchronization is lost, the `distance` threshold controls when local service takes over, and among mutually polling servers with `orphan` the smallest reference ID takes priority.

```conf
local stratum 10 orphan distance 0.1 activate 0.5
```

The `local` directive takes separate activation delays. Use `waitsynced` after loss of synchronization and `waitunsynced` when chronyd has yet to synchronize.

```conf
local stratum 10 waitsynced 60 waitunsynced 300
```

`waitsynced` defaults to 0 seconds from the last clock update, and `waitunsynced` defaults to 300 seconds with `orphan` or 0 seconds otherwise and also applies when source selection fails for lack of a majority. Set `distance 0` to bypass the root-distance threshold for taking over and set `waitsynced` at least as long as the longest expected poll interval to avoid activating between normal updates.

```conf
local stratum 10 orphan distance 0.0 waitsynced 7200 waitunsynced 300
```

### Drift-file write interval and timing (4.7; chrony-4.7-configuration-reference)

The `interval` option on `driftfile` controls how often chronyd writes its clock drift estimate to disk. The default minimum interval between writes is 3600 seconds, and the `interval` value is in seconds. Chronyd writes the drift file only when it updates the local clock, so a write can occur later than the configured interval.

```conf
driftfile /var/lib/chrony/drift interval 600
```

### Holdover after clock updates stop (chrony-4.6-configuration-reference)

`fallbackdrift 16 19` applies progressively longer-term drift estimates after 2^16, 2^17, 2^18, and 2^19 seconds without a clock update. Applying the first fallback marks the clock unsynchronized, and setting either exponent to zero disables fallbacks.

## Clock correction, smoothing, and leap seconds

### Platform limits on slew rates (chrony-4.8-configuration-reference)

The default `maxslewrate` is 83,333.333 ppm, subject to driver ceilings of 100,000 ppm on Linux, 32,500 ppm on illumos, and 5,000 ppm on FreeBSD, NetBSD, and supported macOS versions. Settings between 500 and 5,000 ppm take effect as 500 ppm on FreeBSD, NetBSD, and supported macOS versions, and macOS supports the directive from version 13 onward.

### Serving a leap smear (chrony-4.6-configuration-reference)

Combine `leapsecmode slew` and `smoothtime ... leaponly` to serve a smear with the leap announcement suppressed. This configuration smears over 62,500 seconds, and clients should use only sources with the same smear and leave `leapsectz` and `leapseclist` unset.

```conf
leapsecmode slew
maxslewrate 1000
smoothtime 400 0.001024 leaponly
```

### Activating and resetting server time smoothing (chrony-4.8-configuration-reference)

With `smoothtime` configured, smoothing starts automatically when the estimated local clock skew divided by 10,000 falls below the configured maximum frequency change rate, or on `chronyc smoothtime activate`. Stepping the system clock clears the accumulated smoothing offset and frequency, and `chronyc smoothtime reset` clears them without stepping the clock.

### Temperature compensation from calibration points (chrony-4.6-configuration-reference)

`tempcomp` can read temperature and ppm pairs from a points file and linearly interpolate or extrapolate between them. Chronyd discards corrections outside ±10 ppm, and the temperature values in `/etc/chrony.tempcomp` use the sensor's units.

```conf
tempcomp /sys/class/hwmon/hwmon0/temp2_input 30 /etc/chrony.tempcomp
```

```text
25000 0.0
26000 0.04
```

### Leap-second dates

Chronyd accepts, applies, and announces leap seconds only on June 30 or December 31. Use one of those dates when testing leap-second behavior.

### Setting the system clock's TAI–UTC offset

Starting in chrony 3.2, `leapsectz` also sets the TAI–UTC offset of the system clock.

## Startup, restarts, and process supervision

### Saving and restoring measurement history (chrony-4.6-configuration-reference)

`dumpdir` saves source histories on exit or with `chronyc dump`, and `chronyd -r` loads them on startup. Chronyd removes the dump files at startup even when started without `-r`.

Chrony 4.1 runs source selection immediately after loading measurement dumps and can reload dumps for NTP addresses negotiated with an NTS-KE server.

### Skipping startup step rules on restart

`chronyd -R` ignores `initstepslew` and any `makestep` directive with a positive update limit. Run `chronyd -R -r` for a restart that reloads saved measurements while bypassing those startup step rules.

### Bootstrapping the clock from a drift file

With `chronyd -s`, the drift file's modification time takes precedence when it is later than both the system and RTC times. With `-s -r` and a working RTC, chronyd attempts to preserve saved measurements after setting the clock from the RTC, using estimates from the previous run.

### Starting chronyd as a non-root user

`chronyd -U` skips the root privilege check. Give the process the capabilities and file or device access required by its configuration, and use `-x` if it should serve time without adjusting the system clock.

### Seccomp modes and debugging

With seccomp support built in, `chronyd -F 1` allows only selected system calls and `-F 2` blocks a smaller set such as fork and exec. Set a negative level such as `-F -1` to get SIGSYS on a blocked call for debugging, and keep filtering disabled if the configuration uses `mailonchange`.

### Readiness notification and socket activation (4.7)

Chronyd supports systemd readiness notification. In a systemd service unit, run chronyd in the foreground with `Type=notify` so systemd waits for its readiness signal.

```ini
[Service]
Type=notify
ExecStart=/usr/sbin/chronyd -n
```

Chronyd 4.9 adds the `-N` option for readiness notification to an s6-style service supervisor.

Chronyd accepts prebound sockets from systemd via `LISTEN_FDS`, so those sockets can queue requests across daemon restarts.

## Distribution service and network integration

### Gentoo OpenRC daemon settings

Set `CFGFILE` and `ARGS` in `/etc/conf.d/chronyd` to choose the configuration file and daemon startup flags.

```sh
CFGFILE="/etc/chrony/chrony.conf"
ARGS="-u ntp -F 2"
```

### Keeping DHCP from replacing Gentoo NTP sources

For netifrc, set `nontp` in the DHCP options to keep manually configured sources when DHCP supplies NTP servers.

```sh
# /etc/conf.d/net
dhcp="nontp"
```

### RHEL 10 NetworkManager dispatcher with externally managed routes

If a route appears after NetworkManager's dispatcher has marked the NTP sources offline, they can stay offline until another dispatcher event. Mask the dispatcher script to let chronyd keep polling over routes managed outside NetworkManager.

```sh
sudo ln -sf /dev/null /etc/NetworkManager/dispatcher.d/20-chrony-onoffline
```

### NetworkManager dispatcher on Arch Linux

For Arch configurations that use `offline` sources, install the shipped dispatcher example so NetworkManager can signal connectivity changes to chronyd.

```sh
sudo install -m 700 /usr/share/doc/chrony/examples/chrony.nm-dispatcher.onoffline \
  /etc/NetworkManager/dispatcher.d/20-chrony-onoffline.sh
```
