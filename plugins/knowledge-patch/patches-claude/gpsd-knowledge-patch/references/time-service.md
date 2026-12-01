# Time Service

## Build and register timing sources

### Time-service build profile

`timeservice=yes` requires PPS support at configure time, forces nowait mode and builds `cgps` and `ntpshmmon` even when the general client build is disabled. Enable any additional receiver drivers explicitly because the profile omits most drivers.

```sh
scons timeservice=yes ublox=yes
```

### Linux kernel PPS

Enable `CONFIG_PPS` and `CONFIG_PPS_CLIENT_LDISC` for serial kernel PPS, or `CONFIG_PPS` and `CONFIG_PPS_CLIENT_GPIO` for a GPIO pulse source. The options can be built in or provided as modules.

### PPS device registration

A local PPS source uses a path beginning with `/dev/pps` and requires a local serial or USB GNSS receiver. With `MAGIC_HAT` compiled in, `/dev/ttyAMA0` and `/dev/gpsd0` also open `/dev/pps0`, or `/dev/pps1` when `/dev/pps0` is the synthetic `ktimer` source.

### PPS devices added after startup

On systems that require privileges to set the PPS line discipline, put PPS devices on the original daemon command line so they can be initialized before the privilege drop. Linux gpsd can retain the capability needed to set the line discipline for later additions.

### Reference time without clients or a fix

Use `gpsd -n` for reference clocks so sampling starts without a watch client. `-r` (`--badtime`) accepts receiver time before a fix, which is useful when the receiver has a trustworthy battery-backed clock.

### Host clock and receiver dates

GPSD uses its startup time to detect week rollover while running and can pass through a date the receiver already reports incorrectly. For NMEA-only receivers, an unset host clock can give the wrong century if the receiver omits `GPZDA` at the start of its update cycle.

### Serial PPS troubleshooting

GPSD accepts PPS on either DCD or RI, so check that the cable carries the chosen line. Run `gpsd -N -D 5` with the receiver path to see PPS state changes. The message `KPPS cannot set PPS line discipline` points to line-discipline setup, while `PPS ioctl(TIOCMIWAIT) failed` on a USB adapter can indicate missing driver support for waiting on control-line changes.

### Pulse and timing-message order

GPSD expects the pulse first and its time report afterward, with the report burst ending before the next pulse. A burst that spills into the next second can mispair the pulse and its timestamp, making reported times appear to come from the future.

## SHM allocation and ntpd

### NTP shared-memory allocation

The `ntpd` interface has eight SHM units named `NTP0` through `NTP7`. Local sources specified at startup can occupy successive pairs such as `NTP0`/`NTP1` and `NTP2`/`NTP3`.

### SHM unit access and selection

GPSD uses the first accessible pair for serial time and PPS, normally units 0 and 1 when started as root or 2 and 3 when started unprivileged. Units 0 and 1 are owner-only, and public units are writable by any local user. In NTPsec, request owner-only access for a higher unit with `refclock shm unit 2 mode 1 refid GPS`.

### ntpd SHM refclocks

Match the refclock unit numbers to the active `NTPn` channels shown by `ntpshmmon`. NTPsec accepts `refclock shm`, and classic ntpd uses `127.127.28.<unit>` with a separate `fudge` directive.

```conf
# NTPsec
refclock shm unit 0 refid GPS
refclock shm unit 1 refid PPS prefer
```

```conf
# Classic ntpd
server 127.127.28.0
fudge 127.127.28.0 refid GPS
server 127.127.28.1 prefer
fudge 127.127.28.1 refid PPS
```

### NTPsec SHM sample limits

The SHM driver requires a host receive timestamp from the preceding five seconds. The NTPsec option `flag1 1` enables the clock-difference limit, with `time2` from 1 through 86400 seconds and a default of 14400 seconds. Classic ntpd enables this check with `flag1 0`.

### NTPsec SHM clockstats

With `flag4 1`, fields 4 through 8 give the elapsed one-second ticks, good samples, ticks without valid data, bad samples and reads interrupted by concurrent updates to SHM records. An ntpd read consumes the record by clearing its ready flag, so use one ntpd consumer per unit.

### Inspecting SHM samples

