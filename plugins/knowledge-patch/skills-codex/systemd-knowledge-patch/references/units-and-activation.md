# Units and Activation

## Unit operations, ordering, and transactions

### Optional mount dependencies
Version boundary: Added in v256

`WantsMountsFor=/srv/cache` in `[Unit]` pulls in the mounts needed for that path using `Wants=`. Mount dependencies added for `WorkingDirectory=-…`, `PrivateTmp=yes`, and `crypttab` entries with `nofail` now use the same optional dependency behavior.

Source: <https://github.com/systemd/systemd/releases/tag/v256>

### Generators can detect soft-reboot generations
Version boundary: Added in v257

The manager sets `$SYSTEMD_SOFT_REBOOTS_COUNT` for generator processes to the number of soft reboots since the kernel started.

Source: <https://github.com/systemd/systemd/releases/tag/v257>

### Socket activation can defer conflicting starts
Version boundary: Added in v258

Set `DeferTrigger=yes` and `DeferTriggerMaxSec=30s` in `[Socket]` to give the socket up to 30 seconds to retry a conflicting activation. The trigger uses the new `lenient` job mode, which rejects a transaction that would stop a running unit and lets the socket retry activation when a unit stops.

Source: systemd-v258-news.md

### The manager exposes transactions with ordering cycles
Version boundary: Added in v259

Read the manager's `TransactionsWithOrderingCycle` D-Bus property to inspect transactions with ordering cycles. Messages about a job activation transaction now carry its per-system unique 64-bit transaction ID as an additional log field.

Source: <https://github.com/systemd/systemd/releases/tag/v259>

### Marked jobs have a dedicated systemctl command
Version boundary: Added in v260

Use `systemctl enqueue-marked` in place of the deprecated `--marked` option. `Markers=` now accepts `needs-start` and `needs-stop`, and is currently the sole property writable through the Varlink counterpart of `SetProperties()`.

Source: systemd-v260-news.md

### Basic units can come from the manager binary
Version boundary: Added in v262

PID 1 can load its embedded copies of basic units such as `basic.target`, `sysinit.target`, and `multi-user.target` if it cannot load unit files from disk. On-disk units and masks take precedence. A container can use systemd as PID 1 without installing those unit files.

Source: <https://github.com/systemd/systemd/releases/tag/v262>

### Start, stop, restart, and reload jobs can share a transaction
Version boundary: Added in v262

The manager's D-Bus `EnqueueUnitJobMany()` method queues jobs for multiple units in one transaction so ordering dependencies apply regardless of the order the units were named. `systemctl` and `portablectl` use it when available and fall back to per-unit calls with older managers or in unsupported cases.

Source: <https://github.com/systemd/systemd/releases/tag/v262>

### Architecture-qualified CPU conditions
Version boundary: Added in v262

`ConditionCPUFeature=` supports arm64 ELF hardware capabilities and accepts architecture-qualified feature names, for example `ConditionCPUFeature=arm64.bti` in `[Unit]`.

Source: <https://github.com/systemd/systemd/releases/tag/v262>

## Service lifecycle, readiness, and reloads

### Services can reset their restart backoff
Version boundary: Added in v258

Send `sd_notify(0, "RESTART_RESET=1")` from a service to reset its automatic restart counter. This resets its progress through the delays configured by `RestartSteps=` and `RestartMaxDelaySec=`.

Source: <https://github.com/systemd/systemd/releases/tag/v258>

### Systemd-notify can wait for a child to report readiness
Version boundary: Added in v258

Use `systemd-notify --fork /usr/local/bin/example-daemon` to start a program that sends sd_notify messages. The wrapper waits for `READY=1` and exits while the child continues running.

Source: <https://github.com/systemd/systemd/releases/tag/v258>

### Services can run commands after reloading
Version boundary: Added in v259

Set `ExecReloadPost=` in `[Service]` to run a command once the service's configuration reload has completed.

Source: <https://github.com/systemd/systemd/releases/tag/v259>

### Reloads can control credential and extension refresh
Version boundary: Added in v260

Use the `[Service]` setting `RefreshOnReload=` to control whether reloading the service also refreshes its credentials and extensions.

