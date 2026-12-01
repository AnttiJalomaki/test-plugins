# CLI, SSH, Taildrive, and Observability

## CLI parsing, configuration, and node inspection

### Configuration CLI stability (1.80.0)

The `tailscale configure` command and its subcommands graduate from alpha, with `tailscale configure kubeconfig` as the sole alpha subcommand.


### Interactive CLI confirmation (1.88.1)

The CLI asks for `y/n` confirmation before significant actions. Account for the prompt when scripting commands that perform those actions.


### Duplicate flags and container DNS settings (1.84.0)

The CLI rejects command lines that repeat a flag starting in v1.84.0. Docker image v1.84.2 restores support for passing `--accept-dns` through `TS_EXTRA_ARGS`, which broke under the stricter parsing.

```yaml
environment:
  TS_EXTRA_ARGS: "--accept-dns"
```


### Disconnect reason flag (1.84.0)

Use `tailscale down --reason` to supply a reason for disconnecting.

```console
tailscale down --reason "Network maintenance"
```


### JSON output for DNS commands (1.96.2)

Pass `--json` to `tailscale dns query` or `tailscale dns status` for machine-readable output.

```console
tailscale dns query --json example.com
tailscale dns status --json
```


### Waiting for bindable resources (1.96.2)

Use `tailscale wait` before starting an application that needs to bind to a Tailscale resource. The command waits for the resource to become available for binding.


### Asserting a node IP (1.96.2)

Use `tailscale ip --assert` to check that a specific address is among the node's Tailscale IPs.

```console
tailscale ip --assert=100.64.0.10
```


### Current node preferences (1.102.2)

Run `tailscale get` to read the current node's preferences in v1.102.1 and later.


### Current user and device (1.102.2)

Run `tailscale whoami` to inspect both the current user and device in v1.102.1 and later.


### Services visible to a node (1.102.2)

Run `tailscale service list` to show the Tailscale Services visible to the current node in v1.102.1 and later.


### Local device name in status output (1.102.2)

In v1.102.1, `tailscale status --peers=false` includes the current device name.


### Device tag changes from the CLI (1.98.1)

Version 1.98.9 fixes unexpected logout when changing a device tag from the CLI.


## Tailscale SSH permissions and session lifecycle

### Tailscale SSH account names and socket forwarding (1.98.1)

Version 1.98.9 rejects UIDs, numeric-only usernames, and usernames beginning with a dash for Tailscale SSH. Unix socket forwarding respects symlink permissions.


### Tailscale SSH security updates (1.102.2)

Version 1.102.1 fixes TS-2026-010 by passing Tailscale SSH environment variables to child processes through inherited file descriptors. Version 1.98.10 extends the account-name validation fixes for TS-2026-006 to additional cases.


### Tailscale SSH Unix socket forwarding permissions (2026-10-tailscale-release-notes; client v1.104.4)

Local and remote Unix socket forwards run with the authenticated user's permissions. The user must have permission to access the target socket. [TS-2026-014](https://tailscale.com/security-bulletins#ts-2026-014)


### Tailscale SSH session memory (2026-10-tailscale-release-notes; client v1.104.4)

