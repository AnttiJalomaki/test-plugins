# Operations and Security

## Security updates and AUR review

### Upgrade rsync daemons and clients immediately (3.4.0)

Upgrade `rsync` to `3.4.0-1` or newer and reboot immediately on every Arch Linux system running an rsync daemon or client, including mirrors that serve signed packages. Anonymous read access to a vulnerable daemon can allow remote code execution, and a compromised server can read or overwrite arbitrary files on connected vulnerable clients.

### Update the system CA bundle immediately (2026-10-arch-linux-release-notes)

Upgrade all Arch systems immediately to `ca-certificates-mozilla` version `3.131.1-1` or later. The update removes or invalidates compromised eMudhra intermediate CA certificates that could otherwise enable man-in-the-middle attacks.

### Upgrade PHP on systems with publicly exposed applications (2026-10-arch-linux-release-notes)

If a system publicly exposes a PHP application, immediately upgrade `php` to `8.5.12` or later, `php-legacy` to `8.3.36` or later, or both as applicable. Earlier versions in these branches are vulnerable to remote code execution through `CVE-2026-109618` and `CVE-2026-109619`. [ASA-202610-1](https://security.archlinux.org/ASA-202610-1) and [ASA-202610-2](https://security.archlinux.org/ASA-202610-2)

### Review AUR changes before updating (2026-h1-platform)

During the June 2026 incident involving malicious AUR package adoptions and updates, Arch advised reviewing all changes to PKGBUILD files and install scripts before updating. Report suspicious package commits to Arch staff via the `aur-general` mailing list.

## Remote access and encrypted storage

### Restart sshd immediately after upgrading (9.8p1)

After upgrading Arch Linux to `openssh-9.8p1`, the existing SSH daemon cannot accept new connections. On remote hosts, restart the service immediately after the upgrade:

```sh
systemctl try-restart sshd
```

### Re-enroll TPM2 for LUKS unlocking after upgrading mkinitcpio (2026-09-arch-linux-release-notes)

Starting with `mkinitcpio` package version `42-1`, the `systemd` hook includes `systemd-pcrosseparator.service`, which changes measurements for PCRs 0–7, 9, and 12–14. If TPM2 unlocking for a LUKS volume uses this hook and depends on any of those PCRs, re-enroll TPM2 for that volume.

- For pinned PCR values, see [systemd-cryptenroll(1)](https://man.archlinux.org/man/systemd-cryptenroll.1) or the [ArchWiki guide](https://wiki.archlinux.org/title/Systemd-cryptenroll).
- For a custom policy with `systemd-pcrlock-make-policy.service` disabled, see [systemd-pcrlock(8)](https://man.archlinux.org/man/core/systemd/systemd-pcrlock.8).

## Arch service outages

### Use packaged mirrors when archlinux.org is down (2025-q3-operations)

If the mirror list endpoint that Reflector uses is unavailable, use the mirrors listed in `pacman-mirrorlist`.

### Verify installation images obtained from mirrors (2025-q3-operations)

During a main-site outage, download the ISO from an Arch mirror that carries it, such as a geomirror. Verify its integrity and confirm that the signature comes from `0x3E80CA1A8B89F69CBA57D98A76A5EF9054449A5C` or another trusted Arch installation-image signing key.

### Retrieve AUR build files from GitHub (2025-q3-operations)

If `aur.archlinux.org` is down, clone the package's branch from Arch's GitHub mirror. Set `pkgname` to the package name.

```sh
git clone --branch "$pkgname" --single-branch https://github.com/archlinux/aur.git "$pkgname"
```

### Read packaged ArchWiki snapshots (2025-q3-operations)

If `wiki.archlinux.org` is down, use the recent article snapshots in `arch-wiki-docs` or `arch-wiki-lite`.

## Package-source licensing

### 0BSD licensing for Arch package sources (2024-11)

Under RFC 40, Arch Linux announced plans to license all of its package sources, including `PKGBUILD` files, under `0BSD`. Starting 2024-11-19, Arch planned to send each contributor one email listing all their contributions over the course of a week.

- If you agree to the change, no action is required.
- To object, reply to the notification email.
- If you contributed and missed the notification, contact `package-sources-licensing@archlinux.org`.
