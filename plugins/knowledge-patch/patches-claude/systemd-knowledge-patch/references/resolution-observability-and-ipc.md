# Resolution, Observability, and IPC

## DNS routing and interface scoping

### Per-query single-label DNS (256-release-notes)

`resolvectl query --relax-single-label=yes printer` allows unicast DNS for the single-label name on that query.

### Resolved can route domains through delegate zones (258)

A `/etc/systemd/dns-delegate.d/*.dns-delegate` drop-in can associate one or more DNS servers with a search or routing domain. This gives queries for that domain a lookup scope independent of the interface configuration.

### DNS delegation can set packet marks (260)

Set `FirewallMark=42` in a resolved DNS delegate definition to mark that delegate's outgoing DNS traffic for Linux routing or firewall rules.

### NSS resolution can be limited to one interface (260)

Set `SYSTEMD_NSS_RESOLVE_INTERFACE` in the environment of callers using `nss-resolve` to limit their lookups to a specific interface.

## DNS record policy, trust, and fallbacks

### Resolved can refuse selected DNS record types (258-release-notes)

Set `RefuseRecordTypes=AAAA` under `[Resolve]` in `resolved.conf` to refuse AAAA lookups. The setting accepts a list of record types.

### Resolved drops DNS0 from its default fallback list (259-release-notes)

`systemd-resolved` removed DNS0 from its built-in fallback DNS server list following the DNS provider's shutdown.

### DNS over TLS verification per link (258.10-261.2)

In v259.8, v260.4, and v261.2, resolved applies certificate verification when `DNSOverTLS=yes` is set on the link.

### Resolvectl can return authenticated cryptographic records as JSON (2026-09-systemd-systemd-release-notes)

`resolvectl openpgp --json=pretty` and `resolvectl tlsa --json=pretty` emit only authenticated records of the implied type and reject a conflicting `--type=`. Lookup failures in JSON mode carry structured resolver error fields.

## Local resolution hooks and DNS-SD lifetimes

### Resolved accepts local name resolution hooks (259)

A privileged service can bind an AF_UNIX Varlink socket under `/run/systemd/resolve.hook/` and implement `io.systemd.Resolve.Hook` to answer, deny, or pass through resolution requests. Machined supplies names of local guests, and networkd's DHCP lease hostname hook is enabled by default on host-side networks for local nspawn and vmspawn guests.

### DNS-SD registrations follow the bus connection (2026-09-systemd-systemd-release-notes)

Keep the D-Bus connection that called `org.freedesktop.resolve1.Manager.RegisterService()` open for the lifetime of the advertisement. A one-shot `busctl` or `gdbus` call loses the registration when it exits. Use a `.dnssd` file for a registration independent of the client.

### Browse mDNS services across interfaces (260-release-notes)

Pass `ifindex=0` to resolved's `BrowseServices()` IPC method to browse all mDNS interfaces in one call.

## Inspecting DNS configuration

### Resolved can return its full DNS configuration as JSON (259)

Use `resolvectl --json=pretty status` to fetch the full configuration in one reply through the `DumpDNSConfiguration()` Varlink method.

## Journal storage and seal verification

### Journald defaults to persistent storage (259)

Journald now defaults to `Storage=persistent`. Set `Storage=auto` in `journald.conf` or build with `-Djournal-storage-default=auto` to retain selection based on the presence of `/var/log/journal`.

### Journal storage can be set by credential (256-release-notes)

Journald reads the `journal.storage` credential when selecting its storage mode. For example, supply `volatile` as its contents to request in-memory journal storage.

### Journal seal verification uses OpenSSL (2026-09-systemd-systemd-release-notes)

Forward Secure Sealing moved from libgcrypt to OpenSSL. Without sealing support, readers can still open sealed files and skip seal verification.

## Journal forwarding, remote storage, and gateway filters

### Journald forwards Journal Export Format to sockets (256)

Set `ForwardToSocket=` in `journald.conf` or supply the `journald.forward_to_socket` credential with an IP, UNIX, or vsock address. Use `MaxLevelSocket=` to filter by severity. `systemd-journal-remote` can now receive over UNIX sockets and vsock.

