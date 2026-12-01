# Homed, Users, and Sessions

## Session lifetime and user-manager activation

### Lightweight background sessions (256-release-notes)

Use the `background-light` logind session class for background jobs that can run with the user's service manager stopped. This class leaves `user@.service` inactive if it was already stopped.

### System-account logins may omit the user manager (258)

Automatically classified PAM sessions for system accounts can now use `background-light` or `user-light`, which skip starting the user manager. If a job needs per-user services, set a class such as `class=background` in its `pam_systemd.so` entry or supply `XDG_SESSION_CLASS=background` to the PAM stack.

### Logind sessions end when their leader exits (258)

Logind tracks the leader through a pidfd and stops the session when that process exits. Keeping the descriptor returned by `CreateSession()` open no longer extends the session lifetime.

### A PAM login can omit logind session registration (258-release-notes)

Set `class=none` on a `pam_systemd.so` entry to skip logind session allocation. These logins are excluded from logind's per-user and per-session resource accounting.

## PAM environments, passwords, and login prompts

### PAM services get the login environment by default (256-release-notes)

Setting `PAMName=` now implies `SetLoginEnvironment=yes`. Set `SetLoginEnvironment=no` explicitly in a service that needs to suppress that environment setup.

### Service PAM sessions can ask for a password (258-release-notes)

A PAM password request from a unit with `PAMName=` now goes through `systemd-ask-password`. For example, a lingering homed user can be prompted at boot to unlock their home so their user manager can start.

### Login credentials can customize shell prompts (257-release-notes)

Supply `shell.prompt.prefix`, `shell.prompt.suffix`, or `shell.welcome` as credentials. At login they become `SHELL_PROMPT_PREFIX`, `SHELL_PROMPT_SUFFIX`, and `SHELL_PROMPT_WELCOME`, which `/etc/profile.d/70-systemd-shell-extra.sh` uses for interactive shells.

## Sleep transitions, session freezing, and hibernation

### Sleep and homed freeze user sessions (256)

Sleep services freeze user sessions during sleep transitions, and homed freezes sessions while locking a home. For a driver that needs userspace running through these transitions, set `Environment=SYSTEMD_SLEEP_FREEZE_USER_SESSIONS=false` in the relevant sleep service drop-ins and `Environment=SYSTEMD_HOME_LOCK_FREEZE_SESSION=false` in the `systemd-homed.service` drop-in.

### Sleep can follow logind policy (256)

`systemctl sleep` asks logind to choose a supported operation according to `SleepOperation=`. The corresponding login1 manager API exposes `Sleep()`, `CanSleep()`, and the selected `SleepOperation` property.

### Stale hibernation metadata is cleared on boot (256-release-notes)

`systemd-hibernate-clear.service` clears the `HibernateLocation` EFI variable when the resume device is missing, preventing subsequent boots from retaining stale resume metadata.

### Suspend-then-hibernate can defer hibernation on AC power (257-release-notes)

Set `HibernateOnACPower=no` under `[Sleep]` in `sleep.conf` to suppress hibernation in suspend-then-hibernate mode until AC power is disconnected.

## Inhibitor enforcement, queries, and PAM locks

### Strong logind inhibitors also apply to privileged callers (257)

`block` inhibits the operation even when root or the lock holder requests it. Use `--check-inhibitors=no` for an explicit privileged override, or take an inhibitor with `systemd-inhibit --mode=block-weak COMMAND` when the older caller exemptions are needed.

### Logind reports inhibitor outcomes separately (260)

Handle `inhibited`, `inhibitor-blocked`, and `challenge-inhibitor-blocked` in clients of logind's D-Bus `CanPowerOff()`, `CanReboot()`, `CanSuspend()`, and related methods. These results distinguish temporary inhibitors from administrator policy.

### Inhibitor listings support filters and JSON (260-release-notes)

Run `systemd-inhibit --list --what=sleep --mode=block --json=pretty` to list blocking sleep inhibitors as JSON. Use `--who=` and `--why=` to filter by the inhibitor's owner description or reason.

### PAM sessions can take block inhibitor locks (2026-09-systemd-systemd-release-notes)

Set `inhibit=` and `inhibit-why=` on `pam_systemd.so`, or use `$XDG_SESSION_INHIBIT` and `$XDG_SESSION_INHIBIT_WHY`. The module holds the block inhibitors until the PAM session closes.

## Maintenance shutdowns and session device access

### Logind can schedule a maintenance shutdown (257-release-notes)

Use `DesignatedMaintenanceTime=` in `logind.conf` to set the time for an automatically scheduled shutdown.

### Logind signals a secure-attention request (257-release-notes)

Watch for the `SecureAttentionKey` D-Bus signal from logind to display a secure login dialog when the user presses Ctrl+Alt+Shift+Esc.

### Logind can grant session-managed access to hidraw (257-release-notes)

Session controllers can acquire hidraw file descriptors through logind's device API. Access is suspended when the session switches away, as with evdev and DRM devices.

