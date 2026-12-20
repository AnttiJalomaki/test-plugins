# Homed, Users, and Sessions

## Home directories and user records

### SSH login can unlock homed directories
Version boundary: Added in v256

An SSH login can now unlock a `systemd-homed` home directory during login, removing the need to unlock it separately beforehand.

Source: <https://github.com/systemd/systemd/releases/tag/v256>

### Automatic nscd cache flushing was dropped
Version boundary: Removed in v257

Systemd stopped automatically flushing the `nscd` user and group database caches.

Source: <https://github.com/systemd/systemd/releases/tag/v257>

### Sysusers can create fully locked accounts
Version boundary: Added in v257

Use the `u!` rule type, for example `u! example - "Example service"`, to lock the entire account. A full account lock also matters for authentication methods such as SSH public keys. Systemd’s own service users now use fully locked accounts.

Source: <https://github.com/systemd/systemd/releases/tag/v257>

### Homed users can choose a home area at login
Version boundary: Added in v258

For a homed user `alice`, log in as `alice%proj1` to use `~/Areas/proj1` under the primary home as `$HOME` with the same UID and GID. Set the default with `homectl update alice --default-area=proj1`. The area login syntax is unavailable over SSH, and full graphical sessions lack a per-area user manager in this release.

Source: <https://lwn.net/Articles/1028275/>

### Tmpfs allocations have per-user quotas
Version boundary: Added in v258

Regular users default to 80% of the size of `/dev/shm` and of `/tmp` when it is on tmpfs. For example, `homectl update alice --tmp-limit=20%` lowers Alice's `/tmp` limit to 20%.

Source: <https://lwn.net/Articles/1028275/>

### Homed can register an existing home from its user record
Version boundary: Added in v258

`homectl register -` reads an existing home’s user record from standard input and registers the account locally without creating a home directory. For automatic registration at boot, provide the record in a `home.register.*` system credential.

Source: <https://github.com/systemd/systemd/releases/tag/v258>

### Credentials can provision static user and group records
Version boundary: Added in v258

Supply JSON records through system credentials named `userdb.user.*` or `userdb.group.*`. `systemd-userdb-load-credentials.service` runs `userdbctl load-credentials` to install the records under `/run/userdb/` with the corresponding UID/GID links and membership files.

Source: <https://github.com/systemd/systemd/releases/tag/v258>

### Homed can add recovery keys to existing accounts
Version boundary: Added in v259

Run `homectl update alice --recovery-key=yes` to add a recovery key after account creation.

Source: <https://github.com/systemd/systemd/releases/tag/v259>

### Homed first boot skips shell and group prompts by default
Version boundary: Changed in v259

`systemd-homed-firstboot.service` now turns off the prompts for a login shell and supplementary groups. On interactive first-boot invocations of `homectl`, `--prompt-shell=` and `--prompt-groups=` control the two prompts.

Source: <https://github.com/systemd/systemd/releases/tag/v259>

### User records can be searched by UUID
Version boundary: Added in v259

User records now support a UUID field. Use `userdbctl --uuid=` to search by UUID, or use the userdb Varlink API for a server-side UUID search.

Source: <https://github.com/systemd/systemd/releases/tag/v259>

### New encrypted homes use fscrypt v2 by default
Version boundary: Changed in v262

New fscrypt-backed homes use v2 policies, making the key visible across mount namespaces and containers through the filesystem keyring. Existing v1 homes still support unlock, rekey, and deactivation. There is no in-place policy conversion.

Source: <https://github.com/systemd/systemd/releases/tag/v262>

## Login sessions and console access

### Logind signals a secure attention request
Version boundary: Added in v257

Pressing Ctrl+Alt+Shift+Esc makes logind emit `org.freedesktop.login1.SecureAttentionKey` to request a secure login dialog. Logind configuration can suppress this handling.

Source: <https://github.com/systemd/systemd/releases/tag/v257>

### Logind can broker hidraw descriptors
Version boundary: Added in v257

An unprivileged client can obtain a `hidraw` descriptor through logind’s session device API. Logind suspends access when the session switches away, as it does for DRM and evdev devices.

Source: <https://github.com/systemd/systemd/releases/tag/v257>

### System-account PAM sessions can lose their user manager
Version boundary: Changed in v258

Logind now assigns root and system accounts `background-light` when it would have inferred `background`, and assigns non-root system accounts `user-light` when it would have inferred `user`. These classes skip the per-user manager for affected sessions such as cron or FTP. To retain user services for those sessions, set an explicit `class=` on `pam_systemd.so` or supply `XDG_SESSION_CLASS` to the PAM stack.

Source: systemd-v258-news.md

### Logind sessions end when their leader exits
Version boundary: Changed in v258

Logind tracks a session leader with a pidfd and stops the session immediately when that process exits. The file descriptor returned by `CreateSession()` and related D-Bus calls is now unused.

Source: systemd-v258-news.md

