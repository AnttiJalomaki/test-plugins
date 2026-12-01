# Security, identity, and cryptography

## FIPS, TLS policies, and key formats

### FIPS installation and detection

*Enterprise Linux adoption (`enterprise-linux-10-adoption`).*

RHEL 10 removes `fips-mode-setup` and `/etc/system-fips`. Pass `fips=1` on the installer kernel command line and check `/proc/sys/crypto/fips_enabled` for the running mode.

### TLS crypto policy migration

*Enterprise Linux adoption (`enterprise-linux-10-adoption`).*

`DEFAULT` disables static RSA TLS key exchange, which a custom subpolicy or `LEGACY` can restore. The `SHA1` subpolicy was removed, and legacy peers that need SHA-1 in OpenSSL TLS now require both `LEGACY` and an application cipher string or custom policy with `@SECLEVEL=0`.

### Hybrid-only FUTURE key exchange

*RHEL 10.2.*

The system-wide `FUTURE` policy permits only hybrid ML-KEM key exchange. TLS connections to the distribution CDN fail under this policy, as do Java TLS connections that lack a shared hybrid group.

### OpenSSL private-key migration

*Enterprise Linux adoption (`enterprise-linux-10-adoption`).*

For pre-standard ML-KEM or ML-DSA private keys from the RHEL 10.0 OQS provider, convert to standard PKCS #8 for OpenSSL 3.5 with `openssl pkcs8 -in old.pem -nocrypt -topk8 -out standard.pem`.

### GnuTLS post-quantum TLS

*RHEL 9.8.*

The `PQ` system-wide crypto subpolicy allows GnuTLS 3.8.10 to negotiate hybrid ML-KEM key exchange and ML-DSA-44, ML-DSA-65, and ML-DSA-87 signatures with compatible peers. GnuTLS can export PKCS #12 bundles using PBMAC1, which you should select explicitly when the recipient runs in FIPS mode.

### OpenCryptoki token compatibility

*RHEL 9.8.*

OpenCryptoki 3.26 adds token-specific ML-DSA and ML-KEM support. The software token requires OpenSSL 3.5 or a configured OQS provider, CCA requires library 8.4 or newer, and EP11 requires host library 4.2 or newer and a CEX8P card with minimum firmware of 9.6 on z17 or 8.39 on z16.

### Remote PKCS #11 client packaging

*RHEL 10.2.*

Install `p11-kit-client` for `p11-kit-client.so`, which moved out of `p11-kit-server`. The updated headers expose PKCS #11 3.2 post-quantum definitions.

### Restored CA certificate bundles

*RHEL 10.2.*

The certificate bundles under `/etc/pki/tls` and `/etc/ssl` are restored for applications that load them directly. The transition to directory hashes is deferred to a future major release.

## SSH configuration and key exchange

### OpenSSH host key permissions

*Enterprise Linux adoption (`enterprise-linux-10-adoption`).*

Set SSH host private keys to mode `0600` and remove dependencies on the former `ssh_keys` group. The `ssh-keysign` helper now uses setuid.

### OpenSSH 9.9 defaults and controls

*RHEL 9.8.*

`ssh-keygen` defaults to Ed25519 or to RSA in FIPS mode, and `sshd` now delegates each session to `sshd-session`. Use `PAMServiceName` to select the PAM stack, `PerSourcePenalties` to tune penalties for failed or incomplete authentication, and `ChannelTimeout global=15m` to close all channels after 15 minutes of shared inactivity.

### SSH key exchange in FIPS mode

*RHEL 10.2.*

OpenSSH supports `mlkem768nistp256-sha256` and `mlkem1024nistp384-sha384` in FIPS mode, and system crypto policy enables them there. FIPS mode also permits GSSAPI key exchange with `gss-group14-sha256`, `gss-group16-sha512`, and `gss-nistp256-sha256`.

### Canonical OpenSSH user matching

*RHEL 10.2.*

