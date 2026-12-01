# Client Programming

## Connections and watch policies

### Socket startup and cached polling

A socket starts with a `VERSION` banner. `WATCH` returns `DEVICES` followed by the effective `WATCH` policy. A later `DEVICE` notification can identify the driver once the daemon synchronizes with the receiver, before the receiver has a fix. An unrestricted watch also picks up devices added by hotplug.

For cached polling, enable watching with `?WATCH={"enable":true};` and omit `json:true`. Once the daemon has had time to collect reports, send `?POLL;` to fetch its cached readings.

### C watch flags and device selection

`gps_stream()` can update an existing watch. `WATCH_ENABLE` alone defaults to JSON, `WATCH_RARE` requests hex-encoded binary packets, and `WATCH_RAW` requests literal binary. `WATCH_NMEA` requests generated NMEA for binary devices, and `WATCH_SCALED` asks for scaled AIS or subframe values.

```c
gps_stream(&session, WATCH_ENABLE | WATCH_JSON | WATCH_DEVICE, "/dev/ttyUSB0");
```

### Explicit command replies

Use `gps_stream()` for watch changes. When using `gps_send()` for an explicit protocol command, identify the reply by class because streaming reports can arrive first. In C, `VERSION`, `DEVICELIST`, `RTCM2`, `RTCM3`, `SUBFRAME`, `AIS`, `GST` and `ERROR` may share union storage, so copy needed fields before another report can overwrite them.

## Reading and retaining reports

### C read results and report freshness

`gps_read(&session, NULL, 0)` returns a byte count on success, `0` when no data is available, and `-1` on failure. Clear `errno` before the read if you need to distinguish a system read error, which sets it, from socket closure or an unavailable shared-memory segment, which can leave it clear.

For JSON, a read may receive a fragment or several complete reports. libgps retains fragments for the next read and sets `PACKET_SET` when it decodes a complete report. The session accumulates values and validity bits, so clear `session.set` before a read when tracking updates and use report timestamps to check freshness. Check floating-point values with `isfinite()`.

### Wait timeouts and stream consumption

`gps_waiting()` takes a timeout in microseconds. In socket mode it clears `errno` on entry, so `false` with a clear `errno` indicates a timeout. `gps_mainloop(&session, timeout_us, hook)` calls the hook with the session as reports arrive and returns `-1` on timeout.

Allow at least two receiver cycles for the wait timeout, and service the stream more often than one cycle to avoid backlog and eventual disconnect. C reads can merge several AIS reports into the same session storage, so consume individual wire reports when every AIS message matters.

### Raw buffers and application-managed I/O

Pass a buffer and its size to `gps_read()` to inspect daemon data, or call `gps_data()` for the library's client buffer. With `WATCH_RAW`, treat the data as bytes since a NUL terminator may be absent. If the application owns the socket, frame the JSON before passing it to `gps_unpack(buffer, &session)`.

### C++ session ownership

`gpsmm` opens the connection on construction and closes it on destruction. `gpsmm::read()` returns a pointer to the session's reused `gps_data_t` on success. Copy values that must survive a later read or destruction of the wrapper.

### Python read status and report access

`session.read()` returns `0` while reading succeeds and a nonzero status at termination. `session.response` holds text and `session.bresponse` holds bytes. For a JSON response, `session.data` exposes decoded fields by key or attribute, with `session.data["class"]` identifying the type. Iterating over the session uses `read()` and yields reports.

```python
import gps

session = gps.gps(host="localhost", port="2947")
try:
    session.stream(flags=gps.WATCH_ENABLE | gps.WATCH_JSON)
    while session.read() == 0:
        if hasattr(session, "data") and session.data["class"] == "TPV":
            print(session.data)
finally:
    session.close()
```

### Client API version checks

Use `GPSD_API_MAJOR_VERSION` and `GPSD_API_MINOR_VERSION` from `gps.h` to guard the interfaces a client supports. When porting pre-5 examples, use caller-owned storage with `gps_open(host, port, &session)` and the current `read()` interface in place of `poll()`. Link C clients with `-lgps` and add `-lm` where required.

## Local exports

### Shared-memory snapshots

Open the local export with `gps_open(GPSD_SHARED_MEMORY, NULL, &session)` and use a direct read loop. A successful snapshot returns `sizeof(struct gps_data_t)`, has `gps_fd == -1` and asserts `PACKET_SET`, so inspect field bits and timestamps for updates. The daemon writes the latest snapshot from whichever device reported. Use socket export for device filtering, activation notifications, raw traffic or Python.

Set `GPSD_SHM_KEY` in the test daemon and its clients to isolate their shared-memory segment from production.

### D-Bus position reports

Subscribe to member `fix` on interface `org.gpsd` at object path `/org/gpsd`. The D-Bus export emits the signal on position reports from attached devices.

The `fix` signal starts with Unix time (double) and mode (int32), followed by doubles for time uncertainty, latitude, longitude, horizontal uncertainty, MSL altitude, altitude uncertainty, true course, course uncertainty, speed, speed uncertainty, climb and climb uncertainty, in that order. The last field is the device name (string).

## Command-line clients

### Command-line endpoint syntax

The shared positional argument is `server[:port[:device]]`. A double colon keeps the default port `2947` when selecting a device, while IPv6 literals take brackets before port and device suffixes.

```sh
cgps localhost::/dev/ttyS1
cgps '[2001:db8::1]:2317:/dev/ttyS5'
```

### Command-line unit precedence

Clients that honor unit preferences check the command line, then `GPSD_UNITS` (`i` or `imperial`, `m` or `metric`, `n` or `nautical`), `LC_MEASUREMENT`, and `LANG`. Locale values `C`, `POSIX`, and those beginning with `en_US` select imperial units. The fallback is metric.