### Remote sessions can receive device access (260)

Use the `xaccess` udev mechanism and the PAM environment variable `XDG_SESSION_EXTRA_DEVICE_ACCESS=` to grant selected devices to eligible sessions. This can give a remote graphical session GPU render access without a local seat.

## Homed migration, trust, and boot registration

### Homed can import trust and adopt existing homes (258)

Use `homectl add-signing-key --key-name=old-host.public` with the old host's public key, then use `homectl adopt` for an existing `.home` file or `.homedir` tree. Use `homectl register -` with a user record on standard input when the home already exists elsewhere and only needs local registration.

### Homed can register a supplied record at boot (258-release-notes)

Provide a user record in a `home.register.*` system credential to register an existing home automatically at boot. When migrating a record manually, `homectl --seize=yes register -` strips its old signatures to take local ownership of the record read from standard input.

## Home unlock, recovery, and encryption policies

### Homed can unlock a home at SSH login (256-release-notes)

SSH login can now unlock a locked homed home directory as part of authentication.

### Homed can add recovery keys to existing accounts (259)

Use `homectl update alice --recovery-key=yes` to add a recovery key after account creation.

### LUKS home key replacement order (258.10-261.2)

Homed creates replacement LUKS keyslots before deleting old ones. Key changes therefore need room to add the new slots while the old slots still exist.

### New fscrypt homes use v2 policies (2026-09-systemd-systemd-release-notes)

New fscrypt-backed homes use the filesystem keyring, making the key visible across mount namespaces and containers. Homed still unlocks, rekeys, and deactivates v1 homes, which require recreation to switch policy versions.

## Home areas and per-user tmpfs quotas

### Homed can select a home area at login (258)

Create `~/Areas/work` and log in as `alice%work` to select that area for `$HOME` and `$XDG_RUNTIME_DIR` under Alice's existing UID. Set the default with `homectl update alice --default-area=work` or select an area with `run0 --area=work` when switching users, since v258 supports area selection through local text logins and run0.

### Login assigns per-user tmpfs quotas (258)

Regular users default to 80 percent of the capacity of `/dev/shm` and of `/tmp` when the latter uses tmpfs. For example, use `homectl update alice --tmp-limit=20%` to override the `/tmp` limit in Alice's record.

## User record assets, aliases, and UUID lookup

### Homed stores public assets beside the user record (256-release-notes)

User record blob directories hold public data such as profile images and login backgrounds. Use `homectl update alice --avatar=./avatar.png --login-background=./background.png` to set those assets for an existing account.

### User records accept aliases and realm-qualified names (258-release-notes)

Add an `aliases` array to give a user additional login names. With `realm` set, the primary name and aliases also work with the realm suffix, for example `alice@lab` for a record in realm `lab`.

### Userdb supports lookup by record UUID (259)

Use `userdbctl --uuid=UUID user` to look up a user record by UUID. The Varlink userdb API supports server-side UUID lookup as well.

## System accounts, credentials, and allocation floors

### Automatic nscd cache flushing was removed (257)

If an account provisioning workflow relies on systemd to invalidate nscd's passwd or group cache, arrange for that invalidation in the workflow.

### Sysusers can lock an entire account (257)

Use `u!` in a sysusers definition to create a fully locked system account, including for non-password authentication. For example, `u! demo - "Demo service" /var/lib/demo` locks the account created for the service.

### Static user and group records can arrive as credentials (258)

Supply JSON records as `userdb.user.*` and `userdb.group.*` credentials to populate `/run/userdb/` through `systemd-userdb-load-credentials.service`. The loader also generates UID and GID lookup links and membership files.

### Pkg-config exports system UID and GID allocation floors (259-release-notes)

Query `pkg-config --variable=system-alloc-uid-min systemd` or `pkg-config --variable=system-alloc-gid-min systemd` for the minimum IDs used when allocating system accounts and groups.

## Homed first-boot prompts

### Homed's first-boot service skips shell and group prompts (259)

The first-boot service disables both prompts by default. For interactive setup that needs them, pass `--prompt-shell=yes` and `--prompt-groups=yes` to homectl.

## Privilege elevation and capsules

### Run0 can elevate privileges under the caller's UID (259)

`run0 --empower` keeps the caller's UID and `$HOME` while granting the full ambient capability mask and membership in the `empower` group for Polkit authorization. Programs that require UID 0 still need a root session.

### Capsules run a user manager under a transient identity (256)

A capsule starts a separate per-user manager with a dynamic account and a home under `/var/lib/capsules/<name>`. Target it with `--capsule=` or `-C` on tools such as `systemctl` and `systemd-run`.

```sh
systemctl start capsule@workers.service
systemd-run --capsule=workers /usr/bin/true
```

## Terminal device permissions

### Terminal devices are private by default (258)

TTY and PTY device nodes now default to mode `0600`, equivalent to starting with `mesg n`. Distributions can restore the old default at build time with `-Dtty-mode=0620`.
