# Hardware Timestamping, Interleaved NTP, and PTP

## NTP extensions and transport compatibility

### RFC 10030 NTP-over-PTP

(`chrony-4.9-configuration-reference`)

Chrony 4.9 uses the RFC 10030 transport, which is wire-incompatible with the experimental NTP-over-PTP transport in 4.2–4.8. For one-step transparent-clock corrections, use `extfield 10A` with hardware timestamps and a server that supports the Network Correction extension field (`F324` now selects `10A`).

```conf
server ntp1.example.net xleave port 319 extfield 10A
hwtimestamp eth0 rxfilter ptp
ptpport 319
```

### NTP-over-PTP and transparent clock corrections

(`chrony-4.6-configuration-reference`)

`ptpport 319` enables experimental NTP-over-PTP, and each participating source must also specify `port 319`. Use `rxfilter ptp` on a PTP-only timestamping NIC, and add `extfield F324` for a server running chronyd 4.5 or newer to apply one-step end-to-end transparent-clock corrections to hardware-timestamped measurements.

```conf
server ntp1.example.net xleave port 319 extfield F324
hwtimestamp eth0 rxfilter ptp
ptpport 319
```

### Experimental NTP extensions

(`chrony-4.6-configuration-reference`)

`extfield F323` enables higher-resolution root delay and dispersion and a monotonic receive timestamp with a server running chronyd 4.2 or newer. Multiple `extfield` options can be used on one source, and some server implementations drop requests containing unknown extension fields.

### PTP domain matching

(`chrony-4.6-configuration-reference`)

`ptpdomain` sets the domain in outgoing NTP-over-PTP packets and filters incoming packets to that domain. Its range is 0–255 and the default is 123.

### Receive filters for NTP-over-PTP

(`pps-gps-reference-clocks`)

Set `rxfilter ptp` only if `ethtool -T` lists `ptpv2-event` among the hardware receive filters. Omit the option on an I226 that lists only `none` and `all`.

### CM4 hardware timestamp wait

(`pps-gps-reference-clocks`)

The CM4's Ethernet hardware timestamps PTP packets, so use NTP-over-PTP and set `hwtstimeout 0.1` to accommodate slow PHC reads.

## NIC capabilities and clock ownership

### Checking NIC support for NTP hardware timestamps

(`hardware-timestamping-and-virtualization`)

Run `ethtool -T enp1s0` and look for both `SOF_TIMESTAMPING_TX_HARDWARE` and `SOF_TIMESTAMPING_TX_SOFTWARE`, together with `HWTSTAMP_FILTER_ALL` for the all-packet receive filter.

### Interface patterns for hardware timestamping

(`hardware-timestamping-and-virtualization`)

`hwtimestamp` accepts interface-name patterns such as `eno*`. A bare `*` enables timestamping on all supported interfaces, so use a narrower pattern or explicit names when another daemon such as `ptp4l` uses hardware timestamping on the same host.

```conf
hwtimestamp eno*
```

### Read-only hardware timestamp configuration

(`upstream-news`)

Starting in chrony 3.5, chronyd can use hardware timestamping on interfaces whose timestamping configuration is read-only.

### Free-running NIC clocks for hardware timestamping

(`chrony-4.6-configuration-reference`)

`hwtimestamp` assumes the physical NIC clock is free-running. On Linux 5.14 or newer, create a virtual PHC via `/sys/class/ptp/ptpX/n_vclocks` for applications that need a synchronized clock, such as a PTP daemon.

### Hardware receive timestamps on nonstandard NTP ports

(`chrony-4.8-configuration-reference`)

The automatic receive filter can select `none` on PTP-only NICs, leaving hardware timestamping active for transmit only. On a NIC with an `all` filter, select it to timestamp ordinary NTP traffic on a nonstandard UDP port or to timestamp both NTP and PTP traffic.

```conf
hwtimestamp eth0 rxfilter all
```

### Hardware receive timestamps with a zero interface index

(`upstream-news`)

Chrony 4.9 handles hardware receive timestamps reported with an interface index of zero.

### Hardware cross-timestamping

(`deployment-examples`)

Chronyd automatically uses cross-timestamps when the kernel driver provides them. This can reduce error from asymmetric PCIe latency, for example with PCIe Precision Time Measurement support across the NIC, CPU, and motherboard. To turn off cross-timestamping for a NIC, use `hwtimestamp eth0 nocrossts`.

