# Reference Clocks, PPS, and GPS

## Driver selection and startup

### SHM permissions and deprecation

(`chrony-4.6-configuration-reference`)

The SHM driver is deprecated in favor of SOCK because chronyd attaches to an existing segment regardless of its owner or mode. On existing SHM installations, `perm` applies at segment creation only and defaults to `0600`, so verify the actual owner and mode with `ipcs -m`.

### Optional reference clocks

(`chrony-4.9-configuration-reference`)

Add `optional` to a `refclock` line to let chronyd start if the driver fails to initialize, for example when the device is missing. Chronyd skips the source for that run.

```conf
refclock PHC /dev/ptp0 optional
```

### RTC reference clock

(`4.7`; `chrony-4.7-configuration-reference`)

The `RTC` refclock driver lets chronyd use the machine's real-time clock as a time source. It assumes local time by default and uses the `:utc` suffix on the device path to interpret the RTC as UTC. The driver is incompatible with `rtcfile` and `rtcsync`.

```conf
refclock RTC /dev/rtc0
```

For UTC:

```conf
refclock RTC /dev/rtc0:utc
```

### PHC reference clocks by interface name

(`4.7`)

A `PHC` refclock can take the name of the network interface that exposes the clock in place of its `/dev/ptpN` path.

```conf
refclock PHC eth0
```

### OpenBSD timedelta reference clocks

(`chrony-4.9-configuration-reference`)

On OpenBSD, the `SENSOR` driver uses the first timedelta sensor on the named `hw.sensors` device and waits if the device is absent at startup. A serial receiver attached with `ldattach -t dcd nmea` can supply PPS-corrected offsets, and chronyd skips samples while the kernel marks the sensor invalid or reports a status other than OK.

```conf
refclock SENSOR nmea0 refid GPS
```

### TAI reference clocks

(`chrony-4.6-configuration-reference`)

`tai` applies the current TAI–UTC correction to a refclock that supplies full time in TAI. Use an up-to-date `leapseclist` or `leapsectz` so the correction follows leap seconds.

```conf
leapseclist /usr/share/zoneinfo/leap-seconds.list
refclock PHC /dev/ptp0 tai
```

### Using an unsynchronized refclock for frequency

(`chrony-4.6-configuration-reference`)

The `local` option on a `refclock` line lets a stable free-running oscillator bypass source selection and stabilize the system clock's frequency. Configure at most one such refclock and give it the shortest source polling interval.

### Mixed-width SOCK timestamps

(`news`)

Chrony 4.4 accepts SOCK refclock samples when chronyd and the sending process use different 32-bit and 64-bit `time_t` widths.

## PPS sampling and refclock validation

### PHC external PPS inputs

(`chrony-4.6-configuration-reference`)

Append `:extpps` and the pin and channel options to the PHC device parameter. Use `:pin=-1` on a PHC with a fixed channel function and set `width` to the pulse duration in seconds when both edges are reported, with a separate time source to complete the PPS samples.

```conf
refclock PHC /dev/ptp2:extpps:pin=1:channel=0 width 0.2 poll 2
```

### Multiple external PPS sources on one PHC

(`news`)

Starting with chrony 4.4, multiple `refclock PHC` entries using `:extpps` can share a single PHC.

### External PPS on Linux 6.15 and later

(`4.8`)

Chrony 4.8 restores external PPS support on Linux 6.15 and later for PHC reference clocks configured with `:extpps`.

### High-rate PPS and refclock filter samples

(`chrony-4.6-configuration-reference`; `4.7`)

For a polled 5 Hz PPS input, use `rate 5 dpoll -3` and size `maxlockage` in pulses if the locking reference clock updates less often. In chrony 4.6 a refclock filter of length four or more requires at least four samples per source poll, and shorter filters must fill.

In chrony 4.7, a refclock poll can produce a filtered measurement from a single sample. This relaxes the earlier requirement to collect multiple samples within the poll when configuring longer filters.

### Reachability after high-delay refclock samples

(`4.7`)

Discarding a refclock sample for excessive delay leaves the refclock reachable. Check sample acceptance as well as reachability when troubleshooting.

### Validating refclock reachability

(`4.8`)

Chronyd validates refclock samples before counting them toward reachability, so a device sending invalid samples can appear unreachable.

### PPS lock tolerance

(`news`)

Chrony 4.1 increased the PPS lock tolerance to 40% of the pulse interval, which is 80 ms for a 5 Hz signal.

## gpsd sockets and service ordering

### gpsd time-of-day samples over SOCK

(`chrony-4.8-configuration-reference`; `pps-gps-reference-clocks`)

Chronyd creates the SOCK refclock socket at startup, so start it before gpsd. GPSD 3.25 and later can deliver serial time-of-day samples such as NMEA as well as PPS samples over SOCK.

