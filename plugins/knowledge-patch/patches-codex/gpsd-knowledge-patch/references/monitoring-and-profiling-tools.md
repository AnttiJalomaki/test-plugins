# Monitoring and Profiling Tools

## cgps display formats

Run `cgps --imu` to replace the fix and satellite panes with IMU data. For position, `-l d` shows decimal degrees (the default), `-l m` shows degrees and decimal minutes, and `-l s` shows degrees, minutes and decimal seconds.

Run `cgps --rtk` on 3.24 or later to display RTK details.

## cgps live display controls

Press `d` to cycle coordinate formats, `c` to clear the bottom pane, or `i`, `m` and `n` to select imperial, metric and nautical units. Start with `--magtrack` to show the calculated magnetic track, or press `t` while running to toggle between true and magnetic track.

## Terminal diagnostics

`cgps` returns exit status 2 when the terminal is too small, and the `gpsmon` curses display requires at least 25 rows by 80 columns. With `gpsmon -a` (`--nocurses`), packets scroll as text and typing any character pauses the dump and opens the command prompt.

## gpsmon receiver access

An argument containing a slash and no colon opens the serial device directly, with automatic baud-rate hunting. Over a daemon connection, `gpsmon` requests raw packets by default and `gpsmon -n` requests NMEA 0183.

```sh
gpsmon /dev/ttyUSB0
```

## gpsmon driver selection

Use `gpsmon -L` to list built-in monitors and their generic controls, and `-t TYPE` with a unique driver-name prefix to supply fallback mode, speed and rate controls when the detected driver lacks them. The direct-mode command `tTYPE` switches the driver and display immediately and requires a unique match with monitor support.

## gpsmon subtype probing

In direct mode, `i1` reselects the driver and starts the daemon's subtype probes, `i0` reselects with probing disabled, and `i` toggles it. Normal direct operation can send wakeup strings but leaves subtype probing disabled, so an extended NMEA receiver can appear as generic NMEA until identified, and enabling probes can switch SiRF receivers to binary mode.

## gpsmon protocol and cycle controls

In direct mode, `n0` selects NMEA at the current speed, `n1` selects native binary, and `n` toggles on dual-protocol devices. The prompt retains the original driver after switching to NMEA, and `cSECONDS` changes the report cycle where the receiver supports it.

## gpsmon serial changes

At the direct-mode prompt, `s9600` sets the baud rate with the default 8N1 framing, and `s9600:7E1` supplies explicit framing. A USB or Bluetooth receiver can hang if its adapter rejects the framing or fails to change speed in sync with the receiver UART.

## gpsmon hex writes

In direct mode, enter `x` followed by hex digit pairs and a newline to send a driver-framed control payload, with headers, trailer and checksum supplied by the driver. Use uppercase `X` with the same input syntax to send those bytes verbatim.

## gpsmon packet logging

Start with `gpsmon -l startup.log /dev/ttyUSB0` to capture packets from device open. At the prompt, `lFILE` starts logging when logging is off, and `l` stops it when on, with complete packets appended to the file across sessions.

## gpsmon packet and PPS displays

The NMEA view shows receiver fields, with Cooked PVT and PPS Offset derived separately, and the packet pane prefixes outgoing control packets with `>>>`. The PPS Offset field measures the difference between the last pulse and the host clock at that edge in direct mode and stays stale in daemon client mode even when the packet pane shows PPS events.

## gpsmon SiRF controls

In direct SiRF mode, `M1` enables static navigation and `M0` disables the filter that can freeze position and heading and report zero velocity at low speeds. Use `P` to display selected MID 19 navigation parameters including the static-navigation bit, and `A` to toggle 50 bps subframe reports.

## gpsprof position and sky-view plots

The default `-f space` plot shows fix scatter and probable-error circles and requires a stationary receiver for meaningful results. Use `-f polar` for reported SNR by azimuth and elevation, or `-f polarused` and `-f polarunused` for signals used and unused in the fix, respectively.

## gpsprof PPS clock drift

Use `-f time` to plot the system-clock offset from GPS time using PPS reports, with elapsed sample time on the horizontal axis. `-T png` selects the output terminal in the generated gnuplot program, whose default terminal is `x11`.

```sh
gpsprof -f time -T png | gnuplot > clock-drift.png
```

## gpsprof instrumented latency

`-f instrumented` separates fix-to-cycle-start latency, serial transmission time, daemon analysis and delivery to the profiling client. Cycle-start detection uses the quiet gap between reports and requires at least 9600 bps, and analysis time subtracts the calculated serial transmission time from the interval ending at the last packet gpsd needs for the fix.

## gpsprof latency filtering

In an instrumented plot, `-m` sets the discard threshold in multiples of the receiver cycle time, which can suppress startup outliers from serial buffering. `-f uninstrumented` measures total latency for reports with fixes, so gaps due to fixless reports can produce stair steps.

## gpsprof capture and replot

Use `-n SEC` to set the live sampling duration in seconds (default 100) and `-l FILE` to save the JSON reports. `-r` replots from JSON on standard input and ignores the live duration and logging options.

```sh
gpsprof -n 60 -f polar -l sky.json > sky.gnuplot
gpsprof -r -f polarused -T png < sky.json | gnuplot > sky-used.png
```

## gpsprof data-only output

Use `--dumpfile FILE` to save the numeric plot data for analysis without gnuplot commands. Use the JSON logfile from `--logfile FILE` as input to `--redo`.

## gpsprof progress reporting

Send `SIGUSR1` to the process ID printed first in the startup message to report completion progress on stderr while sampling continues.

## GPSD-MIB for SNMP

GPSD 3.25 installs `GPSD-MIB` under `share/mibs/gpsd`. Use `gpssnmp` with the SNMP agent's `pass` or `pass_persist` mode to expose GPSD data through the MIB.

## xgps options environment variable

With 3.20 or later, use `XGPSOPTS` to supply options for `xgps` through the environment.
