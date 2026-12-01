# ubxtool

## Discover the receiver protocol version

Poll `MON-VER` and use its `PROTVER` extension for `-P`, retaining the minor version when present. The tool defaults to protocol 10, and processes `UBXOPTS` before command-line options, so a command-line `-P` can override the environment when switching receivers.

```sh
ubxtool -p MON-VER
ubxtool -P 27.11 -p NAV-SVIN
```

## Direct serial access and raw captures

Use `-f` for direct access to an available serial port or for replaying a raw file. For serial devices, `-s` sets the local baud rate (default 9600), `-S` changes the receiver's rate, and `-i` selects a receiver interface ID for commands such as `CFG-PRT`.

```sh
ubxtool -r -f /dev/ttyACM0 -s 9600 -w 10 -R receiver.ubx
ubxtool -r -f receiver.ubx -v 2
```

## ubxtool continuous waits

Starting with 3.25, `ubxtool -w 0` waits indefinitely. Give it a finite wait when the caller expects the command to return on its own.

## Raw commands and preset discovery

`-c CLASS,ID[,PAYLOAD...]` takes comma-separated hexadecimal bytes and adds UBX framing, length, and checksum. Use `ubxtool -h -v 2` to list presets and enable or disable options, or `ubxtool -h -v 3` to include configuration-item names.

```sh
ubxtool -c 06,93
```

## ubxtool NED output and preset polls

GPSD 3.20 adds `ubxtool -e NED` to enable north, east and down messages. GPSD 3.21 adds the `CONFIG` and `STATUS` poll presets.

```sh
ubxtool -p CONFIG
```

## Decoded message timestamps

Use `-t` for seconds since the epoch or repeat it to include UTC time.

```sh
ubxtool -r -t -t -v 2
```

## Reset and verify receiver settings

`-p RESET` restores default configuration but can leave settings in flash, while `-p COLDBOOT` restarts acquisition. Poll the setting after any change because a receiver can ACK a command it ignored or omit the ACK for a valid command.

## Configuration item layers

Use configuration items with protocol 27 and newer: Gen9 retains some legacy commands depending on firmware, and Gen10 uses items for configuration. Reads with `-g ITEM[,LAYER]` take one layer index (0 RAM, 1 battery-backed RAM, 2 flash, 7 firmware defaults) and request all four when the index is omitted.

Writes with `-z ITEM,VALUE,MASK` take a bitmask (1 RAM, 2 battery-backed RAM, 4 flash), so use `1` for a test change or `7` to write all three writable layers when supported. `-x ITEM[,MASK]` deletes stored overrides, by default from battery-backed RAM and flash, and the active RAM value can be reset separately by reading layer 7 and writing that value to layer 0 with mask 1.

```sh
ubxtool -z CFG-NAVSPG-DYNMODEL,2,1
ubxtool -g CFG-NAVSPG-DYNMODEL,0
```

## Configuration group reads and pagination

`-g` accepts a group such as `CFG-TP` to read all its items or `CFG` for the whole configuration, including items whose names the tool lacks. Append decimal start and end positions for a large dump, which is read in pages of up to 64 items.

```sh
ubxtool -g CFG-TP,0
ubxtool -g CFG,7,0,1200
```

## Receiver diagnostic messages

Enable informational messages to see rejection reasons or receiver buffer overflows. On Gen8 use `-e INFMSG` and verify with `-p CFG-INF`, or on newer receivers set a `CFG-INFMSG-<protocol>_<port>` mask for each UBX or NMEA output of interest.

```sh
ubxtool -z CFG-INFMSG-UBX_USB,15,1 -z CFG-INFMSG-NMEA_USB,15,1
ubxtool -g CFG-INFMSG,0
```

## Periodic output on a receiver port

On Gen8, `-p CFG-MSG,class,id` reads per-port rates and appending `,rate` changes the current port, with `0` disabling output and `2` reporting every second navigation solution. Some Gen9 firmware accepts that command, while Gen9 and later support explicit `CFG-MSGOUT` items named for the port, so select USB, UART, SPI or I2C as appropriate.

```sh
ubxtool -p CFG-MSG,1,6,2
ubxtool -p CFG-MSG,1,6
```

```sh
ubxtool -z CFG-MSGOUT-UBX_NAV_TIMELS_USB,10,1
ubxtool -g CFG-MSGOUT-UBX_NAV_TIMELS_USB,0
```

## Periodic NMEA output

With `CFG-MSG`, use class `0xf0` and the sentence ID to control a periodic NMEA sentence, and use `-v 2` to display NMEA in ubxtool. This enables GNS on the current port for every navigation solution.

```sh
ubxtool -p CFG-MSG,0xf0,0x0d,1 -v 2
```

## Dynamic platform model

On receivers with `CFG-NAV5`, set the dynamics profile with `-p MODEL,model` and inspect the resulting `dynModel` with `-p CFG-NAV5`. On configuration-item receivers use `CFG-NAVSPG-DYNMODEL`, for example `2` for stationary or `4` for automotive where supported.

```sh
ubxtool -p MODEL,4
ubxtool -p CFG-NAV5
```

## Measurement and navigation rates

On legacy receivers use `-p RATE,meas,nav` and read back with `-p CFG-RATE`. On item-based receivers, use `CFG-RATE-MEAS` for the time between measurements in milliseconds and `CFG-RATE-NAV` for the number of measurement cycles per fix, so 200 ms and 5 cycles yield one fix per second.

```sh
ubxtool -p RATE,200,5
```

```sh
ubxtool -z CFG-RATE-MEAS,200,1 -z CFG-RATE-NAV,5,1
ubxtool -g CFG-RATE,0
```

