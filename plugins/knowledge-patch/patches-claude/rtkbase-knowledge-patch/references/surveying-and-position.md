# Surveying and Reference Position

## Permanent-base surveying and live position

### Surveying a permanent base

With the antenna in its final location, use RTKBase to log 12 or 24 hours of raw observations. Convert the zipped UBX archive to RINEX from **Logs**, submit the RINEX file to a PPP service, and use the returned coordinates as the fixed base position.

### Live position on Status

Leave **Status** open for several hours to let the RTKLIB static PPP estimate converge. Computation continues for 15 minutes after you leave the page, and the map shows the live estimate as a blue arrow and the fixed base coordinates as crosshairs.

## Raw archives and RINEX conversion

### Raw files and archive retention

The supplied `[local_storage]` defaults are `datadir=$BASEDIR/data`, `file_rotate_time='24'` hours, `file_overlap_time='0'` seconds, and `archive_rotate='60'` days. Enable and start `rtkbase_archive.timer` to compress the previous day's data at 04:00 and clean old archives, with oldest-first deletion when free space drops below `min_free_space='500'` MB.

### Logs in a custom data directory (since 2.7.0)

The web interface's **Logs** page now uses the configured path when the data directory is customized.

### File types on the Logs page (since 2.7.0)

The **Type** column now shows a file type for `.sbf` logs and labels `.obs` and `.2?o` observation files as RINEX.

### Galileo in the NRCAN RINEX preset (since 2.7.0)

RINEX conversion with the NRCAN preset now includes Galileo observations.

### RTCM-Pi raw capture

Capture the raw UBX stream from `ttyAMA1` for surveying while keeping the corrections port available. The RTCM-Pi conversion uses a 30-second RINEX observation interval.

```bash
timeout 24h str2str -in serial://ttyAMA1:57600:8:n:1:off -out survey.ubx
convbin -od -os -oi -ot -ti 30 survey.ubx
```

## ELT_RTKBase coordinates and PPP

### ELT_RTKBase coordinate entry and fallback

Enter `0.00 0.00 0.00` in **Settings → Main service → Options → Base coordinates** to average the receiver’s autonomous solution for about one minute. Any other triplet requests a fixed position, and if the receiver rejects a position more than 50 m from its estimate, the fork falls back to the autonomous average and shows an orange **Main service** indicator. [Coordinate guide](https://gnss.store/blogs/elt-rtk-base#article_1000307425612)

### Built-in PPP in ELT_RTKBase

The built-in PPP solution requires at least 10 satellites with a signal level of 33 or higher. After a day, use the copy control on **Status** and paste the coordinates into **Base coordinates**. [Status page guide](https://gnss.store/blogs/elt-rtk-base#article_1000306639180) · [Coordinate guide](https://gnss.store/blogs/elt-rtk-base#article_1000307425612)

### Effects of saving base coordinates

Saving base coordinates in ELT_RTKBase stops all services and restarts **Main service** only if it was running, so start any other services you need again. Changes to base coordinates or other main-service settings reset PPP convergence. [Coordinate guide](https://gnss.store/blogs/elt-rtk-base#article_1000307425612) · [Service behavior](https://gnss.store/blogs/elt-rtk-base#article_1000307458380)

### Full-day RTCM3 archives in ELT_RTKBase

Keep **Main service** and **File Service** running for one complete UTC day to collect a single continuous RTCM3 log. In **Logs**, click the pencil next to that day’s ZIP archive, select the **Nrcan** or **Ign** preset for your processing service, and click **Create RINEX file**. [External processing guide](https://gnss.store/blogs/elt-rtk-base#article_1000307491148)

## External PPP processing

### Final orbits in CSRS-PPP

Submit the observation file as **Static** in **ITRF** and open the emailed **Summary** for the ITRF2020 coordinates. When final orbit products are required, use observations more than 15 days old and verify **Final** under **Orbits and Clocks Used** in the report. [External processing guide](https://gnss.store/blogs/elt-rtk-base#article_1000307491148)

## Windows survey utilities

### WinRtkBaseUtils survey modes

Run `RTK.bat` with a nearby correction source’s NTRIP v1 address, port, mountpoint, and credentials, or run `HAS.bat` on a supported receiver for a survey without an NTRIP source. Both ask for the receiver address, port, and measurement duration, save the inputs in `Ini.cmd`, and copy the result to the clipboard and restore base mode on success. Press `Q` to end the measurement early. [Windows utility guide](https://gnss.store/blogs/elt-rtk-base#article_1000307458380)

### WinRtkBaseUtils service and recovery

Enable **Rtcm tcp service** for the survey and disable it afterward because it exposes receiver configuration over TCP. Use separate working directories for concurrent surveys, and rerun receiver configuration if either script fails. [Windows utility guide](https://gnss.store/blogs/elt-rtk-base#article_1000307458380)

## RTK Firmware logging and fixed coordinates

### Onboard UBX logging for PPP

In RTK Firmware, select **GNSS Config → Message Rates → NMEAx5 + RXMx2** or press `2` then `8` in the serial menu to enable the PPP logging preset. Save and leave the unit in **Rover** mode with a 1–32 GB FAT16 or FAT32 microSD card inserted to record a `.ubx` file. [Permanent-base firmware guide](https://docs.sparkfun.com/SparkFun_RTK_Firmware/permanent_base/#creating-a-permanent-base)

### Fixed ECEF coordinates in RTK Firmware

Select **Fixed** and **ECEF Coordinates** in the Wi-Fi configuration, or press `3` then `1` in the serial menu for **Fixed/Static Position**, and enter the Cartesian X, Y, and Z values from the PPP summary in metres. Save, power-cycle the unit, and use **Setup** to enter **Base** mode. [Permanent-base firmware guide](https://docs.sparkfun.com/SparkFun_RTK_Firmware/permanent_base/#creating-a-permanent-base)
