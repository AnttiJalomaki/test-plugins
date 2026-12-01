# Platform and Installation

## Compatibility and upgrades

### Platform and Python support (since 2.7.0)

RTKBase now supports Debian 13 (Trixie). Systems older than Debian 12 or Ubuntu 24.04 can no longer update RTKBase, and Python versions below 3.11 are deprecated.

### Release number during upgrades (since 2.6.1)

During an upgrade, RTKBase writes the new release number to `settings.conf` before restarting services.

### RTKLIB installer fallback (since 2.6.1)

The installer runs additional checks before installing prebuilt RTKLIB command-line tools. If the previously installed RTKLIB release is unusable, the installer builds RTKLIB from source.

## Images and installer workflows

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

## Web interface and network administration

### Custom web port (since 2.6.1)

RTKBase uses the configured `web_port` value for its web interface.

### Web authentication

`[general]` uses the exact key `web_authentification`, which defaults to `true`. Set `new_web_password` to change the password on the next start of `rtkbase_web`, after which RTKBase clears that field and stores the hash in `web_password_hash`.

### Prerelease updates

`[general]` defaults to `prerelease=False`. Set `prerelease=True` to receive beta updates.

### LAN discovery

Install the Avahi service definition with `sudo ./install.sh --zeroconf`, or copy `rtkbase/tools/zeroconf/rtkbase_web.service` into `/etc/avahi/services/` and substitute the HTTP port for `{port}`. On Linux or Windows, the `find_rtkbase` utility in `tools/find_rtkbase/dist/` can find the station and open its web interface.

### Network interface MAC address (since 2.7.0-update-2)

The web interface's **Settings** page shows the network interface's MAC address, which you can use to identify the interface on your network.

### Mount name in the page title (since 2.7.0-update-2)

The web page title includes the mount name, so you can identify the mount from its browser tab.

### Cellular modem public IP switch (since 2.6.1)

RTKBase updates the modem's NetworkManager connection through `nmcli` when the modem switches to a public IP address.

### Aerial map tiles

Add `maptiler_key=your_key` to `[general]` to enable the aerial imagery layer on the station map.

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
