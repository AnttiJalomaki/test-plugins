# Units and Activation

## Service API and environment migrations

### Auxiliary scope API lifecycle

(256-release-notes) The manager's D-Bus method `StartAuxiliaryScope()` moves processes out of a service into a scope that survives stopping or restarting that service. The new scope inherits the source unit's cgroup settings, including its resource limits.

(257) `org.freedesktop.systemd1.StartAuxiliaryScope()` is deprecated because cgroup accounting cannot reliably move with the processes. Avoid depending on the method for new service integration.

(258-release-notes) V258 removes `org.freedesktop.systemd1.StartAuxiliaryScope()`. Callers that still offload workers through this method need to manage their lifetime through a separate unit.

### Environment expansion in transient scopes

(256-release-notes) In v256, `systemd-run --scope` leaves environment references in command arguments literal by default. A future release will enable expansion by default, so scripts that pass literal references can set `--expand-environment=no` explicitly.

(258) `systemd-run --scope` now expands command-line environment references by default, like transient services. Pass `--expand-environment=no` to preserve literal references in arguments.

### UnsetEnvironment is applied after command expansion (2026-09-systemd-systemd-release-notes)

`Exec*=` arguments can expand variables listed in `UnsetEnvironment=` before those variables are removed from the child process environment. Check units that previously relied on a whole-word `$VAR` reference disappearing.

### Notify-reload services must handle the reload signal at readiness (2026-09-systemd-systemd-release-notes)

A `Type=notify-reload` service must catch or block its `ReloadSignal=` before sending `READY=1`. The manager fails startup with a protocol error if the signal still has its default handling.

## Editing units and testing activation conditions

### Unit edits from standard input (256-release-notes)

Use `systemctl edit --stdin` to create a drop-in from a script. It chooses the drop-in path, creates any needed directories, and reloads the manager.

```sh
printf '[Service]
Restart=on-failure
' | systemctl edit --stdin demo.service
```

### Unit paths can use the data directory specifier (256-release-notes)

The unit-file specifier `%D` expands to `$XDG_DATA_HOME` in the user manager and `/usr/share/` in the system manager. For example, `Environment=APP_DATA=%D/demo` points the service at a directory under the appropriate data root.

### Unit conditions can check systemd and glibc versions (258-release-notes)

Use a condition such as `ConditionVersion=systemd >= 258` in `[Unit]`. `ConditionVersion=` can test the running kernel, systemd, or glibc, and the older `ConditionKernelVersion=` remains supported.

### Units can check for a socket at a path (260-release-notes)

In `[Unit]`, set `ConditionPathIsSocket=/run/example.sock` to skip activation if the path does not refer to a socket. Use `AssertPathIsSocket=/run/example.sock` to fail the start job in that case.

### Unit conditions can match architecture-qualified CPU features (2026-09-systemd-systemd-release-notes)

`ConditionCPUFeature=arm64.bti` tests the ARM64 BTI feature. ARM64 feature detection uses ELF hardware capabilities, and the `ARCH.FEATURE` syntax disambiguates feature names on mixed fleets.

### Getty instances need explicit enablement (260)

`getty@.service` now has an `[Install]` section and needs explicit enablement. Run `systemctl enable getty@tty2.service` to enable it on tty2.

## Transient commands and file descriptors

### Explicit names for transient trigger units (258.10-261.2)

`systemd-run --unit=` accepts the trigger unit's suffixed name. With a trigger, `--no-block` queues the start and returns without waiting for the trigger unit to start.

```sh
systemd-run --no-block --unit=example.timer --on-active=5min /usr/bin/true
```

### Transient unit option compatibility (258.10-261.2)

`systemd-run --scope` rejects `--no-block` and `--ignore-failure`, and `--wait` rejects `--remain-after-exit`. JSON output is rejected for scopes, trigger units, forwarded standard I/O, and verbose logging.

### PTY forwarding can wait for activation (258)

Use `systemd-run --pty-late` to start forwarding the terminal after the unit activates, leaving the terminal available for password prompts during activation. Interactive `run0` uses this mode by default.

