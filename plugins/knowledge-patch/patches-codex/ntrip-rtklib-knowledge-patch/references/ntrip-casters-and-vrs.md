# NTRIP Protocol, Casters, and VRS

## NTRIP revisions and sourcetable interpretation

### Rev1 compatibility for rover clients and base uploads

A Rev2 rover client should also accept a Rev1 `ICY 200 OK` reply, which can carry RTCM immediately after the status line's CRLF. Use a Rev1 listener for upstream RTKLIB clients, and configure base uploads by revision since Rev1 uses `SOURCE` with `Source-Agent` and Rev2 uses `POST`.

### Rev1 sourcetable replies

Request `GET /` with the appropriate HTTP version to fetch the table. On Rev1 a bad mountpoint request can also return `SOURCETABLE 200 OK` with a table ending in `ENDSOURCETABLE`, then close the connection.

### GGA and authentication flags in STR records

The two fields immediately after longitude give the NMEA requirement (`1` requires GGA) and solution type (`0` single base, `1` network). The authentication field after compression/encryption is `N` for none, `B` for Basic, or `D` for Digest.

```text
STR;VRS_RTCM3;VRS;RTCM 3;;2;GPS+GLO;Example;DE;0.00;0.00;1;1;Caster;none;B;N;9600;
```

### NTRIP sourcetable browser (RTKLIB 2.4.1)

In `srctblbrows.exe`, select `host:port` to fetch a caster's table, with port `2101` assumed when omitted. Use `STR`, `CAS`, `NET`, and `SRC` to switch among the stream, caster, and network lists and the original sourcetable.

## VRS negotiation and reference coordinates

### Initial GGA on VRS connections

On Rev1, send a WGS 84 GGA on the same socket after `ICY 200 OK`, before waiting for RTCM, and follow the provider's refresh interval, typically 5–60 seconds.

### VRS GGA validation and anchoring

A caster can stay silent until it accepts a GGA, and stricter services validate the timestamp, satellite count, and fix status as well as coordinates. Some services anchor the corrections to the first usable GGA and keep streaming even if later fixes become invalid.

### Reference position in VRS, iMAX, and NEAR streams

Compare the decoded RTCM 1005 or 1006 reference coordinates with the position sent in GGA, expressed in the same coordinate system. A VRS can return a synthesized position near the initial GGA, iMAX can use a nearby physical base with network adjustments, and NEAR or NRT selects the closest physical base for a single baseline.

## VRTK2 correction input

### VRTK2 correction input settings

In **RTK correction data**, select the built-in Rev1 client, fill in the mountpoint and both credential fields, and use `dummy` or `none` for both credentials on an open caster. The client reports either the automatic GNSS position or the **Manual RTK reference position**.

### VRTK2 direct RTCM input

Select direct RTCM input on `UART1` or TCP port `21000` to disable the built-in NTRIP client and its upstream position reporting. For serial input, **System Info** shows received bytes as `rx` and received RTCM 3 messages as `rtcm3`.

### RTCM message intervals for VRTK2

Feed the same RTCM 3 OSR messages over NTRIP or direct input. Supply the reference position and GLONASS biases at the intervals below, plus one observation message from each constellation group at 1 Hz.

- Every 10 seconds or faster — `1005` or `1006`.
- Every 5 seconds or faster — `1230`.
- GPS — `1074`, `1075`, or `1077`.
- GLONASS — `1084`, `1085`, or `1087`.
- Galileo — `1094`, `1095`, or `1097`.
- BeiDou — `1124`, `1125`, or `1127`.

## Professional NtripCaster installation, networking, and relays

### Professional NtripCaster installation and process control

Use `./configure --prefix=/path` to change the default prefix of `/usr/local/ntripcaster`, and copy the supplied `.dist` templates to active names such as `ntripcaster.conf`, `sourcetable.dat`, and the four `.aut` files in the configuration directory. The manual lists `/etc/ntripcaster` for installed configuration and `conf/` in its caster home layout. Use LF line endings and manage the service with `./ntripcaster start`, `./ntripcaster restart`, or `./ntripcaster stop` from the script's directory, since `casterwatch` can relaunch `ntripdaemon` after the daemon exits.

### Pull relays and mountpoint aliases

In `ntripcaster.conf`, `relay pull` defaults to Rev1 for an upstream NTRIP mountpoint, `-2` selects Rev2, `-s` enables TLS and implies Rev2, and `-p host:port` selects an HTTP proxy, normally for Rev2. A target consisting of just `host:port` pulls raw TCP, and an `alias` makes an old mountpoint usable while keeping the alias out of the sourcetable and the web source and listener views.

```text
relay pull -s -i relay-user:example-password -m /BASE upstream.example:443/REMOTE
relay pull -m /RAW upstream.example:8000
alias /OLD /BASE
```

### TLS for incoming connections and outbound relays

Terminate incoming Rev2 TLS at a proxy such as stunnel or Apache and forward to the caster's plain listener, for example `127.0.0.1:2101`. Outbound TLS relays use OpenSSL and expect a hashed directory of individual PEM certificates at `/etc/ssl/certs` by default. Choose a different directory at build time with `./configure --with-tls-certs-dir=/path/to/certs`.

### Network access and listening ports

