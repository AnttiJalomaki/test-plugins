# Security, Identity, and Cryptography

## Mandatory access controls and hardening

### Leap SELinux and AppArmor choices

Leap 16.0 (`leap-16.0`); Leap 16.0 (`leap-16.0-guide`).

Leap 16.0 defaults to SELinux. You can switch to AppArmor after installation. [Switching instructions](https://en.opensuse.org/SDB:AppArmor#Switching_from_SELinux_to_AppArmor_for_Leap_16.0_and_Tumbleweed)

Manual upgrades from Leap 15.6 retain AppArmor by default. The migration tool prompts after migration to keep AppArmor or switch to SELinux.

AppArmor 4.1 adds the `priority=<number>` rule prefix so profile authors can override other rules.

### SELinux and AppArmor migration

SLES 16 migration (`sles-16-migration`).

SLES 16 removes AppArmor and defaults to enforcing SELinux, so review the AppArmor profiles flagged by the migration tool and convert any required policies. Configuring the system to run SAP applications automatically sets SELinux to permissive mode.

### Regular-file protection default

SLES 16.0 (`16.0-rev-2026-08-04`).

SLES 16.0 enables regular-file security protection by default.

### Kernel hardening through tuned

SLES 16.0 (`16.0-rev-2026-08-04`).

A `tuned` profile centralizes activation of kernel hardening settings.

### Yama tracing restrictions

SLES 16 migration (`sles-16-migration`).

SLES 16 supports the Yama security module. Its configurable `ptrace` scopes control debugger and other process attachments. [Tracing controls](https://documentation.suse.com/sles/16.0/html/SLE-differences-faq/index.html#migration-security-yama)

### RPM IMA/EVM plug-in

SLES 15 SP6 (`sles-15-sp6-release-notes`).

Install `rpm-imaevmsign` for the RPM plug-in that supports IMA/EVM signing.

## Accounts, login, and PAM

### Cockpit root login default

Leap 15.6 (`leap-15.6`).

Cockpit ships with password-based root login disabled. To enable it, remove `root` from `/etc/cockpit/disallowed-users` and run `systemctl restart cockpit.socket`.

### Root SSH on new installations

Leap 16.0 (`leap-16.0-guide`).

The installer enables `sshd` automatically only if a root SSH key is configured. Upgrades keep the previous SSH login behavior, and `openssh-server-config-rootlogin` restores password-based root login where it is needed.

### Primary groups for new users

Leap 16.0 (`leap-16.0-guide`).

`USERGROUPS_ENAB` in `/usr/etc/login.defs` makes newly created accounts use a primary group matching their username, including on upgrades that kept the default login configuration. Add accounts to `users` explicitly where existing policy requires that membership, and update group ownership on inherited home files when needed.

```sh
find "$HOME" -group users -exec chgrp myuser {} \;
```

### Wheel authentication policy

SLES 16 migration (`sles-16-migration`).

New installations include `sudo-policy-wheel-auth-self` and put the first user in `wheel`. The policy prompts `wheel` members for their own password when authenticating with `sudo -i`, `kexec`, or Polkit and prompts other users for the root password.

### PAM on upgrades from SLES 12

SLES 15 SP6 (`sles-15-sp6-release-notes-current`).

After an upgrade from SLES 12 SP4 or earlier, regular accounts can fail to log in because their PAM configuration uses the deprecated `pam_unix2` module. [PAM migration procedure](https://www.suse.com/support/kb/doc/?id=000019703)

### SAP Host Agent PAM migration

SLES 16.0 (`16.0-rev-2026-08-04`).

Migration from SLE 15 corrects the PAM configuration for SAP Host Agent.

### PAM compatibility links

SLES 16.0 (`sles-16-release-notes`).

The migration tool rewrites references to `pam_unix_auth.so`, `pam_unix_acct.so`, `pam_unix_session.so`, and `pam_unix_passwd.so` to `pam_unix.so` throughout `/etc/pam.d/`. Check any templates that will regenerate those files after migration.

## Identity services

### Entra ID authentication

Leap 16.0 (`leap-16.0-guide`).

The `himmelblau` package adds PAM and NSS modules for Linux authentication against Azure Entra ID and integrates with Intune.

### Entra ID authentication flow

SLES 15 SP7 (`sles-15-sp7-release-notes`).

On SP7 the supported `himmelblau` sign-in flow is Device Authorization Grant. Deployments using the experimental MFA flow are outside the supported configuration.

### Unprivileged SSSD

SLES 16.0 (`16.0-rev-2026-08-04`); SLES 15 SP7 (`sles-15-sp7-release-notes`).

SLES 16.0 supports running SSSD as an unprivileged user.

On SLES 15 SP7, SSSD 2.10 runs as root by default and supports running as `sssd` on filesystems with POSIX capabilities. On filesystems such as NFS that lack those capabilities, keep the root service configuration.

Create the following SP7 override with `systemctl edit sssd.service`, then run `systemctl daemon-reload` and `systemctl restart sssd`.

```ini
[Service]
User=sssd
Group=sssd
SupplementaryGroups=
```

### NIS removal

SLES 16.0 (`16.0-rev-2026-08-04`).

SLES 16.0 removed NIS. Systems that still use it need a replacement for network identity lookups before migration.

### OpenLDAP migration window

SLES 15 SP6 (`sles-15-sp6-release-notes`).

OpenLDAP is available again in SLE 15 SP5 and SP6 to give deployments time to migrate to 389 Directory Server.

### OpenLDAP 2.5 package

SLES 15 SP7 (`sles-15-sp7-release-notes`).

SP7 GA adds `openldap2_5` for installations that still need an OpenLDAP server during migration to `389-ds`.

### OpenLDAP 2.4 compatibility and shim limits

SLES 16.0 (`16.0-rev-2026-08-04`); SLES 16.0 (`sles-16-release-notes`).

SLES 16.0 offers an OpenLDAP 2.4 compatibility package.

The compatibility shims expose the OpenLDAP 2.4 `libldap` and `liblber` library names while linking to OpenLDAP 2.6. Applications must use the public API and avoid the two GSSAPI functions removed in 2.6.

## Signing keys and cryptographic policy

### RPM and repository signing key on upgrades

Leap 15.6 (`leap-15.6`).

Leap 15.5 switched to a 4096-bit RSA signing key that Leap 15.4 had already received through a maintenance update. If the upgrade source predates that key, import it manually before upgrading. [Signing key instructions](https://en.opensuse.org/SDB:System_upgrade#0._New_4096_bit_RSA_signing_key)

### Enterprise signing key rollover

SLES 15 SP6 (`sles-15-sp6-release-notes`).

SLE 15 switches from a 2048-bit RSA key to a 4096-bit key for RPM packages, repositories, and ISO signatures. Update verification jobs that pin the previous enterprise key.

### OpenSSH system crypto policy

SLES 15 SP6 (`sles-15-sp6-release-notes`).

OpenSSH 9.6p1 follows the system `crypto-policies` configuration, whose default rejects RSA keys under 2,048 bits. Before the upgrade, inventory saved RSA host keys and verify and record valid replacements for affected hosts.

```sh
grep ssh-rsa ~/.ssh/known_hosts | ssh-keygen -lf -
```

### OpenSSL development package conflict

SLES 15 SP6 (`sles-15-sp6-release-notes`).

OpenSSL 3.1.4 replaces 1.1.1 as the default. Select `libopenssl1_1-devel` for removal during upgrade because the competing development packages are mutually exclusive and the updater leaves the conflict for the administrator to resolve.

### OpenSSL 3.2 default

SLES 15 SP7 (`sles-15-sp7-release-notes`).

SP7 updates the default OpenSSL 3 line to 3.2.3.

### Post-quantum key exchange default

SLES 16.0 (`16.0-rev-2026-08-04`).

SLES 16.0 enables post-quantum key exchange by default.

### FIPS 140-3 mode

SLES 16.0 (`sles-16-release-notes`).

FIPS mode is available in SLES 16.0, with certification still pending in the July 2026 release notes. The notes specify that in FIPS mode, SHA-1 is disabled or marked unapproved.

### SQL Server 2025 legacy hashes

SLES 16.0 (`16.0-rev-2026-08-04`); SLES 15 SP6 (`sles-15-sp6-release-notes-current`).

In the SLES 16.0 revision, OpenSSL 3 supports the legacy hashing algorithms used by SQL Server 2025.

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

## Hardware cryptography and image inspection

### Protected-key disk encryption on s390x

SLES 15 SP7 (`sles-15-sp7-release-notes`).

Select `paes-xts-plain64` in YaST Partitioner after configuring a Crypto Express adapter in CCA or EP11 mode. EP11 requires CEX7S or newer, and LUKS2 lets you choose an AES data key or an AES cipher key.

### OpenSSL PKCS #11 provider on s390x

SLES 16.0 (`sles-16-release-notes`).

Use `openssl-pkcs11` in place of `openssl-ibmpkcs11`. The replacement provider also supports applications that fork.

### openCryptoki CCA token

SLES 16.0 (`sles-16-release-notes`).

The openCryptoki CCA token is available on x86-64 and ppc64le.

### Secure Execution image inspection

SLES 16.0 (`sles-16-release-notes`).

Use `pvimg info` to inspect Secure Execution image information on s390x. Unencrypted Secure Execution images can serve as generic images.

### CPACF capability inspection

SLES 16.0 (`sles-16-release-notes`).

Use `cpacinfo` from `s390-tools` to check supported CPACF Message Security Assist levels, instructions, and subfunctions.
