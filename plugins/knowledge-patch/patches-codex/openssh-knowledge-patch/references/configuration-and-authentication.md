# Configuration and Authentication

Each item is attributed to its source batch; release-note batch IDs are
shown alongside the OpenSSH version they describe.

## Password authentication and attempt limits

### Password authentication on musl Linux without PAM (10.6p2; 2026-11-openssh-release-notes)

Upgrade Portable OpenSSH servers built and run without PAM support on musl-based Linux to 10.6p2 for the password authentication bypass fix.

### Public-key probes and authentication limits (10.6; 2026-10-openssh-release-notes)

By default, the first six queries about whether a public key is acceptable are exempt from `MaxAuthTries`. Set `PubkeyAuthOptions max-pk-ok:10` in `sshd_config` to allow ten exempt probes before further probes count as authentication failures.

### Source penalties for unknown accounts (10.0-10.3)

10.3 adds `invaliduser` to `PerSourcePenalties`, defaulting to five seconds for attempts against nonexistent accounts. Penalties can now be fractional, for example `PerSourcePenalties invaliduser:10s authfail:0.5s`.

## Client identity and conditional configuration

### Expansion in client configuration (10.0-10.3)

10.0 expands environment variables and percent tokens in `User` and `SetEnv`. In `User`, choose tokens other than the self-referential `%r` and `%C`.

```sshconfig
Host work
    User ${WORK_SSH_USER}
    SetEnv SSH_TARGET=%h
```

### Match the local version, session type, or remote command (10.0-10.3)

10.0 adds `Match version` to both configuration files. The client also supports `Match sessiontype` with `shell`, `exec`, `subsystem`, or `none`, plus `Match command` for the remote command supplied on the command line. Use `Match tagged ""` or `Match command ""` to match an empty tag or command.

```sshconfig
Match version OpenSSH_10.* sessiontype shell
    ServerAliveInterval 30
```

### Client identification string (10.0-10.3)

10.0 honors `VersionAddendum` in `ssh_config`. For example, `VersionAddendum site-build` appends a site label to the client's SSH identification string.

### Refuse a connection from client configuration (10.0-10.3)

In 10.1, an active `RefuseConnection` directive terminates `ssh` and displays the supplied message.

```sshconfig
Match host retired-host
    RefuseConnection "Use replacement-host instead"
```

### Client username and jump-host validation (10.0-10.3)

10.1 rejects control characters in command-line and percent-expanded usernames and rejects NULs in `ssh://` URIs. 10.3 validates command-line usernames before expanding configuration tokens and validates usernames and hostnames supplied via `-J` or `-oProxyJump=...` on the command line.

### Command-line destination usernames (10.6; 2026-10-openssh-release-notes)

`ssh` now rejects destination usernames containing a dollar sign or backslash when supplied on the command line. Set such usernames with the `User` directive in the client configuration file.

### DNS case in canonical hostnames (10.4)

When `CanonicalizePermittedCNAMEs` is used, canonicalized hostnames no longer inherit the randomized letter case used in DNS queries.

## Authorization files and forwarding restrictions

### Globs in authorization file paths (10.0-10.3)

10.0 accepts glob patterns in `AuthorizedKeysFile` and `AuthorizedPrincipalsFile`, for example `AuthorizedKeysFile .ssh/authorized_keys .ssh/keys/*.pub`.

### Disabled authorization files in Match blocks (10.6; 2026-10-openssh-release-notes)

`AuthorizedPrincipalsFile none` now disables the principals file when set in an `sshd_config` `Match` block.

### Forwarding restrictions (10.0-10.3)

In 10.0, `DisableForwarding yes` also blocks agent and X11 forwarding, including on servers configured to permit them.

### DisableForwarding covers tunnel forwarding (10.4)

`DisableForwarding yes` now overrides `PermitTunnel yes`, including where tunnel forwarding was explicitly enabled.

### Tunnel forwarding with restricted keys (10.6; 2026-10-openssh-release-notes)

The `restrict` option in `authorized_keys` now blocks tunnel forwarding even when `sshd_config` enables it with `PermitTunnel`.

## Configuration precedence, dumps, and validation

### Unix socket bind-mask precedence (10.6; 2026-10-openssh-release-notes)

`StreamLocalBindMask` now follows first-match precedence in both client and server configuration. The client also honors the directive inside `Host` and `Match` blocks.

### Mixed-case server configuration dumps (10.4)

`sshd -G` now emits mixed-case directive names such as `PubkeyAuthentication`. Match directive names case-insensitively in scripts that parse this output.

### Client configuration dump casing (10.6; 2026-10-openssh-release-notes)

10.6 corrects option casing in `ssh -G` output. Match directive names case-insensitively in scripts that parse this output.

### Cipher and MAC list validation (10.4)

`ssh` and `sshd` now reject invalid cipher or MAC lists supplied in configuration files or on the command line, catching errors before they cause runtime failures.

## GSSAPI and PAM authentication

### Server control of GSSAPI delegation (10.0-10.3)

In 10.3, set `GSSAPIDelegateCredentials no` in `sshd_config` to decline delegated credentials offered by clients.

### GSSAPI acceptor checks on Active Directory (10.4)

`GSSAPIStrictAcceptorCheck` is ineffective when the SSH server is joined to Windows Active Directory.

### GSSAPI pre-authentication denial of service (10.4)

10.4 fixes a pre-authentication denial of service on servers with `GSSAPIAuthentication` enabled. On affected servers, `PerSourcePenalties` can penalize attempts, while `MaxAuthTries` is ineffective against this issue.

### GSSAPI credential storage (10.6; 2026-10-openssh-release-notes)

`sshd` stores GSSAPI credentials only after successful GSSAPI authentication. A later successful login via another authentication method no longer exposes credentials from a failed GSSAPI attempt.

### PAM account name consistency (10.0-10.3)

10.1 checks that PAM leaves the login name unchanged during authentication. 10.3 fixes a 10.2p1 regression that could leave PAM and `sshd` using different account names across authentication requests.

### PAM service selection in Match blocks (10.6; 2026-10-openssh-release-notes)

`sshd_config` again accepts `PAMServiceName` in `Match` blocks after the 10.4 regression.

## Server packaging, configuration size, and platform support

### Authentication helper packaging (10.0-10.3)

Server packages for 10.0 must install the new `sshd-auth` binary. Some messages previously logged under `sshd-session` now appear under `sshd-auth`.

### Server configuration size (10.0-10.3)

10.1 raises the supported `sshd` configuration size from 256 KB to 4 MB and reports an error early if the limit is exceeded.

### Fatal Linux sandbox initialization failures (10.4)

On Linux builds with the seccomp sandbox enabled, failure to enable seccomp or `NO_NEW_PRIVS` is now fatal. For targets that lack these facilities, disable the sandbox at configure time.

### File descriptor passing and legacy platforms (10.6; 2026-10-openssh-release-notes)

On platforms that lack file descriptor passing and require root for PTY allocation, such as QNX 6 and SCO OpenServer 5, `sshd` forcibly disables `GatewayPorts` and `StreamLocalForwarding` and will drop support for those platforms in a future release. Portable OpenSSH 10.6 removes the `--disable-fd-passing` configure option.

### macOS SDK sandbox support (10.6; 2026-10-openssh-release-notes)

`sshd` builds against macOS SDK 27 or later lack sandbox support because the SDK removed the sandboxing API OpenSSH used.
