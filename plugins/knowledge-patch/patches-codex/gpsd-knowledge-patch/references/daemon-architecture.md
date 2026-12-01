# Daemon Architecture

## Device registration and activation

By default, gpsd keeps a device registered while its port is closed, opens it when a watch selects it, and can close it again after the last watcher leaves. In nowait mode, adding a device opens it immediately.

## Local control socket commands

Send one command per line to the daemon's Unix control socket. Prefix the device path with `+` to add it or `-` to remove it, or use `!` followed by the path, `=`, and a device-specific control string to write to the receiver. The socket replies with `OK` or `ERROR`.

```text
+/dev/ttyUSB0
!/dev/ttyUSB0=<receiver control string>
-/dev/ttyUSB0
```

## Binary control-socket writes

Send `&DEVICE=HEX` on the Unix control socket to write binary bytes to a receiver. Supply two hex digits per byte.

```text
&/dev/ttyUSB0=b5620a0400000e34
```

## Driver detection and serial probing

GPSD selects the driver from incoming packets and can switch drivers when a receiver changes its reporting protocol. Use `gpsd -b` with receivers that hang when gpsd tries to change the baud rate during detection.

## Daemon identity and read-only devices

A root-started daemon switches to the compiled-in user and the group used by the tty devices. If a read/write open fails, gpsd retries read-only, so a receiver can supply reports even when the daemon lacks write access.

## RTCM correction forwarding

GPSD can receive corrections from an NTRIP caster as a device source and relay RTCM to every active receiver whose driver accepts the corrections.