Set `CanonicalMatchUser yes` in `sshd_config` to evaluate `Match User` against the name resolved through the account database, so AD username aliases and capitalization follow the same restrictions. The `sshd` system role exposes `sshd_CanonicalMatchUser`.

### Server-side GSSAPI delegation

*RHEL 10.2.*

Set `GSSAPIDelegatedCredentials no` in `sshd_config` to reject delegated credentials at the server. The server defaults to `yes`.

### libssh hybrid key exchange

*RHEL 10.2.*

The system crypto policy prioritizes `mlkem768x25519-sha256` for libssh by default. Libssh 0.12 also adds `GSSAPIKeyExchange` and `GSSAPIKexAlgorithms` and raises its minimum RSA key size to 1024 bits.

## SELinux, integrity, and application policy

### SELinux policies for EPEL

*Enterprise Linux adoption (`enterprise-linux-10-adoption`).*

On RHEL 10.1 and later, EPEL-related policy modules are in the CRB packages `selinux-policy-targeted-extra` and `selinux-policy-mls-extra`, replacing the RHEL 10.0 `selinux-policy-epel` package.

### SELinux policy files in image mode

*Enterprise Linux adoption (`enterprise-linux-10-adoption`).*

Use `/etc/selinux/targeted` to locate the installed policy modules in image mode. `rpm -ql` reports `/var/lib/selinux/targeted` for these modules.

### Valkey SELinux domain

*RHEL 9.8.*

Valkey processes now run under `redis_t`, so local SELinux rules for that domain also apply to Valkey.

### SELinux relabeling controls

*RHEL 10.2.*

`restorecon -c PATH` relabels, prints the count, and returns zero only when it relabels at least one file. Use `setfiles -A` when memory is constrained and skipping hard-link context conflict tracking is acceptable.

### AIDE 0.19 configuration migration

*RHEL 9.8.*

Replace `database`, `summarize_changes`, and `grouped` with `database_in`, `report_summarize_changes`, and `report_grouped`. Replace `verbose` and `--verbose` with `log_level` and `report_level`. Use `aide --dry-init` to test initialization without writing a database and `--path-check` to test rule matching.

### fapolicyd filters and database sizing

*RHEL 10.2.*

Use `fapolicyd-cli --file` with `--filter` and test filter rules with `fapolicyd-cli --test-filter`. Set `db_max_size = auto` to let the daemon size its database, and use `fapolicyd-cli --check-ignore_mounts --verbose` to review mount exclusions.

### OpenSCAP command and library changes

*Enterprise Linux adoption (`enterprise-linux-10-adoption`).*

Use `--skip-validation` in place of `--skip-valid`, and update automation that used the removed `oscap ds` composing and splitting subcommands (`sds-compose`, `sds-add`, `sds-split`, `rds-create`, `rds-split`). The `openscap-devel` package is removed and `libopenscap` is now an internal library.

### SOS certificate treatment

*RHEL 9.8.*

Use `--treat-certificates` during SOS cleaning to select whether TLS certificates are removed, obfuscated, or retained in their original binary format.

## Authentication profiles and local authorization

### Authselect ownership of PAM and NSS

*Enterprise Linux adoption (`enterprise-linux-10-adoption`).*

PAM requires `authselect`, and `authselect-libs` owns `/etc/nsswitch.conf` and the managed PAM stacks. `authselect` overwrites direct edits without prompting when it reapplies a managed profile, so store changes in a custom profile or take ownership with `authselect opt-out`.

### Local identity and the SSSD files provider

*Enterprise Linux adoption (`enterprise-linux-10-adoption`).*

New installations default to the `authselect` profile `local`, and upgrades migrate `minimal` to `local`. The SSSD files provider and the `with-files-domain` and `with-files-access-provider` profile features were removed, so use the SSSD proxy provider for local accounts that need smart-card authentication or session recording.

### Account lockout persistence

*RHEL 9.8.*

Jobs run by `crond` and `systemd-user` no longer clear `faillock` counters. A locked account stays locked until the timeout expires or an administrator clears it.

