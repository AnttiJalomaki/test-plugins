# Networking, Identity, Time, and Security

## Netplan readiness and backend support

### Netplan network readiness (Ubuntu 24.10)

Netplan 1.1 configures `systemd-networkd-wait-online` to wait for link-local addresses and one routable interface. For Raspberry Pi server provisioning that needs connectivity at first boot, set `optional: false` on at least one interface in `network-config` on the boot partition.

### Netplan backend support and DNS readiness (Ubuntu 25.04)

Netplan 1.1.2 supports WPA-PSK-SHA256 Wi-Fi and `routing-policy` with the NetworkManager renderer. Ubuntu's `systemd-networkd-wait-online` integration can also wait for configured DNS servers to be reachable before reporting an interface online.

### Netplan in non-standard Open vSwitch environments (Ubuntu 25.10)

Netplan 1.1.2ubuntu3 supports non-standard Open vSwitch installations, including OVS running inside snap environments.

## DHCP search domains and cloud image overrides

### DHCP search domains with systemd-networkd (Ubuntu 24.10)

Search domains advertised in DHCP leases are no longer applied by default. To restore them, set `UseDomains=true` in the applicable `systemd-networkd` configuration.

### DHCP search domains on cloud images (Ubuntu 25.04)

Cloud images now enable DHCP-provided search domains by setting `UseDomains=true` in `/etc/systemd/networkd.conf.d/50-cloudimg-settings.conf`.

## Chrony sources, NTS, and timezone configuration

### Chrony default pool configuration (Ubuntu 24.10)

The default NTP pools are now defined in `/etc/chrony/sources.d/ubuntu-ntp-pools.sources`. If you retain a customized `/etc/chrony/chrony.conf` during the upgrade, check both files for duplicate or unwanted pools.

### Chrony defaults to Network Time Security (Ubuntu 25.04)

The default sources require TCP 4460 for NTS key exchange and UDP 123 for NTP, and the bootstrap CA at `/etc/chrony/nts-bootstrap-ubuntu.crt` is assigned to certificate set 1 in `/etc/chrony/conf.d/ubuntu-nts.conf`. If the network cannot reach the NTS service, switch to the listed plain NTP servers in `/etc/chrony/sources.d/ubuntu-ntp-pools.sources` or restore the previous source file.

### Chrony is the default time daemon (Ubuntu 25.10)

New installations use Chrony in place of `systemd-timesyncd`. On an upgraded system, migrate with `sudo apt-mark auto systemd-timesyncd && sudo apt install chrony`.

### Timezone configuration (Ubuntu 25.04)

Starting with tzdata 2024b-5, the package updates `/etc/timezone` only if it exists. Read the system timezone from the `/etc/localtime` symlink to the zoneinfo file.

## SSH environment, configuration, and package selection

### SSH login environment changes (Ubuntu 24.10)

The packaged `/etc/pam.d/sshd` drops `user_readenv=1`, so SSH logins stop loading `~/.pam_environment`. To forward selected variables, configure `SendEnv` on the client and `AcceptEnv` on the server. Locale forwarding is already configured by default.

### OpenSSH packaging and host keys (Ubuntu 25.04)

`sshd.service` is now an alias of `ssh.service`, and the new `openssh-client-gssapi` and `openssh-server-gssapi` packages currently pull in their regular counterparts. The package no longer generates DSA host keys.

### OpenSSH 10 configuration and compatibility (Ubuntu 25.10)

OpenSSH 10 adds `version`, `sessiontype`, and `command` criteria for `Match` and glob support for `AuthorizedKeysFile` and `AuthorizedPrincipalsFile`. For example, `Match version OpenSSH_10.*` selects 10.x. DSA support has been removed, and version checks using `OpenSSH_1*` now also match the 10.0 banner.

### OpenSSH Kerberos package selection

Fresh Ubuntu 26.10 installations use the standard OpenSSH builds without GSSAPI or Kerberos. Use `openssh-server-gssapi` and `openssh-client-gssapi` where needed, which replace their standard counterparts and are selected automatically on upgrade when Kerberos or GSSAPI use is detected.

### OpenSSH delegated Kerberos credentials

The GSSAPI server can now store forwarded credentials according to `default_ccache_name` in the target host's `/etc/krb5.conf`. [Ubuntu ccache patch](https://bugs.launchpad.net/ubuntu/+source/openssh-gssapi/+bug/1889548)

### Purging replaced OpenSSH packages