`ntpshmmon` can run alongside ntpd. `Clock` is the host timestamp and `Real` is the receiver timestamp, both in UTC seconds. Use `-o` to replace the `Seen@` collection time with the difference between those timestamps, or `-s` to remove all GPSD time-service SHM segments after stopping the daemons.

```sh
sudo ntpshmmon -o -n 10
```

### NTPsec one-second polling

NTPsec 0.9.5 and later accept `minpoll 0 maxpoll 0` for one-second refclock polling.

### NTPsec single-source operation

Set `tos minclock 1 minsane 1` in a deployment that needs to synchronize with a single usable reference.

## Chrony and calibration

### Chrony SOCK paths

Have chronyd create the SOCK refclock sockets before gpsd starts. For `/dev/ttyS0`, gpsd looks for `@RUNDIR@/chrony.ttyS0.sock` for PPS and `@RUNDIR@/chrony.clk.ttyS0.sock` for serial-message time, using its configured runtime directory in place of `@RUNDIR@`.

If gpsd cannot open the chrony socket in its runtime directory, it tries the matching name under `/tmp`. For PPS registered as a separate `/dev/pps0` input, the fallback socket is `/tmp/chrony.pps0.sock`.

### Chrony SHM precision and delay

Set `precision` explicitly for chrony SHM inputs so the PPS channel gets the appropriate weight. A larger `delay` on the coarse serial source widens its selection interval so it can overlap other sources.

```conf
refclock SHM 0 refid GPS precision 1e-1 delay 0.2
refclock SHM 1 refid PPS precision 1e-7
```

### Calibrating serial-message time

Keep serial time in `noselect` while the host is synchronized to another source, then measure its offset after the clock settles. For ntpd SHM, subtract the mean `peerstats` offset in seconds from the current `time1`, or use `ntpviz` to estimate the correction. With chrony, measure using `refclock SHM 0 poll 8 filter 1000 noselect` and no initial correction, then use the stable `chronyc sourcestats` offset in seconds as `offset`.

## Native NTPsec GPSD refclock

### Native NTPsec GPSD refclock

`refclock gpsd` watches the registered receiver through the local gpsd TCP connection, using `/dev/gps<unit>` by default or `path` to select its registered device name. Reconnection starts after 10 seconds and backs off to about 10 minutes. With daemons that predate GPSD protocol 3.10, the driver uses TPV for in-band timing in place of TOFF.

### Native GPSD refclock modes

`mode 0` uses in-band time, and `mode 1` emits samples only when valid in-band time and PPS can be paired. Experimental `mode 2` falls back to in-band time after 120 seconds without valid paired samples and returns to strict mode after 40 seconds of stable PPS.

### Native GPSD secondary PPS units

Pair primary unit `u` with PPS-only unit `u + 128`. The secondary requires an already synchronized clock and absolute system offset and PPS phase correction each below 400 ms. Set PPS calibration with `time1` on the applicable unit and in-band calibration with `time2` on the primary. On the secondary, `flag1 1` makes it eligible as a PPS peer while valid pulses are available.

```conf
refclock gpsd unit 0 mode 0 path /dev/ttyS0
refclock gpsd unit 128
```

### Native GPSD refclock diagnostics

On the primary, `flag2 1` suppresses PPS processing to test a dropout, `flag3 1` disables the log throttle, and `flag4 1` enables per-poll clockstats. After the common three fields, clockstats report recognized JSON records, malformed records, cycles without a usable fix, serial timing records received and used, and PPS records received and used by the secondary.

## PTP through SHM

### PTP samples through SHM

With software timestamping, `ptp4l -S` can publish samples to chrony or ntpd through its `ntpshm` servo. Assign a unit that gpsd leaves free and configure the same unit in the time daemon. This example uses unit 2 on a host where gpsd occupies units 0 and 1.

```ini
[global]
clock_servo ntpshm
ntpshm_segment 2
[eth0]
```

```conf
refclock SHM 2 refid PTP precision 1e-7
```

### Hardware PTP samples through SHM

On a hardware-timestamped client, run `ptp4l -H` with `clock_servo linreg` and have `phc2sys` export the NIC clock to the free SHM unit consumed by the time daemon. For a client using unit 0, start the exporter after `ptp4l` is running.

```sh
phc2sys -a -r -E ntpshm -M 0
```
