# Monitoring, Selection, and Troubleshooting

## Command access and protocol compatibility

### Selecting remote monitoring commands

(`4.7`)

Use `opencommands` to choose which monitoring commands chronyd accepts over the network. For example, expose only `tracking` to clients already permitted by `cmdallow`.

```conf
opencommands tracking
```

### UDP monitoring defaults and compatibility

(`chrony-4.7-configuration-reference`)

Chrony 4.7 enables `activity`, `manual`, `rtcdata`, `serverstats`, `smoothing`, `sourcename`, `sources`, and `tracking` by default. The opt-in commands `authdata`, `clients`, `ntpdata`, `selectdata`, and `sourcestats` can produce `Invalid command` or `Bad reply from daemon` when `chronyc` and `chronyd` use different protocol versions.

```conf
opencommands tracking ntpdata
```

### UDP monitoring defaults

(`chrony-4.9-configuration-reference`)

Chrony 4.9 enables `sourcestats` by default over UDP and makes `serverstats` opt-in through `opencommands`. This list restores the earlier set of commands, and `serverstats` can fail when chronyc and chronyd use different protocol versions.

```conf
opencommands activity manual rtcdata serverstats smoothing sourcename sources tracking
```

### UDP and Unix command sockets

(`chrony-4.6-configuration-reference`)

`cmdport 0` closes the UDP monitoring socket, including loopback access for unprivileged local callers. `bindcmdaddress /` disables the Unix socket, and remote UDP monitoring requires both a non-loopback bind address and a matching `cmdallow` rule.

### Forcing the Unix command connection

(`commands-and-monitoring`)

Chronyc defaults to trying its compiled-in Unix socket path, then UDP on `127.0.0.1` and `::1`, and accepts a comma-separated fallback list in `-h`. Pass a single socket path, such as `-h /var/run/chrony/chronyd.sock`, for commands that would return `Not authorised` over UDP even from localhost.

### Dropping chronyc root privileges

(`4.8`)

When started as root, `chronyc -u` drops privileges to the specified account. The configure script sets the build's default account. This example uses an existing `chrony` account.

```sh
sudo chronyc -u chrony tracking
```

### Hidden chronyc client socket

(`4.8`)

Chronyc now hides the Unix socket it creates for local commands to reduce exposure when changing the socket's permissions.

### Diagnosing command connection failures

(`selection-and-troubleshooting`)

For `506 Cannot talk to daemon`, check that chronyd is running and that remote monitoring requests can reach UDP port 323 by default. If a local privileged command returns `501 Not authorised`, check the daemon log for a missing Unix socket caused by incorrect ownership or permissions on its parent directory.

## Scripted commands and source inspection

### Delimiting responses in scripts

(`commands-and-monitoring`)

Use `-e` to end each response with a line containing a single dot, including when you run several commands with `-m`.

```sh
chronyc -c -e -m tracking 'sources -a'
```

### Adjusting command timeouts

(`commands-and-monitoring`)

Chronyc's `timeout` command sets the initial wait in milliseconds (default 1000), and each retransmission doubles the wait. The `retries` command sets the maximum number of retransmissions (default 2).

```sh
chronyc -m 'timeout 250' 'retries 1' tracking
```

### Reconnecting while waiting for synchronization

(`upstream-news`)

Starting in chrony 4.3, `chronyc waitsync` reconnects when it stops receiving replies, allowing a waiting script to recover its connection after a daemon restart.

### Running an isolated offset check

(`commands-and-monitoring`)

Passing configuration directives on the chronyd command line bypasses the configuration file. Use `-Q` to print the offset with the system clock untouched and server ports disabled, which permits an unprivileged run with a configuration like this one.

```sh
chronyd -Q -t 10 'pool pool.ntp.org iburst'
```

### Finding sources without resolved addresses

(`commands-and-monitoring`)

Use `chronyc sources -a` to get an unresolved source's `ID#XXXXXXXXXX` identifier for commands such as `selectopts` and `offset`. Use `chronyc -N sources -a` to view configured names, which can be shared by multiple sources from a pool.

### Wider IPv6 monitoring output

(`news`)

Use `chronyc -w sources` in 4.9 to widen the output for IPv6 addresses.

### Applying runtime selection options

(`commands-and-monitoring`)

`selectopts` adds or removes options on an NTP source by address or a reference clock by reference ID. Check `COpts` and `EOpts` in `selectdata` for the configured and effective options, and run `reselect` to apply the change immediately.

```sh
chronyc -m 'selectopts 192.0.2.10 -noselect +prefer' reselect
```

### Changing a source offset at runtime

(`upstream-news`)

Starting in chrony 4.6, use `chronyc offset` to change a configured source's offset correction in seconds during a run.

```sh
sudo chronyc offset 192.0.2.10 0.001
```

## Selection, sample acceptance, and recovery

### Interpreting detailed source selection states

(`commands-and-monitoring`)

In `chronyc selectdata -v`, `S` means the source's measurements are too old relative to reachable sources or it has exceeded `maxunreach`, `s` means it is unsynchronized, and `D` means its root distance is or recently was too large to combine. A source score above 1 indicates it has fared better than the current `*` source in recent selections, and a score of 10 triggers reselection and resets the scores to 1.

### Distinguishing reachable sources from accepted measurements

(`commands-and-monitoring`)