### Journal remote output directory (258.10-261.2)

In v260.4 and v261.2, `systemd-journal-remote` no longer creates `/var/log/journal/remote` itself. Ensure the directory exists if launching the daemon directly with an output path there.

### Journal Gateway time filters (256-release-notes)

Add `realtime=<since>:<until>` to a `systemd-journal-gatewayd` request URL to bound the retrieved entries by realtime. Either bound may be omitted.

## Journal invocation, field, and namespace queries

### Journal queries can select one service invocation (257-release-notes)

Use `journalctl -u demo.service -I` for the latest invocation of `demo.service`. Pass an invocation ID to `--invocation=` to select a specific run.

### Journal field listing and namespace lookup (258.10-261.2)

`journalctl --fields` rejects entry filters. When reading namespaced journals under an alternate root, journalctl uses that root's machine ID to select the namespace.

### Journal field values reject entry filters (2026-09-systemd-systemd-release-notes)

`journalctl -F FIELD` and `journalctl --field=FIELD` reject entry filters such as unit, boot, time, cursor, or grep. Query the matching entries and extract the field from those results when you need filtered values.

## Journal following, synchronization, and Varlink access

### Journal followers can drain pending logs on interrupt (258)

Run `journalctl --follow --synchronize-on-exit=yes` to print entries submitted before Ctrl-C before exiting. Follow mode now exits successfully on SIGINT, SIGTERM, and a disconnected output pipe.

### Journald synchronization can finish while logging continues (258-release-notes)

Unprivileged clients can call journald's Varlink `Synchronize()`. It waits for messages queued before the call to reach disk and can return while later messages are still arriving.

### Journal entries over Varlink (260-release-notes)

Use the `GetEntries()` method on journalctl's Varlink interface to retrieve journal entries programmatically.

### Journal Varlink queries can follow new entries (2026-09-systemd-systemd-release-notes)

Call `io.systemd.JournalAccess.GetEntries` with `{"follow": true}` to receive the requested backlog and then stream new matching entries until the client disconnects.

## Coredump retention, symbols, and kernel sockets

### Core dumps have a longer default retention period (256-release-notes)

The default core dump retention period is now two weeks, up from three days.

### Coredump can look for debug symbols inside a container (257)

Set `EnterNamespace=yes` under `[Coredump]` in `coredump.conf` to let the host look for symbols in the crashed process's mount namespace. This defaults to off and is useful when the container cannot process its own core dumps.

### Coredumps can use a persistent kernel socket (2026-09-systemd-systemd-release-notes)

On Linux 6.17 or newer, `systemd-coredump-register.service` registers the socket used by `systemd-coredumpd.service` via `kernel.core_pattern`. Reload `systemd-coredumpd.service` after changing `coredump.conf`, or stop and disable it if the deployment manages `kernel.core_pattern` itself.

## Execution timestamps and transaction diagnostics

### Execution handoff timestamps (256-release-notes)

Service units expose `ExecMainHandoffTimestamp` and `ExecMainHandoffTimestampMonotonic` over D-Bus, recording the point just before control passes to the executable. For mount, swap, and socket units, inspect handoff timing in `systemd-analyze dump`.

### Service exit messages include elapsed time (259-release-notes)

The service manager's exit log message now includes wall-clock runtime alongside CPU time.

### Job transactions can be tracked across log messages (259)

Activation transactions have a per-system unique 64-bit ID recorded in related journal messages. The manager's `TransactionsWithOrderingCycle` D-Bus property exposes transactions with ordering cycles.

## Varlink streaming, transports, errors, and descriptors

### Varlink streaming replies can be collected into JSON (256-release-notes)

Pass `--collect` to `varlinkctl call` to collect the replies from a streaming method in a single JSON array. For remote calls, the new `ssh:` transport requires OpenSSH 9.4 or newer.

### Varlink over SSH can start a remote server (257)

Use an `ssh-exec:` address with `varlinkctl` to launch a remote executable and speak Varlink to it. Use `ssh-unix:` for a remote UNIX socket, with the old `ssh:` prefix still accepted.

### Varlink scripts can accept specific errors (257-release-notes)