### Transient services can start in a selected root directory (259)

Use `systemd-run --root-directory=/srv/root /usr/bin/true` to start a service in that root. Both `systemd-run` and `run0` accept `--same-root-dir` to use the caller's root, with `-R` available in `systemd-run`.

### Transient services can start with additional file descriptors (257-release-notes)

When invoking the manager's `StartTransientUnit()` D-Bus method, use the `ExtraFileDescriptor=` property to pass additional descriptors to the service at activation.

### A transient service can take its root as a descriptor (259)

When creating a transient service, pass an open directory descriptor in `RootDirectoryFileDescriptor=` to use that directory as the service root.

### Systemd-notify can wait for a child's readiness (258)

Use `systemd-notify --fork` before a command that sends `READY=1`. The wrapper waits for that notification, then exits and leaves the child running.

## Restarts, reloads, and live updates

### Failed services can restart in debug mode (257)

Set `Restart=on-failure` and `RestartMode=debug` in `[Service]` to retry failed invocations with `DEBUG_INVOCATION=1` and a temporary `LogLevelMax=debug`.

### A service can reset its restart backoff (258-release-notes)

After recovering, a service can send `sd_notify(0, "RESTART_RESET=1")` to reset the automatic restart counter used by `RestartSteps=` and `RestartMaxDelaySec=`.

### Automatic service restarts can add jitter (2026-09-systemd-systemd-release-notes)

`RestartRandomizedDelaySec=` adds a uniformly distributed delay on top of `RestartSec=` and any exponential backoff. For example, spread retries over 5 to 20 seconds with this service configuration.

```ini
[Service]
Restart=on-failure
RestartSec=5s
RestartRandomizedDelaySec=15s
```

### Services can run commands after reload completes (259)

Set `ExecReloadPost=/usr/bin/logger reload-complete` in `[Service]` to run a command once the service's configuration reload has completed.

### Services can refresh credentials and extensions on reload (260)

Set `RefreshOnReload=yes` in `[Service]` to refresh extensions and credentials when the service is reloaded.

### Services can request live-update sessions (2026-09-systemd-systemd-release-notes)

`LUOSession=` asks systemd to create Live Update Orchestrator sessions and pass them through the file descriptor store. With LUO available, `systemd-analyze time` also reports timing across kexec and live-update cycles.

## Jobs, transactions, and manager control

### The service manager expands its Varlink API (259)

The manager exposes service execution settings, supports cgroup and invocation ID filters on `Unit.List()`, and offers `Reload()` and `Reexecute()` through Varlink as well as D-Bus.

### Job transactions can be tracked across log messages (259)

Activation transactions have a per-system unique 64-bit ID recorded in related journal messages. The manager's `TransactionsWithOrderingCycle` D-Bus property exposes transactions with ordering cycles.

### Multi-unit jobs use a single transaction (2026-09-systemd-systemd-release-notes)

The manager's D-Bus `EnqueueUnitJobMany()` queues start, stop, restart, or reload jobs together. With a supporting manager, `systemctl` and `portablectl` use it so ordering dependencies between named units are honored regardless of their command-line order.

### Marked jobs have a dedicated systemctl verb (260)

Use `systemctl enqueue-marked` in place of the deprecated `--marked` option. `Markers=` now accepts `needs-start` and `needs-stop`, and Varlink clients can set those markers with `SetProperties()` and submit them with `EnqueueMarkedJobs()`.

### PID 1 crash action (256-release-notes)

Set `CrashAction=reboot` in the `[Manager]` section of `systemd.conf`, or pass `systemd.crash_action=reboot` on the kernel command line. The action setting supersedes the older `systemd.crash_reboot=` switch.

## Socket activation and connection handling

### Socket hooks can receive listening file descriptors (256)

Set `PassFileDescriptorsToExec=yes` in `[Socket]` to pass the unit's descriptors to `ExecStartPost=`, `ExecStopPre=`, and `ExecStopPost=` through the usual `LISTEN_FDS` protocol.

### UNIX socket connection limits apply per UID (256)

