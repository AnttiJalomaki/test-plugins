# Receiver Hardware and Control

## Use gpsctl

### gpsctl receiver access

With one receiver attached to a running gpsd, omit the device path to let the daemon select it. Baud-rate and protocol changes are unreliable through the daemon, so release the port and use `gpsctl -f` with the device path and write access.

### gpsctl driver selection

Use `gpsctl -l` to see which controls each driver supports and choose a substring of exactly one driver name for `-t TYPE`. Through gpsd, a driver mismatch causes gpsctl to warn and exit, while direct mode uses the specified driver when probing identifies only Generic NMEA.

### gpsctl identification and timeout

With no action options, gpsctl reports the receiver type, and `-T SECONDS` sets the sampling timeout from its default of eight seconds. Identification itself can switch a SiRF receiver from NMEA to binary.

### gpsctl action order and reset

Combined changes always run in the order protocol (`-b` or `-n`), baud rate (`-s`), seconds per report (`-c`), then control string (`-x`). A reset (`-r`) requires a device path and `-t TYPE` and must be the sole action.

```sh
gpsctl -f -n -s 9600 /dev/ttyUSB0
```

### gpsctl control strings through gpsd

Single-quote the `-x` argument so gpsctl receives the backslashes in `\xNN` for a hex byte or `\e` for Escape. For a daemon-mediated write, supply the complete packet, including its framing and checksum, because gpsd forwards the decoded bytes verbatim.

```sh
gpsctl -x '\xb5\x62\x0a\x04\x00\x00\x0e\x34' /dev/ttyUSB0
```

### Direct gpsctl payloads

In direct mode gpsctl adds the driver’s framing and checksum, and an NMEA command must already start with `$`. The layout of a binary `-x` argument depends on the protocol.

- UBX, Allystar and CASIC use one byte each for message class and type, followed by the payload.
- NCT and TSIP use a one-byte command ID followed by the payload.
- Zodiac uses a 16-bit little-endian message ID followed by 16-bit little-endian payload words.
- SiRF and the other supported binary drivers take the whole input as the payload.

### Generate receiver packets without hardware

Use `-e` with `-t TYPE` and omit the device path to generate a packet on stdout. Binary packets are written as raw bytes.

```sh
gpsctl -e -t u-blox -x '\x0a\x04' | od -An -tx1
```

### Remove the gpsd export segment

Use `gpsctl -R` to remove the gpsd client shared-memory export segment. Set `GPSD_SHM_KEY` to the test daemon’s key when cleaning up an isolated test instance.

## Detect and configure receivers

### Driver detection and serial probing

GPSD selects the driver from incoming packets and can switch drivers when a receiver changes its reporting protocol. Use `gpsd -b` with receivers that hang when gpsd tries to change the baud rate during detection.

Use `gpsd -b` for GBT709, Blumax GPS009, BT-318, GR-239 over Bluetooth, NL-209P, BGR6205 and BT-Q818. On an M-241, probing at 9600 baud can hang the receiver, so use `-b` and, if needed, preset the port with `stty -F /dev/ttyUSB1 speed 38400`.

### Receivers with limited mode control

GPSD decodes WBT-200 in NMEA or iTalk and WBT-201 in NMEA or UBX, with protocol switching and configuration handled outside gpsd. Keep the HI-303S in NMEA mode on its main port, where it appears to ignore the `$PSRF100` mode switch.

### GP-27 persistent controls

GP-27 settings survive reconnection and power-off. Leave its baud rate alone because the Bluetooth interface cannot follow a `PNMRX100` speed change.

### Enable live output before starting gpsd

An AC12 can start silent, so use `ashctl` to enable its default reports. On an RGM-3800 logger, turn on the live receiver stream before starting gpsd.

```sh
rgm3800.py -d /dev/ttyUSB0 gmouse on
```

### eXplorist 210 USB mode

Choose `NMEA Data Comm` with the `V2.1 GSA` submode to get a live tty such as `/dev/ttyACM0`. GPSD has trouble with the APA and XTE extensions in the other NMEA submodes.

### GPS 76 and GPS-18 USB setup

Set the serial GPS 76 communications mode to `NMEA` and connect its RS-232 adapter lead. The gpsd build guide lists the Linux `garmin_gps` module for the GPS-18 USB. gpsd approximates the receiver’s DOP from its EPE. For Garmin binary USB attachment failures, see [Garmin binary USB on Linux](troubleshooting.md#garmin-binary-usb-on-linux).

### Manual configuration and separate PPS

Configure the MAX-M10Q, MAX-M10S and EVK-F10T-00 manually before using them with gpsd. For PPS on EVK-F10T-00, EVK-F9T-20-00 or EVK-M9DR-0, use the board’s hardware pulse output alongside the USB data connection.

### Receiver firmware and dates

Keep the factory XTrac firmware on the GPS-360, since tested units stopped working after being flashed with other firmware. GPS-320FW simulator tests showed dates after 2019 wrapping to 1999, so check the receiver’s reported date when diagnosing time errors.

### Raw observations on older receivers

`RXM-RAW` is available on Antaris, timing variants of Antaris 4 and generation 5 firmware with the premium raw-data feature. SuperStar II message 23 requires carrier-phase-enabled firmware, and the usual SiRFstarIII message 28 provides only partial raw data without carrier phase.

## Enable pulse and error reports

### PPS over serial adapters

To carry PPS through a USB-to-serial adapter, wire the receiver’s pulse to the adapter’s DCD input. For the MR-350P S4, route its TTL PPS separately with level conversion for RS-232, since the supplied BR305-RS232 cable omits the pulse lead.

### GPS-15 PPS reset

Send the receiver reset sentence to start PPS on the GPS-15, then allow about five minutes for gpsd to detect the pulse.

```sh
gpsctl -x '$PGRMI,,,,,,,R*3F\r\n' /dev/ttyUSB0
```

### Enable GST on the LEA 5Q

Enable `GPGST` manually to receive pseudorange error statistics from the LEA 5Q.

```sh
gpsctl -x '$PUBX,40,GST,1,1,1,0*5A\n' /dev/ttyUSB0
```