In `sources`, even with `Reach` at `377`, `LastRx` can be stale because it shows time since the last accepted sample. In `ntpdata`, `Total valid RX` counts packets that passed the first two groups of tests, and `Total good RX` counts measurements that passed all three.

### Windows servers with excessive root dispersion

(`selection-and-troubleshooting`)

A Windows NTP server can yield valid samples yet report root dispersion of several seconds, making it ineligible for selection. Confirm the reported dispersion with `chronyc ntpdata`, then increase `maxdistance` if you can tolerate the resulting uncertainty.

```conf
maxdistance 16.0
```

### Adaptive delay rejection after a route change

(`selection-and-troubleshooting`)

After a sustained increase in network delay, a failure of test C in `chronyc ntpdata` can explain hours of rejected measurements. Reset the measurement history for immediate recovery, raise `maxclockerror` to speed recovery, or set a very large `maxdelaydevratio` on the affected source to effectively disable the test.

```conf
server ntp1.example.net maxdelaydevratio 1000000
```

### Offset monitoring with large sample histories

(`selection-and-troubleshooting`)

Raising `minsamples` can make the offsets in `tracking` and `sourcestats` substantially smaller than the actual offsets. Keep that in mind when tuning the sample history on a host whose offsets are used for monitoring.

### Discarding invalid measurements after a clock jump

(`commands-and-monitoring`)

`chronyc reset sources` drops all source measurements and marks the daemon unsynchronized. Use it when old measurements are invalid after a network move or an unexpected clock jump that chronyd missed.

### Detecting competing clock adjustments

(`4.7`)

Chronyd can detect interference from other processes adjusting the system clock. If it detects interference, check for another time synchronization service or a process that steps the clock.

### Guest clock steps after resume

(`hardware-timestamping-and-virtualization`)

On ESXi, guest tools can step the guest system clock immediately after resume from suspend. Check for that external correction when diagnosing a sudden clock jump in a guest running chronyd.

## DNS troubleshooting

### Retrying unresolved source names

(`selection-and-troubleshooting`)

Chronyd retries unresolved `server`, `pool`, and `peer` names at increasing intervals. Run `chronyc online` when DNS becomes available to trigger an immediate lookup.

### Warning for unresolved online sources

(`news`)

Chronyd 4.9 warns when none of the hostnames configured for online sources can be resolved.

### Bootstrapping DNSSEC with a wrong clock

(`selection-and-troubleshooting`)

A badly wrong startup clock can cause DNSSEC validation to fail before chronyd can resolve its time sources. When chronyd uses `nss-resolve`, this systemd service override disables DNSSEC validation for its lookups.

```ini
[Service]
Environment=SYSTEMD_NSS_RESOLVE_VALIDATE=0
```

## Logs and server counters

### Logging measurement and selection rejections

(`chrony-4.6-configuration-reference`)

`log rawmeasurements selection` records per-packet test results in `measurements.log`, including the group of four flags for the delay and synchronization-loop checks, and writes source selection decisions to `selection.log`. The latter includes effective flags from `authselectmode` and distinguishes `w` (waiting for sources with too few measurements) from `W` (waiting for a `minsources` or `require` condition).

### Restricting the measurements log to valid samples

(`upstream-news`)

Starting in chrony 3.1, `log measurements` records only valid measurements from synchronized sources.

### Reopening the daemon message log

(`4.7`)

`chronyc cyclelogs` also attempts to reopen the daemon message log specified by `chronyd -l`. Use it after rotating that file.

### Filtering and resetting client counters

(`commands-and-monitoring`)

Use `chronyc clients -k -p 10` to filter for clients with at least 10 received packets or accepted connections and show NTS-KE data in the last four columns, which normally show UDP monitoring-command data. Add `-r` to reset the reported receive and drop counters after printing them.

### Client record drops below the apparent limit

(`selection-and-troubleshooting`)

The dropped-client counter in `serverstats` can rise while `clients` shows fewer entries than the apparent `clientloglimit` capacity. Once the table stops growing, a collision can evict the oldest record in a full slot.

### Server statistics counter width

(`upstream-news`)

Chrony 4.4 changes the fields in `chronyc serverstats` to 64 bits. Monitoring scripts that parse the report need to accept values beyond the 32-bit range.

## Exporter configuration and interpretation

### Exporter access through the command socket

(`commands-and-monitoring`)

When chronyd uses `cmdport 0` or the exporter needs `--collector.sources.with-ntpdata`, set the exporter's `--chrony.address` to the daemon's Unix socket URI. Run the exporter as chronyd's user or use `--collector.chmod-socket` when running it as root.

```sh
sudo chrony_exporter --chrony.address=unix:///run/chrony/chronyd.sock \
  --collector.chmod-socket --collector.sources.with-ntpdata
```

### Exporting source statistics

(`commands-and-monitoring`)

The exporter can collect the `sourcestats` report with `--collector.sourcestats`, alongside its source status metrics.

### Clock-error bounds and the exporter recording rule

(`commands-and-monitoring`)

The bound for the system clock uses the absolute value of tracking's `System time` (the remaining correction), plus root dispersion and half the root delay, assuming the stratum-1 clock is correct. The exporter README's example uses `chrony_tracking_last_offset_seconds`, the estimate at the last update, which can differ from the remaining correction during a slew.

### Exporter build requirement

(`commands-and-monitoring`)

Building the exporter from this source snapshot requires Go 1.25.0 or later.