Tailscale SSH bounds session memory usage and releases that memory when the peer disconnects, preventing session activity from exhausting `tailscaled` memory. [TS-2026-015](https://tailscale.com/security-bulletins#ts-2026-015)


### Tailscale SSH check mode approval expiry (2026-11-tailscale-release-notes)

Starting in v1.104.5, established Tailscale SSH sessions stay connected when a check mode approval expires. [Client release notes](https://tailscale.com/changelog/#2026-11-02-client)


### Tailscale SSH restarts and background tasks (2026-11-tailscale-release-notes)

Version 1.104.5 fixes an issue that could hang Tailscale SSH restarts or terminate background tasks. [Client release notes](https://tailscale.com/changelog/#2026-11-02-client)


## SSH connectivity and login auditing

### Publickey-first Tailscale SSH clients (1.80.0)

On Linux, macOS, and FreeBSD, v1.80.2 restores support for SSH clients that skip the `none` authentication method and start with `publickey`.


### Peer owner names and Tailscale SSH (1.80.0)

Version 1.80.2 restores peer owner display names in cases where they went missing. Missing names in `tailscale status` could also prevent incoming Tailscale SSH connections from being accepted.


### Tailscale SSH by IP address (1.88.1)

With MagicDNS disabled, you can connect to a Tailscale SSH server using its tailnet IP address.


### SSH login auditing on Linux (1.94.1)

Successful Tailscale SSH authentication emits a `LOGIN` message to the Linux kernel audit subsystem.


### SSH session recorder connections (1.90.1)

Version 1.90.5 fixes a 10-second connection stall to `tsrecorder` on Linux in tailnets that use SSH session recording.


## Taildrive and Taildrop

### Taildrive without `su` (1.88.1)

Linux and other Unix-like hosts can share folders through Taildrive even if `su` is missing.


### Taildrive sharing on macOS (1.90.1)

Use the macOS client GUI to share Taildrive directories. The `tailscale drive` command for sharing directories was removed on macOS.


### macOS Taildrive folder picker (1.88.1)

Version 1.88.3 restores the device list under **File Sharing > Choose Shared Folders**.


### Taildrop from the macOS Share menu (1.92.1)

macOS v1.92.2 restores sending files via Taildrop from the system Share menu.


## Client and relay metrics

### DERP and Peer Relay metrics (1.94.1)

Use `tailscaled_home_derp_region_id` to monitor the client’s home DERP region. Peer Relay hosts expose `tailscaled_peer_relay_forwarded_packets_total` and `tailscaled_peer_relay_forwarded_bytes_total` for forwarded traffic.


### Peer Relay endpoint metric (1.96.2)

Peer Relay hosts expose the `tailscaled_peer_relay_endpoints` gauge.


### Serve traffic metrics for Services (1.102.2)

Client v1.102.1 exposes `tailscaled_serve_outbound_bytes_total` and `tailscaled_serve_inbound_bytes_total` to count bytes sent to and received from peers on Serve connections for Tailscale Services.


## Session recording and Recorder operation

### Session recording reliability (1.90.1)

Recorder v1.90.5 restores `kubectl exec` recordings and keeps recording sessions that exceed one minute. Caching recordings also continues when it takes more than one minute.


### Session recording search (1.90.1)

The v1.90.5 recorder web interface supports filtering and free-text search over recording metadata such as user ID, date, and invoked commands.


### Recorder auth keys from files (1.92.1)

In `tsrecorder` v1.92.3, set `TS_AUTHKEY_FILE` to the path of a file containing the auth key, such as a mounted secret.

```sh
TS_AUTHKEY_FILE=/run/secrets/tailscale-authkey tsrecorder
```


### Recorder startup indexing (1.102.2)

Recorder v1.102.2 skips empty recording placeholder files when building its index at startup.


### Recorder container settings (changelog, 2026-12-01)

Use `TS_STATE` or `--state` to select a Kubernetes Secret for `tsrecorder` state. Set `TSRECORDER_DST`, `TSRECORDER_BUCKET`, `TSRECORDER_HOSTNAME`, and `TSRECORDER_UI` for the recording destination, S3 bucket, hostname, and web UI respectively. [Recorder deployment](https://tailscale.com/kb/1263/session-recording-s3#deploy-the-recorder-node)


## Aperture CLI and sandboxes

### Aperture CLI and sandboxes (changelog, 2026-12-01)

The alpha Aperture CLI applies gateway policy, guardrails, and observability when launching coding agents on devices inside or outside the tailnet. Sandboxes are in private alpha and can run ephemerally from chat or as longer-lived environments, with hosted and third-party options. [Aperture CLI](https://tailscale.com/docs/aperture/cli)
