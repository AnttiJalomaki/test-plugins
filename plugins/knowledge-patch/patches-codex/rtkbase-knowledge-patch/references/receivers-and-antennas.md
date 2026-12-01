# Receivers and Antennas

## Receiver detection and configuration

### Receiver detection and setup

Automatic setup supports the ZED-F9P over USB or UART, the Mosaic-X5 over USB, and the UM980/UM982. Run the detector with `--no-write-port` to inspect the result without updating `settings.conf`, or pair it with `--configure-gnss` to program a supported receiver.

```bash
sudo ./install.sh --detect-gnss --no-write-port
sudo ./install.sh --detect-gnss --configure-gnss
```

### Manual receiver setup and remote configuration

For other receivers, configure raw or RTCM3 output on the receiver and select the serial port and format on the RTKBase **Settings** page. To use a network-capable receiver configuration tool from another computer, expose the receiver's serial device temporarily with `socat` and connect the tool to the board on TCP port 128.

```bash
sudo socat tcp-listen:128,reuseaddr /dev/ttyS1,b115200,raw,echo=0
```

### Receiver fields in `settings.conf`

In `[main]`, `position` is a space-separated latitude, longitude, and height, and `com_port_settings` uses `baud:data_bits:parity:stop_bits` with a default of `38400:8:n:1`. Set `receiver_format` to the input format and use `antenna_info` for the antenna ID and serial number, with no spaces inside either value.

```ini
[main]
position='47.0983869 -1.2655108 36.40'
com_port='ttyS1'
com_port_settings='115200:8:n:1'
antenna_info='ADVNULLANTENNA'
```

### Static dynamic model for ZED-F9P

RTKBase 2.7.0.

RTKBase sets the ZED-F9P receiver's dynamic model to Static during receiver configuration.

### Mosaic-X5 firmware 4.15

RTKBase 2.7.0.

RTKBase supports Mosaic-X5 receivers running firmware 4.15. The default login is `basegnss` and the default password is `basegnss!`.

### Raw TCP input and receiver web proxy

The local raw stream defaults to `127.0.0.1:5015`, and changing `tcp_port` in `[main]` also requires updating the URL in gpsd's `DEVICES`. Set `ext_tcp_source` and `ext_tcp_port` to take raw input from another base for development, or use `gnss_rcv_web_ip` and `gnss_rcv_web_proxy_port` to configure the receiver's web proxy, whose defaults are `192.168.3.1` and `9090`.

## UM980 input and native logging

### UM980 input with older RTKLIB builds

For RTKLIB builds that lack a UM980 binary decoder, configure the receiver's `COM1` to emit RTCM3 MSM observations and constellation navigation messages, with position and antenna messages disabled in the receiver feed. The tested setup also sends `GPRMC` on `COM1` for gpsd and chrony and uses an FTDI adapter that appears as `ttyUSB0` on the host. [Receiver setup](https://github.com/Stefal/rtkbase/issues/351#issue-2060474636)

```ini
[main]
com_port='ttyUSB0'
receiver_format='rtcm3'
```

### UM980 native observation logs

The `unicore` RTKBase fork configures the receiver with a startup command file and records native observations from `COM2` directly in the file service, using `ttyS0` in the documented Pi setup. Convert the resulting ASCII or binary logs to RINEX using `Converter` on Windows or under Wine. [Logging setup](https://github.com/Stefal/rtkbase/issues/351#issue-2060474636)

## USB access, bandwidth, and receiver diagnostics

### C099-F9P configuration over USB

On Windows 10, select the COM port shown as **USB Serial Device** in Device Manager when connecting the C099-F9P to u-center. This connection works without matching the baud rate of a receiver UART. [USB setup](https://deepsouthrobotics.com/2019/06/03/the-taming-of-the-u-blox-zed-f9p/#wired-1)

### USB bandwidth and unused UARTs

An enabled UART with a low baud rate can throttle the receiver's USB output even when the UART is unwired. Disable unused UARTs in u-center under **Configuration View → PORT** and save the settings to flash with **CFG**.

### ZED-F9P diagnostic logs

To collect base and rover diagnostics in u-center, enable NMEA, `UBX-RXM-RTCM`, `UBX-MON-COMMS`, `UBX-NAV-CLOCK`, and `UBX-NAV-PVT` through **View → Message View**, then record each receiver with **Player → Record**. [Diagnostic message list](https://www.ardusimple.com/gps-gnss-antenna-installation-guide/)

## Antenna placement

### ANN-MB antenna ground plane

Mount the ANN-MB patch antenna level with a clear view of the sky on a circular or square metal ground plane at least 10 cm across, ideally 15 cm. [Antenna installation guide](https://www.ardusimple.com/gps-gnss-antenna-installation-guide/)