For an `Accept=yes` UNIX socket unit, `MaxConnectionsPerSource=8` caps simultaneous connections from each peer UID, as reported by `SO_PEERCRED`.

### Accepted sockets pass descriptor names and UNIX peer addresses (257)

`FileDescriptorName=` now names the descriptor passed by an `Accept=yes` socket unit. For a UNIX stream connection, the activated service also receives the peer address in `REMOTE_ADDR`.

### Socket units can listen with Multipath TCP (257-release-notes)

Set `SocketProtocol=mptcp` in `[Socket]` to use Multipath TCP for an IP stream listener.

### Socket activation can wait out conflicts (258)

With `DeferTrigger=yes` in `[Socket]`, activation uses the `lenient` job mode, which rejects transactions that would stop an active unit. The socket retries when units stop, up to the timeout set by `DeferTriggerMaxSec=`.

### Accepted socket instances carry connection identifiers (258-release-notes)

For `Accept=yes`, the service instance name includes the Linux socket cookie and, on UNIX sockets, the peer's pidfd inode ID. The service also receives the decimal socket cookie in `SO_COOKIE` for log correlation.

### UNIX sockets can control descriptor passing (258-release-notes)

In `[Socket]`, set `PassPIDFD=yes` to request `SO_PASSPIDFD` for an `AF_UNIX` socket. `AcceptFileDescriptors=` controls `SO_PASSRIGHTS`, which governs acceptance of file descriptors sent by peers.

### Socket activation can validate the pidfd identity (259)

When `LISTEN_PIDFDID` accompanies `LISTEN_PID`, validate it against the receiving process's pidfd inode ID as well as checking the PID. This distinguishes the intended receiver even if a PID has been recycled.

### UNIX socket inode tags enable Varlink discovery (2026-09-systemd-systemd-release-notes)

On Linux 7.0 or later, `.socket` units can tag UNIX socket inodes with `XAttrEntryPoint=`, `XAttrListen=`, and `XAttrAccept=`. Varlink uses `user.varlink` to distinguish these socket roles, and `varlinkctl list-sockets` discovers tagged local entrypoints.

## Calendar timers

### Calendar timers can skip immediate reactivation (257-release-notes)

Set `DeferReactivation=yes` in `[Timer]` with `OnCalendar=`. If an event comes due while the service is still running, the service waits for the next calendar event after it finishes.

### Calendar timers can use a stable randomized offset (258)

Set `RandomizedOffsetSec=` to spread scheduled runs over a window with a stable offset. For example, stagger a weekly job over three days.

```ini
[Timer]
OnCalendar=weekly
RandomizedOffsetSec=3d
```

### Calendar expressions with conflicting dates (258.10-261.2)

`systemd-analyze calendar` and `systemd-run` warn when the weekday in a calendar expression conflicts with its specified date.

## Mount and swap dependencies

### Mount dependencies can be weak (256)

`WantsMountsFor=/srv/data` adds a weak dependency on the mounts for that path. Systemd uses weak mount dependencies for `WorkingDirectory=-…`, `PrivateTmp=yes`, and `nofail` entries in `crypttab`.

### Mount and swap units accept fstab identifiers (256-release-notes)

Use `What=UUID=…` or `What=LABEL=…` in a `.mount` or `.swap` unit to identify its backing device by filesystem UUID or label.

### Fstab mounts can pull in optional units (257-release-notes)

Add `x-systemd.wants=cache.service` to the mount's options in `/etc/fstab` to give its generated `.mount` unit a `Wants=` dependency on `cache.service`.

### Mount options can depend on kernel support (258)

In the options field of an fstab mount or in a mount unit's `Options=`, use `x-systemd.graceful-option=usrquota` to request a kernel mount option when supported. Systemd drops unsupported options marked this way, and the mechanism applies only to kernel options.

### Mount units can consume credentials (258-release-notes)

Set `LoadCredential=`, `SetCredential=`, or `ImportCredential=` in `[Mount]` to provide data to a mount helper through the same credential mechanism used by services.
