# Platform and Installation

## Platform requirements and upgrades

### Platform and Python support

RTKBase 2.7.0.

RTKBase now supports Debian 13 (Trixie). Systems older than Debian 12 or Ubuntu 24.04 can no longer update RTKBase, and Python versions below 3.11 are deprecated.

### RTKLIB installer fallback

RTKBase 2.6.1.

The installer runs additional checks before installing prebuilt RTKLIB command-line tools. If the previously installed RTKLIB release is unusable, the installer builds RTKLIB from source.

### Release number during upgrades

RTKBase 2.6.1.

During an upgrade, RTKBase writes the new release number to `settings.conf` before restarting services.

## Installation and LAN discovery

### Ready-to-flash images and first boot

The BaseGNSS Armbian images for 64-bit Raspberry Pi and Orange Pi Zero, Zero 2, and Zero 3 provide SSH access via `ssh basegnss@basegnss.local` with password `basegnss!`. With the receiver and Ethernet connected, allow about five minutes or more for first boot, then open `http://basegnss.local/` or the board's IP address on the same LAN using the web password `admin`. [Image releases](https://github.com/Stefal/build/releases/latest)

### Release installation

Connect the GNSS receiver before running the installer so it can detect and configure it alongside the prerequisites and services. After installation, open the board's IP address in a browser and use **Settings** to enter the fixed coordinates and caster credentials.

```bash
wget https://raw.githubusercontent.com/Stefal/rtkbase/master/tools/install.sh -O install.sh
chmod +x install.sh
sudo ./install.sh --all release
```

### Installer sources and service account

Use `--all repo --rtkbase-repo dev` with the installer from the `dev` branch to install that branch, `--all bundled` when the script includes the release archive, or `-f <url>` to fetch an archive as a separate step. `--user=john` installs under `/home/john/rtkbase` and sets `User=john` in the service units.

### Staged installation

Without `--all`, the installer has separate steps for `--dependencies`, `--rtklib`, `--rtkbase-release`, and `--unit-files`. Use `--start-services` to start `rtkbase_web`, `str2str_tcp`, `gpsd`, and `chrony` after setup.

### LAN discovery

Install the Avahi service definition with `sudo ./install.sh --zeroconf`, or copy `rtkbase/tools/zeroconf/rtkbase_web.service` into `/etc/avahi/services/` and substitute the HTTP port for `{port}`. On Linux or Windows, the `find_rtkbase` utility in `tools/find_rtkbase/dist/` can find the station and open its web interface.

## Web access, network identity, and map settings

### Web authentication

`[general]` uses the exact key `web_authentification`, which defaults to `true`. Set `new_web_password` to change the password on the next start of `rtkbase_web`, after which RTKBase clears that field and stores the hash in `web_password_hash`.

### Custom web port

RTKBase 2.6.1.

RTKBase uses the configured `web_port` value for its web interface.

### External TCP access to the GNSS receiver

RTKBase 2.7.0.

Use **Tcp host addr** in the web interface's **Settings** page to allow or block external TCP access to the GNSS receiver.

### Network interface MAC address

RTKBase 2.7.0-update-2.

The web interface's **Settings** page shows the network interface's MAC address, which you can use to identify the interface on your network.

### Mount name in the page title

RTKBase 2.7.0-update-2.

The web page title includes the mount name, so you can identify the mount from its browser tab.

### Cellular modem public IP switch

RTKBase 2.6.1.

RTKBase updates the modem's NetworkManager connection through `nmcli` when the modem switches to a public IP address.

### Prerelease updates

`[general]` defaults to `prerelease=False`. Set `prerelease=True` to receive beta updates.

### Aerial map tiles

Add `maptiler_key=your_key` to `[general]` to enable the aerial imagery layer on the station map.

## Raw files, retention, and the Logs page

### Raw files and archive retention

The supplied `[local_storage]` defaults are `datadir=$BASEDIR/data`, `file_rotate_time='24'` hours, `file_overlap_time='0'` seconds, and `archive_rotate='60'` days. Enable and start `rtkbase_archive.timer` to compress the previous day's data at 04:00 and clean old archives, with oldest-first deletion when free space drops below `min_free_space='500'` MB.

### Logs in a custom data directory

RTKBase 2.7.0.

The web interface's **Logs** page now uses the configured path when the data directory is customized.

### File types on the Logs page

RTKBase 2.7.0.

The **Type** column now shows a file type for `.sbf` logs and labels `.obs` and `.2?o` observation files as RINEX.

## GNSS-backed system time and PPS

### GNSS-backed system time

Use `sudo ./install.sh --gpsd-chrony` to set up GNSS time, with gpsd reading the local raw stream and providing a shared-memory refclock to chrony. If gpsd cannot decode the receiver's raw format, run `sudo systemctl enable --now rtkbase_raw2nmea` and point gpsd at `[main]` `nmea_port` (default `5014`).

```ini
DEVICES="tcp://localhost:5015"
GPSD_OPTIONS="-n -b"
```

```text
refclock SHM 0 refid GPS precision 1e-1 offset 0.2 delay 0.2
```

### Pulse-per-second time service

Configure the receiver timepulse as a `pps-gpio` input, add `/dev/pps0` alongside the TCP URL in gpsd's `DEVICES`, and let chrony lock the PPS source to the GPS refclock. After reboot, `chronyc sources -v` shows `*` beside `PPS` when chrony is using it.

```text
refclock SHM 0 refid GPS precision 1e-1 offset 0 delay 0.2 noselect
refclock PPS /dev/pps0 refid PPS lock GPS
```

## ELT_RTKBase installation and administration

### ELT_RTKBase installation

The ELT_RTKBase fork supports Raspberry Pi OS with UM98x, M2x, Mosaic X5, and ZED-X20P receivers. Run its `./install.sh` with the receiver attached, or run `./install.sh -1` first to provision without a receiver, connect it, then run `./install.sh -2`.

```bash
wget https://github.com/GNSSOEM/ELT_RTKBase/raw/main/install.sh
chmod +x install.sh
./install.sh
```

### ELT_RTKBase network and system administration

The fork advertises `rtkbase.local` via Zeroconf, supports static IPs and push-button Wi-Fi setup, and lets you configure Wi-Fi and add users from the Windows utility after first boot. The web interface can run system updates and upgrades and displays NTRIP disconnections.