### Sudo policy and auditing controls

*RHEL 9.8.*

Sudo 1.9.17p2 supports regular expressions in `sudoers`, the `log_subcmds` and `intercept` settings, and `json_compact` logging. Use `sudo -N` to avoid updating cached credentials, and use `log_stdin`, `log_stdout`, `log_stderr`, `log_ttyin`, and `log_ttyout` for finer I/O logging control.

### Direct identity provider login

*RHEL 10.2.*

SSSD's generic IdP Technology Preview reads users and groups directly from Keycloak or Entra ID and authenticates using the OAuth 2.0 Device Authorization Grant. For the GDM authentication selector Technology Preview, enable `with-switchable-auth` in `authselect` and configure SSSD for the desired methods.

## SSSD, Kerberos, and Active Directory

### SSSD dynamic DNS over TLS

*Enterprise Linux adoption (`enterprise-linux-10-adoption`).*

Install an `nsupdate` build with DNS-over-TLS support and set `dyndns_dns_over_tls = true` in the SSSD domain configuration. Use `dyndns_tls_ca_cert` for custom CA trust and `dyndns_tls_cert` and `dyndns_tls_key` for client credentials.

### SSSD LDAP discovery

*Enterprise Linux adoption (`enterprise-linux-10-adoption`).*

RHEL 10.1 adds `ldap_read_rootdse`, which defaults to an anonymous read before authentication. Set `ldap_read_rootdse = authenticated` to defer the read until authentication or use `never` to skip it entirely.

### Kerberos PKINIT

*Enterprise Linux adoption (`enterprise-linux-10-adoption`).*

MIT Kerberos removes RSA-mode PKINIT, making `kinit -X flag_RSA_PROTOCOL` ineffective. PKINIT now uses Diffie–Hellman by default.

### FIPS IdM replica compatibility

*Enterprise Linux adoption (`enterprise-linux-10-adoption`).*

A RHEL 10 replica in FIPS mode cannot join a deployment whose Kerberos master key uses AES HMAC-SHA1. Check deployment history before adding the replica, since domains initialized on RHEL 8.6 or earlier can retain that key after server upgrades.

### Active Directory computer removal

*RHEL 9.8.*

Add `--recursive` to `adcli delete-computer` when the computer object has child objects such as BitLocker recovery metadata. This deletes the child objects along with the computer.

## IdM provisioning, certificates, and automation

### FreeIPA Ansible collection names

*Enterprise Linux adoption (`enterprise-linux-10-adoption`).*

The `ansible-freeipa` RPM installs roles and modules under `freeipa.ansible_freeipa`, for example `freeipa.ansible_freeipa.ipahbacrule`. Beginning with RHEL 10.1, the RPM also supports playbooks that reference the `redhat.rhel_idm` collection names.

### IdM authorities backed by an HSM

*Enterprise Linux adoption (`enterprise-linux-10-adoption`).*

Provision a new CA or KRA with HSM-backed keys using `--token-name=HSM-TOKEN` and `--token-library-path=/path/to/pkcs11.so` with `ipa-server-install` when installing both authorities. Moving an existing CA or KRA onto an HSM requires reinstalling that authority with keys on the HSM.

### IdM lifecycle and trust changes

*RHEL 10.2.*

IdM 4.13 defaults to RSNv3 random certificate serials and removes expired certificates after 30 days. NIS server emulation is removed, and the AD trust support matrix adds Windows Server 2025 and drops Windows Server 2012 R2.

### IdM password character credits

*RHEL 10.2.*

IdM password policies accept `--dcredit`, `--ucredit`, `--lcredit`, and `--ocredit`, all mutually exclusive with `--minclasses`. A negative value sets the required count for that class, while a positive value credits characters toward minimum length.

### IdM system accounts for password resets

*RHEL 9.8.*

Use the `ipasysaccount` module to manage a dedicated LDAP-authenticated account and `iparole` to assign password-management privileges. Resets by a configured password reset agent leave the user's password-change-required flag unset.

