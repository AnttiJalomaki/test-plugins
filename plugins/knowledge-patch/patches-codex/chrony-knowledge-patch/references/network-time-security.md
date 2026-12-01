# Network Time Security

## Shared-key compatibility and source trust

### RIPEMD authentication keys

(`news`)

Chrony 4.0 removes support for the `RMD128`, `RMD160`, `RMD256`, and `RMD320` key types. Update the shared keys on both ends before upgrading an association that uses them.

### Long MACs from older chrony clients

(`news`)

Chrony 4.0 removes support for non-standard long authentication MACs in NTPv4. Set `version 3` on the source in a chrony 2.x client that uses a non-MD5/SHA1 key.

### NTP version with long shared-key hashes

(`chrony-4.6-configuration-reference`)

With a keyed hash longer than 160 bits, such as SHA256, chronyd defaults to NTPv3 for compatibility with older chronyd servers unless `xleave` or `extfield` is enabled. Set `version 4` explicitly when using a long hash with an ntpd server.

### AES-CMAC shared keys

(`upstream-news`)

The `AES128` and `AES256` key types use AES-CMAC for shared-key NTP authentication. Chrony supports them with Nettle starting in 4.0 and with GnuTLS starting in 4.2.

### Default authentication policy for mixed sources

(`chrony-4.6-configuration-reference`)

With the default `authselectmode mix`, configuring both authenticated and unauthenticated NTP sources gives authenticated NTP sources and refclocks the effective `trust` and `require` options. Use `authselectmode require` to exclude unauthenticated NTP sources from selection altogether.

## NTS algorithms and library support

### NTS AEAD algorithm selection

(`chrony-4.6.1-configuration-reference`)

The global `ntsaeads` list defaults to `30 15` (AES-128-GCM-SIV followed by AES-SIV-CMAC-256), skips algorithms unsupported by the installed crypto library, and should include `15` on servers for RFC 8915 compliance. Clients offer algorithms in list order, servers choose the first enabled ID in the client's offer, and `chronyc authdata` reports the ID in use.

```conf
ntsaeads 15
```

### AES-128-GCM-SIV key interoperability

(`chrony-4.6.1-configuration-reference`)

Chronyd defaults to legacy AES-128-GCM-SIV keys for compatibility with older chrony clients and can negotiate RFC 8915-compliant keys through an NTS-KE record introduced in 4.6.1. A chrony 4.6.1 client can also interoperate with a server that uses compliant keys without that record if the server responds to an incorrectly authenticated request with an NTS NAK.

### Crypto library support for AES-GCM-SIV

(`news`)

Chrony 4.4 adds AES-GCM-SIV for NTS with Nettle 3.9 or later, and 4.5 adds support with GnuTLS. The shorter NTS cookies can help on networks that filter NTP packets by length.

### NTS library requirements

(`4.7`)

The minimum supported library versions for NTS are Nettle 3.6 and GnuTLS 3.6.14.

### Nettle 4.0 build support

(`news`)

Chrony 4.9 supports building against Nettle 4.0.

## Certificates and clock bootstrap

### NTS certificate scopes and renewal

(`chrony-4.6-configuration-reference`)

Use `certset` on a source to select a numbered trust set, with system CAs in set 0 by default unless `nosystemcert` is configured. Chronyd picks up changes to client trust files without a restart and loads renewed server certificates from `ntsservercert` on restart.

```conf
ntstrustedcerts 1 /etc/chrony/private-nts-ca.pem
server ntp1.example.net nts certset 1
```

### NTS-KE endpoints specified by IP address

(`chrony-4.8-configuration-reference`)

A numeric address on a source configured with `nts` works when the NTS-KE certificate includes that address as a Subject Alternative Name.

```conf
server 192.0.2.10 nts
```

### NTS certificate validity checks during clock bootstrap

(`chrony-4.8-configuration-reference`)

On a machine that boots with an incorrect clock, `nocerttimecheck 1` skips certificate activation and expiration checks until the first clock update. The default is 0, which keeps the checks enabled, and a bootstrap exception is best paired with a narrowly scoped set of trusted certificates.