For serial time-of-day samples, use `/run/chrony.clk.<device-basename>.sock`, with `refclock SHM 0` as a fallback for older gpsd releases that provide only the `/run/chrony.<device-basename>.sock` PPS socket. Restart gpsd after restarting chronyd so it reconnects to the recreated socket.

```conf
refclock SOCK /run/chrony.clk.ttyAMA3.sock
```

### gpsd serial SOCK configuration

(`deployment-examples`)

For a serial receiver on `/dev/ttyS0`, configure the matching SOCK path in chronyd and run `gpsd -n /dev/ttyS0`. The `-n` flag starts receiver polling immediately, even when no gpsd client is connected.

```conf
refclock SOCK /var/run/chrony.ttyS0.sock
```

### Alpine startup ordering for direct serial PPS

(`pps-gps-reference-clocks`)

Load `pps_ldisc` via `/etc/modules` for serial PPS on Alpine. The default OpenRC order starts gpsd after chronyd, so if you configure `refclock PPS /dev/pps0`, adjust service ordering so gpsd initializes the PPS device before chronyd opens it.

## PPS calibration and device diagnostics

### PPS selection with a single GPS receiver

(`pps-gps-reference-clocks`)

When a single receiver supplies two selectable refclocks, put `lock NMEA trust` on the PPS source so it can remain selected when chrony marks the serial source `#x` (falseticker). Use a receiver-specific correction for the NMEA `offset`.

```conf
refclock SHM 0 refid NMEA offset 0.511 precision 1e-3 poll 2
refclock PPS /dev/pps0 refid PPS lock NMEA poll 2 trust
```

### NMEA sentences arriving a second late

(`pps-gps-reference-clocks`)

Serial time messages arriving nearly a second late can make a 1 Hz PPS lock select the adjacent second. Increase the baud rate or disable unused NMEA sentences, then use `log statistics` to measure the NMEA `Est offset` against known-good time and add its negation to the configured NMEA `offset`.

### Calibrating time-of-day data for 16 Hz PPS

(`deployment-examples`)

A server can timestamp the PPS input and NTP packets on the same NIC clock. With 16 Hz PPS and a 1 Hz serial time-of-day source, calibrate the serial `offset` against a known-good time source to within about 25 ms. A bad offset can lock the PHC to the wrong pulse, shifting served time by a multiple of 62.5 ms.

```conf
refclock PHC /dev/ptp0:extpps:pin=0 dpoll -4 poll -2 rate 16 width 0.03125 refid GPS lock NMEA maxlockage 32
refclock SHM 0 refid NMEA noselect offset 0.120 poll 6 delay 0.010
```

### Checking external PPS on the CM4 PHC

(`pps-gps-reference-clocks`)

To check whether the CM4 kernel driver sees PPS on `SYNC_OUT`, enable external timestamps on channel 0 and read the PHC FIFO before starting chronyd. Each line contains the channel number, seconds, and nanoseconds.

```sh
echo 1 0 | sudo tee /sys/class/ptp/ptp0/pins/SYNC_OUT
echo 0 1 | sudo tee /sys/class/ptp/ptp0/extts_enable
sudo cat /sys/class/ptp/ptp0/fifo
```

## RTC tracking and maintenance

### RTC interpretation and automatic trimming

(`chrony-4.6-configuration-reference`)

`hwclockfile /etc/adjtime` takes precedence over `rtconutc` when determining whether the RTC keeps local time or UTC. On Linux, `rtcautotrim 30` requires `rtcfile` and trims the RTC when the system clock is synchronized and the estimated RTC error exceeds 30 seconds.

### RTC tracking and shutdown writes

(`selection-and-troubleshooting`)

`rtcfile` and `rtcsync` are mutually exclusive. When tracking RTC drift with `rtcfile`, disable shutdown jobs that set the RTC with `hwclock`, since those writes invalidate the saved estimates that `chronyd -s` uses on the next boot.

### Trimming the RTC and saving its estimates

(`commands-and-monitoring`)

With RTC tracking configured, `chronyc trimrtc` acts when the estimated RTC error exceeds one second, then remeasures the remaining offset and saves the RTC parameters. `chronyc writertc` writes the estimated offset and drift to the configured `rtcfile`.

### RTC driver and interrupt failures

(`selection-and-troubleshooting`)

For `513 RTC driver not running`, check for a usable RTC, Linux kernel RTC support, and a configured `rtcfile`. An `Invalid argument` error when enabling or disabling RTC interrupts can indicate missing `RTC_UIE_ON` or `RTC_UIE_OFF` support, which a kernel built with `CONFIG_RTC_INTF_DEV_UIE_EMUL` can emulate.
