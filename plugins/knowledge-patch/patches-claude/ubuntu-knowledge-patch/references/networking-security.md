# Networking, Identity, Time, and Security

## Netplan and host networking

### DHCP search domains with systemd-networkd
Version boundary: Changed in Ubuntu 24.10

`systemd-networkd` stops enabling `UseDomains=true` by default, so DHCP search domains are omitted from `/etc/resolv.conf` unless the default is overridden. Administrators can override it globally or per interface.

Source: <https://discourse.ubuntu.com/t/oracular-oriole-release-notes/44878>

### DHCP search domains on cloud images
Version boundary: Changed in Ubuntu 25.04

Cloud images set `UseDomains=true` in `/etc/systemd/networkd.conf.d/50-cloudimg-settings.conf`, so DHCP-provided search domains are again added to `/etc/resolv.conf`.

Source: <https://discourse.ubuntu.com/t/plucky-puffin-release-notes/48687>

### Netplan wait-online and Raspberry Pi provisioning
Version boundary: Changed in Netplan 1.1

Netplan’s new `systemd-networkd-wait-online` logic waits for link-local addresses and one routable interface. On Raspberry Pi Server images whose first-boot cloud-init tasks require networking, at least one interface must have `optional: false` in `network-config` on the boot partition.

Source: <https://discourse.ubuntu.com/t/oracular-oriole-release-notes/44878>

### Netplan authentication, routing, and DNS readiness
Version boundary: Changed in Ubuntu 25.04 with Netplan 1.1.2

Netplan supports WPA-PSK-SHA256 Wi-Fi networks and accepts `routing-policy` with the NetworkManager renderer. Ubuntu also enables `systemd-networkd-wait-online` to wait for DNS servers to be configured and reachable before considering an interface online.

Source: <https://discourse.ubuntu.com/t/plucky-puffin-release-notes/48687>

### Netplan with nonstandard Open vSwitch setups
Version boundary: Added in Ubuntu 25.10 with Netplan 1.1.2ubuntu3

Netplan supports Open vSwitch in nonstandard environments, such as inside snaps.

Source: <https://discourse.ubuntu.com/t/questing-quokka-release-notes/59220>

## Time synchronization and time zones

### Chrony default pool configuration
Version boundary: Changed in Ubuntu 24.10

The default Ubuntu NTP pools move from `/etc/chrony/chrony.conf` into `/etc/chrony/sources.d/ubuntu-ntp-pools.sources`. An upgrade with a modified `chrony.conf` prompts for a configuration choice, and keeping the old file still enables the pools from the new snippet.

Source: <https://discourse.ubuntu.com/t/oracular-oriole-release-notes/44878>

### Chrony uses Network Time Security by default
Version boundary: Changed in chrony 4.5-3ubuntu4 in Ubuntu 25.04

The default configuration uses Ubuntu NTS servers, with key establishment over TCP port 4460 and time synchronization over UDP port 123. For systems with a clock too far off for normal certificate validation, `/etc/chrony/conf.d/ubuntu-nts.conf` assigns `/etc/chrony/nts-bootstrap-ubuntu.crt` to certificate set 1. If the network blocks the NTS servers or required ports, switch to the listed NTP servers in `/etc/chrony/sources.d/ubuntu-ntp-pools.sources` or restore the previous file.

Source: <https://discourse.ubuntu.com/t/plucky-puffin-release-notes/48687>

### Chrony replaces systemd-timesyncd
Version boundary: Changed in Ubuntu 25.10

New installations come with Chrony as the default time daemon. Run this command on an upgraded system to switch from `systemd-timesyncd`.

```sh
apt-mark auto systemd-timesyncd && apt install chrony
```

Source: <https://discourse.ubuntu.com/t/questing-quokka-release-notes/59220>

### Timezone file creation
Version boundary: Changed in tzdata 2024b-5 in Ubuntu 25.04

`tzdata` stops creating `/etc/timezone` automatically but still updates it when it exists. Read the zone from the `/etc/localtime` symlink, which points into `/usr/share/zoneinfo`.

Source: <https://discourse.ubuntu.com/t/plucky-puffin-release-notes/48687>

## SSH

### Local socket activation for SSH in systemd
Version boundary: Added in Ubuntu 24.10

When `sshd` is installed, `systemd-ssh-generator` can bind a socket-activated SSH server to local `AF_VSOCK` and `AF_UNIX` sockets under certain conditions. It operates independently of the `sshd-socket-generator` shipped in Ubuntu’s `openssh-server` package.

Source: <https://discourse.ubuntu.com/t/oracular-oriole-release-notes/44878>

### SSH login environment changes
Version boundary: Changed in OpenSSH 1:9.6p1-3ubuntu17

Ubuntu removes `user_readenv=1` from the `pam_env.so` invocation in `/etc/pam.d/sshd`, ending automatic loading of the target user’s `~/.pam_environment` at SSH login. Deployments that relied on it can use client `SendEnv` with server `AcceptEnv`.

Source: <https://discourse.ubuntu.com/t/oracular-oriole-release-notes/44878>

