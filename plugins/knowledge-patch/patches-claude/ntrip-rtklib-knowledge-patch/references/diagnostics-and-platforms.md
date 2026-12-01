# Diagnostics, Output, and Platforms

## Source builds, toolchains, and platform flags

### Building upstream 2.4.2 from source

Use the full source package for builds. The Windows binary-only archive omits the build projects and source, including the core in `src/` and receiver decoders in `src/rcv/`. For a stock GCC console build, run `make` from the application's `gcc` directory and run the executable from there. [Upstream build guide](https://deepwiki.com/tomojitakasu/RTKLIB/1.2-installation-and-compilation)

```sh
make -C app/str2str/gcc
```

### Windows GUI projects and toolchain

Open `app/rtknavi/rtknavi.cbproj` or `app/rtkpost/rtkpost.cbproj` in C++Builder for the upstream VCL GUI, or select the separate `*_mkl.cbproj` project for an MKL build and configure its library paths. The 2.4.2 Windows release used C++Builder XE2, and its GUI string types are incompatible with the Turbo C++ 2006 toolchain used through 2.4.1. [Upstream RTKLIB system requirements](https://www.rtklib.com/)

### Platform and matrix library flags

Compile the upstream C library with `-DWIN32` to select Winsock and Win32 threads. The Linux/Unix build uses POSIX sockets and pthreads with that define omitted. To use an external matrix library, set `-DLAPACK` and link LAPACK/BLAS, or set `-DMKL` and link MKL. [Upstream RTKLIB system requirements](https://www.rtklib.com/)

### Constellation, observation, and trace build flags

Set these defines in the GCC makefile's `OPTS` or in `BCC_Defines` in the Windows project. `ENAGLO`, `ENAGAL`, `ENAQZS`, and `ENACMP` enable GLONASS, Galileo, QZSS, and BeiDou respectively, `NFREQ` sets the number of frequencies, `NEXOBS` allocates extra observation slots, and `TRACE` enables debug trace output. [Upstream RTKNAVI project](https://github.com/tomojitakasu/RTKLIB/blob/71db0ffa/app/rtknavi/rtknavi.cbproj#L97-L100)

```makefile
OPTS = -DENAGLO -DENAGAL -DENAQZS -DENACMP -DNFREQ=3 -DNEXOBS=3 -DTRACE
```

### Demo5 console build paths on Raspberry Pi

The 2020 tree used `app/<tool>/gcc` for individual console tools and `make` from `app` for the group build. The 2022 Pi instructions use `app/consapp/<tool>/gcc`. From the newer checkout root, build and install the two tools used by the Pi workflow:

```sh
make -C app/consapp/str2str/gcc
make -C app/consapp/rtkrcv/gcc
sudo install -m 755 app/consapp/str2str/gcc/str2str /usr/local/bin/
sudo install -m 755 app/consapp/rtkrcv/gcc/rtkrcv /usr/local/bin/
```

### Qt build paths around 2.4.3 b34

For the older Demo5 tree, run `qmake` in `app`, then `qmake` and `make` at the repository root so the shared core builds before the apps. The first `qmake` replaces the console-only `app/Makefile`. The documented Ubuntu 20.04 dependencies are `build-essential`, `libpng-dev`, `qt5-default`, and `libqt5serialport5-dev`. Install the last package if qmake reports an unknown `serialport` module.

Upstream b34's GUI rewrite left its Qt files unusable. The June 2021 Demo5 update imported a Qt port of b34 with a new build path. Some Demo5-specific options were still missing from the Qt dialogs, and RTKPLOT was only partly functional in that update.

```sh
cd app/qtapp
qmake
make
./install_qtapp
```

### IERS solid earth tide build (RTKLIB 2.4.2)

To use the IERS Conventions 2010 solid earth tide model, rebuild with `-DIERS_MODEL` and link the Fortran `DEHANTTIDEINEL` routine.

### Reproducing the benchmark's upstream versions

At the time of the benchmark, `master` selected the 2.4.2 line in both the upstream `RTKLIB` source and `RTKLIB_BIN` executables repositories. Select the `2.4.3` branch explicitly in the relevant repository to reproduce the 2.4.3 setup.

## Input, position, and ambiguity diagnostics

### Debug trace levels

In the GUI, set **Options → Output Debug Trace** to level 2 for input and setup diagnostics, then use level 3 for ambiguity-resolution details, 4 for stream diagnostics, or 5 for solution matrices. A leading `1` marks an error and a leading `2` marks a warning, so level 1 can miss the warning that explains a later error.

```sh
rnx2rtkp -k options.conf -x 2 -o solution.pos rover.obs base.obs rover.nav
```

### RTKNAVI base position initialization

Open RTK Monitor with the small square above **Start/Stop** and choose **Error/Warning** to see a repeated `initial base station position error` even if the main window reports nothing. If **RTCM Position** is selected for a raw receiver stream with no RTCM station coordinates, supply the base coordinates or use **Average of Single Position** when a standalone base solution is available.

### RTKNAVI navigation messages

If all SNR bars are gray and **Error/Warning** repeats `No common satellites`, inspect **Nav Data** in RTK Monitor for missing ephemerides. RTKNAVI can retain ephemerides when switching streams, so use the monitor to verify that the newly selected stream supplies navigation messages.

### RTKPOST base-position errors

When RTKPOST reports a base-position error, check the level-2 trace for a file-open warning naming a missing rover observation file. If the base position comes from the RINEX header, check `APPROX POSITION XYZ` for all zeros, which RTKCONV can write when the original log lacks navigation messages.

### RTKPOST input mismatches at Q=0

If processing runs through the data with `Q=0` throughout, an `age of differential` warning can identify rover and base observations that do not overlap in time. A `no common satellites` trace entry can indicate that the navigation file does not cover the observations.

### RTKPOST float with large startup outliers

If `Q=2` persists and the trace shows very large outliers across all satellites starting at the first epoch, check whether the configured base coordinates came from a different station or recording.

### Demo5 chi-square warning

In the Demo5 build described, a single-point chi-square residual failure is a warning and can still produce a position. Treat that position as potentially low quality and inspect the raw observations.

### Isolating conversion problems in upstream 2.4.3 b33

If the b33 solution has few fixes on older single-frequency UBX data, rerun with RINEX converted by upstream 2.4.2 p13 while keeping the b33 solver and settings. The benchmark restored many fixes with that substitution and identified possible loss of cycle-slip flags during b33 conversion as an unconfirmed cause.

### Diagnosing float transitions in RTKPLOT

Compare the satellite-count and AR-ratio plots in RTKPLOT’s **Nsat** view. If the ratio drops as the satellite count rises, try a longer AR lock count to let new phase-bias estimates settle, or shorten the delay if frequent cycle slips or sparse coverage leave too few satellites eligible for fixing.

## Plotting observations, residuals, maps, and visibility

### Checking converted observations in RTKPLOT

Open **Plot** from RTKCONV and check both the base and rover output. In the observation view, green means dual-frequency data, yellow means single-frequency data, and red ticks mark cycle slips. If every satellite is gray, check for missing navigation output. A few gray rows can indicate satellites below the elevation mask.

### RTKPLOT multipath inputs

The L1/L2 multipath plot needs observations on both bands. Plotting against elevation also requires valid navigation data for the observation epochs.

### Demo5 L5 signal strength

In the Demo5 build described, selected S1C and S5Q observations are available at `snr[0]` and `snr[2]` respectively in quarter-dB-Hz units. Enable the third band, labeled **L5/E5a** in most Demo5 dialogs and **L3** in that RTKCONV build.

```c
double s5q_dbhz = rtk->ssat[sat - 1].snr[2] * 0.25;
```

### Directional elevation masks

The azimuth-dependent elevation-mask pattern is specific to RTKPLOT. In RTKPOST, use an SNR mask when weak signals from partial obstructions need to be excluded from the solution.

### RTKPLOT residuals and NMEA inputs (RTKLIB 2.4.1)

Enable **Output Solution Status → Residuals** before plotting L1, L2, or L5 residuals. Red carrier-phase markers indicate slips and gray markers indicate unresolved half cycles, and NMEA solution files need both GPRMC and GPGGA sentences.

### RTKPLOT map calibration and observation QC (RTKLIB 2.4.1)

For a custom ground-track background, load a north-up JPEG and set its center latitude and longitude and X/Y scales under **Edit → Map Image**. **Save Tag** writes `<image>.tag` for automatic reuse, and **Edit → Obs Data QC** runs the configured QC tool (TEQC by default), which must be on the command search path or in the RTKLIB executable directory.

### TLE visibility analysis in RTKPLOT (RTKLIB 2.4.2)

In **Options**, load a two- or three-line element file as **TLE Data**, load the **Sat No** mapping file such as `data/TLE_GNSS_SATNO.txt`, and set **Receiver Position** to **Lat/Lon/Hgt**. Then use **File → Visibility Analysis** with a GPS-time window and interval to predict visibility, or use the same TLE data and fixed receiver position for skyplots when RINEX navigation is unavailable.

### POS2KML filtering and time stamps (RTKLIB 2.4.1)

Use `-q` to keep one solution quality (`0` keeps all) and `-i` to thin the track in seconds (`0` keeps all epochs). `-a` includes altitude, `-ag` requests geodetic altitude, `-tg` and `-tu` select GPST and UTC timestamps, and `-f` takes north, east, and height offsets in metres.

```sh
pos2kml -q 1 -i 5 -ag -tu -f 1 0 0 -o fixed.kml rover.pos
```

## Solution formats, covariance, and status records

### Solution file headers and covariance (RTKLIB 2.4.1)

Keep the `%` field indicator line when editing a `.pos` file since RTKLIB uses it to detect the record format and time system. Reconstruct covariance by squaring `sdn`, `sde`, and `sdu` for the diagonal and using `s × abs(s)` for each `sdne`, `sdeu`, and `sdun` off-diagonal entry.

### Solution status state records (RTKLIB 2.4.1)

In the 2.4.1 status file, `$POS` reports float then fixed XYZ in ECEF metres, and `$VELACC` reports float then fixed east/north/up velocity and acceleration. `$ION` carries per-satellite float and fixed vertical L1 delay differences, `$TROP` carries float and fixed zenith delays by receiver (`1` rover, `2` base), and `$HWBIAS` carries float and fixed GLONASS receiver bias coefficients in m/MHz by frequency.

```text
$POS,week,tow,stat,x,y,z,xf,yf,zf
$VELACC,week,tow,stat,ve,vn,vu,ae,an,au,vef,vnf,vuf,aef,anf,auf
$ION,week,tow,stat,sat,az,el,ion,ionf
$TROP,week,tow,stat,rcv,ztd,ztdf
$HWBIAS,week,tow,stat,frq,bias,biasf
```

### Solution status residual records (RTKLIB 2.4.1)

The stock 2.4.1 `$SAT` layout places pseudorange residual `resp` before carrier-phase residual `resc`, both in metres, and ends at the outlier rejection count `rejc`. Its `fix` flags are `0` no data, `1` float, `2` fixed, and `3` hold, and `slip` uses masks `1` for a slip and `2` for parity unknown.

```text
$SAT,week,tow,sat,frq,az,el,resp,resc,vsat,snr,fix,slip,lock,outc,slipc,rejc
```

### Demo5: Ambiguity diagnostics in the status file

Set `out-outstat=residual` to inspect per-satellite `$SAT` records. The `fix` field distinguishes no data (`0`), a satellite outside the AR set (`1`), a satellite in the AR set (`2`), and a satellite in the hold set (`3`). The Demo5 format documents four trailing fields in order `icbias`, `bias`, `bias_var`, and `lambda`, for GLONASS inter-channel bias, phase bias, phase bias variance, and wavelength.

### Stock receiver clock status record (RTKLIB 2.4.2)

Appendix B.3 documents a receiver ID before the clock fields in the stock `$CLK` record, with `1` for rover and `2` for base. It lists `clk1` and `clk2` as GPS and GLONASS clock biases in nanoseconds and reserves `clk3` and `clk4`.

```text
$CLK,week,tow,stat,rcv,clk1,clk2,clk3,clk4
```

### Receiver clock estimates from RTKPOST

For Demo5 RTK/PPK, enable **Residuals** in the Output tab and read `$CLK,week,tow,stat,clk1,clk2,clk3,clk4,cmn_bias` in the `.pos.stat` file. The four clock fields are the GPS receiver clock bias and the GLONASS, Galileo, and BeiDou biases relative to GPS, all in nanoseconds. `cmn_bias` is the common phase bias removed from the states.