## Persist legacy configuration

`-p SAVE` uses `CFG-CFG` to save the current configuration to available storage, so verify a change again after a power cycle. `CFG-CFG` is deprecated from protocol 23.01, and receivers using configuration items should write the desired storage layers explicitly. A negative acknowledgement when reading a saved layer can mean the item has no saved value there.

## Receiver flash logging

Receiver-side fix logging requires protocol 15 or newer and external SQI flash with a valid Flash Information Structure. Check `filestoreCapacity` in `LOG-INFO` before creating a log and use `-p LOG-ERASE` if replacing an existing log.

```sh
ubxtool -p LOG-INFO -v 2
ubxtool -p LOG-CREATE
ubxtool -e LOG
# Allow time for the receiver to record fixes.
ubxtool -p LOG-INFO -v 2
ubxtool -d LOG
ubxtool -p LOG-RETRIEVE -v 2
```

## RAM batching

On supported Gen8 through Gen10 receivers with protocol 23.01 or newer and batch RAM, poll `MON-BATCH` to check availability and inspect fill level and drops. Gen8 uses `-e BATCH` and `-d BATCH`, while Gen9 and Gen10 use the `CFG-BATCH` configuration items and retain the same retrieval command.

```sh
ubxtool -p MON-BATCH
ubxtool -e BATCH
# Allow time for the receiver to collect fixes.
ubxtool -p LOG-RETRIEVEBATCH -v 2
ubxtool -d BATCH
```

## Survey-in through legacy time-mode commands

On base-capable receivers use `-e SURVEYIN3` for `CFG-TMODE3` with `NAV-SVIN`, or `-e SURVEYIN` for `CFG-TMODE2` with `TIM-SVIN`. The survey is complete when the report has `valid=1` and `active=0`, and `NAV-PVT` reports fix type 5 in fixed base mode.

```sh
ubxtool -e SURVEYIN3,60,200000
ubxtool -p NAV-SVIN
# To exit base mode, use the matching disable preset.
ubxtool -d SURVEYIN3
```

## Survey-in through configuration items

On compatible item-based receivers, set the minimum duration and accuracy limit before setting `CFG-TMODE-MODE` to `1`, then poll `NAV-SVIN` or `TIM-SVIN` for the calculated position. Set `CFG-TMODE-MODE` to `0` to return to normal navigation.

```sh
ubxtool -z CFG-TMODE-SVIN_MIN_DUR,30,1 -z CFG-TMODE-SVIN_ACC_LIMIT,200000,1
ubxtool -g CFG-TMODE,0
ubxtool -z CFG-TMODE-MODE,1,1
ubxtool -p NAV-SVIN
```

## RTCM3 output on USB

On compatible Gen9 timing or high-precision receivers, the `RTCM3` preset enables RTCM3 on USB and sets correction-message rates such as type 1005. Check for decoded RTCM3 packets and use the matching disable option to stop the stream.

```sh
ubxtool -e RTCM3 -v 2
ubxtool -d RTCM3 -v 2
```

## Constellation and signal limits

On Gen8 poll `MON-GNSS` for simultaneous constellation limits and disable an active constellation before enabling a replacement when the receiver is at capacity. On Gen9 and later, read the active `CFG-SIGNAL` group to see separate constellation and signal switches because `MON-GNSS` can omit newer constellations.

```sh
ubxtool -g CFG-SIGNAL,0
ubxtool -z CFG-SIGNAL-BDS_B2_ENA,1,1
ubxtool -g CFG-SIGNAL-BDS_B2_ENA,0
```

## Dead-reckoning sensor output

On Gen8 ADR or UDR firmware with protocol 19.20 or newer, `-e ESF` and `-e HNR` enable periodic sensor fusion and high-rate navigation output, while raw `ESF-MEAS` and `ESF-RAW` require explicit enablement and have fixed rates. On Gen9 and later, use a per-port configuration item such as `CFG-MSGOUT-UBX_ESF_MEAS_USB` for periodic output.

```sh
ubxtool -p CFG-MSG,0x10,2,1
ubxtool -p CFG-MSG,0x10,3,1
```

## Timepulse on legacy receivers

Poll with `-p CFG-TP5,0` for TIMEPULSE or `-p CFG-TP5,1` for TIMEPULSE2. Empty positional fields take preset defaults, and flags `0x77` select period and length in microseconds while `0x6f` selects frequency in Hz and duty cycle scaled to 0 through 4294967295.

```sh
# Pin 0, 1 Hz with a 100 ms pulse unlocked, 4 Hz with a 25 ms pulse locked.
ubxtool -p CFG-TP5,0,,,1000000,250000,100000,25000,,0x77
```

## Timepulse through configuration items

On Gen9 and later, read `CFG-TP` in the default layer to find supported keys and use `CFG-TP-TP1_ENA` to control the first output. The `PERIOD` and `LEN` items have separate locked versions such as `CFG-TP-PERIOD_LOCK_TP1`, selected by `CFG-TP-USE_LOCKED_TP1`.

```sh
ubxtool -g CFG-TP,7
ubxtool -z CFG-TP-TP1_ENA,1,1
```

## Antenna passband scans

On Gen9 and Gen10 receivers supporting `MON-SPAN`, enable the signals of interest first because that changes which receiver filters are in use. Verbosity 3 emits frequency and amplitude rows suitable for plotting the antenna response.

```sh
ubxtool -p MON-SPAN -v 3 |
  grep -E '^     1[[:digit:]]{9}, [[:digit:]]{1,3}' > ant.dat
```