Repeat the `port` directive to listen on multiple ports. Set `acl_policy 0` for an allowlist that includes your own administrative address, or use `acl_policy 1` with `deny` entries to allow addresses by default.

```text
port 2101
port 1080
acl_policy 0
allow all 192.0.2.*
```

## Professional NtripCaster authorization and administration

### Listener accounts and connection limits

Create `user:password` records in `users.aut`, group them in `groups.aut`, and give each protected mountpoint one or more comma-separated groups in `clientmounts.aut`. Mountpoints omitted from `clientmounts.aut` are open to listeners. A group's optional numeric suffix, such as `:10`, caps concurrent listeners across the group, while an `:ip3` suffix overrides `max_ip_connections` with three listeners per client IP for that group.

- `users.aut` — `rover:example-password`
- `groups.aut` — `field:rover:ip3`
- `clientmounts.aut` — `/BASE:field`

### Upload authorization by NTRIP revision

Rev1 upload to an existing mountpoint uses the shared `encoder_password` in `ntripcaster.conf`. Rev2 uses an account in `users.aut` whose group in `groups.aut` has the mountpoint in `sourcemounts.aut`. Set `default:uploaders` in `sourcemounts.aut` to limit uploads to undefined mountpoints to that group. The `default` entry omits the leading slash.

- `users.aut` — `provider:example-password`
- `groups.aut` — `uploaders:provider`
- `sourcemounts.aut` — `/BASE:uploaders` and `default:uploaders` on separate lines

### LDAP password checks

Setting `ldap_server` enables simple LDAP bind for password verification, with a bind DN of `{prefix}={user},{context}`. Keep the account in `users.aut` as, for example, `rover:*` and continue to assign its mountpoint permissions through the authorization files.

```text
ldap_server 127.0.0.1
ldap_uid_prefix uid
ldap_people_context ou=people
```

### Dynamic sourcetable and unpublished streams

Omit `ENDSOURCETABLE` from `sourcetable.dat`. The client-facing table includes only configured streams that are currently up, and the `STR` authentication field only advertises the expected credentials. An authorized upload missing from `sourcetable.dat` appears in the admin **Sources** view, and listeners can request it by its exact mountpoint subject to `clientmounts.aut`.

### Web and Telnet administrator credentials

Assign user groups to `/admin` and `/oper` in `clientmounts.aut` to grant web administration and operator rights, respectively. Operators can use `/admin?mode=set`. Telnet uses `ADMIN <admin_password>` followed by a blank line and `oper <oper_password>` for elevation, both using passwords from `ntripcaster.conf`. From 2.0.36, send the initial password within about four seconds.

### Applying persistent caster changes

After editing the files, use `/admin?mode=rehash` to activate additions while keeping connections open, or `/admin?mode=resync` to restart the caster and apply changes at the cost of disconnecting sources and listeners. Telnet changes are temporary. The Telnet command `rehash /path/to/caster.conf` parses the supplied file.

### Caster metrics and access logs

Scrape Prometheus-format metrics from the authenticated endpoint `/admin?mode=stats&argument=prom&nohtml=1`. The daily `access-yymmdd.log` is CSV with client, mountpoint, duration, and byte counts, and the caster keeps its daily logs until they are removed externally.

## Hosted casters and RTKBase publishing

### RTK2go ports and rover credentials

Use `rtk2go.com:2101` for plain Rev1 or Rev2, or `rtk2go.com:2102` for Rev2 over TLS. For a rover, enter a valid email address as the username without creating an account, and leave the ignored password field empty or enter `none` if the client requires a value.

### RTK2go base reservations

Before uploading, reserve a unique, case-sensitive mountpoint and use the private password and NTRIP revision assigned to the reservation. Choose a distinctive ASCII name starting with a letter and avoid whitespace, commas, semicolons, and reserved names such as `SNIP` or `Base`.

### RTK2go stream parsing and diagnostics

RTK2go parses and filters recognized RTCM 3 streams and populates their sourcetable metadata, which can take about 200 seconds. Mixed RTCM and proprietary data or formats such as CMR pass through as sent and need metadata from the uploader, with the reservation's expected format used when specified. Open `http://rtk2go.com:2101/SNIP::STATUS` to inspect active mountpoints, **Former Data Streams**, and temporary IP blocks after repeated failed connections.

### Centipede RTKBase access

Open `http://basegnss.local` and use the default web password `admin` for first login. If discovery by hostname fails, open the base's IP address directly or use `Find_rtkbase` with RTKBase 2.6.3 or later.

### Centipede RTKBase publishing

In RTKBase, enable **Main Service** and configure **Ntrip A** with a unique uppercase mount name of at most four characters, `caster.centipede.fr`, port `2101`, and the lowercase caster password `centipede`. Leave **Ntrip A** off until the station coordinates are established. Enable **File Service** to collect a full 00:00–23:59 recording for the coordinate calculation, which is available in the daily archive created at 04:00.

### Hosted base and rover credentials

Sign in at `caster.emlid.com` to obtain the NTRIP settings for both roles. Apply the base credentials to the uploader and the rover credentials to the listener for the assigned mountpoint.

### Direct serial input in Lefebure NTRIP Caster

The caster can serve data from one serial port directly on a mountpoint, so a colocated base can feed it through a serial connection.