When switching OpenSSH variants, the removed package can appear as `rc` in `dpkg` output. Leave the residual configuration in place until the package being purged includes the fix, because purging the removed variant can delete files required by the active client or server. [Purge issue](https://bugs.launchpad.net/ubuntu/+source/openssh/+bug/2169738)

## AppArmor user namespaces and sudo authentication

### AppArmor user namespaces (Ubuntu 25.04)

The packaged `bwrap-userns-restrict` profile lets bubblewrap create user namespaces while setting up a sandbox, then limits capabilities inside it even for privileged callers. The dedicated BusyBox and Nautilus profiles that allowed user namespaces were removed, so BusyBox `unshare` can no longer create unprivileged user namespaces.

### Original sudo binaries and LDAP packaging (Ubuntu 25.10)

With `sudo-rs` as the default provider, the original sudo binaries have a `.ws` suffix, as in `sudo.ws`. The `sudo-ldap` package was removed. Use LDAP authentication through PAM.

## SSSD failover, LDAP, and cache settings

### SSSD primary-server retries (Ubuntu 24.10)

Set `failover_primary_timeout` to control how often SSSD retries a primary server after connecting to a backup. The default remains 31 seconds.

### SSSD LDAP and cache defaults (Ubuntu 25.04)

SSSD 2.10.1 defaults `ldap_id_use_start_tls` to `true` and removes the `config_file_version` and `reconnection_retries` settings. Drop `sssctl cache-upgrade` from scripts because the service upgrades its cache on startup.

## authd registration, sign-in, and administration

### authd device registration (Ubuntu 25.10)

`authd` supports device registration with Entra ID. Use `authctl` to administer `authd` from the command line.

### authd Entra ID authentication and administration

Enable the new Entra ID flow for password and MFA sign-in across the desktop, terminal, SSH, and Polkit, or for passwordless sign-in with FIDO2 keys, Microsoft Authenticator, or Temporary Access Passes. The release adds `authctl` commands to change home directories and login shells and delete users and groups, and supports per-PAM-service authentication failure delays in `/etc/authd/authd.yaml`. [Authentication flows](https://ubuntu.com/docs/authd/stable-docs/howto/configure-authd/?broker=msentraid#ref-config-auth-flows) · [CLI reference](https://ubuntu.com/docs/authd/stable-docs/reference/cli/)

## ADSys certificate enrollment and Group Policy

### ADSys direct certificate enrollment

ADSys can enroll machine certificates directly against Active Directory Certificate Services over LDAP and MS-ICPR, removing the need for certmonger, CEPCES, and the Certificate Enrollment web service for direct enrollment. Add `--online` to `adsysctl certificate verify` for a best-effort revocation check. [Certificate guide](https://ubuntu.com/docs/adsys/latest/how-to/certificates/)

### ADSys Group Policy scope and values

Group Policy values can use placeholders like `${USER}`, `${HOSTNAME}`, and `${DOMAIN}`, which expand locally when the policy is applied. ADSys checks the Global Catalog for cross-domain group memberships in the forest. [Dynamic values](https://ubuntu.com/docs/adsys/latest/explanation/dynamic-values/)

## OpenSSL, certificates, and OpenPGP

### OpenSSL configuration drop-ins (Ubuntu 24.10)

The packaged OpenSSL 3.3 loads local configuration snippets from `/etc/ssl/openssl.conf.d`.

### OpenSSL 4 and PKCS#11

OpenSSL 4 adds Encrypted Client Hello and removes engines. Migrate configurations that use the `pkcs11` engine to the provider shipped by `libengine-pkcs11-openssl` under `ossl-modules/`. [Package change](https://bugs.launchpad.net/ubuntu/+source/libp11/+bug/2155023)

### Self-signed certificate generation

`make-ssl-cert` now generates 3072-bit keys by default. It accepts separate key and certificate paths outside `generate-default-snakeoil` mode and supports overriding the common name and Subject Alternative Name from the command line.

### Sequoia OpenPGP in Main

Ubuntu 26.10 adds Sequoia to Main. Use `sq` for OpenPGP operations and `sqv` for signature verification.

## strongSwan proposals and certificate checks

### strongSwan NTRU removal (Ubuntu 25.10)

strongSwan 6.0.1 drops NTRU. Update any VPN proposals that require NTRU before upgrading peers.

### strongSwan certificate validity and connection listing

strongSwan 6.0.7 enforces validity periods for pre-trusted self-signed certificates and for the final certificate in an incomplete trust chain. Use the `--ike` filter on `swanctl --list-conns` to narrow connection listings.

## FreeRADIUS secrets and ClamAV scanning

### FreeRADIUS secret suppression

New FreeRADIUS 3.2.10 installations suppress secrets by default. [FreeRADIUS release notes](https://www.freeradius.org/release_notes/)

### ClamAV archive scanning (Ubuntu 25.04)

ClamAV 1.4 recognizes ALZ and LHA/LZH archives as `CL_TYPE_ALZ` and `CL_TYPE_LHA_LZH`. Dynamic configuration signatures can toggle both archive handlers and image fuzzy hashing.