### Services can request passwords through PAM
Version boundary: Changed in v258

When a service with `PAMName=` opens a PAM session that asks for a password, systemd now forwards the request to its password agents. This can prompt at boot to unlock a homed user's home when lingering is enabled.

Source: systemd-v258-news.md

### Getty instances require explicit enabling
Version boundary: Changed in v260

`getty@.service` now has an `[Install]` section and instances must be explicitly enabled, for example with `systemctl enable getty@tty2.service`.

Source: systemd-v260-news.md

### Session device access without a local seat
Version boundary: Added in v260

Logind and udev can grant access to specific devices through `xaccess` for sessions marked via the `XDG_SESSION_EXTRA_DEVICE_ACCESS` PAM environment variable. This can give a graphical session without a local seat access to GPU render devices.

Source: systemd-v260-news.md

## Sleep and inhibitors

### Sleep and homed lock freeze user sessions
Version boundary: Changed in v256

Systemd freezes user sessions on entry to sleep or when locking a homed-managed home. Proprietary NVIDIA driver packagers may set `Environment=SYSTEMD_SLEEP_FREEZE_USER_SESSIONS=false` in service drop-ins for `systemd-suspend.service` and related sleep services, and `Environment=SYSTEMD_HOME_LOCK_FREEZE_SESSION=false` in a drop-in for `systemd-homed.service`.

Source: <https://www.mail-archive.com/systemd-devel@lists.freedesktop.org/msg49813.html>

### Generic sleep operation
Version boundary: Added in v256

`systemctl sleep` calls logind's `org.freedesktop.login1.Manager.Sleep()`, which selects suspend-then-hibernate, suspend, hybrid sleep, or hibernate based on support and configuration. Configure the choice with `SleepOperation=` and query availability via `CanSleep()`.

Source: <https://github.com/systemd/systemd/releases/tag/v256>

### Block inhibitors also apply to privileged callers
Version boundary: Changed in v257

Logind honors `block` inhibitors even when the caller holds the lock or is root. Use `block-weak` to retain the previous behavior for a lock. A privileged caller can still bypass inhibitors with `--force` or `--check-inhibitors=no`.

Source: <https://www.mail-archive.com/systemd-devel@lists.freedesktop.org/msg50398.html>

### Hibernation on external power
Version boundary: Added in v257

Set `HibernateOnACPower=no` in `sleep.conf` to defer hibernation during suspend-then-hibernate until the system is disconnected from external power.

Source: <https://www.mail-archive.com/systemd-devel@lists.freedesktop.org/msg50398.html>

### Logind power queries return more inhibitor states
Version boundary: Changed in v260

Logind’s Manager D-Bus methods `CanPowerOff()`, `CanReboot()`, `CanSuspend()`, and related calls can now return `inhibited`, `inhibitor-blocked`, or `challenge-inhibitor-blocked`. Clients can distinguish temporary inhibitor restrictions from administrator policy.

Source: systemd-v260-news.md

### Inhibitor listings support filters and JSON
Version boundary: Added in v260

`systemd-inhibit --list` supports JSON output and filters `--what=`, `--who=`, `--why=`, and `--mode=`. For example, `systemd-inhibit --list --mode=block` lists block inhibitors.

Source: <https://github.com/systemd/systemd/releases/tag/v260>

### PAM sessions can hold block inhibitors
Version boundary: Added in v262

Use `pam_systemd.so` options `inhibit=` and `inhibit-why=` or environment variables `XDG_SESSION_INHIBIT` and `XDG_SESSION_INHIBIT_WHY` to request block inhibitor locks held until the PAM session closes.

Source: <https://github.com/systemd/systemd/releases/tag/v262>

## Run0

### Run0 defers forwarding the terminal until activation
Version boundary: Changed in v258

Interactive `run0` now waits for the transient unit to finish activation before forwarding the terminal, allowing password agents to prompt without competing for the TTY. Use `systemd-run --pty-late` to request the same behavior for a transient service.

Source: systemd-v258-news.md

### Run0 can skip starting the target user manager
Version boundary: Added in v258

Use `run0 --lightweight=yes` to select a lightweight PAM session class and avoid starting the target account's per-user service manager.

Source: <https://github.com/systemd/systemd/releases/tag/v258>

### Run0 can elevate a session while retaining its UID
Version boundary: Added in v259

`run0 --empower` keeps the caller's UID and `$HOME` while granting the full ambient capability mask and membership in the `empower` group, which polkit recognizes. Programs that authorize solely by UID may still reject privileged operations.

Source: systemd-v259-news.md

### Run0 manages temporary polkit authorizations
Version boundary: Added in v262

`run0` accepts the sudo-compatible `-k`/`--reset-timestamp` and `-K`/`--remove-timestamp` to revoke temporary authorization and `-v`/`--validate` to refresh it. `-n` and `--non-interactive` alias `--no-ask-password`.

Source: <https://github.com/systemd/systemd/releases/tag/v262>