### OpenSSH service and GSSAPI packages
Version boundary: Changed in Ubuntu 25.04 with OpenSSH 9.9

`sshd.service` is now an alias of `ssh.service` for `systemctl` commands. The new `openssh-client-gssapi` and `openssh-server-gssapi` packages currently pull in their regular client and server counterparts in preparation for a future split.

Source: <https://discourse.ubuntu.com/t/plucky-puffin-release-notes/48687>

### OpenSSH 10 configuration matching
Version boundary: Changed in Ubuntu 25.10 with OpenSSH 10.0

`AuthorizedKeysFile` and `AuthorizedPrincipalsFile` accept globs, and OpenSSH adds `Match` criteria for version, session type, and command, such as `Match version OpenSSH_10.*`. It advertises `SSH-2.0-OpenSSH_10.0`, so avoid matching on `OpenSSH_1*`.

Source: <https://discourse.ubuntu.com/t/questing-quokka-release-notes/59220>

### Google Compute Engine browser SSH
Version boundary: Changed in Ubuntu 25.10

The Google Cloud console’s browser SSH fails on 25.10 because it relies on `diffie-hellman-group-exchange-sha256` and `diffie-hellman-group14-sha1`, which the release deprecates.

Source: <https://discourse.ubuntu.com/t/questing-quokka-release-notes/59220>

### OpenSSH packages for Kerberos
Version boundary: Changed in Ubuntu 26.10

Fresh installs use `openssh-client` and `openssh-server`, which lack GSSAPI/Kerberos support. Use `openssh-client-gssapi` or `openssh-server-gssapi` for that support. Each conflicts with and replaces its regular counterpart. The release upgrader checks for signs of GSSAPI use and selects the corresponding variant when appropriate. The GSSAPI build honors `default_ccache_name` in the target host’s `/etc/krb5.conf` for forwarded credentials.

Source: <https://documentation.ubuntu.com/release-notes/26.10/>

### Purging replaced OpenSSH packages
Version boundary: unversioned, documented as of 2026-12-20

Switching between OpenSSH variants can leave the removed package in `rc` state. Do not purge it until the update in LP #2169738 is released. Purging can delete configuration files the installed counterpart needs and may cut off remote access. The fix shipped in `openssh-gssapi` at release and was pending a stable release update for `openssh`.

Source: <https://documentation.ubuntu.com/release-notes/26.10/>

## Login, identity, and policy

### Legacy login accounting
Version boundary: Removed in Ubuntu 25.04

Ubuntu builds systemd without utmp support, so its default tmpfiles configuration no longer creates `/run/utmp`. The release notes flag that `who` needs a coreutils rebuild to work correctly. FreeRADIUS drops `radlast` because it calls the now-unavailable `last` command.

Source: <https://discourse.ubuntu.com/t/plucky-puffin-release-notes/48687>

### AppArmor profiles for user namespaces
Version boundary: Changed in Ubuntu 25.04

The `bwrap-userns-restrict` profile lets Bubblewrap create a user namespace and set up its sandbox, then denies capabilities to processes inside the sandbox. The profile can also restrict privileged invocations. BusyBox and Nautilus lose their direct user-namespace allowances, so BusyBox `unshare` can no longer create unprivileged user namespaces and Nautilus should continue to work through Bubblewrap.

Source: <https://discourse.ubuntu.com/t/plucky-puffin-release-notes/48687>

### SSSD primary server retries
Version boundary: Added in SSSD 2.9.5

Set `failover_primary_timeout` to control how often SSSD retries a primary server after connecting to a backup. The default is 31 seconds.

Source: <https://discourse.ubuntu.com/t/oracular-oriole-release-notes/44878>

### SSSD LDAP and cache settings
Version boundary: Changed in Ubuntu 25.04 with SSSD 2.10.1

`ldap_id_use_start_tls` defaults to `true`, and `config_file_version` and `reconnection_retries` are removed. SSSD upgrades its cache automatically at startup when needed, replacing `sssctl cache-upgrade`.

Source: <https://discourse.ubuntu.com/t/plucky-puffin-release-notes/48687>

### Sudo provider and LDAP migration
Version boundary: Changed in Ubuntu 25.10

Ubuntu defaults to sudo-rs, whose 0.2.8 release supports `sudoedit`, `NOEXEC`, and AppArmor profile switching, and ships the original sudo binaries with a `.ws` suffix, as in `sudo.ws`. The `sudo-ldap` package is removed, so switch to LDAP authentication via PAM.

Source: <https://discourse.ubuntu.com/t/questing-quokka-release-notes/59220>

### authd device registration
Version boundary: Added in Ubuntu 25.10

`authd` supports Microsoft Entra ID device registration and can be managed with the new `authctl` command.

Source: <https://discourse.ubuntu.com/t/questing-quokka-release-notes/59220>

### authd Entra sign-in
Version boundary: Added in Ubuntu 26.10 with authd 0.7.1

