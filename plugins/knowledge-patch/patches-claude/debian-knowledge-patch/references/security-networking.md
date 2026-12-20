# Security and networking

## Security support

### Browser-engine security coverage
Version boundary: unversioned, documented as of 2025-08-09

Debian provides security support for applications using `webkit2gtk` and excludes Qt WebEngine applications using `qtwebengine-opensource-src` or `qt6-webengine`. Debian recommends Firefox or Chromium for general browsing, and Chromium receives six months of security support once Trixie becomes oldstable.

Source: <https://www.debian.org/releases/trixie/release-notes/issues.en.html>

### Package security support classifications
Version boundary: Changed in Debian 13.3

`debian-security-support` marks `hdf5` and `zabbix` as receiving limited security support and `wpewebkit` as unsupported.

Source: <https://www.debian.org/News/2026/20260110>

## SSH, sudo, and authentication

### run0 authentication
Version boundary: Added in Debian 13 (trixie)

Systemd’s `run0` checks membership in the `sudo` group and authenticates with the calling user’s password.

Source: debian-13-trixie-wiki.md

### SSH user environment files
Version boundary: Changed in Debian 13 (trixie)

`openssh-server` now ignores `~/.pam_environment`, so variables defined only in that file are no longer set for SSH sessions.

Source: <https://www.debian.org/releases/trixie/release-notes/index.en.html>

### LemonLDAP::NG Ajax responses
Version boundary: Changed in Debian 13.2

LemonLDAP::NG now omits the session ID from Ajax responses.

Source: <https://www.debian.org/News/2025/20251115>

### Colons in sudoers drop-in filenames
Version boundary: Changed in Debian 13.4

`sudo` again handles colons in `sudoers.d` filenames, such as `20:operators`.

Source: <https://www.debian.org/News/2026/20260314>

### LemonLDAP::NG OpenID Connect settings
Version boundary: Changed in Debian 13.5

LemonLDAP::NG honors a configured non-default OIDC signature algorithm and registers the front-channel logout URL.

Source: <https://www.debian.org/News/2026/20260516>

### OpenSSH proxy-mode multiplexing
Version boundary: Changed in Debian 13.5

OpenSSH applies connection multiplexing confirmation to proxy-mode multiplexing sessions.

Source: <https://www.debian.org/News/2026/20260516>

### OpenSSH ECDSA algorithm restrictions
Version boundary: Changed in Debian 13.5

OpenSSH fully applies `PubkeyAcceptedAlgorithms` and `HostbasedAcceptedAlgorithms` to ECDSA keys.

Source: <https://www.debian.org/News/2026/20260516>

### OpenSSH jump-host arguments
Version boundary: Changed in Debian 13.5

OpenSSH now validates user and host names supplied on the command line through `ProxyJump` or `-J`.

Source: <https://www.debian.org/News/2026/20260516>

### SSSD warning for sudo LDAP searches
Version boundary: Changed in Debian 13.8

SSSD warns when `ldap_sudo_search_base` falls back to the root DN.

Source: <https://www.debian.org/News/2026/20261121>

## Certificates, signing, and cryptographic libraries

### OpenLDAP TLS trust defaults
Version boundary: Changed in Debian 13 (trixie)

With the switch to OpenSSL, `libldap2` and `slapd` automatically load the system trust store when no TLS CA certificates are specified. To exclude the default CAs, you must configure the trusted CAs explicitly.

Source: <https://www.debian.org/releases/trixie/release-notes/issues.en.html>

### Kamailio OpenSSL version check
Version boundary: Changed in Debian 13.1

Kamailio now requires only the OpenSSL major version to match in its version check.

Source: <https://www.debian.org/News/2025/20250906>

### GnuPG output verification and filename prompts
Version boundary: Changed in Debian 13.3

GnuPG now treats unverified output from non-detached signatures as an error. When it prompts for another output filename, it no longer supplies a default.

Source: <https://www.debian.org/News/2026/20260110>

### Debian Ports archive signing keys
Version boundary: Changed in Debian 13.4

`debian-ports-archive-keyring` adds the 2027 Debian Ports Archive Automatic Signing Key and moves the 2025 key to the removed-keys keyring.

Source: <https://www.debian.org/News/2026/20260314>

### dpkg OpenPGP verification keyrings
Version boundary: Changed in Debian 13.4

`Dpkg::OpenPGP` skips invoking signature verification when it has no keyrings.

Source: <https://www.debian.org/News/2026/20260314>

### TLS certificate-purpose checks in ejabberd
Version boundary: Changed in Debian 13.5

`ejabberd` skips certificate-purpose checks on incoming server-to-server connections. `erlang-p1-tls` accepts client certificates without the `sslpurpose` flag.

