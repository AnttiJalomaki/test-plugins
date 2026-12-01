---
name: rtkbase-knowledge-patch
description: RTKBase
version: "2.7.0"
license: MIT
metadata:
  author: Nevaberry
---


# RTKBase knowledge patch

Use this skill when installing or updating RTKBase, configuring receivers and
correction streams, surveying a fixed base, or operating RTKLIB on a Raspberry Pi.
It also covers ELT_RTKBase, RTCM-Pi, WinRtkBaseUtils, and RTK Firmware workflows.

## Reference index

| Reference | Topics |
| --- | --- |
| [Platform and installation](references/platform-and-installation.md) | OS and Python support, installers, web settings, LAN discovery, archives, GNSS time, PPS, ELT_RTKBase administration |
| [Receivers and antennas](references/receivers-and-antennas.md) | Detection, serial settings, receiver web proxy, ZED-F9P, Mosaic-X5, UM980, USB diagnostics, ANN-MB ground plane |
| [NTRIP and RTCM streaming](references/ntrip-and-rtcm.md) | Raw-stream services, external and local casters, network and serial outputs, RTCM-Pi, RTK2GO, SNIP metadata |
| [RTKLIB and Raspberry Pi operations](references/rtklib-and-raspberry-pi.md) | Console and Qt builds, captures, VRS, TCP sharing, RTKRCV configuration and diagnostics, RTKNAVI playback |
| [Surveying and reference position](references/surveying-and-position.md) | Permanent-base surveys, live position, RINEX, ELT_RTKBase PPP, WinRtkBaseUtils, CSRS-PPP, RTK Firmware |

## Update constraints and service side effects

Systems older than Debian 12 or Ubuntu 24.04 can no longer update RTKBase.
Python versions below 3.11 are deprecated; Debian 13 (Trixie) is supported.
The installer checks prebuilt RTKLIB command-line tools and builds from source
if the previously installed RTKLIB release is unusable.
During upgrades, RTKBase writes the new release number to `settings.conf`
before restarting services.

In ELT_RTKBase, saving base coordinates stops all services and restarts
**Main service** only if it was running. Start other needed services again.
Changes to coordinates or other main-service settings reset PPP convergence.

For RTK2GO, wait for the final email confirming the mountpoint and source
password before enabling NTRIP output. Repeated attempts with a temporary
password can trigger an IP ban when the password changes.

## Install and find the station

Connect the GNSS receiver before running the release installer so it can
be detected and configured alongside prerequisites and services.

```bash
wget https://raw.githubusercontent.com/Stefal/rtkbase/master/tools/install.sh -O install.sh
chmod +x install.sh
sudo ./install.sh --all release
```

After installation, open the board's IP address in a browser and enter the
fixed coordinates and caster credentials in **Settings**.
The BaseGNSS Armbian images for 64-bit Raspberry Pi and Orange Pi Zero,
Zero 2, and Zero 3 provide SSH through `ssh basegnss@basegnss.local` with
password `basegnss!`. With receiver and Ethernet connected, allow about
five minutes or more for first boot, then use `http://basegnss.local/` or the
board's IP address on the same LAN; the web password is `admin`.

Use `sudo ./install.sh --zeroconf` to install the Avahi service definition.
On Linux or Windows, `find_rtkbase` in `tools/find_rtkbase/dist/` can find the
station and open its web interface. See the installation reference for
alternate installer sources, service accounts, and staged setup.

## Detect and configure receivers

Automatic setup supports ZED-F9P over USB or UART, Mosaic-X5 over USB, and
UM980/UM982. Use `sudo ./install.sh --detect-gnss --no-write-port` to inspect
detection without updating `settings.conf`, or
`sudo ./install.sh --detect-gnss --configure-gnss` to program a supported receiver.
RTKBase sets the ZED-F9P dynamic model to Static during configuration.

