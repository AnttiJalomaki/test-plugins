# Connections and Agents

Each item is attributed to its source batch; release-note batch IDs are
shown alongside the OpenSSH version they describe.

## Multiplexing and rekeying

### ControlPersist terminal sessions (10.0-10.3)

10.2 fixes the 10.1 regression that could make terminal sessions unusable with `ControlPersist` enabled.

### Multiplexed remote forwarding (10.5)

OpenSSH 10.5 fixes a client memory-safety issue during concurrent remote-forward setup on a multiplexed connection.

### Proxy-mode multiplexing confirmation (10.0-10.3)

10.3 applies `ControlMaster ask` and `autoask` confirmation to `ssh -O proxy` as well.

### Rekeying with older peers (10.0-10.3)

From 10.3, peers that lack rekeying support can connect initially but lose the connection when the transport next needs to rekey.

### Stricter post-authentication rekeying (10.4)

Both `ssh` and `sshd` now disconnect peers that send non-key-exchange messages during post-authentication rekeying. Check peer implementations for compliance with RFC 4253 section 7.1 if connections start dropping during rekeying.

## Traffic marking, keepalives, timeouts, and compression

### Dynamic IPQoS marking (10.0-10.3)

10.1 defaults to `ef` for interactive traffic and the OS default for noninteractive traffic. A connection carrying both a shell and SFTP uses the noninteractive marking while the SFTP channel is open. The old `lowdelay`, `reliability`, and `throughput` keywords now select the OS default. 10.3 adds the `va` codepoint, as in `IPQoS ef va`, and makes the first applicable `IPQoS` setting in `sshd_config` win.

### TCP keepalives for forwarded sockets (10.6; 2026-10-openssh-release-notes)

In `ssh_config` and `sshd_config`, `TCPKeepAlive all` enables TCP keepalives on the SSH connection and on forwarding sockets. The values `yes` and `transport` enable them on the SSH connection alone.

### Unused connection timeout after channel closure (10.0-10.3)

For a connection that has opened channels, 10.3 starts `UnusedConnectionTimeout` after the final channel closes, including when `ChannelTimeout` closes it.

### Fractional channel timeouts (10.6; 2026-10-openssh-release-notes)

Both `ssh` and `sshd` accept fractional seconds, as in `ChannelTimeout session=1.5s`. A general `session` rule now applies correctly to shell channels.

### SSH transport compression (10.6; 2026-10-openssh-release-notes)

`ssh` and `sshd` disable LZ77 dictionary coding to mitigate a compression side channel. `Compression yes` still works with reduced effectiveness. Applications can compress their data before sending it over SSH.

## Agent socket placement, cleanup, and activation

### Agent socket location and cleanup (10.0-10.3)

10.1 puts both local agent sockets and server-side forwarded sockets under `~/.ssh/agent`. By default, `ssh-agent` cleans stale sockets for the local hostname on startup. Use `-U` to skip cleanup, `-u` to clean and exit, `-uu` to include sockets from other hostnames, or `-T` to place the local agent socket under `/tmp`.

### Forwarded agent socket placement (10.6; 2026-10-openssh-release-notes)

`AgentSocketPath` in `sshd_config` controls where the forwarded `SSH_AUTH_SOCK` is created. The default `AgentSocketPath user:.ssh/agent` uses a directory under the user's home, while `AgentSocketPath shared:/tmp` uses a randomly named subdirectory under `/tmp`.

### Local agent socket directory (10.6; 2026-10-openssh-release-notes)

Use `ssh-agent -A user:.ssh/agent` to choose a socket directory under your home or `ssh-agent -A shared:/tmp` to use a shared base directory.

### Agent sockets on platforms without `openat(2)` (10.6p2; 2026-11-openssh-release-notes)

Portable OpenSSH 10.6p2 fixes socket creation for local `ssh-agent` and server-side agent forwarding on platforms without `openat(2)`.

### Agent socket activation (10.0-10.3)

Portable OpenSSH 10.0 supports socket activation for `ssh-agent` via `LISTEN_PID` and `LISTEN_FDS`. Start the agent with `-D` or `-d` and omit the explicit socket path.

## Agent keys, forwarding constraints, and protocol extensions

### Clear agent keys by signal (10.0-10.3)

In 10.0, `kill -USR1 "$agent_pid"` clears all keys from that `ssh-agent` process without requiring socket access.

### Agent-loaded certificate expiry (10.0-10.3)

From 10.1, certificates added with `ssh-add` are removed from the agent five minutes after expiry. Use `ssh-add -N ~/.ssh/id_ed25519` to omit the automatic certificate lifetime when loading the identity and its certificate.

### Forwarding restrictions for locked agents (10.5)

In OpenSSH 10.5, `ssh-agent` records forwarded sessions even while locked. This preserves local-only PKCS#11 token-loading restrictions and key destination constraints for forwarded agents.

### Query agent protocol extensions (10.0-10.3)

Run `ssh-add -Q` in 10.3 to list the extensions reported by the connected agent through the `query` extension.

## Live connection and channel inspection

### Inspect live connections and channels (10.0-10.3)

10.3 adds the interactive `~I` escape and `ssh -O conninfo user@host` for connection details, plus `ssh -O channels user@host` to list open channels on a multiplexed connection. Starting in 10.1, `ssh` and `sshd` also log active channel and session information on `SIGINFO` where that signal is available.

### Client and server versions in live sessions (10.6; 2026-10-openssh-release-notes)

The interactive `~I` display now includes both the local and remote SSH version strings.
