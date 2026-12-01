# Monitoring, Selection, and Troubleshooting

## Command access and UDP compatibility

### UDP and Unix command sockets (chrony-4.6-configuration-reference)

`cmdport 0` closes the UDP monitoring socket, including loopback access for unprivileged local callers. `bindcmdaddress /` disables the Unix socket, and remote UDP monitoring requires both a non-loopback bind address and a matching `cmdallow` rule.

### Choosing commands and handling UDP default changes (4.7; chrony-4.7-configuration-reference; chrony-4.9-configuration-reference)

Use `opencommands` to choose which monitoring commands chronyd accepts over the network. For example, expose only `tracking` to clients already permitted by `cmdallow`.

```conf
opencommands tracking
```

Chrony 4.7 enables `activity`, `manual`, `rtcdata`, `serverstats`, `smoothing`, `sourcename`, `sources`, and `tracking` by default. The opt-in commands `authdata`, `clients`, `ntpdata`, `selectdata`, and `sourcestats` can produce `Invalid command` or `Bad reply from daemon` when `chronyc` and `chronyd` use different protocol versions.

```conf
opencommands tracking ntpdata
```

Chrony 4.9 enables `sourcestats` by default over UDP and makes `serverstats` opt-in through `opencommands`. This list restores the earlier set of commands, and `serverstats` can fail when chronyc and chronyd use different protocol versions.

```conf
opencommands activity manual rtcdata serverstats smoothing sourcename sources tracking
```

### Binding server and monitoring sockets by interface

Chrony 4.0 adds `binddevice` for the NTP server socket and `bindcmddevice` for the UDP monitoring socket. Specify interface names to constrain each socket to the intended network.

```conf
binddevice eth0
bindcmddevice eth1
```

## Command connections, privileges, and scripting

### Forcing the Unix command connection

Chronyc defaults to trying its compiled-in Unix socket path, then UDP on `127.0.0.1` and `::1`, and accepts a comma-separated fallback list in `-h`. Pass a single socket path, such as `-h /var/run/chrony/chronyd.sock`, for commands that would return `Not authorised` over UDP even from localhost.

### Dropping chronyc root privileges (4.8)

When started as root, `chronyc -u` drops privileges to the specified account. The configure script sets the build's default account. This example uses an existing `chrony` account.

```sh
sudo chronyc -u chrony tracking
```

### Hidden chronyc client socket (4.8)

In chrony 4.8, chronyc now hides the Unix socket it creates for local commands to reduce exposure when changing the socket's permissions.

### Delimiting responses in scripts

Use `-e` to end each response with a line containing a single dot, including when you run several commands with `-m`.

```sh
chronyc -c -e -m tracking 'sources -a'
```

### Adjusting command timeouts

Chronyc's `timeout` command sets the initial wait in milliseconds (default 1000), and each retransmission doubles the wait. The `retries` command sets the maximum number of retransmissions (default 2).

```sh
chronyc -m 'timeout 250' 'retries 1' tracking
```

### Wider IPv6 monitoring output

Use `chronyc -w sources` in 4.9 to widen the output for IPv6 addresses.

### GNU Readline removal

Chrony 4.0 drops GNU Readline support for interactive `chronyc` line editing.

### Reconnecting while waiting for synchronization

Starting in chrony 4.3, `chronyc waitsync` reconnects when it stops receiving replies, allowing a waiting script to recover its connection after a daemon restart.

### Diagnosing command connection failures

For `506 Cannot talk to daemon`, check that chronyd is running and that remote monitoring requests can reach UDP port 323 by default. If a local privileged command returns `501 Not authorised`, check the daemon log for a missing Unix socket caused by incorrect ownership or permissions on its parent directory.

## Source selection and sample acceptance

### Unreachable-source limits and sample freshness (4.8; 4.8-configuration)

`maxunreach` limits how long an unreachable source remains eligible for selection. `maxunreach` is a per-source option for `server`, `pool`, `peer`, and `refclock` that defaults to 100000 polls once the source is unreachable (eight NTP requests without a valid reply or eight refclock polls without a valid sample). If any sources are reachable, an unreachable source can stay selected only if it has a sample newer than the oldest sample across the reachable sources.

```conf
server ntp1.example.net maxunreach 4
refclock RTC /dev/rtc0:utc maxunreach 4
```

### Source stratum bounds (chrony-4.9-configuration-reference)

The global `minstratum` and `maxstratum` directives reject sources outside the configured range (default 0–15), which appear as `r` in `selection.log` and can trigger DNS address replacement for servers configured by hostname. The per-source `minstratum` option still raises that source's effective stratum for selection.

```conf
minstratum 1
maxstratum 4
```

### Finding sources without resolved addresses

Use `chronyc sources -a` to get an unresolved source's `ID#XXXXXXXXXX` identifier for commands such as `selectopts` and `offset`. Use `chronyc -N sources -a` to view configured names, which can be shared by multiple sources from a pool.

### Interpreting detailed source selection states

In `chronyc selectdata -v`, `S` means the source's measurements are too old relative to reachable sources or it has exceeded `maxunreach`, `s` means it is unsynchronized, and `D` means its root distance is or recently was too large to combine. A source score above 1 indicates it has fared better than the current `*` source in recent selections, and a score of 10 triggers reselection and resets the scores to 1.

### Applying runtime selection options

`selectopts` adds or removes options on an NTP source by address or a reference clock by reference ID. Check `COpts` and `EOpts` in `selectdata` for the configured and effective options, and run `reselect` to apply the change immediately.

```sh
chronyc -m 'selectopts 192.0.2.10 -noselect +prefer' reselect
```

### Distinguishing reachable sources from accepted measurements

