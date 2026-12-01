# Security and networking

## Privilege escalation, identity, and SSH

### LDAP-backed sudo before Forky (13-known-issues)

Migrate `sudo-ldap` setups to `libsss-sudo` while still on Trixie to retain LDAP-based privileges when `sudo-ldap` is removed in Forky.

### OpenSSH GSS-API packages for Forky (13-known-issues)

If SSH uses `GSSAPI*` configuration options, install `openssh-client-gssapi` or `openssh-server-gssapi` as appropriate on Trixie. These depend on the main OpenSSH packages in Trixie and become separate builds in Forky, where the main packages drop GSS-API support.

### `run0` authentication (13-whats-new)

Use `run0 apt update` to run a command with elevated privileges. With Debian’s default policy, members of the `sudo` group authenticate with their own password.

### Colons in sudoers drop-in filenames (13.4)

`sudo` again handles filenames containing colons in `sudoers.d`.

### SSSD sudo search-base warning (2026-11-debian-release-notes)

SSSD now warns when `ldap_sudo_search_base` falls back to the root DN.

### OpenSSH proxy-mode multiplexing (13.5)

Proxy-mode sessions now honor connection multiplexing confirmation. If the SSH master requires confirmation, connecting through it in proxy mode also requires approval.

### OpenSSH ECDSA algorithm restrictions (13.5)

OpenSSH now fully applies `PubkeyAcceptedAlgorithms` and `HostbasedAcceptedAlgorithms` to ECDSA keys. Check those allowlists if ECDSA authentication stops working after the update.

### OpenSSH jump-host arguments (13.5)

The SSH client now validates user and host names in jump-host arguments supplied on the command line with `-J` or `-o ProxyJump=…`.

### SSHFS symlink containment (13.6-update-2)

Use `-o contain_symlinks` to prevent symlinks in an SSHFS mount from resolving outside that mount.

```sh
sshfs -o contain_symlinks user@example.org:/srv/share ~/mnt
```

### Firewalld desktop policy authentication (13.5)

When the desktop policy is active, local users must authenticate before changing the runtime firewall state.

### C-Kermit remote control default (13.6-update-2)

The packaged C-Kermit now blocks remote control of the local Kermit process by default. Review automation that expects a remote peer to issue commands to it.

## Cryptography, certificates, and package trust

### OpenLDAP TLS uses OpenSSL (13-known-issues)

The TLS settings for `libldap2` and `slapd` now use OpenSSL semantics. When no CA certificates are configured, OpenLDAP loads the system trust store, so configure trusted CAs explicitly if the deployment needs its own trust set and review `/usr/share/doc/libldap2/NEWS.Debian.gz` for option changes.

### strongSwan daemon selection (13-known-issues)

The `strongswan` metapackage now pulls in `charon-systemd`, managed with `swanctl` and configured in `/etc/swanctl/conf.d`. Existing setups can keep using `ipsec` and `/etc/ipsec.conf` as long as `charon-daemon` stays installed.

### OpenConnect XML forms and TLS channel binding (13.3)

OpenConnect honors the URL path when handling AnyConnect and OpenConnect XML forms. For Cisco STRAP over TLS 1.3, it uses `tls-exporter` channel binding as specified in RFC 9266.

### Kamailio OpenSSL compatibility check (13.1)

Kamailio now checks only the OpenSSL major version. A difference in the minor or patch version alone no longer causes the check to fail.

### TLS certificate purpose in ejabberd (13.5)

ejabberd skips the certificate-purpose check for incoming server-to-server connections. Separately, `erlang-p1-tls` now accepts client certificates that omit the `sslpurpose` flag.

### Certbot renewal profiles (13.5)

Certbot reuses the selected ACME certificate profile at renewal.

### Crypt::PK key generation after fork (13.5)

The updated `libcryptx-perl` makes `Crypt::PK` key generation safe to use in forked workers, where the previous implementation could generate identical keys.

### Crypt::PBKDF2 defaults (13.6-update-2)

`Crypt::PBKDF2` now defaults to HMAC-SHA256 with 600,000 iterations and generates salts using `Crypt::URandom`. Set the algorithm and iteration count explicitly for integrations that require fixed parameters.

### GnuPG output verification and prompts (13.3)

GnuPG exits with an error when it cannot verify output from a non-detached signature. When it prompts for a different output filename, enter the name explicitly.

### Debian Ports archive signing keys (13.4)

`debian-ports-archive-keyring` adds the 2027 Debian Ports Archive Automatic Signing Key and moves the 2025 key to the removed-keys keyring. Refresh the keyring in Debian Ports installations and bootstrap images.