Source: systemd-v260-news.md

### Oneshot services reject cgroup exit tracking
Version boundary: unversioned, documented as of 2026-07-23

`Type=oneshot` services reject `ExitType=cgroup`.

Source: <https://api.github.com/repos/systemd/systemd/compare/v261.1...v261.2>, <https://api.github.com/repos/systemd/systemd/compare/v260.3...v260.4>, <https://api.github.com/repos/systemd/systemd/compare/v259.7...v259.8>, <https://api.github.com/repos/systemd/systemd/compare/v258.9...v258.10>

### Notify-reload services must handle the reload signal at readiness
Version boundary: Changed in v262

A `Type=notify-reload` service must catch or block `ReloadSignal=` before sending `READY=1`. Otherwise startup fails with a protocol error.

Source: <https://github.com/systemd/systemd/releases/tag/v262>

### Random delay for automatic service restarts
Version boundary: Added in v262

Set `RestartRandomizedDelaySec=15s` in `[Service]` to add a uniformly distributed delay of up to 15 seconds on top of `RestartSec=` and any restart backoff.

Source: <https://github.com/systemd/systemd/releases/tag/v262>

### Service units can receive live update sessions
Version boundary: Added in v262

`LUOSession=` lets systemd create Live Update Orchestrator sessions for a service and pass them through the file descriptor store.

Source: <https://github.com/systemd/systemd/releases/tag/v262>

## Socket activation and descriptor passing

### Socket unit hooks can receive descriptors
Version boundary: Added in v256

Set `PassFileDescriptorsToExec=yes` in a unit's `[Socket]` section to pass the sockets via `$LISTEN_FDS` to `ExecStartPost=`, `ExecStopPre=`, and `ExecStopPost=`. A start hook can then configure the already allocated sockets.

Source: <https://www.mail-archive.com/systemd-devel@lists.freedesktop.org/msg49813.html>

### Per-UID connection limits on Unix sockets
Version boundary: Changed in v256

In an `Accept=yes` socket unit using `AF_UNIX`, `MaxConnectionsPerSource=8` limits concurrent connections to eight per source UID. Systemd obtains the UID via `SO_PEERCRED`.

Source: <https://github.com/systemd/systemd/releases/tag/v256>

### Descriptor names on per-connection sockets
Version boundary: Changed in v257

For a socket with `Accept=yes`, `FileDescriptorName=client` now names the passed connection descriptor `client`. Previously these sockets always passed the name `connection`.

Source: <https://www.mail-archive.com/systemd-devel@lists.freedesktop.org/msg50398.html>

### Unix stream socket activation sets REMOTE_ADDR
Version boundary: Changed in v257

A per-connection service activated by an `AF_UNIX` stream socket now receives the peer’s Unix socket address in `$REMOTE_ADDR`. This extends the variable beyond IP sockets.

Source: <https://github.com/systemd/systemd/releases/tag/v257>

### Transient services can receive extra descriptors
Version boundary: Added in v257

Set the `ExtraFileDescriptor=` unit property on a transient service created with the manager’s `StartTransientUnit()` D-Bus method to pass additional file descriptors to service processes at activation.

Source: <https://github.com/systemd/systemd/releases/tag/v257>

### Socket activation identifies the recipient by pidfd inode
Version boundary: Added in v259

The `LISTEN_FDS` protocol now includes `LISTEN_PIDFDID`, the inode ID of the intended recipient's pidfd. A process can check its own pidfd inode ID as well as `LISTEN_PID` to distinguish a recycled PID from the original process.

Source: systemd-v259-news.md

## Transient services, scopes, and capsules

### Capsules run a service manager under a transient identity
Version boundary: Added in v256

Start a capsule with `systemctl start capsule@demo.service` and inspect its units with `systemctl --capsule=demo list-units`. The capsule has a user service manager with home `/var/lib/capsules/demo` and a dynamic user identity that exists while the manager runs. `systemd-run` also accepts `--capsule=` or `-C`.

Source: <https://www.mail-archive.com/systemd-devel@lists.freedesktop.org/msg49813.html>

### Auxiliary scopes survive service restarts
Version boundary: Added in v256