Source: <https://www.debian.org/News/2026/20260516>

### Exim hostname verification with GnuTLS
Version boundary: Changed in Debian 13.5

Exim's GnuTLS hostname verification now handles server certificates with a zero-length Subject.

Source: <https://www.debian.org/News/2026/20260516>

### Crypt::PK key generation after fork
Version boundary: Changed in Debian 13.5

`libcryptx-perl` makes `Crypt::PK` key generation safe to use in forked processes.

Source: <https://www.debian.org/News/2026/20260516>

### Certbot renewal profiles
Version boundary: Changed in Debian 13.5

Certbot reuses the selected certificate profile at renewal.

Source: <https://www.debian.org/News/2026/20260516>

### Crypt::PBKDF2 defaults
Version boundary: Changed in Debian 13.6

In `libcrypt-pbkdf2-perl`, `Crypt::PBKDF2` now defaults to HMAC-SHA256 with 600,000 iterations.

Source: <https://www.debian.org/News/2026/20260711>

## Network configuration and protocols

### Unprivileged ping after an upgrade
Version boundary: Changed in Debian 13 (trixie)

`iputils-ping` dropped `CAP_NET_RAW` and uses ICMP datagram sockets, whose access is controlled by `net.ipv4.ping_group_range`. The `linux-sysctl-defaults` package normally sets a broadly permissive range, but some upgrades may leave that package uninstalled.

Source: <https://www.debian.org/releases/trixie/release-notes/issues.en.html>

### strongSwan daemon selection
Version boundary: Changed in Debian 13 (trixie)

The `strongswan` metapackage now pulls in `charon-systemd`, managed with `swanctl` and configured in `/etc/swanctl/conf.d`. Existing `/etc/ipsec.conf` installations are unaffected while `charon-daemon` remains installed.

Source: <https://www.debian.org/releases/trixie/release-notes/issues.en.html>

### Replacement for isc-dhcp-client with ifupdown
Version boundary: unversioned, documented as of 2025-08-09

On systems that use `ifupdown`, `dhcpcd-base` can replace `isc-dhcp-client`. NetworkManager and systemd-networkd include their own DHCP clients, so systems using either can safely remove `isc-dhcp-client`.

Source: <https://www.debian.org/releases/trixie/release-notes/issues.en.html>

### ikvswitch setup defaults
Version boundary: Changed in Debian 13.2

`ikvswitch` defaults to Trixie during setup and writes its sysctl settings to a `sysctl.d` fragment.

Source: <https://www.debian.org/News/2025/20251115>

### nfdump dynamic flow source subdirectories
Version boundary: Changed in Debian 13.2

The `nfdump` package honors the subdirectory option (`-S`) when using dynamic `FlowSource` (`-M`).

Source: <https://www.debian.org/News/2025/20251115>

### dhcpcd requests NTP servers by default again
Version boundary: Changed in Debian 13.3

The `dhcpcd` package re-enables the `ntp_servers` option by default.

Source: <https://www.debian.org/News/2026/20260110>

### OpenConnect XML form paths
Version boundary: Changed in Debian 13.3

OpenConnect now respects the path when handling AnyConnect and OpenConnect XML forms.

Source: <https://www.debian.org/News/2026/20260110>

### OpenConnect channel binding with TLS 1.3
Version boundary: Changed in Debian 13.3

For Cisco STRAP over TLS 1.3, OpenConnect now uses the RFC 9266 `tls-exporter` channel binding.

Source: <https://www.debian.org/News/2026/20260110>

### BIRD systemd restart policy
Version boundary: Changed in Debian 13.4

The packaged `bird2` service changes `Restart=` from `on-abort` to `on-abnormal`.

Source: <https://www.debian.org/News/2026/20260314>

### Chrony reference-clock access
Version boundary: Changed in Debian 13.4

Chrony opens the reference clock for writing to stay compatible with newer kernels.

Source: <https://www.debian.org/News/2026/20260314>

### clatd service and dispatcher installation
Version boundary: Changed in Debian 13.4

The `clatd` package fixes installation of its systemd unit and corrects the NetworkManager dispatcher script's install path. It ships an example configuration and removes the obsolete dispatcher script on upgrade.

Source: <https://www.debian.org/News/2026/20260314>

### passt user namespaces under AppArmor
Version boundary: Changed in Debian 13.4

The packaged `passt` AppArmor profile uses ABI 4.0 to allow user namespace creation.

Source: <https://www.debian.org/News/2026/20260314>

### Empty OpenFlow OXM fields
Version boundary: Changed in Debian 13.4

`python-os-ken` now accepts empty OXM fields.

Source: <https://www.debian.org/News/2026/20260314>

### Firewalld desktop policy authentication
Version boundary: Changed in Debian 13.5

