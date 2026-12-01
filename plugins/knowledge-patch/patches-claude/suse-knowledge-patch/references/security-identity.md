# Security, Identity, and Cryptography

## Mandatory access controls and hardening

### AppArmor selection and upgrade retention

*Leap 16.0 (leap-16.0); Leap 16.0 (leap-16.0-guide).*

Leap 16.0 defaults to SELinux. You can switch to AppArmor after installation. [Switching instructions](https://en.opensuse.org/SDB:AppArmor#Switching_from_SELinux_to_AppArmor_for_Leap_16.0_and_Tumbleweed)

Manual upgrades from Leap 15.6 retain AppArmor by default. The migration tool prompts after migration to keep AppArmor or switch to SELinux.

### AppArmor rule priorities

*Leap 16.0 (leap-16.0-guide).*

AppArmor 4.1 adds the `priority=<number>` rule prefix so profile authors can override other rules.

### SELinux and AppArmor migration

*SLES 16.0 (sles-16-migration).*

SLES 16 removes AppArmor and defaults to enforcing SELinux, so review the AppArmor profiles flagged by the migration tool and convert any required policies. Configuring the system to run SAP applications automatically sets SELinux to permissive mode.

### Regular-file protection default

*SLES 16.0 (16.0-rev-2026-08-04).*

SLES 16.0 enables regular-file security protection by default.

### Yama tracing restrictions

*SLES 16.0 (sles-16-migration).*

SLES 16 supports the Yama security module. Its configurable `ptrace` scopes control debugger and other process attachments. [Tracing controls](https://documentation.suse.com/sles/16.0/html/SLE-differences-faq/index.html#migration-security-yama)

## SSH and administrator access

### Root SSH on new installations

*Leap 16.0 (leap-16.0-guide).*

The installer enables `sshd` automatically only if a root SSH key is configured. Upgrades keep the previous SSH login behavior, and `openssh-server-config-rootlogin` restores password-based root login where it is needed.

### Cockpit root login default

*Leap 15.6 (leap-15.6).*

Cockpit ships with password-based root login disabled. To enable it, remove `root` from `/etc/cockpit/disallowed-users` and run `systemctl restart cockpit.socket`.

### OpenSSH system crypto policy

*SLES 15 SP6 (sles-15-sp6-release-notes).*

OpenSSH 9.6p1 follows the system `crypto-policies` configuration, whose default rejects RSA keys under 2,048 bits. Before the upgrade, inventory saved RSA host keys and verify and record valid replacements for affected hosts.

```sh
grep ssh-rsa ~/.ssh/known_hosts | ssh-keygen -lf -
```

## PAM, directory identity, and SSSD

### PAM on upgrades from SLES 12

*SLES 15 SP6 (sles-15-sp6-release-notes-current).*

After an upgrade from SLES 12 SP4 or earlier, regular accounts can fail to log in because their PAM configuration uses the deprecated `pam_unix2` module. [PAM migration procedure](https://www.suse.com/support/kb/doc/?id=000019703)

### PAM compatibility links

*SLES 16.0 (sles-16-release-notes).*

The migration tool rewrites references to `pam_unix_auth.so`, `pam_unix_acct.so`, `pam_unix_session.so`, and `pam_unix_passwd.so` to `pam_unix.so` throughout `/etc/pam.d/`. Check any templates that will regenerate those files after migration.

### SAP Host Agent PAM migration

*SLES 16.0 (16.0-rev-2026-08-04).*

Migration from SLE 15 corrects the PAM configuration for SAP Host Agent.

### Entra ID authentication

*Leap 16.0 (leap-16.0-guide).*

The `himmelblau` package adds PAM and NSS modules for Linux authentication against Azure Entra ID and integrates with Intune.

### Entra ID authentication flow

*SLES 15 SP7 (sles-15-sp7-release-notes).*

On SP7 the supported `himmelblau` sign-in flow is Device Authorization Grant. Deployments using the experimental MFA flow are outside the supported configuration.

### Running SSSD without root

*SLES 15 SP7 (sles-15-sp7-release-notes).*

SSSD 2.10 runs as root by default and supports running as `sssd` on filesystems with POSIX capabilities. On filesystems such as NFS that lack those capabilities, keep the root service configuration.

Create the following override with `systemctl edit sssd.service`, then run `systemctl daemon-reload` and `systemctl restart sssd`.

```ini
[Service]
User=sssd
Group=sssd
SupplementaryGroups=
```

### Unprivileged SSSD

*SLES 16.0 (16.0-rev-2026-08-04).*

SSSD can run as an unprivileged user.

### NIS removal

*SLES 16.0 (16.0-rev-2026-08-04).*

SLES 16.0 removed NIS. Systems that still use it need a replacement for network identity lookups before migration.

## Signing keys and RPM integrity

### RPM and repository signing key on upgrades

*Leap 15.6 (leap-15.6).*

Leap 15.5 switched to a 4096-bit RSA signing key that Leap 15.4 had already received through a maintenance update. If the upgrade source predates that key, import it manually before upgrading. [Signing key instructions](https://en.opensuse.org/SDB:System_upgrade#0._New_4096_bit_RSA_signing_key)

### Enterprise signing key rollover

*SLES 15 SP6 (sles-15-sp6-release-notes).*

SLE 15 switches from a 2048-bit RSA key to a 4096-bit key for RPM packages, repositories, and ISO signatures. Update verification jobs that pin the previous enterprise key.

### RPM IMA/EVM plug-in

*SLES 15 SP6 (sles-15-sp6-release-notes).*

Install `rpm-imaevmsign` for the RPM plug-in that supports IMA/EVM signing.

## OpenSSL and cryptographic policy

### OpenSSL development package conflict

*SLES 15 SP6 (sles-15-sp6-release-notes).*

OpenSSL 3.1.4 replaces 1.1.1 as the default. Select `libopenssl1_1-devel` for removal during upgrade because the competing development packages are mutually exclusive and the updater leaves the conflict for the administrator to resolve.

### OpenSSL 3.2 default

*SLES 15 SP7 (sles-15-sp7-release-notes).*

SP7 updates the default OpenSSL 3 line to 3.2.3.

### SQL Server 2025 legacy hashes

*SLES 16.0 (16.0-rev-2026-08-04).*

OpenSSL 3 supports the legacy hashing algorithms used by SQL Server 2025.

### SQL Server 2025 legacy hashes on SP6

*SLES 15 SP6 (sles-15-sp6-release-notes-current).*

The SP6 OpenSSL build enables MD2 at compile time. For SQL Server workloads that use legacy hashes, edit the existing provider sections in `/etc/ssl/openssl.cnf` to activate both providers, then confirm that `openssl list -providers` lists both as active.

```ini
[provider_sect]
default = default_sect
legacy = legacy_sect

[default_sect]
activate = 1

[legacy_sect]
activate = 1
```

### Post-quantum key exchange default

*SLES 16.0 (16.0-rev-2026-08-04).*

SLES 16.0 enables post-quantum key exchange by default.

### FIPS 140-3 mode

*SLES 16.0 (sles-16-release-notes).*

FIPS mode is available in SLES 16.0, with certification still pending in the July 2026 release notes. The notes specify that in FIPS mode, SHA-1 is disabled or marked unapproved.

## Service credentials

### Encrypted systemd credentials

*SLES 15 SP6 (sles-15-sp6-release-notes).*

The systemd update adds support for encrypted and authenticated service credentials.