The manager's `StartAuxiliaryScope()` D-Bus method moves selected service processes into a scope that keeps running when the original service stops or restarts. The new scope copies the originating unit's cgroup properties, retaining its limits.

Source: <https://www.mail-archive.com/systemd-devel@lists.freedesktop.org/msg49813.html>

### StartAuxiliaryScope D-Bus method
Version boundary: Deprecated in v257

`org.freedesktop.systemd1.StartAuxiliaryScope()` is deprecated and may be removed in a future release. Cgroup accounting data cannot be reliably migrated with the processes moved into the auxiliary scope.

Source: <https://www.mail-archive.com/systemd-devel@lists.freedesktop.org/msg50398.html>

### The auxiliary scope D-Bus method is gone
Version boundary: Removed in v258

The manager no longer exports `org.freedesktop.systemd1.StartAuxiliaryScope()`.

Source: systemd-v258-news.md

### Transient scopes expand environment variables by default
Version boundary: Changed in v258

`systemd-run --scope` now expands environment variables in command arguments by default. To pass a literal variable reference, use a command such as `systemd-run --scope --expand-environment=no /usr/bin/echo '$HOME'`.

Source: <https://github.com/systemd/systemd/releases/tag/v258>

### Transient trigger names and nonblocking starts
Version boundary: Changed in v261.2, v260.4, v259.8, v258.10

`systemd-run` accepts explicit trigger unit names and honors `--no-block` when starting trigger units.

Source: <https://api.github.com/repos/systemd/systemd/compare/v261.1...v261.2>, <https://api.github.com/repos/systemd/systemd/compare/v260.3...v260.4>, <https://api.github.com/repos/systemd/systemd/compare/v259.7...v259.8>, <https://api.github.com/repos/systemd/systemd/compare/v258.9...v258.10>

### Incompatible systemd-run options are rejected
Version boundary: Changed in v261.2, v260.4, v259.8, v258.10

`systemd-run --scope` rejects `--no-block` and `--ignore-failure`, and `--wait` rejects services configured to remain after exit. JSON output is rejected for scopes and trigger units and when forwarding standard I/O or using verbose logs.

Source: <https://api.github.com/repos/systemd/systemd/compare/v261.1...v261.2>, <https://api.github.com/repos/systemd/systemd/compare/v260.3...v260.4>, <https://api.github.com/repos/systemd/systemd/compare/v259.7...v259.8>, <https://api.github.com/repos/systemd/systemd/compare/v258.9...v258.10>

## Execution environments and timers

### The double-exclamation command prefix is ignored
Version boundary: Removed in v258

Systemd ignores the former ambient-capability compatibility prefix `!!` on `ExecStart=` and related directives.

Source: <https://github.com/systemd/systemd/releases/tag/v258>

### Timers can use a stable randomized offset
Version boundary: Added in v258

Set `RandomizedOffsetSec=6h` in a unit's `[Timer]` section to add a randomized but stable offset to its scheduled elapse time.

Source: <https://github.com/systemd/systemd/releases/tag/v258>

### Calendar tools warn about weekday and date conflicts
Version boundary: Changed in v261.2, v260.4, v259.8, v258.10

`systemd-analyze` and `systemd-run` warn when a calendar expression specifies a weekday that conflicts with its date.

Source: <https://api.github.com/repos/systemd/systemd/compare/v261.1...v261.2>, <https://api.github.com/repos/systemd/systemd/compare/v260.3...v260.4>, <https://api.github.com/repos/systemd/systemd/compare/v259.7...v259.8>, <https://api.github.com/repos/systemd/systemd/compare/v258.9...v258.10>

### UnsetEnvironment applies after command-line expansion
Version boundary: Changed in v262

`ExecStart=` and related directives can expand variables listed in `UnsetEnvironment=`. The variables are then removed from the executed process's environment. Units relying on whole-word `$VAR` arguments disappearing need updating.

Source: <https://github.com/systemd/systemd/releases/tag/v262>

## Unit listings and inspection

### Varlink unit listings can filter by invocation
Version boundary: Added in v259

The service manager's Varlink `Unit.List()` method can filter by cgroup or invocation ID.

Source: <https://github.com/systemd/systemd/releases/tag/v259>
