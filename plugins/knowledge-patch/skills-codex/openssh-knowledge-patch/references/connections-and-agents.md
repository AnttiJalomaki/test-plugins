# Connections and Agents

## Transport and connection inspection

### Rekeying with older peers
Version boundary: Removed in 10.3

`ssh` and `sshd` drop compatibility handling for implementations that lack rekeying support. A connection to such a peer will fail when the transport needs to rekey, even if the initial connection succeeds.

Source: <https://www.openssh.org/txt/release-10.3>

### Confirmation for multiplexed proxy sessions
Version boundary: Changed in 10.3

`ssh -O proxy` now honors confirmation requested by `ControlMaster ask` or `autoask`.

Source: <https://www.openssh.org/txt/release-10.3>

### Inspect live connections and channels
Version boundary: Added in 10.3

Enter `~I` in an interactive session to display connection information. For a multiplexing master, `ssh -O conninfo user@host` shows connection information and `ssh -O channels user@host` lists open channels.

Source: <https://www.openssh.org/txt/release-10.3>

### Stricter post-authentication rekeying
Version boundary: Changed in 10.4

`ssh` and `sshd` disconnect peers that send non-key-exchange messages during post-authentication rekeying. Implementations that fail to observe the message restrictions in RFC 4253 §7.1 may be disconnected.

Source: <https://www.openssh.com/txt/release-10.4>

### Version strings in live sessions
Version boundary: Changed in 10.6

The `~I` connection information display now includes both local and remote SSH version strings.

Source: <https://www.openssh.com/releasenotes.html>

### SSH transport compression
Version boundary: Changed in 10.6

The `Compression` option in `ssh` and `sshd` is less effective following a change that mitigates compression side-channel leaks. The release recommends application-level compression over SSH where possible.

Source: <https://www.openssh.com/releasenotes.html>

## Traffic marking

### Dynamic `IPQoS` marking
Version boundary: Changed in 10.1

Both `ssh` and `sshd` default to EF for interactive traffic and the OS default DSCP for noninteractive traffic. The connection's marking changes with the channels currently open. For example, an SFTP channel alongside a shell selects the noninteractive marking until the transfer channel closes.

Source: <https://www.openssh.org/txt/release-10.1>

### Legacy `IPQoS` keywords
Version boundary: Deprecated in 10.1

`ssh` and `sshd` ignore `lowdelay`, `reliability`, and `throughput` in `IPQoS`, use the system QoS settings, and emit a debug message suggesting DSCP values.

Source: <https://www.openssh.org/txt/release-10.1>

### Voice-Admit `IPQoS` and directive precedence
Version boundary: Changed in 10.3

`IPQoS va` selects the Voice-Admit DSCP codepoint in `ssh_config` or `sshd_config`. In server configuration, the first applicable `IPQoS` setting takes precedence.

Source: <https://www.openssh.org/txt/release-10.3>

## Forwarding and timeouts

### `UnusedConnectionTimeout` after channel closure
Version boundary: Changed in 10.3

`sshd` starts `UnusedConnectionTimeout` only after the last channel closes. If `ChannelTimeout` closes one channel, any other open channel keeps the connection from counting as unused.

Source: <https://www.openssh.org/txt/release-10.3>

### DisableForwarding covers tunnel forwarding
Version boundary: Changed in 10.4

In `sshd_config`, `DisableForwarding yes` now overrides `PermitTunnel yes` and blocks tunnel forwarding even when explicitly enabled.

Source: <https://www.openssh.com/txt/release-10.4>

### Multiplexed remote forwarding
Version boundary: Changed in 10.5

The `ssh` client fixes a potential memory-safety error during concurrent remote-forwarding setup on a multiplexed connection.

Source: <https://www.openssh.org/txt/release-10.5>

### TCP keepalives for forwarded connections
Version boundary: Added in 10.6

In `ssh_config` and `sshd_config`, `TCPKeepAlive all` enables TCP keepalives on the SSH transport and forwarding sockets. `TCPKeepAlive yes` and `TCPKeepAlive transport` enable them on the SSH transport only.

Source: <https://www.openssh.com/releasenotes.html>