Pass `--graceful=` with a Varlink error name to make `varlinkctl` treat that particular error as success.

### Varlink calls can pass descriptors through the shell (258)

Use `varlinkctl call --push-fd=` to send descriptors over a local UNIX socket. With `--exec`, the executed program receives the JSON reply on standard input and reply descriptors through the `LISTEN_FDS` protocol.

### Streaming Varlink calls can signal readiness (259)

`varlinkctl --more` sends `READY=1` through `NOTIFY_SOCKET` when the first reply arrives. A wrapper can use that notification to detect when the reply stream has started.

## Varlink discovery and transport bridges

### Varlink service discovery (260)

Publish a Varlink socket by symlinking it under `/run/varlink/registry/`. Use `varlinkctl list-registry` to enumerate registered endpoints, which a Varlink HTTP bridge can also expose.

### Custom Varlink URL transports (260)

For an otherwise unrecognized URL scheme, `sd_varlink_connect_url()` looks for an executable with the scheme's name in `/usr/lib/systemd/varlink-bridges/`. It starts the executable with one end of a UNIX socket pair passed through `LISTEN_FDS`.

### UNIX socket inode tags enable Varlink discovery (2026-09-systemd-systemd-release-notes)

On Linux 7.0 or later, `.socket` units can tag UNIX socket inodes with `XAttrEntryPoint=`, `XAttrListen=`, and `XAttrAccept=`. Varlink uses `user.varlink` to distinguish these socket roles, and `varlinkctl list-sockets` discovers tagged local entrypoints.

## Varlink schemas and server lifecycle

### Varlink wildcard fields and v260-rc1 compatibility (260-release-notes)

Use `SD_VARLINK_ANY` in a Varlink interface schema for a field that can hold values of different types. Rebuild sd-varlink clients compiled with v260-rc1 headers because v260-rc2 restored the previous numeric values of existing `sd_varlink_field_type_t` members.

### Varlink clients can reset the relative timeout (259)

Call `sd_varlink_set_relative_timeout(link, 0)` to restore the default timeout.

### Varlink servers can exit cleanly on termination signals (259)

Pass `SD_VARLINK_SERVER_HANDLE_SIGTERM` or `SD_VARLINK_SERVER_HANDLE_SIGINT` to `sd_varlink_server_new()` to have `sd_varlink_server_loop_auto()` exit cleanly on the selected signal.

## Event loops and device monitors

### sd-event child watchers can leave reaping to the caller (259)

Pass `WNOWAIT` to `sd_event_add_child()` or `sd_event_add_child_pidfd()` to keep the child waitable after notification and reap it separately.

### An sd-event loop can exit when its sources are idle (259)

Call `sd_event_set_exit_on_idle(event, 1)` to exit the loop when all sources except exit sources are disabled or gone. Query the setting with `sd_event_get_exit_on_idle()`.

### Event rate limits include time spent suspended (258.10-261.2)

Libsystemd's sd-event rate limits use `CLOCK_BOOTTIME`, so time spent in suspend counts toward the rate-limit interval.

### sd-device monitors can run in an external event loop (257-release-notes)

Use `sd_device_monitor_get_fd()`, `sd_device_monitor_get_events()`, and `sd_device_monitor_get_timeout()` to configure the event loop, and call `sd_device_monitor_receive()` to read the device event.

## D-Bus waiting

### Busctl wait can stop after a message count (260-release-notes)

Pass `--limit-messages=2` to `busctl wait` to stop after two matching messages.

## System reports and signatures

### System reports (260)

Run `systemd-report` to collect a combined JSON report from Varlink sockets under `/run/systemd/report/`. The system service manager and networkd provide endpoints, and the report schema is experimental.

### System reports can carry cryptographic signatures (2026-09-systemd-systemd-release-notes)

Both `systemd-report generate` and `upload` accept `--sign=no`, `best-effort`, `require-one`, or `require-all`, using Varlink signers under `/run/systemd/report.sign/`. Signed output is JSON-SEQ with the report followed by signature objects, and Varlink `io.systemd.Report.GenerateSigned()` returns that stream Base64-encoded. Signers can use a local Ed25519 key, configfs TSM attestation, or TPM2 attestation.
