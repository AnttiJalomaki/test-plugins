# Networking, Security Policy, and Identity

## Network profiles and interface control

### NetworkManager ifcfg migration (41)

Fedora 41 removes `NetworkManager-initscripts-ifcfg-rh`, `NetworkManager-dispatcher-routing-rules`, and `NetworkManager-initscripts-updown`. If automatic migration was disabled on Fedora 39 or 40, convert remaining profiles in `/etc/sysconfig/network-scripts` to NetworkManager keyfiles before upgrading. [Keyfile migration](https://fedoramagazine.org/converting-networkmanager-from-ifcfg-to-keyfiles/)

### Legacy network-scripts removal (41)

Removing `network-scripts` takes out `network.service`, `ifup`, and `ifdown`. Update automation to use commands such as `nmcli connection up PROFILE` and `nmcli connection down PROFILE` for NetworkManager, or `networkctl up IFACE` and `networkctl down IFACE` for systemd-networkd.

### Workstation IPv6 reverse-path filtering (42)

Fedora Workstation sets `IPv6_rpfilter=loose` in `/etc/firewalld/firewalld.conf` so connectivity checks work on multihomed systems. Upgrading keeps a locally customized configuration.

## Cryptographic policy and CA trust paths

### OpenSSL SHA-1 signature policy (41)

The default policy blocks both creation and verification of SHA-1 signatures. For legacy interoperability, `runcp FEDORA40 command args` from the Copr `crypto-policies-extra` tool applies the older policy to one process, and `sudo update-crypto-policies --set FEDORA40` selects it system-wide. [Per-process compatibility tool](https://copr.fedorainfracloud.org/coprs/asosedkin/crypto-policies-extras/)

### Legacy CA trust bundles are removed (44)

Fedora removes `/etc/pki/tls/cert.pem` and the legacy `ca-certificates.crt`, `ca-bundle.crt`, and `ca-bundle.trust.crt` files under `/etc/pki/tls/certs/`, including access through their `/etc/ssl` aliases. Use the TLS library's default trust store or set `/etc/pki/ca-trust/extracted/pem/tls-ca-bundle.pem` where a PEM file path is required. [Affected paths](https://fedoraproject.org/wiki/Changes/droppingOfCertPemFile#Scope)

For an application that still requires the old paths, an administrator can restore them until the next `ca-certificates` update or reinstall. [Temporary restoration](https://fedoraproject.org/wiki/Changes/droppingOfCertPemFile#Temporary_fix)

```sh
sudo update-ca-trust extract --rhbz2387674
```

## FIPS provisioning and boot policy

### FIPS provisioning (42)

Fedora removes `fips-mode-setup`, so provision a new system with `fips=1` on the Anaconda kernel command line or use the Image Builder customization below. For bootc builds, install `crypto-policies-scripts`, run `update-crypto-policies --no-reload --set FIPS`, and put `kargs = ["fips=1"]` in a TOML file under `/usr/lib/bootc/kargs.d/`. [Provisioning options](https://web.archive.org/web/2025/https://docs.fedoraproject.org/en-US/fedora/f42/release-notes/sysadmin/#_fips_mode_setup_has_been_removed_from_fedora)

```toml
[customizations]
fips = true
```

### FIPS policy follows the boot flag (42)

Booting with `fips=1` automatically applies the FIPS crypto policy, including on upgraded systems that previously ran with a different policy. For test systems switched after installation, a separate `/boot` partition also requires `boot=UUID=<boot-partition-uuid>`, and existing LUKS and SSH keys can retain choices made before FIPS was enabled. [Change page](https://fedoraproject.org/wiki/Changes/RemoveFipsModeSetup#Detailed_Description)

## SSSD, SSH, PAM, and login history

### SSSD service user (41)

SSSD defaults to running as `sssd`, with privileged operations delegated to helper processes. Set the service user through systemd configuration if a deployment requires `root`, which still drops root capabilities from the main service.

### SSSD SSH known hosts (41)

The removal of `sss_ssh_knownhostsproxy` requires updating SSH configurations that invoke it. Use the replacement `sss_ssh_knownhosts` to supply host keys through `KnownHostsCommand`.

### SSH-agent PAM authentication package removed (42)

Fedora 42 removes `pam_ssh_agent_auth`. Review PAM stacks and sudo authentication that reference `pam_ssh_agent_auth.so` before upgrading.

### lastlog2 and PAM (43)

Fedora migrates existing `/var/log/lastlog` records to the SQLite-backed `lastlog2` database on upgrade and provides a `lastlog` symlink to the new command. Update custom PAM stacks to use `pam_lastlog2.so`, which records logins for the new database. [Login history migration](https://fedoraproject.org/wiki/Changes/Migrate_to_lastlog2)