### Fractional channel timeouts
Version boundary: Added in 10.6

`ChannelTimeout` in `ssh_config` and `sshd_config` accepts fractional seconds, as in `ChannelTimeout session:shell=2.5s`.

Source: <https://www.openssh.com/releasenotes.html>

### Channel timeout matching
Version boundary: Changed in 10.6

`ssh` and `sshd` now respect a configured `ChannelTimeout` for a broad channel type such as `session` when the channel has a more specific type such as `session:shell`.

Source: <https://www.openssh.com/releasenotes.html>

### Tunnel forwarding with restricted keys
Version boundary: Changed in 10.6

The `authorized_keys` option `restrict` now applies to tunnel forwarding controlled by `PermitTunnel`. `PermitTunnel` is disabled by default.

Source: <https://www.openssh.com/releasenotes.html>

### Unix socket bind-mask precedence
Version boundary: Changed in 10.6

`StreamLocalBindMask` uses the first applicable setting in `ssh` and `sshd`. On the client, the setting now respects `Host` and `Match` blocks.

Source: <https://www.openssh.com/releasenotes.html>

## Agent sockets and lifetimes

### Clear agent keys by signal
Version boundary: Added in 10.0

`ssh-agent` deletes all loaded keys when it receives `SIGUSR1`, so `kill -USR1 "$SSH_AGENT_PID"` can clear the agent without access to `SSH_AUTH_SOCK`.

Source: <https://www.openssh.org/txt/release-10.0>

### Agent socket activation
Version boundary: Added in 10.0

Portable `ssh-agent` supports systemd-style socket activation when `LISTEN_PID` and `LISTEN_FDS` are set, the agent starts with `-d` or `-D`, and no socket path is specified.

Source: <https://www.openssh.org/txt/release-10.0>

### Agent socket location and cleanup
Version boundary: Changed in 10.1

The default local and forwarded agent sockets move from `/tmp` to `~/.ssh/agent`. On startup, `ssh-agent` cleans up stale sockets for the same host by default. `-U` skips startup cleanup, `-u` cleans up without leaving an agent running, `-uu` ignores the hostname during cleanup, and `-T` puts a local agent socket back in `/tmp`.

Source: <https://www.openssh.org/txt/release-10.1>

### Lifetime of agent-loaded certificates
Version boundary: Changed in 10.1

`ssh-add` sets agent-loaded certificates to expire five minutes after the certificate's own expiry time. Use `ssh-add -N` to disable this automatic lifetime.

Source: <https://www.openssh.org/txt/release-10.1>

### Forwarded agent socket paths
Version boundary: Added in 10.6

`AgentSocketPath` in `sshd_config` controls where the forwarded `SSH_AUTH_SOCK` is created. The default `AgentSocketPath user:.ssh/agent` uses a directory under the user's home, while `AgentSocketPath shared:/tmp` creates the socket in a randomly named subdirectory of `/tmp`.

Source: <https://www.openssh.com/releasenotes.html>

### Local agent socket directories
Version boundary: Added in 10.6

`ssh-agent -A` accepts the same `user:` and `shared:` directory styles as the server's `AgentSocketPath`, for example `ssh-agent -A user:.ssh/agent`.

Source: <https://www.openssh.com/releasenotes.html>

### Agent socket creation without `openat(2)`
Version boundary: Changed in 10.6p2

`sshd` and `ssh-agent` can now create agent sockets on platforms that lack the `openat(2)` system call.

Source: <https://www.openssh.com/releasenotes.html>

## Agent forwarding

### Agent forwarding and extension discovery
Version boundary: Added in 10.3

OpenSSH supports the IANA-assigned agent forwarding names and prefers them when the server advertises support. The `@openssh.com` forwarding extensions remain supported. Run `ssh-add -Q` to list extensions offered by an agent that supports the new `query` extension.

Source: <https://www.openssh.org/txt/release-10.3>

### Forwarding restrictions for locked agents
Version boundary: Changed in 10.5

`ssh-agent` now processes forwarded-session bindings while locked. This preserves the local-only restriction on adding PKCS#11 tokens and keeps destination restrictions on keys in effect.

Source: <https://www.openssh.org/txt/release-10.5>