### IdM passkey automation

*RHEL 9.8.*

Use `ipapasskeyconfig` to set the user-verification requirement for passkeys. The `ipauser` module accepts `passkey` as an authentication type, and `ipahost` and `ipaservice` accept it as an authentication indicator.

### IdM ID ranges

*RHEL 9.8.*

IdM 4.13 supports the full 32-bit ID range. Use `ipa-idrange-fix` to identify users and groups outside existing ranges and propose ranges for them.

### IdM client CA trust refresh

*RHEL 9.8.*

Run `ipa-certupdate --force-server ipa2.example.org` to refresh the local CA trust store from a specific replica when the configured default server is unreachable.

### IdM migration and SSH keys

*RHEL 9.8.*

`ipa-migrate` omits SSH public keys from user accounts and ID overrides. Export them from the source with `ipa user-find --all` or `ldapsearch` and reapply them to the corresponding entries on the destination.

### Modern IdM web UI

*RHEL 9.8.*

The Modern Web UI Technology Preview is available at `/ipa/modern-ui` and from the existing IdM login page.

## Directory Server storage and group configuration

### Directory Server LMDB migration

*Enterprise Linux adoption (`enterprise-linux-10-adoption`).*

Migrate Berkeley DB instances to LMDB for `389-ds-base` on RHEL 10. LMDB settings `nsslapd-mdb-max-size`, `nsslapd-mdb-max-readers`, and `nsslapd-mdb-max-dbs` live under `cn=mdb,cn=config,cn=ldbm database,cn=plugins,cn=config`.

### Directory Server LMDB sizing

*RHEL 9.8.*

Both `dscreate` and `dsconf` accept `k`, `m`, `g`, and `t` size suffixes for the LMDB size limit and align the result to a page boundary. For example, run `dsconf INSTANCE backend config set --mdb-max-size 4g`.

### Directory Server subtree moves

*Enterprise Linux adoption (`enterprise-linux-10-adoption`).*

The `nsslapd-subtree-rename-switch` setting was removed. Use an access control instruction to restrict moves between subtrees.

### Directory Server online TLS refresh

*RHEL 10.2.*

After deploying renewed certificates, run `dsconf INSTANCE config refresh-certs` to use them for new TLS connections without restarting `dirsrv`. If the CA changes, existing LDAPS clients can disconnect with `SERVER_DOWN`.

### Directory Server dynamic groups

*RHEL 10.2.*

Under `cn=config,cn=ldbm database,cn=plugins,cn=config`, set `nsslapd-dynamic-lists-enabled` to `on`. By default, the server evaluates the LDAP search URLs in `memberUrl` on `groupOfURLs` entries and exposes the resulting DNs through `member`.

### Directory Server MemberOf group scope

*RHEL 10.2.*

Set the multivalued `memberOfSpecificGroupFilter`, `memberOfExcludeSpecificGroupFilter`, and `memberOfSpecificGroupOC` attributes in `cn=MemberOf Plugin,cn=plugins,cn=config` to select or exclude specific groups within a suffix. LMDB instances ignore `memberOfDeferredUpdate`.

## Authentication services and device onboarding

### FreeRADIUS support scope

*Enterprise Linux adoption (`enterprise-linux-10-adoption`).*

Supported FreeRADIUS deployments use IdM as the backend through Kerberos, LDAP, or PAM, or use FreeRADIUS as an authentication source for IdM through the Python 3 module. The MySQL, PostgreSQL, SQLite, unixODBC, Perl, and REST modules are outside the RHEL 10 offering.

### Go-based FIDO Device Onboarding

*RHEL 10.2.*

The supported implementation ships as `go-fdo-client`, `go-fdo-server`, and the `go-fdo-server-{manufacturer,owner,rendezvous}` packages. Deploy these components together since the older `fdo-*` RPMs and container images use an incompatible Technology Preview implementation.
