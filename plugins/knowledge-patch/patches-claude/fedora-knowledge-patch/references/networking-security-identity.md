# Networking, Security Policy, and Identity

## Network profiles and firewall configuration

### NetworkManager ifcfg profiles
Version boundary: Removed in Fedora 41

NetworkManager drops `NetworkManager-initscripts-ifcfg-rh`, `NetworkManager-dispatcher-routing-rules`, and `NetworkManager-initscripts-updown`. If automatic migration was disabled on Fedora 39 or 40, convert any remaining profiles in `/etc/sysconfig/network-scripts` to NetworkManager keyfiles before upgrading.

Source: <https://fedoraproject.org/wiki/Changes/RemoveIfcfgSupportInNM>

### Legacy network-scripts
Version boundary: Removed in Fedora 41

`network-scripts` provided `network.service` and the legacy `ifup` and `ifdown` commands. Replace calls to those commands in local scripts with `nmcli connection up` or `nmcli connection down` for NetworkManager, or `networkctl up` or `networkctl down` for systemd-networkd.

```sh
nmcli connection up "$profile"
nmcli connection down "$profile"
```

Source: <https://fedoraproject.org/wiki/Changes/NetworkScriptsRemoval>

### Predictable interface names in Fedora Cloud
Version boundary: Changed in Fedora 41

Fedora Cloud removes `net.ifnames=0` from the image kickstart. New images use predictable interface names, so provisioning that assumes `eth0` needs to account for the new names.

Source: <https://docs.fedoraproject.org/en-US/fedora/f41/release-notes/sysadmin/#consistent-device-naming-in-fedora-cloud>

### Workstation IPv6 reverse-path filtering
Version boundary: Changed in Fedora 42

Workstation defaults to `IPv6_rpfilter=loose` in `/etc/firewalld/firewalld.conf` so connectivity checks can work on multihomed systems. An upgrade applies the new value if the file was unmodified and retains customized configurations.

Source: <https://docs.fedoraproject.org/en-US/fedora/f42/release-notes/sysadmin/#workstation-firewalld-loose>

### Libvirt virtual-network firewall backend
Version boundary: Changed in Fedora 41

Libvirt prefers nftables for virtual networks when its userspace tools are installed, and firewalls other than firewalld can require explicit rules for guest-to-host DHCP, DNS, and SSH. If Docker's forwarding policy blocks guests, set the following in `/etc/libvirt/network.conf` and restart `virtnetworkd`.

```ini
firewall_backend = "iptables"
```

Source: <https://fedoraproject.org/wiki/Changes/LibvirtVirtualNetworkNFTables>

## OpenSSL and FIPS policy

### OpenSSL rejects SHA-1 signatures by default
Version boundary: Changed in Fedora 41

OpenSSL blocks both the creation and verification of SHA-1 signatures by default. Software that relies on those signatures needs to move away from SHA-1.

Source: <https://fedoraproject.org/wiki/Changes/OpenSSLDistrustSHA1SigVer>

### OpenSSL ENGINE support
Version boundary: Deprecated in Fedora 41

Fedora disables building packages against the OpenSSL ENGINE API while preserving its ABI. Applications using engines should migrate to OpenSSL providers.

Source: <https://docs.fedoraproject.org/en-US/fedora/f41/release-notes/sysadmin/#deprecate-openssl-engine>, <https://fedoraproject.org/wiki/Releases/41/ChangeSet#Deprecate_Openssl_engine_support>

### FIPS provisioning without fips-mode-setup
Version boundary: Removed in Fedora 42

Provision FIPS mode with `fips=1` on Anaconda's kernel command line or with the Image Builder customization below. For bootc disk images, install `crypto-policies-scripts`, run `update-crypto-policies --no-reload --set FIPS` during the build, and ship a TOML file containing `kargs = ["fips=1"]` under `/usr/lib/bootc/kargs.d/`.

```toml
[customizations]
fips = true
```

Switching after installation is discouraged because installation and first boot may already have made choices incompatible with FIPS mode. If post-install activation is necessary and `/boot` is a separate partition, pass `boot=UUID=<boot-partition-uuid>` along with `fips=1`. On upgrade, a system booted in FIPS mode automatically gets the FIPS policy if it was configured with a different policy.

Source: <https://docs.fedoraproject.org/en-US/fedora/f42/release-notes/sysadmin/#_fips_mode_setup_has_been_removed_from_fedora>, <https://fedoraproject.org/wiki/Changes/RemoveFipsModeSetup>

### OpenSSL certificate bundle paths
Version boundary: Removed in Fedora 44

The detailed change records removal of `/etc/pki/tls/cert.pem` so OpenSSL defaults to the hashed certificate directory, and the ChangeSet lists the overall change as in progress. Software that uses that path, its `/etc/ssl/cert.pem` alias, or the legacy `ca-certificates.crt`, `ca-bundle.crt`, and `ca-bundle.trust.crt` bundles under `/etc/pki/tls/certs/` should prefer the TLS library defaults or use `/etc/pki/ca-trust/extracted/pem/tls-ca-bundle.pem` if an explicit bundle is required.

End users can temporarily restore the bundles until `ca-certificates` is updated or reinstalled. The change strongly discourages using this option in spec files or automation.

```sh
update-ca-trust extract --rhbz2387674
```

Source: <https://fedoraproject.org/wiki/Changes/droppingOfCertPemFile>, <https://fedoraproject.org/wiki/Releases/44/ChangeSet#Dropping_of_cert.pem_file>

## Authentication and identity

### SSSD service user
Version boundary: Changed in Fedora 41

SSSD defaults to the `sssd` account, selected through its systemd service configuration. Even when configured to run as `root`, SSSD drops root capabilities except for a few privileged helpers.

Source: <https://docs.fedoraproject.org/en-US/fedora/f41/release-notes/sysadmin/#SSSD>

### SSSD SSH known-hosts command
Version boundary: Removed in Fedora 41

`sss_ssh_knownhostsproxy` was removed. Use `sss_ssh_knownhosts` and consult its man page when updating the SSH client configuration.

Source: <https://docs.fedoraproject.org/en-US/fedora/f41/release-notes/sysadmin/#_removal_of_the_sss_ssh_knownhostsproxy_tool>

### SSH-agent PAM authentication
Version boundary: Removed in Fedora 42

Fedora no longer ships `pam_ssh_agent_auth`, so PAM configurations that reference the module lose that authentication mechanism.

Source: <https://docs.fedoraproject.org/en-US/fedora/f42/release-notes/sysadmin/#pam-ssh-agent-auth-removed>

### Last-login records and PAM
Version boundary: Changed in Fedora 43

`lastlog2` and `pam_lastlog2` replace the old command and PAM module, and a `lastlog` symlink preserves the command name. The upgrade imports existing records from `/var/log/lastlog` into the new SQLite database, with PAM recording subsequent logins.

Source: <https://fedoraproject.org/wiki/Changes/Migrate_to_lastlog2>
