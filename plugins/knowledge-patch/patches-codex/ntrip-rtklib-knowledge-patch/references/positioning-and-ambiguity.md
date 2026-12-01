# Positioning and Ambiguity Resolution

## Positioning modes, dynamics, and processing direction

### Single, moving-baseline, and fixed modes

Upstream 2.4.2 **Single** uses code measurements without carrier smoothing, and **Moving-Baseline** uses a single-point solution to estimate the base position. Select **Fixed** or **PPP-Fixed** for RTK or PPP residual analysis, respectively. [Positioning modes](https://wiki.openstreetmap.org/wiki/RTKLIB#Real-time_and_post-processing_modes)

### Legacy processing option limits (RTKLIB 2.4.1)

The manual limits rover dynamics to DGPS/DGNSS and Kinematic, estimated STEC to DGPS/DGNSS, Kinematic, and Static, and backward or combined filtering to RTKPOST. It marks L6 and QZSS LEX as reserved, Galileo and Compass as unavailable in the positioning selector, and the Doppler error and ocean-loading settings as inactive.

### Moving-base baseline constraint (Configuration guide)

In the builds covered by the configuration guide, turn off rover dynamics for `movingbase`. If the antennas maintain a fixed separation, set `pos2-baselen` to that distance in metres and `pos2-basesig` to its standard deviation in metres.

```ini
pos1-posmode=movingbase
pos1-dynamics=off
pos2-baselen=1.0
pos2-basesig=0.01
```

### Rover acceleration settings (Configuration guide)

With `pos1-dynamics=on`, set `stats-prnaccelh` and `stats-prnaccelv` to the horizontal and vertical acceleration standard deviations, respectively. Estimate them from an acceleration plot in RTKPLOT using representative rover data that includes antenna vibration and bumps.

### Static-start positioning (Demo5)

Set `pos1-posmode=static-start` when the rover starts stationary and will move after the first fix. Demo5 assumes a stationary rover while acquiring that fix, then switches to kinematic positioning.

### Combined filtering, phase states, and validation

**Demo5.** In RTKPOST, **Combined** resets the phase bias states before the backward pass. **Combined – no phase reset** carries the states into the backward pass to avoid reconvergence. If the two passes both produce fixed solutions but disagree beyond the validation tolerance, the merged epoch is reported as float.

**Configuration guide.** In the older Demo5 builds described by the configuration guide, `pos1-soltype=combined` uses `pos2-armode` to decide how to initialize the backward pass. `continuous` carries over the phase-bias states and `fix-and-hold` resets them.

The benchmarked builds compared positions against a four-standard-deviation discrepancy threshold at epochs with fixes in both directions. An epoch fixed in only one direction bypasses this check, so a combined fix can come from a single pass.

### Matched real-time solution setting (RTKLIB 2.4.2)

Leave `pos2-syncsol=off` in 2.4.2. The matched-epoch mode is unimplemented in this release, so normal real-time output uses the rover epoch and extrapolates delayed base or correction data.

### Base interpolation and static output

**Configuration guide.** Set `misc-timeinterp=on` to interpolate base observations in post-processing when the base sampling interval is longer than the rover's.

**Configuration guide.** `out-solstatic=single` emits one position for a static run, while `out-solstatic=all` emits positions by epoch. The guide confirms the single-position setting for both forward and combined processing in Demo5 b31a.

**RTKLIB 2.4.1.** With RTKPOST base interpolation enabled, 2.4.1 linearly interpolates to the rover epoch before forming double differences. With interpolation off it uses the nearest base epoch, and with single-result output in Static or PPP-Static the output timestamp is the first processing epoch.

## Frequency selection, masks, and measurement weighting

### Galileo frequency selection across Demo5 builds

**Demo5.** Demo5 uses `pos1-frequency=l1+l2/e5b` for Galileo E1 and E5b and `pos1-frequency=l1+l2/e5b+l5/e5a` to add E5a.

**Configuration guide.** In the Demo5 b33 builds described in the configuration guide, `pos1-frequency=l1+l2` includes Galileo E5b in the L2 solution when Galileo is enabled.

### Scalar SNR mask and satellite overrides (RTKLIB 2.4.1)

In 2.4.1, `pos1-snrmask` is a single threshold in dB-Hz. In the space-separated `pos1-exclsats` list, a bare PRN excludes the satellite and a leading `+` forces inclusion even when it is marked unhealthy.

```ini
pos1-snrmask=35
pos1-exclsats=12 +R05
```

### Stock SNR mask keys (RTKLIB 2.4.2)

The stock 2.4.2 configuration spells the rover and base enable keys with underscores and supports a separate L5 threshold list. For L5 observations, a constant rover threshold of 30 dB-Hz across the nine elevation points can be set as follows.

```ini
pos1-snrmask_r=on
pos1-snrmask_b=off
pos1-snrmask_L5=30,30,30,30,30,30,30,30,30
```

### Rover and base SNR masks (Configuration guide)

`pos1-snrmask-r` and `pos1-snrmask-b` enable the elevation-dependent signal thresholds separately for rover and base. Supply nine comma-separated thresholds per band and set both `pos1-snrmask_L1` and `pos1-snrmask_L2` for the two-band configuration below.

```ini
pos1-snrmask-r=on
pos1-snrmask-b=off
pos1-snrmask_L1=35,35,35,35,35,35,35,35,35
pos1-snrmask_L2=35,35,35,35,35,35,35,35,35
```

### Directional elevation masks

The azimuth-dependent elevation-mask pattern is specific to RTKPLOT. In RTKPOST, use an SNR mask when weak signals from partial obstructions need to be excluded from the solution.

### Per-frequency code weighting (Demo5)

Use `stats-eratio1`, `stats-eratio2`, and `stats-eratio5` for the code-to-carrier-phase standard deviation ratios on L1, L2, and L5, respectively. Increasing a ratio gives the code measurements on that band less weight.

### SNR and receiver-reported uncertainty weighting

**Demo5.** `stats-errsnr` sets the SNR-dependent error term, with `stats-snrmax` setting its reference SNR. `stats-errrcv` enables the receiver-reported uncertainty term for UBX observations when set above zero. To preserve the receiver standard deviations in otherwise unused RINEX fields during conversion, pass `-RCVSTDS` to the UBX decoder.

```sh
convbin -r ubx -ro -RCVSTDS rover.ubx
```

**Configuration guide.** In the builds with `pos2-rcvstds`, set `pos2-rcvstds=on` to include receiver-reported pseudorange and carrier-phase uncertainties for UBX observations. This weighting is applied in addition to the elevation-dependent term.

### Code and phase innovation rejection

**Demo5.** Demo5 uses `pos2-rejcode` for code innovations and `pos2-rejionno` for carrier-phase innovations, both in metres. The documented defaults are `10` and `2`, respectively. A tighter phase threshold can catch unflagged cycle slips and can also reject valid measurements on noisy data.

```ini
pos2-rejcode=10
pos2-rejionno=2
```

**Configuration guide.** The older behavior described in the guide uses `pos2-rejionno` as a common pre-fit residual limit in metres for code and phase. In the guide's Demo5 b33-era behavior, phase uses the configured value directly and code uses that value multiplied by the code-to-phase error ratio.

### Doppler cycle-slip threshold (Demo5)

`pos2-dopthres` checks the discrepancy between Doppler and the carrier-phase change between epochs, in Hz. The default `0` disables this check. `pos2-slipthres` separately sets the geometry-free phase-change threshold in metres.

### RAIM fault detection and exclusion

**Configuration guide.** `pos1-posopt5=on` enables **RAIM FDE**, which can exclude a satellite when its residual indicates a large error.

**RTKLIB 2.4.2.** After a failed single-point chi-squared check, RAIM FDE retries the fit with each visible satellite omitted in turn and selects the valid fit with the smallest normalized residuals. The procedure requires at least six visible satellites and can isolate a single faulty measurement.

## Ambiguity admission, fixing, and hold feedback

### AR lock-count compatibility

Older RTKLIB builds could admit newly tracked satellites to integer ambiguity resolution immediately even with a nonzero `pos2-arlockcnt` because the lock counter was unsigned. The signed-counter fix is available in the `arlockcnt` and `demo1` branches and was reported in upstream 2.4.3 b17.

### AR lock count and elevation mask

`pos2-arlockcnt` counts observation epochs, so `150` corresponds to about 30 seconds at 5 Hz. The separate `pos2-arelmask` sets the minimum elevation in degrees for integer fixing, and both settings default to `0` in the builds discussed.

```ini
pos2-arlockcnt=150
pos2-arelmask=15
```

### Adaptive admission and upstream fixed delays

**Demo5.** `pos2-arfilter=on` delays integer fixing for a new or reacquired satellite when adding it significantly degrades the AR ratio. It can be used with the epoch delay in `pos2-arlockcnt`.

The benchmark's upstream builds, 2.4.2 p13 and 2.4.3 b33, lack Demo5 b33b2's adaptive `pos2-arfilter`. Use the fixed epoch delay `pos2-arlockcnt` for newly tracked satellites in those builds, as in the benchmark's `pos2-arlockcnt=10` setting.

### Satellite-count-dependent AR threshold (Demo5)

Set `pos2-arthresmin` and `pos2-arthresmax` to bound the ratio threshold. Demo5 uses `pos2-arthres` at eight satellite pairs, reduces the threshold with more pairs, and raises it with fewer. Set all three values equal for a fixed threshold.

```ini
pos2-arthres=3.0
pos2-arthresmin=1.5
pos2-arthresmax=10.0
```

### Satellite counts for fixing, holding, and exclusion (Demo5)

`pos2-minfixsats` and `pos2-minholdsats` require at least four and five satellites by default, respectively. At `pos2-mindropsats` satellites or more, Demo5 can test excluding one satellite at a time from the AR set, rotating the candidate across epochs and keeping it out if the ratio improves sufficiently. The default for `pos2-mindropsats` is `10`.

### Demo5 conditions for fixing and holding

`pos2-arthres1` sets the maximum position variance for attempting a fix, and `pos2-arminfix` sets how many consecutive fixed epochs are required before hold. The following uses the example variance threshold of `0.004` and a 20-second hold delay at 5 Hz.

```ini
pos2-arthres1=0.004
pos2-arminfix=100
```

### Zero AR ratio (Configuration guide)

An AR ratio of `0` in the Demo5 output indicates that the ratio was never computed for that epoch. If zeros persist during startup, check whether the position variance is still above the fixing threshold.

### Hold elevation and ambiguity outages (Configuration guide)

`pos2-elmaskhold` is the minimum elevation in degrees for applying hold feedback. `pos2-aroutcnt` controls the ambiguity reset after consecutive missing observations in epochs, while `pos2-maxage` bounds the rover–base observation time difference in seconds.

### Legacy ambiguity and rejection defaults (RTKLIB 2.4.1)

The 2.4.1 manual gives `10` for the minimum fix count before hold, `5` for the outage reset count, and `0.05` m for the geometry-free cycle-slip threshold. The defaults for maximum differential age, GDOP rejection, and innovation rejection are `30` s, `30`, and `30` m, respectively.

```ini
pos2-arminfix=10
pos2-aroutcnt=5
pos2-slipthres=0.05
pos2-maxage=30
pos2-rejgdop=30
pos2-rejionno=30
```

### Confidence after ambiguity hold

Once hold engages, repeated feedback toward the chosen integers can sustain a false fix and inflate both the AR ratio and the fraction of fixed epochs. Reprocess the same data in Continuous mode to check how the fix behaves with hold feedback disabled.

### Demo5 hold feedback strength and default changes

Fix-and-Bump was a single-epoch experiment, and Demo5 b26b added `pos2-varholdamb` to tune repeated hold updates. The default in that release was `0.001`, with larger values such as `1.0` weakening feedback and making it easier to release a false fix.

```ini
pos2-varholdamb=1.0
```

**Demo5.** The August 2024 Demo5 manual gives `0.1` as the default for `pos2-varholdamb`.

### Early Demo5 ambiguity controls in the GUI

The initial Demo5 port to 2.4.3 b18 exposed Static-start and GLONASS Fix-and-Hold in RTKNAVI, while the new AR controls still used defaults from `rtkcmn.c`. A later Demo5 update exposed `minfixsats`, `minholdsats`, `arthres1`, and ARFilter in both RTKNAVI and RTKPOST.

## GLONASS ambiguity and receiver bias handling

### GLONASS in the float filter

For GPS plus GLONASS, this configuration retains GLONASS observations in the float filter while restricting integer fixing to GPS. GLONASS AR mode `2` is the calibration mode for the FDMA inter-channel biases that can otherwise interfere with fixing GLONASS ambiguities.

```ini
pos1-navsys=5
pos2-gloarmode=off
```

### GLONASS Auto Cal acquisition, calibration, and diagnosis

**Configuration guide.** Demo5 can include GLONASS ambiguities during initial acquisition with `pos2-gloarmode=autocal`. The guide reports that the upstream 2.4.3 build defines `pos2-arthres2` through `pos2-arthres4` and leaves those fields unused.

**Demo5.** With `pos2-gloarmode=autocal`, set `pos2-arthres2` to the relative GLONASS hardware bias in metres per frequency slot. `pos2-arthres3` sets its initial variance and `pos2-arthres4` its process noise. Smaller values give more weight to a known starting bias. This example uses a known zero relative bias.

```ini
pos2-gloarmode=autocal
pos2-arthres2=0.0
pos2-arthres3=1e-9
pos2-arthres4=1e-5
```

For mixed receiver types, check the configured inter-channel hardware bias if GLONASS **Auto Cal** fails to fix ambiguities. GLONASS **Fix-and-Hold** can be used for a mixed pair when the bias is unknown.

### GLONASS bias calibration during hold (Demo5)

With `pos2-armode=fix-and-hold` and `pos2-gloarmode=fix-and-hold`, GLONASS integer fixing waits for bias calibration, which begins after the first GPS hold. `pos2-gainholdamb` controls the GLONASS inter-channel bias calibration gain and defaults to `0.01`.

## Station coordinates and antenna corrections

### Base position averaging limit (Demo5)

For `ant2-postype=single`, set `ant2-maxaveep` to cap the number of standalone base positions used in the average. Setting it to `1` keeps the base coordinates from moving as the relative filter converges.

```ini
ant2-postype=single
ant2-maxaveep=1
```

### Base coordinates from a station position file

The RTKRCV configuration guide lists `ant2-postype=posfile` for taking base coordinates from a station position file.

**RTKLIB 2.4.1.** For `ant2-postype=posfile`, the manual describes using the first four characters of the rover observation filename as the station ID. Set `file-staposfile` to a SINEX file or a text table with latitude, longitude, ellipsoidal height in metres, station ID, and station name, with `%` introducing comment lines.

```text
60.1700 24.9400 42.5 TST1 Test station
```

### Antenna phase-center correction switches (Configuration guide)

`pos1-posopt1=on` enables satellite phase-center corrections for PPP and requires a satellite antenna calibration file. `pos1-posopt2=on` enables receiver phase-center corrections and requires receiver calibrations matching the configured antenna types.

### RTKPOST antenna type and offsets

Set **Antenna Type** to `*` to import the antenna type and offsets together from the RINEX observation header. To configure them manually, select the antenna type and enter **Delta-E/N/U** in metres, with vertical height in **U**.

### RTKNAVI antenna metadata from RTCM (RTKLIB 2.4.1)

Set the rover or base antenna type to `*` to use antenna type and offset metadata from RTCM in RTKNAVI. Manual offsets, when used, are the antenna reference point's east, north, and up displacement from the marker in metres.

```ini
ant2-anttype=*
```

### Antenna calibration grids

Use azimuth-independent ANTEX corrections (`NOAZI`) for the 2.4.2-era reader. The ANTEX and NGS PCV readers use a fixed 5° angular step for antenna phase-center variations. [Calibration limits](https://wiki.openstreetmap.org/wiki/RTKLIB#Missing_features)

## PPP, SSR, atmospheric models, and tides

### SSR orbit reference point (Configuration guide)

For broadcast ephemeris with SSR corrections, select `EPHOPT_SSRAPC` for antenna phase center products or `EPHOPT_SSRCOM` for center of mass products.

```c
prcopt_t opt = prcopt_default;
opt.sateph = EPHOPT_SSRCOM;
```

### SBAS model selection (Configuration guide)

The documented RTKLIB fork exposes separate choices for SBAS orbit and clock corrections, ionospheric grid corrections, and the SBAS troposphere model.

```c
prcopt_t opt = prcopt_default;
opt.sateph = EPHOPT_SBAS;
opt.ionoopt = IONOOPT_SBAS;
opt.tropopt = TROPOPT_SBAS;
```

### Additional ionospheric model choices (Configuration guide)

The documented fork provides `IONOOPT_QZS` for the QZSS broadcast ionosphere model and documents `IONOOPT_IFLC` for an L1/L2 or L1/L5 ionosphere-free combination.

### Real-time SSR and offline ionospheric grids (RTKLIB 2.4.1)

In 2.4.1, apply `pos1-sateph=brdc+ssrapc` or `brdc+ssrcom` in RTKNAVI with a real-time correction stream. For offline IONEX, select `pos1-ionoopt=ionex-tec` and put the grid in an RTKPOST auxiliary input field, since the separate **Files → Ionosphere Data File** control is reserved.

### Recorded SSR in RTKPOST (RTKLIB 2.4.2)

Add a recorded RTCM 3 SSR stream to an auxiliary input field alongside the broadcast navigation file. Use `.rtcm3` or `.RTCM3` for format detection and select `pos1-sateph=brdc+ssrapc` for an antenna phase center product or `pos1-sateph=brdc+ssrcom` for a center of mass product.

### Ionosphere correction modes (RTKLIB 2.4.2)

Set `pos1-ionoopt=qzs-brdc` to use the QZSS broadcast model. The `dual-freq` option applies the ionosphere-free combination in Single and PPP modes using L1/L2 for GPS, GLONASS, and QZSS and L1/L5 for Galileo.

### IONEX and ANTEX files in RTKPOST

For single-frequency processing with an external TEC map, choose **IONEX TEC** for ionosphere correction in **Setting1**, then select the map in **Files**. Load the ANTEX calibration file in **Files** as well when applying antenna corrections and use the calibration identified in the RINEX clock header when specified.

### RTKPOST tide loading files (RTKLIB 2.4.2)

Select **Solid/OTL** for earth-tide correction to add ocean loading and pole tides in post-processing. Set `file-blqfile` to a BLQ file whose station matches the input RINEX marker name and `file-eopfile` to an IGS ERP version 2 file for pole tides.

```ini
file-blqfile=stations.blq
file-eopfile=earth.erp
```

### PPP phase windup and eclipse handling (RTKLIB 2.4.2)

Use `pos1-posopt3` for phase windup correction and `pos1-posopt4` to exclude eclipsing GPS Block IIA satellites. Both switches apply to the PPP modes.

```ini
pos1-posopt3=on
pos1-posopt4=on
```

### Experimental PPP ambiguity resolution (RTKLIB 2.4.2)

In RTKPOST, select **Setting 2 → Integer Ambiguity Resolution → PPP-AR** in a PPP mode. The experimental implementation uses CNES wide-lane fractional cycle biases and integer recovery clocks, with **Min Confidence to Fix Amb.** and **Max FCB to Fix Amb.** controlling validation.

### PPP day-boundary clock correction (Demo5)

Set `pos1-posopt6=on` to enable **DBCorr** for satellite clock jumps across day boundaries in PPP.