## Key establishment, persistence, and server topology

### NTS key refresh interval

(`chrony-4.6-configuration-reference`)

`ntsrefresh` is in seconds and defaults to four weeks. Keep it longer than every NTS source's polling interval so a source can exchange NTP packets between key establishments.

### NTS-KE retry backoff ceiling

(`chrony-4.9-configuration-reference`)

Set `maxntsretry` on an `nts` source to cap exponential backoff when NTS-KE requests fail or return unusable cookies. The value is a base-2 exponent in seconds, from 6 (64 seconds) to 24 (about six months), with a default of 19 (about six days).

```conf
server ntp1.example.net nts maxntsretry 12
```

### Persisting NTS state across restarts

(`chrony-4.8-configuration-reference`)

With `ntsdumpdir` configured, the client saves cookies in files named after the NTS-KE server IP, and the server saves its cookie-encryption keys in `ntskeys`. This lets clients reuse cookies across restarts and avoids a surge of key establishment requests when a server restarts.

```conf
ntsdumpdir /var/lib/chrony
```

### Saving NTS state on demand

(`commands-and-monitoring`)

`chronyc dump` also writes the server's NTS keys and client's NTS cookies to the configured `ntsdumpdir`, so you can save the current state during a run.

### Separate NTS-KE and NTP servers

(`chrony-4.6-configuration-reference`)

Add `ntsntpserver` to an existing NTS-KE configuration to tell clients where to send NTP requests. Set `ntsrotate 0` on the NTS-KE host, copy `ntskeys` into its `ntsdumpdir` from the NTP server that rotates the keys, and run `chronyc rekey` there after copying updates.

```conf
ntsntpserver ntp1.example.net
ntsrotate 0
ntsdumpdir /var/lib/chrony
```

### Clearing previously negotiated NTP destinations

(`upstream-news`)

Chrony 4.1 clears a previously negotiated NTP address or port when a subsequent NTS-KE exchange stops supplying that setting. An NTS-KE server can withdraw an alternate destination during key refresh.

### NTS-KE connection limits per process

(`chrony-4.8-configuration-reference`)

`maxntsconnections` defaults to 100 concurrent connections per process, with a practical ceiling of half the system's `FD_SETSIZE`. `ntsprocesses` defaults to one helper, and setting it to 0 moves NTS-KE handling into the main daemon process.

```conf
ntsprocesses 2
maxntsconnections 100
```

## Distribution configuration and verification

### RHEL 10 client defaults and DHCP sources

(`network-time-security`)

RHEL 10 leaves NTS off by default. For an NTS-only client, remove or comment out `sourcedir /run/chrony-dhcp` in `/etc/chrony.conf` to stop importing DHCP-provided NTP servers.

### Ubuntu 25.10 client default

(`network-time-security`)

Ubuntu enables NTS by default in its shipped chrony configuration starting with 25.10.

### RHEL 10 FIPS and OSPP compatibility

(`network-time-security`)

An NTS-enabled `chronyd` can abort at startup with the FIPS and OSPP profile enabled. Set the following in `/etc/sysconfig/chronyd` and restart the service to disable FIPS mode and OSPP for `chronyd`.

```sh
GNUTLS_FORCE_FIPS_MODE=0
```

### Diagnosing NTS key establishment

(`commands-and-monitoring`)

In `chronyc authdata`, an NTS source's `KeyID` starts at zero and increments on each successful key establishment, and `Atmp` counts attempts since the last success. More than one attempt or fewer than eight cookies in `Cook` after a successful exchange can indicate a network or server problem, and `NAK` indicates that a cookie was rejected since the last request and fresh key establishment is needed.

### End-to-end NTS server verification

(`network-time-security`)

An offset from this client probe confirms both NTS key establishment and an authenticated NTP response. On the server, use `chronyc serverstats` to check for increases in `NTS-KE connections accepted` and `Authenticated NTP packets`.

```sh
chronyd -Q -t 3 'server ntp.example.net iburst nts maxsamples 1'
```
