# Daemon Operation

## Passive receiver operation

`gpsd -p` (`--passive`) suppresses automatic receiver configuration while allowing manual configuration changes. In ordinary operation, receiver settings such as sentence rates can stay changed after gpsd exits.

## Fixed serial settings

`-f FRAME` takes a three-character frame matching `[78][ENO][012]`, and `-s SPEED` fixes the baud rate. The daemon manpage lists 4800, 9600, 19200, 38400, 57600, 115200, 230400, 460800 and 921600. See the higher serial rates below for the libc requirements. By default gpsd searches for framing and speed, and some receivers with integrated USB ignore the speed setting.

```sh
gpsd -f 8N1 -s 9600 /dev/ttyUSB0
```

## Higher serial rates and USB ACM

GPSD 3.23.1 adds rates of 1,000,000, 1,152,000 and 1,500,000 baud and higher where libc supports them. It treats USB ACM as a distinct source type without configurable baud rates.

## Compiled driver inventory

Run `gpsd -l` (`--drivers`) to list the drivers in the installed daemon. The letters beside each driver name identify the receiver-control commands that driver supports.

## TCP and UDP receiver feeds

Use `tcp://host:port` to connect to a remote stream and `udp://address:port` to bind a local datagram listener. GPSD decodes both as receiver packets, including AIS feeds previously configured with the retired AIS-specific scheme.

## Upstream gpsd feeds

Register `gpsd://host[:port[:device]]` as a daemon input to relay JSON from another gpsd to local clients. The port defaults to 2947, and the optional final field selects an upstream receiver.

```sh
gpsd gpsd://gps.example.org:2947:/dev/ttyS0
```

## Correction-source URIs

An NTRIP source requires a mountpoint and accepts credentials in the form `ntrip://user:password@caster:port/mountpoint`. A `dgpsip://host[:port]` source reads RTCM2 corrections and defaults to port 2101.

GPSD 3.24 supports NTRIP 2.0 over HTTP and retries `ntrip://` and `tcp://` connections. The published 3.26.1 release also handles chunked NTRIP 2.0 responses.

## NMEA 2000 receiver selection

A source such as `nmea2000://can0` requires a Linux SocketCAN interface already configured to receive CAN traffic. On a shared bus, gpsd selects the unit that sends the first GPS message.

## PPS device registration

A local PPS source uses a path beginning with `/dev/pps` and requires a local serial or USB GNSS receiver. With `MAGIC_HAT` compiled in, `/dev/ttyAMA0` and `/dev/gpsd0` also open `/dev/pps0`, or `/dev/pps1` when `/dev/pps0` is the synthetic `ktimer` source.

## PPS devices added after startup

On systems that require privileges to set the PPS line discipline, put PPS devices on the original daemon command line so they can be initialized before the privilege drop. Linux gpsd can retain the capability needed to set the line discipline for later additions.

## Hotplug-only startup

Use `-F FILE` (`--sockfile`) to create the local Unix control socket used by root-run hotplug helpers. The socket is disabled by default and is required for a start with an empty device list, after which the daemon exits once it has seen devices and again has neither devices nor subscribers.

```sh
gpsd -F /run/gpsd.sock
```

## Device activation hook

On activation, gpsd runs the optional hook as `/etc/gpsd/device-hook DEVICE ACTIVATE` and passes `DEACTIVATE` as the second argument on deactivation. The configuration directory defaults to `/etc/gpsd` and can vary by build.

## Device removal and SIGHUP

An end-of-file read can remove a receiver from the device pool. Sending `SIGHUP` closes all receiver and client connections, then gpsd attempts to reconnect to receivers still in its pool and resumes listening for clients.

## Daemon diagnostics

At debug level 2 or higher, gpsd logs incoming sentences and actions. With `-N`, those messages go to stderr, and a background daemon logs to syslog with ident `gpsd` and facility `LOG_USER`.

```sh
gpsd -N -D 2 /dev/ttyUSB0
```

## Device group for hotplug

For a root-started daemon with no initial receiver path or a missing initial device, gpsd takes its runtime group from the owner group of `/dev/ttyS0`. Give the receiver ttys that group and group read/write access.

## File capabilities for unprivileged startup

A build with Linux capabilities support can retain some functionality when started as a normal user with `CAP_FOWNER`, `CAP_SETGID` and `CAP_SETUID` on the daemon binary. Set the capabilities as root and inspect them with `getcap`.

```sh
setcap 'cap_fowner,cap_setgid,cap_setuid=ep' /usr/sbin/gpsd
getcap /usr/sbin/gpsd
```

## USB-serial hotplug contention

Linux hotplug can trigger a probe of a non-GNSS adapter that shares USB identifiers with receivers. GPSD skips devices already open in another process, but an application attempting to open a device during the probe may need to retry.

## Client timeouts

An unassigned connection times out after 60 seconds, and a polling client with an assigned device times out after 15 minutes. Watch and raw streams have no idle timer and are dropped when the outbound socket buffer fills.