For other receivers, configure raw or RTCM3 output and select the serial port
and format in **Settings**. In `[main]`, `position` is latitude, longitude,
and height separated by spaces. `com_port_settings` uses
`baud:data_bits:parity:stop_bits`, defaulting to `38400:8:n:1`.
Use `receiver_format` for the input format and `antenna_info` for the antenna
ID and serial number, with no spaces inside either value.

For RTKLIB builds without a UM980 binary decoder, the documented UM980 setup
uses RTCM3 MSM observations and constellation navigation messages on `COM1`,
with receiver position and antenna messages disabled in that feed.
It also sends `GPRMC` for gpsd and chrony; see the receiver reference for
host settings and the separate `unicore` fork's native logging workflow.

## Configure web access and receiver input

RTKBase uses `web_port` for its web interface. In `[general]`, the exact
key `web_authentification` defaults to `true`. `new_web_password` changes
the password on the next start of `rtkbase_web`; RTKBase then clears it
and stores the hash in `web_password_hash`.
Use **Tcp host addr** in **Settings** to allow or block external receiver TCP access.

The local raw stream defaults to `127.0.0.1:5015`. Changing `[main]` `tcp_port`
also requires updating the URL in gpsd's `DEVICES`.
For raw input from another base for development, set `ext_tcp_source` and
`ext_tcp_port`. Receiver web proxy keys are `gnss_rcv_web_ip` and
`gnss_rcv_web_proxy_port`, defaulting to `192.168.3.1` and `9090`.

## Route correction streams

`str2str_tcp.service` publishes one raw TCP stream from the receiver for
downstream `str2str` instances; `run_cast.sh` configures them from `settings.conf`.
`str2str_file.service` records that stream.
Configure external casters separately in `[ntrip_A]` and `[ntrip_B]`, using
matching `_a` or `_b` suffixes. Both default to `caster.centipede.fr:2101`.
The streaming reference contains exact destination and message-key examples.

`str2str_local_ntrip_caster.service` serves RTCM directly to rovers.
Set its credentials, mountpoint, and message list with `local_ntripc_` keys
in `[local_ntrip_caster]`.
`[rtcm_svr]` listens on `rtcm_svr_port`, default `5016`; `[rtcm_client]`
sends to `rtcm_client_addr` and `rtcm_client_port`, with optional credentials.
UDP listeners, UDP destinations, and serial output have separate sections
and examples in the streaming reference.

For u-blox receivers, set an RTCM or NTRIP output's **Receiver options** to
`-TADJ=1` to work around non-rounded RTCM timestamps.
For NTRIP A, use `ntrip_a_receiver_options='-TADJ=1'`.

## Record observations and establish a fixed position

With the antenna in its final location, log 12 or 24 hours of raw observations.
Convert the zipped UBX archive to RINEX from **Logs**, submit it to a PPP service,
and use the returned coordinates as the fixed base position.
The NRCAN RINEX preset includes Galileo observations.

Leave **Status** open for several hours for the RTKLIB static PPP estimate to
converge. Computation continues for 15 minutes after leaving the page.
The map's blue arrow is the live estimate; crosshairs are the fixed coordinates.

`[local_storage]` defaults to `datadir=$BASEDIR/data`, 24-hour file rotation,
zero-second overlap, and 60-day archive retention. Enable and start
`rtkbase_archive.timer` to compress the previous day's data at 04:00 and clean
old archives, deleting oldest first below `min_free_space='500'` MB.
**Logs** uses a customized data directory and identifies `.sbf` files;
its **Type** column labels `.obs` and `.2?o` observation files as RINEX.

## Supply GNSS time and PPS

Use `sudo ./install.sh --gpsd-chrony` for gpsd to read the local raw stream
and provide a shared-memory refclock to chrony.
If gpsd cannot decode the raw format, run
`sudo systemctl enable --now rtkbase_raw2nmea` and point gpsd at `[main]`
`nmea_port`, default `5014`.

