# RTKLIB and Raspberry Pi Operations

## RTKLIB dependency and builds

### RTKLIB v2.5.0-EX (since 2.7.0)

RTKBase now uses RTKLIB v2.5.0-EX.

### Console builds on a headless Pi

Build `str2str` and `rtkrcv` from their own `gcc` directories under `app/consapp`. Older trees use `app/<program>/gcc` and provide `make -C app` to build all five console tools together.

```bash
git clone https://github.com/rtklibexplorer/RTKLIB.git
cd RTKLIB
make -C app/consapp/str2str/gcc
make -C app/consapp/rtkrcv/gcc
sudo cp app/consapp/str2str/gcc/str2str app/consapp/rtkrcv/gcc/rtkrcv /usr/local/bin/
```

### Qt GUI build

For demo5 trees with restored Qt support, build and install from `app/qtapp` in the repository. The documented Ubuntu 20.04 build uses `build-essential`, `libpng-dev`, `qt5-default`, and `libqt5serialport5-dev`. [Linux build guide](https://rtklibexplorer.wordpress.com/2020/12/18/building-rtklib-code-in-linux/)

```bash
cd app/qtapp
qmake
make
./install_qtapp
```

## Raw captures and receiver-side RTK

### Inspecting and naming raw captures

Run `str2str -in serial://ttyACM0` to inspect the incoming bytes in the terminal. Add a file output with `%m%d_%h%M` in its name to include the starting month, day, hour, and minute.

```bash
str2str -in serial://ttyACM0 -out rover_%m%d_%h%M.ubx
```

### VRS corrections for receiver-side RTK

Enable GGA on the rover and use `-b 1` to relay its serial output back to the VRS while `str2str` writes corrections to the receiver at the configured baud rate. To generate GGA from a fixed position, use `-p <lat> <lon> <height> -n 1` in place of `-b 1`.

```bash
str2str -in 'ntrip://user:password@caster.example:2101/MOUNT' \
  -b 1 -out 'serial://ttyACM0:115200:8:n:1'
```

### Sharing the receiver's serial output over TCP

Append a port suffix such as `#1000` to the serial output URL (`serial://ttyACM0:115200:8:n:1#1000`) to expose the bytes read from the receiver. A second process on the Pi can read them from `127.0.0.1:1000` while `str2str` owns the serial device and delivers corrections.

## RTKRCV configuration and diagnostics

### Rover and base inputs for RTKRCV

Start with demo5's `rtknavi_example.conf` and assign the rover's UBX stream to input 1 and the base's RTCM3 stream to input 2. `ant2-postype=rtcm` takes the base coordinates from RTCM, and `inpstr2-nmeareq=single` makes `rtkrcv` send GGA based on its single-point rover solution for a VRS. [Raspberry Pi guide](https://rtklibexplorer.wordpress.com/2022/11/10/raspberry-pi-based-ppk-and-rtk-solutions-with-rtklib/)

```ini
ant2-postype=rtcm
inpstr1-type=serial
inpstr1-path=ttyACM0
inpstr1-format=ubx
inpstr2-type=ntripcli
inpstr2-path=user:password@caster.example:2101/MOUNT
inpstr2-format=rtcm3
inpstr2-nmeareq=single
```

### RTKRCV solution output and raw logs

`outstr*` writes the computed solution and `logstr1` and `logstr2` record the original rover and base inputs for post-processing. Set `outstr2-format=nmea` and enable the second output with a type and path to publish NMEA alongside the position file.

```ini
outstr1-type=file
outstr1-path=rtkrcv_%m%d_%h%M.pos
outstr1-format=llh
logstr1-type=file
logstr1-path=rover_%m%d_%h%M.ubx
logstr2-type=file
logstr2-path=base_%m%d_%h%M.rtcm3
```

### RTKRCV output during correction loss

Set `out-outsingle=on` to keep emitting positions when `rtkrcv` can compute only a standalone fix, such as when the NTRIP connection drops.

### RTKRCV console diagnostics

Run `rtkrcv -s -o rtkrcv_pi.conf` and enter `status 1` for one-second status updates, including counts for base position messages such as RTCM 1005. Press Ctrl+C to return to the prompt for `stream`, `observ`, `error`, or `shutdown`, and add `-t 3` to the launch command to write a trace file.

## Recorded stream playback

### Recorded stream playback in RTKNAVI

Enable **Time Tags** both when recording a stream and when reopening it as a file input in RTKNAVI so playback can use the recorded timing.

## GNSS and PPS system time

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