When the desktop policy is active, local users must authenticate before changing the runtime firewall state.

Source: <https://www.debian.org/News/2026/20260516>

### StayRTR stale data and service restarts
Version boundary: Changed in Debian 13.5

StayRTR stops serving stale VRPs when its validator is stuck. The packaged service changes `Restart=` from `on-abort` to `on-abnormal`.

Source: <https://www.debian.org/News/2026/20260516>

### Unbound transport to root nameservers
Version boundary: Changed in Debian 13.5

Unbound never attempts TLS when contacting root nameservers.

Source: <https://www.debian.org/News/2026/20260516>

### Older IP allocation data in `geoip-database`
Version boundary: Changed in Debian 12.15

`geoip-database` reverted to a version from around December 2019, so applications that use it may rely on out-of-date IP allocation information.

Source: <https://www.debian.org/News/2026/2026071102.en.html>

### GeoIP data in Trixie
Version boundary: Changed in Debian 13.6

Trixie now ships the older DFSG-compatible `geoip-database`. Debian strongly encourages consumers to obtain a GeoLite license directly and stop relying on the packaged database.

Source: <https://www.debian.org/News/2026/20260711>

### Net::CIDR::Lite input validation
Version boundary: Changed in Debian 13.6

`Net::CIDR::Lite` rejects IP and CIDR inputs containing non-ASCII digits or trailing newlines, and rejects zero-padded CIDR masks.

Source: <https://www.debian.org/News/2026/20260711>

## HTTP clients and servers

### HTTP/3 in curl and libcurl
Version boundary: Added in Debian 13 (trixie)

Debian’s curl CLI and libcurl now support HTTP/3. Use `--http3` or `--http3-only` to request it from the CLI.

Source: <https://www.debian.org/releases/trixie/release-notes/whats-new.en.html>

### Debian Edu web server rewrite rule
Version boundary: Changed in Debian 13.2

The packaged Apache `RewriteRule` in `debian-edu-config` now takes the server address from `SERVER_ADDRESS`.

Source: <https://www.debian.org/News/2025/20251115>

### Eventlet HTTP request trailers
Version boundary: Changed in Debian 13.2

`python-eventlet` now discards trailers on chunked HTTP requests.

Source: <https://www.debian.org/News/2025/20251115>

### Apache SSI query strings
Version boundary: Changed in Debian 13.3

Apache’s server-side include `#exec` directives no longer receive the request query string.

Source: <https://www.debian.org/News/2026/20260110>

### Guzzle PSR-7 query encoding and host validation
Version boundary: Changed in Debian 13.6

Guzzle PSR-7 query helpers now percent-encode literal `+` signs. The library validates `Host` header authority and rejects control characters in URI hosts.

Source: <https://www.debian.org/News/2026/20260711>

### Python HTTP proxy tunnel validation
Version boundary: Changed in Debian 13.6

The packaged Python 3.13 HTTP client rejects carriage returns and line feeds in proxy tunnel headers and host names.

Source: <https://www.debian.org/News/2026/20260711>

### rsync HTTP proxy response limits
Version boundary: Changed in Debian 13.6

`rsync` rejects excessively long response lines from an HTTP proxy.

Source: <https://www.debian.org/News/2026/20260711>

### libwww-perl redirect defaults
Version boundary: Changed in Debian 13.8

`libwww-perl` strips the `Authorization` header on cross-origin redirects and refuses insecure downgrades by default.

Source: <https://www.debian.org/News/2026/20261121>

## File transfer and remote access

### GVfs passive FTP connections and paths
Version boundary: Changed in Debian 13.5

GVfs uses the FTP control connection's address for passive-mode data connections and rejects FTP paths containing carriage returns or line feeds.

Source: <https://www.debian.org/News/2026/20260516>

### Remmina phone-home functionality
Version boundary: Changed in Debian 13.5

Debian disables Remmina's phone-home functionality.

Source: <https://www.debian.org/News/2026/20260516>

### C-Kermit remote control default
Version boundary: Changed in Debian 13.6

`ckermit` blocks remote control of the local Kermit process by default.

Source: <https://www.debian.org/News/2026/20260711>

### SSHFS symlink containment
Version boundary: Added in Debian 13.6

Use `contain_symlinks` to prevent symlinks in an SSHFS mount from resolving outside that mount.

```sh
sshfs -o contain_symlinks user@example.com:/srv/data /mnt/data
```

Source: <https://www.debian.org/News/2026/20260711>

### lrzsz received paths in restricted mode
Version boundary: Changed in Debian 13.8

`rz` rejects sender-supplied absolute paths in restricted mode. It also rejects received filenames that exceed the length limit.

Source: <https://www.debian.org/News/2026/20261121>
