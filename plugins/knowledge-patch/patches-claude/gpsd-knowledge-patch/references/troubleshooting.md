# Troubleshooting

## Systemd and hotplug

### Isolate gpsd from systemd socket activation

Stop both `gpsd.socket` and `gpsd.service` before launching a foreground test, since a connection to an active socket can start the daemon again. If the packaged daemon still comes back, the troubleshooting guide disables both units and reboots before testing.

```sh
sudo systemctl stop gpsd.socket gpsd.service
```

### Start polling at boot under systemd

On Debian and Ubuntu, set `DEVICES` and include `-n` in `GPSD_OPTIONS` in `/etc/default/gpsd`, then enable the service itself at boot so polling can begin before a client connects. Save the unit as `/etc/systemd/system/gpsd.service`, run `sudo systemctl daemon-reload`, and apply its install settings with `sudo systemctl reenable gpsd.service`.

```ini
[Unit]
Requires=gpsd.socket

[Service]
EnvironmentFile=-/etc/default/gpsd
ExecStart=/usr/sbin/gpsd -N $GPSD_OPTIONS $DEVICES

[Install]
WantedBy=multi-user.target
Also=gpsd.socket
```

### Remote access with a systemd-owned socket

When systemd opens the listeners, set `-G` in `GPSD_OPTIONS` and use `sudo systemctl edit --full gpsd.socket` to replace the IPv4 loopback listener with a reachable address. Retain the installed Unix control socket path and restart both units with `sudo systemctl restart gpsd.socket gpsd.service`.

```ini
[Socket]
ListenStream=/run/gpsd.sock
ListenStream=[::1]:2947
ListenStream=0.0.0.0:2947
SocketMode=0600
```

### Trace udev registration

If the kernel creates the tty but gpsd sees no add event, watch the foreground daemon while invoking the installed hotplug handler in a second terminal. If the manual call works, check the adapter's USB vendor and product IDs against `gpsd.rules` and check how udev invokes the handler. If the call never reaches gpsd, compare the handler's control-socket path with `-F`.

```sh
sudo gpsd -N -n -D 5 -F /run/gpsd.sock
```

```sh
cd /lib/udev
sudo ./gpsd.hotplug add /dev/ttyUSB0
```

### Verify that a registered tty opened

The log message `stashing device /dev/ttyUSB0 at slot 0` can appear even before the device node exists. While a client is watching, use `sudo lsof /dev/ttyUSB0` to confirm gpsd opened it or identify a competing process such as ModemManager.

### Garmin binary USB on Linux

If a Garmin binary USB receiver fails to attach, check whether the `garmin_gps` kernel module is blacklisted. After removing the blacklist entry, load the module with `sudo modprobe garmin_gps`.

### Preset framing for hotplugged receivers

GPSD tries the tty's existing speed and framing first, including for devices added with `gpsdctl`. Preset a port before registration when automatic probing struggles with an unusual frame such as 115200 baud at 8O1.

```sh
stty -F /dev/ttyS0 115200 cs8 parenb parodd -cstopb
```

### Keep a stable USB receiver path across suspend

Linux can assign a different `ttyUSB` number on resume while gpsd still holds the old device open. Match the receiver's USB vendor ID from `lsusb` in the persistent udev rule and give gpsd the symlink the rule maintains. [Persistent USB GPS rules](https://gpsd.gitlab.io/gpsd/70-persistent-usb-gps.rules)

## Receiver behavior and captures

### SiRF receiver time errors

If SiRF binary timestamps are correct at startup and fall progressively behind at 4800 baud, raise the line speed to at least 9600 baud so each reporting burst can finish before the next fix. A persistent one-second offset can occur with firmware `2.3.2-GSW2-2.05.024-C1Prod1.1`, which can send a malformed `MID52` leap-second report and leave gpsd using its compiled-in offset.

### SiRF static navigation thresholds

With static navigation enabled, a SiRF receiver freezes position after three seconds below 1.2 m/s and resumes position updates above 1.4 m/s. Account for that behavior when investigating missing movement at walking speed.

### Check whether SBAS corrections are in use

The sky view can show an SBAS satellite such as PRN 138 even when its corrections are unused, and some receivers apply corrections without marking the satellite as used. GGA fix quality `2` in field 6 confirms differential corrections, which usually means SBAS on a standalone consumer receiver.

### Annotate a reproducible receiver capture

Keep the smallest packet span that still reproduces the problem in `gpsfake`, with the receiver bytes unchanged after the LF-terminated header. Include the receiver and chipset or firmware in the header, and use colon-free comment lines to identify any no-fix, stationary-fix, and moving-fix spans.

```text
# Name: Receiver model
# Chipset: Chipset and firmware revision
# Capture begins without a fix
```