### dpkg OpenPGP keyrings (13.4)

`Dpkg::OpenPGP` skips verification when its keyring list is empty. Supply a keyring when using the module to verify signatures.

## DHCP, routing, DNS, and network monitoring

### ISC DHCP client replacement for ifupdown (13-known-issues)

Use `dhcpcd-base` as a replacement for `isc-dhcp-client` on ifupdown systems. NetworkManager and systemd-networkd already provide their own DHCP clients.

### dhcpcd startup without wpasupplicant (13.2)

`dhcpcd` can now start on systems where `wpasupplicant` is absent.

### dhcpcd requests NTP servers by default (13.3)

`dhcpcd` again requests the `ntp_servers` DHCP option by default.

### BIRD service restart policy (13.4)

The packaged `bird2` service changes its restart policy from `Restart=on-abort` to `Restart=on-abnormal`.

### clatd service and dispatcher installation (13.4)

`clatd` fixes installation of its systemd unit and the path of its NetworkManager dispatcher. The upgrade removes the obsolete dispatcher script, and the package now ships an example configuration.

### StayRTR stale data and service restarts (13.5)

StayRTR stops serving stale validated ROA payloads when its validator is stuck. The packaged systemd service changes from `Restart=on-abort` to `Restart=on-abnormal`.

### Unbound transport to root nameservers (13.5)

Unbound no longer attempts TLS when querying the DNS root nameservers.

### nfdump dynamic flow source layout (13.2)

The `nfdump` package now honors the `-S` subdirectory layout when using dynamic flow sources configured with `-M`.

### Empty OpenFlow OXM fields (13.4)

`python-os-ken` now accepts empty OXM fields.

## HTTP, proxies, and transfer validation

### Explicit APT proxy precedence (13.1)

`auto-apt-proxy` now checks explicitly configured proxies before probing the network gateway.

### HTTP/3 in curl and libcurl (13-whats-new)

Trixie’s packaged curl and libcurl support HTTP/3. Use `curl --http3 URL` to allow a fallback or `curl --http3-only URL` to require HTTP/3.

### GVfs passive FTP connections and paths (13.5)

For passive FTP transfers, GVfs opens the data connection to the control connection’s address. It also rejects FTP paths containing carriage returns or line feeds.

### Eventlet request trailers (13.2)

`python-eventlet` discards trailers on chunked HTTP requests.

### R gh response objects and pagination (13.3)

`r-cran-gh` omits outgoing request headers from returned response objects. Pagination passes the authentication context to subsequent requests.

### Net::CIDR::Lite input validation (13.6-update-2)

`Net::CIDR::Lite` rejects non-ASCII digits, trailing newlines, and zero-padded CIDR prefix lengths. Strip record delimiters before parsing CIDRs read from a file.

### Guzzle PSR-7 query encoding and host validation (13.6-update-2)

The Guzzle PSR-7 query helpers encode literal `+` as `%2B`. Host authority validation is stricter, and URI hosts containing control characters are rejected.

### Python HTTP proxy tunnel validation (13.6-update-2)

Python 3.13’s `http.client` rejects carriage returns and line feeds in HTTP proxy tunnel hosts and headers.

### rsync HTTP proxy response limits (13.6-update-2)

`rsync` rejects excessively long HTTP proxy response lines. Check the proxy’s response if a proxied transfer starts failing after the update.

### Proton API response header timeout (2026-11-debian-release-notes)

The packaged `go-proton-api` increases the `NetCtl` response header timeout to 10 seconds.

### Perl LWP redirect policy (2026-11-debian-release-notes)

`libwww-perl` strips `Authorization` on cross-origin redirects and refuses HTTPS-to-HTTP redirects by default.

### ZMODEM receive path restrictions (2026-11-debian-release-notes)

`rz` from `lrzsz` rejects sender-supplied absolute paths in restricted mode. It also rejects overlong received filenames.

## Security coverage and local auditing

### Browser engine security coverage (13-known-issues)

Debian’s security coverage excludes applications using `qtwebengine-opensource-src` or `qt6-webengine`. Chromium receives six months of security support once Trixie becomes oldstable.

### Package security support (13.3)

Debian now classifies `hdf5` and `zabbix` as receiving limited security support and `wpewebkit` as unsupported.

### AIDE build cache timer (13.2)

AIDE now runs its `bin/buildcache` helper from a timer with root privileges.

### AIDE LVM check under dash (2026-11-debian-release-notes)

AIDE’s `31_aide_lvm_needsroot` check now works under `dash`.
