# NTRIP and RTCM Streaming

## Raw stream distribution and receiver access

### Raw-stream and output services

`str2str_tcp.service` reads the receiver and publishes one raw TCP stream for the downstream `str2str` instances, which `run_cast.sh` configures from `settings.conf`. `str2str_file.service` records the raw stream, while `str2str_ntrip_A.service`, `str2str_ntrip_B.service`, `str2str_local_ntrip_caster.service`, `str2str_rtcm_svr.service`, and `str2str_rtcm_serial.service` produce corrections for their respective destinations.

### Raw TCP input and receiver web proxy

The local raw stream defaults to `127.0.0.1:5015`, and changing `tcp_port` in `[main]` also requires updating the URL in gpsd's `DEVICES`. Set `ext_tcp_source` and `ext_tcp_port` to take raw input from another base for development, or use `gnss_rcv_web_ip` and `gnss_rcv_web_proxy_port` to configure the receiver's web proxy, whose defaults are `192.168.3.1` and `9090`.

### External TCP access to the GNSS receiver (since 2.7.0)

Use **Tcp host addr** in the web interface's **Settings** page to allow or block external TCP access to the GNSS receiver.

## Correction destinations and receiver options

### External NTRIP destinations

Configure each destination in its own section, `[ntrip_A]` or `[ntrip_B]`, using the corresponding `_a` or `_b` suffix on the caster address, port, password, mount name, and RTCM message keys. Both destinations default to `caster.centipede.fr:2101`.

```ini
[ntrip_A]
svr_addr_a='caster.centipede.fr'
svr_port_a='2101'
svr_pwd_a='your_source_password'
mnt_name_a='YOUR_MOUNT'
rtcm_msg_a='1005(10),1077'
```

### Local NTRIP caster

`str2str_local_ntrip_caster.service` serves RTCM directly to rovers. In `[local_ntrip_caster]`, set the rover credentials, mountpoint, and message list with the `local_ntripc_` keys.

```ini
[local_ntrip_caster]
local_ntripc_user='rover'
local_ntripc_pwd='your_rover_password'
local_ntripc_port='2101'
local_ntripc_mnt_name='YOUR_MOUNT'
local_ntripc_msg='1005(10),1077'
```

### RTCM network and serial outputs

`[rtcm_svr]` listens on `rtcm_svr_port` (default `5016`), while `[rtcm_client]` sends to `rtcm_client_addr` and `rtcm_client_port` with optional `rtcm_client_user` and `rtcm_client_pwd`. Use `rtcm_udp_svr_port` under `[rtcm_udp_svr]` for a UDP listener, `rtcm_udp_client_addr` and `rtcm_udp_client_port` under `[rtcm_udp_client]` for a UDP destination, and `[rtcm_serial]` for a radio or other serial peripheral.

```ini
[rtcm_serial]
out_com_port='ttyS1'
out_com_port_settings='115200:8:n:1'
rtcm_serial_msg='1005(10),1077'
```

### Receiver options per output

For u-blox receivers, enter `-TADJ=1` in the RTCM or NTRIP output's **Receiver options** to work around non-rounded RTCM timestamps. For NTRIP A, the corresponding key is `ntrip_a_receiver_options='-TADJ=1'`.

## Caster activation and sourcetable metadata

### RTK2GO mountpoint activation

Wait for the final RTK2GO email confirming the mountpoint and source password before enabling the station's NTRIP output. Repeated connection attempts with a temporary password can trigger an IP ban when the password changes. [RTK2GO setup](https://learn.sparkfun.com/tutorials/how-to-build-a-diy-gnss-reference-station/all#strsvr-and-rtk2go)

### SNIP sourcetable discovery

You can leave RTKLIB's **NTRIP Server Options → String** blank when pushing to SNIP. A public push with blank or malformed metadata can still connect and initially appears as `Raw` with unknown message types and no coordinates. SNIP can fill the message list and base latitude and longitude by decoding RTCM3 during roughly the first 120 seconds.

### Manual caster strings for SNIP

Start the **String** field with the station description and enter the mountpoint separately. SNIP supplies the `STR;<mountpoint>;` prefix in its sourcetable. Preserve empty fields with adjacent semicolons and give latitude and longitude to two decimal places.

```text
Collocated Testing;RTCM 3.1;1004(1);1;GPS;SNIP;USA;34.00;-117.00;0;0;sNTRIP;None;B;N;0;
```

## ELT_RTKBase correction settings and caster controls

### ELT_RTKBase receiver and correction settings

The fork can set the base position on the receiver and applies baud-rate changes from the main settings to the receiver itself. It supports five NTRIP outputs and NTRIP 2.0, and setting both the mount name and password to the literal `TCP` switches that output to TCP client mode.

### ELT_RTKBase caster controls

In **Settings**, open **Options** beside **Ntrip Caster Service** and click **Save** after entering the rover username, password, and mount point. Close **Options**, then click the service's **Off** button to turn the caster on.

## RTCM-Pi receiver-generated corrections

### RTCM-Pi receiver streams

RTCM-Pi uses the ZED-F9P's UART1 for raw observations and UART2 for receiver-generated corrections, both at 57600 baud. Set the protocols and message rates in u-center and save the receiver configuration to **ALL** from the **CFG** tab.

- UART1 uses no input protocol, outputs `UBX + NMEA + RTCM3`, and sends `RXM-RAWX` and `RXM-SFRBX` at rate `1`.
- UART2 uses `RTCM3` for input and output and sends RTCM3.3 messages `1005`, `1074`, `1084`, `1094`, and `1124` at rate `1` and `1230` at rate `5`.

### RTCM-Pi serial ports

On the RTCM-Pi Ubuntu Server 22.04 setup, add these overlays after `enable_uart=1` in the Pi's boot configuration. Use `ttyAMA1` for raw observations and `ttyAMA2` for corrections.

```ini
dtoverlay=uart4
dtoverlay=uart5
```

### RTCM-Pi NTRIP push at boot

Once the receiver is set to its surveyed fixed position and generating corrections, forward the RTCM bytes from `ttyAMA2` with `str2str`. Use the `ntrips://` output with an empty username and the caster's source password, and add the command to the Pi user's crontab to start it at boot.

```cron
@reboot "$HOME/RTKLIB/app/consapp/str2str/gcc/str2str" -in serial://ttyAMA2:57600:8:n:1:off -out 'ntrips://:source_password@caster.example:2101/MOUNT'
```