With the new Entra authentication flow enabled, users can sign in with their Entra ID password and complete MFA on the desktop, in terminal or SSH sessions, and in Polkit dialogs using Microsoft Authenticator approvals or authenticator app codes. The flow also supports passwordless sign-in with FIDO2 keys, Microsoft Authenticator, or Temporary Access Passes.

Source: <https://documentation.ubuntu.com/release-notes/26.10/>

### authd account and broker settings
Version boundary: Changed in Ubuntu 26.10 with authd 0.7.1

`authctl` can change home directories and login shells and delete users or groups. `authd` identifies local accounts by stable provider ID and lets administrators set failed-authentication delays per PAM service in `/etc/authd/authd.yaml`. Broker checks reject unknown settings and unsafe file permissions while supporting configurations from earlier releases. The GNOME keyring unlocks automatically at login.

Source: <https://documentation.ubuntu.com/release-notes/26.10/>

### ADSys certificate enrollment
Version boundary: Added in Ubuntu 26.10 with ADSys 0.17.0

Machines can enroll directly with Active Directory Certificate Services over LDAP and MS-ICPR. Direct enrollment eliminates the need for certmonger or CEPCES on the client and for the Certificate Enrollment web service on the server. `adsysctl certificate verify --online` makes a best-effort revocation check.

Source: <https://documentation.ubuntu.com/release-notes/26.10/>

### ADSys Group Policy values and membership
Version boundary: Changed in Ubuntu 26.10 with ADSys 0.17.0

GPO values can use `${USER}`, `${HOSTNAME}`, and `${DOMAIN}`, which ADSys expands locally when applying policy. ADSys queries the Global Catalog for group membership so policies can apply to members of groups in other domains in the forest. GPO lookups fall back to the next server in the SSSD `ad_server` list if a domain controller is unreachable, and dconf policies are restored for short-name logins when `use_fully_qualified_names = False`.

Source: <https://documentation.ubuntu.com/release-notes/26.10/>

### FreeRADIUS secret suppression
Version boundary: Changed in Ubuntu 26.10 with FreeRADIUS 3.2.10

New installations suppress secrets by default.

Source: <https://documentation.ubuntu.com/release-notes/26.10/>

## TLS, VPNs, and security tooling

### OpenSSL configuration drop-ins
Version boundary: Added in Ubuntu 24.10

The OpenSSL 3.3 package loads local configuration drop-ins from `/etc/ssl/openssl.conf.d`.

Source: <https://discourse.ubuntu.com/t/oracular-oriole-release-notes/44878>

### OpenSSL TLS group preference and QUIC
Version boundary: Changed in Ubuntu 25.10 with OpenSSL 3.5.3

The default TLS supported-groups list includes and prefers hybrid post-quantum KEM groups. OpenSSL also supports server-side QUIC and the ML-KEM, ML-DSA, and SLH-DSA algorithms.

Source: <https://discourse.ubuntu.com/t/questing-quokka-release-notes/59220>

### PKCS#11 engine migration
Version boundary: Changed in Ubuntu 26.10 with OpenSSL 4

OpenSSL 4 drops engine support. The `libengine-pkcs11-openssl` package now ships only the PKCS#11 provider under `ossl-modules/`. Configurations that reference the `pkcs11` engine need to migrate to the provider.

Source: <https://documentation.ubuntu.com/release-notes/26.10/>

### Generated TLS certificates
Version boundary: Changed in Ubuntu 26.10 with ssl-cert 1.2.0

New keys generated by `make-ssl-cert` default to 3072 bits. Existing 2048-bit keys are unchanged. The command can override the certificate CN and SubjectAltName, and it accepts separate key and certificate paths outside `generate-default-snakeoil`.

Source: <https://documentation.ubuntu.com/release-notes/26.10/>

### strongSwan NTRU support
Version boundary: Removed in Ubuntu 25.10 with strongSwan 6.0.1

strongSwan no longer supports NTRU.

Source: <https://discourse.ubuntu.com/t/questing-quokka-release-notes/59220>

### strongSwan certificate validation and connection inspection
Version boundary: Changed in Ubuntu 26.10 with strongSwan 6.0.7

strongSwan now enforces validity for pre-trusted self-signed certificates and the last certificate in an incomplete trust chain. The `list-conn` event includes IKE/IPsec proposals, and `swanctl --list-conns` accepts the `--ike` filter.

Source: <https://documentation.ubuntu.com/release-notes/26.10/>

### ClamAV archive support
Version boundary: Added in ClamAV 1.4.0, shipped in Ubuntu 25.04

ClamAV can extract ALZ and LHA/LZH archives, identified as `CL_TYPE_ALZ` and `CL_TYPE_LHA_LZH`. Dynamic Configuration via ClamAV `.cfg` signatures can enable or disable each archive format.

Source: <https://discourse.ubuntu.com/t/plucky-puffin-release-notes/48687>

### Sequoia OpenPGP in Main
Version boundary: Added in Ubuntu 26.10

Ubuntu Main includes Sequoia PGP. Its `sq` and `sqv` tools are intended to become the default counterparts to `gpg` and `gpgv`, both of which remain in Main in 26.10.

Source: <https://documentation.ubuntu.com/release-notes/26.10/>