For PPS, configure the receiver timepulse as a `pps-gpio` input, add
`/dev/pps0` alongside the TCP URL in gpsd's `DEVICES`, and let chrony lock
PPS to the GPS refclock. After reboot, `chronyc sources -v` shows `*`
beside `PPS` when it is in use. Exact refclock settings are in the platform reference.

## Use RTKLIB streams and solutions

Build `str2str` and `rtkrcv` from their own `gcc` directories under `app/consapp`.
Older trees use `app/<program>/gcc`; see the RTKLIB reference for build commands
and the demo5 Qt workflow.
For receiver-side VRS RTK, enable rover GGA and use `-b 1` to relay serial
output back to the VRS while `str2str` delivers corrections to the receiver.
For GGA from a fixed position, use `-p <lat> <lon> <height> -n 1` instead.
A suffix such as `#1000` on the serial output URL exposes bytes read from
the receiver to another process on `127.0.0.1:1000`.

For `rtkrcv`, begin with demo5's `rtknavi_example.conf`: rover UBX is input 1
and base RTCM3 is input 2. `ant2-postype=rtcm` takes base coordinates from RTCM;
`inpstr2-nmeareq=single` makes `rtkrcv` send GGA based on its single-point
rover solution for a VRS.
`outstr*` writes solutions; `logstr1` and `logstr2` record original inputs.
`out-outsingle=on` keeps positions flowing when only a standalone fix is possible.
Use `status 1` in the console for one-second updates and `-t 3` at launch for a trace.
Enable **Time Tags** both when recording and reopening files in RTKNAVI.

## Operate ELT_RTKBase and survey utilities

ELT_RTKBase supports five NTRIP outputs and NTRIP 2.0. Setting both an output's
mount name and password to literal `TCP` switches it to TCP client mode.
For its local caster, open **Options** beside **Ntrip Caster Service**, set
rover credentials and mount point, click **Save**, close **Options**, then
click the service's **Off** button to turn it on.

In **Settings → Main service → Options → Base coordinates**, `0.00 0.00 0.00`
averages the autonomous solution for about one minute; other triplets request
a fixed position. If the receiver rejects a position more than 50 m from
its estimate, the fork falls back to the autonomous average and shows an
orange **Main service** indicator.
Built-in PPP needs at least 10 satellites with signal level 33 or higher.
After a day, copy coordinates from **Status** into **Base coordinates**.

WinRtkBaseUtils offers `RTK.bat` with a nearby NTRIP v1 correction source,
or `HAS.bat` on a supported receiver without an NTRIP source.
Enable **Rtcm tcp service** for the survey and disable it afterward because
it exposes receiver configuration over TCP. Use separate directories for
concurrent surveys and rerun receiver configuration if either script fails.

## RTCM-Pi, SNIP, and external PPP

RTCM-Pi uses ZED-F9P UART1 for raw observations and UART2 for corrections,
both at 57600 baud. Its Ubuntu Server 22.04 setup uses `ttyAMA1` for raw
observations and `ttyAMA2` for corrections.
See the streaming reference for protocols, message rates, overlays, and the
NTRIP boot command; the surveying reference gives raw capture and conversion commands.

When pushing to SNIP, RTKLIB's **NTRIP Server Options → String** may be blank.
A public push with blank or malformed metadata can still connect; SNIP can
fill message types and base latitude and longitude by decoding RTCM3 during
roughly the first 120 seconds. For a manual string, start with the station
description and enter the mountpoint separately; preserve empty fields with
adjacent semicolons and use two decimal places for latitude and longitude.

For ELT_RTKBase external PPP, keep **Main service** and **File Service** running
for one complete UTC day, then convert the day's ZIP in **Logs** using
**Nrcan** or **Ign** for the processing service.
In CSRS-PPP, submit the observation file as **Static** in **ITRF** and read
ITRF2020 coordinates from the emailed **Summary**. When final orbit products
are required, use observations more than 15 days old and verify **Final**
under **Orbits and Clocks Used**. The surveying reference also gives the
RTK Firmware onboard UBX logging preset and fixed ECEF coordinate workflow.