In `sources`, even with `Reach` at `377`, `LastRx` can be stale because it shows time since the last accepted sample. In `ntpdata`, `Total valid RX` counts packets that passed the first two groups of tests, and `Total good RX` counts measurements that passed all three.

### Windows servers with excessive root dispersion

A Windows NTP server can yield valid samples yet report root dispersion of several seconds, making it ineligible for selection. Confirm the reported dispersion with `chronyc ntpdata`, then increase `maxdistance` if you can tolerate the resulting uncertainty.

```conf
maxdistance 16.0
```

### Adaptive delay rejection after a route change

After a sustained increase in network delay, a failure of test C in `chronyc ntpdata` can explain hours of rejected measurements. Reset the measurement history for immediate recovery, raise `maxclockerror` to speed recovery, or set a very large `maxdelaydevratio` on the affected source to effectively disable the test.

```conf
server ntp1.example.net maxdelaydevratio 1000000
```

### Offset monitoring with large sample histories

Raising `minsamples` can make the offsets in `tracking` and `sourcestats` substantially smaller than the actual offsets. Keep that in mind when tuning the sample history on a host whose offsets are used for monitoring.

### Changing a source offset at runtime

Starting in chrony 4.6, use `chronyc offset` to change a configured source's offset correction in seconds during a run.

```sh
sudo chronyc offset 192.0.2.10 0.001
```

## Clock jumps and measurement resets

### Competing clock adjustments and guest resume (4.7)

Chronyd can detect interference from other processes adjusting the system clock. If it detects interference, check for another time synchronization service or a process that steps the clock.

On ESXi, guest tools can step the guest system clock immediately after resume from suspend. Check for that external correction when diagnosing a sudden clock jump in a guest running chronyd.

### Discarding invalid measurements after a clock jump

`chronyc reset sources` drops all source measurements and marks the daemon unsynchronized. Use it when old measurements are invalid after a network move or an unexpected clock jump that chronyd missed.

## Measurement, selection, and daemon logs

### Measurement and selection logging (chrony-4.6-configuration-reference)

`log rawmeasurements selection` records per-packet test results in `measurements.log`, including the group of four flags for the delay and synchronization-loop checks, and writes source selection decisions to `selection.log`. The latter includes effective flags from `authselectmode` and distinguishes `w` (waiting for sources with too few measurements) from `W` (waiting for a `minsources` or `require` condition).

Starting in chrony 3.1, `log measurements` records only valid measurements from synchronized sources.

### Reopening the daemon message log (4.7)

`chronyc cyclelogs` also attempts to reopen the daemon message log specified by `chronyd -l`. Use it after rotating that file.

## Server access, client limits, and counters

### Access rules that replace subnet exceptions (chrony-4.6-configuration-reference)

`allow all <subnet>` overrides earlier rules for more specific networks inside that subnet. In this example the final rule also permits the previously denied subnet, which can be verified with `chronyc accheck 10.1.2.10`.

```conf
deny 10.1.2.0/24
allow all 10.1.0.0/16
```

### Rate limiting, bursts, and Kiss-o'-Death responses (chrony-4.6-configuration-reference; chrony-4.9-configuration-reference)

`ratelimit` applies per IP address, so clients behind the same NAT share a limit. Even above the configured interval and burst limits, `leak 2` (the default) gives roughly one in four requests a normal reply, and chronyd can suspend the limit for clients that poll faster when replies stop.

In chrony 4.9, `ratelimit burst` accepts 1–255 responses per burst for each client IP address, with a default of 8. This allows a larger burst of rapid startup polls before applying the normal response rate.

```conf
ratelimit interval 1 burst 64
```

Chrony 4.6 adds the `kod` option to `ratelimit` to enable NTP Kiss-o'-Death responses with the `RATE` code.

### Filtering and resetting client counters

Use `chronyc clients -k -p 10` to filter for clients with at least 10 received packets or accepted connections and show NTS-KE data in the last four columns, which normally show UDP monitoring-command data. Add `-r` to reset the reported receive and drop counters after printing them.

### Interpreting server timestamp counters

In `chronyc serverstats`, `NTP timestamps held` and `NTP timestamp span` report the number of interleaved receive/transmit timestamp pairs currently retained and the time they span in seconds. The kernel and hardware TX counters count responses that actually included those transmit timestamps, which occurs in interleaved mode.

### Client record drops below the apparent limit

The dropped-client counter in `serverstats` can rise while `clients` shows fewer entries than the apparent `clientloglimit` capacity. Once the table stops growing, a collision can evict the oldest record in a full slot.

### Server statistics counter width

Chrony 4.4 changes the fields in `chronyc serverstats` to 64 bits. Monitoring scripts that parse the report need to accept values beyond the 32-bit range.

## Exporter setup and interpretation

### Exporter access through the command socket

When chronyd uses `cmdport 0` or the exporter needs `--collector.sources.with-ntpdata`, set the exporter's `--chrony.address` to the daemon's Unix socket URI. Run the exporter as chronyd's user or use `--collector.chmod-socket` when running it as root.

```sh
sudo chrony_exporter --chrony.address=unix:///run/chrony/chronyd.sock \
  --collector.chmod-socket --collector.sources.with-ntpdata
```

### Exporting source statistics

The exporter can collect the `sourcestats` report with `--collector.sourcestats`, alongside its source status metrics.

### Clock-error bounds and the exporter recording rule

The bound for the system clock uses the absolute value of tracking's `System time` (the remaining correction), plus root dispersion and half the root delay, assuming the stratum-1 clock is correct. The exporter README's example uses `chrony_tracking_last_offset_seconds`, the estimate at the last update, which can differ from the remaining correction during a slew.

### Exporter build requirement

Building the exporter from this source snapshot requires Go 1.25.0 or later.