### PTP-to-NTP bridge on separate interfaces

(`hardware-timestamping-and-virtualization`)

Use `ptp4l` and `phc2sys` to discipline the system clock through one interface, then bind chronyd to the address of a second interface and enable hardware timestamping there. `local stratum 1` serves the system clock as a stratum-1 source to permitted NTP clients.

```conf
bindaddress 203.0.113.74
hwtimestamp enp1s0
local stratum 1
```

## Polling, compensation, and transmit timestamps

### Filtering high-rate hardware-timestamped polls

(`deployment-examples`)

For a hardware-timestamped LAN client, set the hardware-clock polling interval to match the NTP polling interval. Here `filter 5` groups 16 measurements per second into roughly three filtered measurements per second.

```conf
server 192.0.2.10 minpoll -4 maxpoll -4 xleave extfield F323 filter 5
hwtimestamp eth0 minpoll -4
```

### Hardware-clock polling ceiling

(`chrony-4.9-configuration-reference`)

The `maxpoll` option on `hwtimestamp` caps the interval between NIC clock readings and defaults to `minpoll + 1` (2 seconds with the default `minpoll 0`). Both options take a base-2 exponent in seconds from −6 to 20.

```conf
hwtimestamp eth0 minpoll -2 maxpoll 0
```

### NIC timestamp offsets and transmit wait

(`chrony-4.6-configuration-reference`)

`txcomp` adds seconds to NIC transmit timestamps and `rxcomp` subtracts seconds from receive timestamps. If `chronyc ntpdata` often shows kernel transmit timestamps because valid replies arrive before hardware timestamps, `hwtstimeout` can increase the default 1 ms wait up to the NTP polling interval.

```conf
hwtimestamp eth0 txcomp 300e-9 rxcomp 645e-9
hwtstimeout 0.01
```

### I210 timestamp compensation

(`deployment-examples`)

The Linux `igb` driver already compensates for the I210's transmit and receive timestamp errors. Leave `txcomp` and `rxcomp` unset for that built-in correction.

### Server clock precision in hardware-timestamped deployments

(`chrony-4.8-configuration-reference`)

Chronyd measures `clockprecision` at startup by default and uses it to estimate measurement noise and randomize low-order bits in outgoing NTP response timestamps. Setting a smaller value on a server with a high-precision clocksource and hardware timestamping can stabilize client measurements.

```conf
clockprecision 8e-9
```

### Transmit timestamps through tunnels and non-Ethernet devices

(`chrony-4.9-configuration-reference`)

On Linux 6.13 and newer, `maxtxbuffers` lets chronyd match kernel or hardware transmit timestamps to NTP packets sent through tunnels such as WireGuard or other non-Ethernet devices that provide timestamps. It defaults to 0 (disabled) and accepts up to 1,048,576 entries at about 1.5 KB each, with a warning if the buffer is too small.

```conf
maxtxbuffers 128
```

## Interleaved measurements and state

### Warming up a connection before a measurement

(`chrony-4.6-configuration-reference`)

`presend 9` sends a request two seconds before the measurement when the poll interval is at least 512 seconds, so ARP lookups can finish before the measurement. With `xleave` it sends two extra requests and reduces how long the server must retain interleaved state.

### Client logging and interleaved mode

(`chrony-4.6-configuration-reference`)

`noclientlog` also disables serving interleaved timestamps. With logging enabled, `clientloglimit` bounds memory for server-side interleaved state, which can also be overwritten by clients sharing an IP address.

### First interleaved response

(`news`)

Chrony 4.3 skips the first interleaved response to reduce error in the measured delay.

### Offsets in reciprocal NTP measurements

(`selection-and-troubleshooting`)

When two synchronized hosts measure each other in basic mode, chronyd can use different transmit timestamps for serving time and for its own synchronization. Enable `xleave` on both sides to avoid the resulting systematic offset.

### Interpreting server timestamp counters

(`commands-and-monitoring`)

In `chronyc serverstats`, `NTP timestamps held` and `NTP timestamp span` report the number of interleaved receive/transmit timestamp pairs currently retained and the time they span in seconds. The kernel and hardware TX counters count responses that actually included those transmit timestamps, which occurs in interleaved mode.
