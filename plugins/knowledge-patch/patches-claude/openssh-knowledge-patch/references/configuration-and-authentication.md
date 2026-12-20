# Configuration and Authentication

## Client and server configuration

### Token and environment expansion in `User` and `SetEnv`
Version boundary: Added in 10.0

In `ssh_config`, `SetEnv` and `User` accept percent tokens and environment variables, as in `SetEnv APP_ENV=${APP_ENV}` and `User ${REMOTE_USER}`. `User` excludes the self-referential `%r` and `%C` tokens.

Source: <https://www.openssh.org/txt/release-10.0>

### Match local version, session type, or remote command
Version boundary: Added in 10.0

`Match version OpenSSH_10.*` tests the local program version in `ssh_config` and `sshd_config`. In client configuration, `Match sessiontype` tests the initial session request (`shell`, `exec`, `subsystem`, or `none`), and `Match command` tests the remote command supplied on the command line. `Match command ""` and `Match tagged ""` match an empty command and tag, respectively.

Source: <https://www.openssh.org/txt/release-10.0>

### Refuse connections from client configuration
Version boundary: Added in 10.1

`RefuseConnection` in an active `ssh_config` block exits with an error containing the supplied message.

```sshconfig
Match host old.example.com
    RefuseConnection "Use new.example.com"
```

Source: <https://www.openssh.org/txt/release-10.1>

### Server configuration size
Version boundary: Changed in 10.1

`sshd` raises its configuration size limit from 256 KB to 4 MB and reports an error early if the configuration exceeds the new limit.

Source: <https://www.openssh.org/txt/release-10.1>

### Mixed-case server configuration dumps
Version boundary: Changed in 10.4

`sshd -G` switches from lowercase directive names to mixed-case spellings such as `PubkeyAuthentication`.

Source: <https://www.openssh.com/txt/release-10.4>

### Client configuration dump casing
Version boundary: Changed in 10.6

`ssh -G` corrects the case of option names in the client configuration dump, which can affect case-sensitive parsers.

Source: <https://www.openssh.com/releasenotes.html>

## Destination validation and canonicalization

### Client username and URI validation
Version boundary: Changed in 10.1

`ssh` rejects control characters in usernames supplied on the command line or produced by percent-token expansion, and rejects NUL characters in `ssh://` URIs. Literal usernames in `ssh_config` are exempt from these username checks. Avoid constructing SSH command lines from untrusted input.

Source: <https://www.openssh.org/txt/release-10.1>

### Jump-host and early command-line validation
Version boundary: Changed in 10.3

`ssh` validates command-line usernames before percent-token expansion. It also checks usernames and hostnames supplied via `-J` or `-o ProxyJump=...`. These new jump-host checks apply to the command line only.

Source: <https://www.openssh.org/txt/release-10.3>

### Case in canonicalized hostnames
Version boundary: Changed in 10.4

`ssh` keeps DNS case randomization (DNS0x20) out of hostnames canonicalized through `CanonicalizePermittedCNAMEs`.

Source: <https://www.openssh.com/txt/release-10.4>

### Command-line destination usernames
Version boundary: Changed in 10.6

`ssh` rejects dollar signs (`$`) and backslashes (`\`) in destination usernames supplied on the command line. Usernames specified with the `User` directive in `ssh_config` are exempt from these restrictions.

Source: <https://www.openssh.com/releasenotes.html>

## Authorization and authentication limits

### Globs in authorization file paths
Version boundary: Added in 10.0

`AuthorizedKeysFile` and `AuthorizedPrincipalsFile` in `sshd_config` accept `glob(3)` patterns. For example, `AuthorizedKeysFile .ssh/authorized_keys.d/*` reads matching key files under the user's home directory.

Source: <https://www.openssh.org/txt/release-10.0>

### Disabling authorization files inside Match blocks
Version boundary: Changed in 10.6

`AuthorizedPrincipalsFile none` now disables the principals file when set in an `sshd_config` `Match` block.

Source: <https://www.openssh.com/releasenotes.html>

### ECDSA authentication allow-lists
Version boundary: Changed in 10.3

`sshd` enforces each listed ECDSA algorithm in `PubkeyAcceptedAlgorithms` and `HostbasedAcceptedAlgorithms` separately. For example, an allow-list containing only `ecdsa-sha2-nistp384` matches that ECDSA variant alone.

Source: <https://www.openssh.org/txt/release-10.3>

### Multiple revocation files
Version boundary: Added in 10.3

`RevokedHostKeys` in `ssh_config` and `RevokedKeys` in `sshd_config` accept multiple files in a single directive, for example `RevokedKeys /etc/ssh/local.krl /etc/ssh/site.krl`.

Source: <https://www.openssh.org/txt/release-10.3>

### Invalid-user and fractional source penalties
Version boundary: Added in 10.3

`PerSourcePenalties` accepts fractional durations and an `invaliduser` penalty for attempts using nonexistent accounts. `invaliduser` defaults to 5 seconds, matching the default for `authfail`.

Source: <https://www.openssh.org/txt/release-10.3>

### Public-key probes and authentication limits
Version boundary: Changed in 10.6

`sshd` gives public-key probes their own allowance before charging further probes as failures against `MaxAuthTries`. The default allowance is six, equivalent to `PubkeyAuthOptions max-pk-ok:6` in `sshd_config`.

Source: <https://www.openssh.com/releasenotes.html>

## GSSAPI, PAM, and password authentication

### Server policy for GSSAPI credential delegation
Version boundary: Added in 10.3

`GSSAPIDelegateCredentials` in `sshd_config` controls whether the server accepts delegated credentials offered by the client.

Source: <https://www.openssh.org/txt/release-10.3>

### GSSAPI acceptor checks on Active Directory
Version boundary: Changed in 10.4

The `sshd` documentation now states that `GSSAPIStrictAcceptorCheck` is ineffective when the server is joined to a Windows Active Directory.

Source: <https://www.openssh.com/txt/release-10.4>

### GSSAPI pre-authentication denial-of-service fix
Version boundary: Changed in 10.4

`sshd` fixes a potential pre-authentication denial of service when `GSSAPIAuthentication` is enabled (off by default). On affected releases, `PerSourcePenalties` penalized the behavior when enabled, and `MaxAuthTries` did not mitigate the issue.

Source: <https://www.openssh.com/txt/release-10.4>

### GSSAPI credential storage
Version boundary: Changed in 10.6

With `GSSAPIAuthentication` enabled, `sshd` stores GSSAPI credentials only after successful GSSAPI authentication.

Source: <https://www.openssh.com/releasenotes.html>

### PAM service selection in Match blocks
Version boundary: Changed in 10.6

`sshd_config` accepts `PAMServiceName` inside `Match` blocks again, restoring per-match PAM service selection after a regression in 10.4.

Source: <https://www.openssh.com/releasenotes.html>

### Password authentication on musl Linux without PAM
Version boundary: Changed in 10.6p2

`sshd` includes a critical workaround for a password authentication bypass that affects some musl-based Linux systems when `sshd` is built and run with PAM support disabled.

Source: <https://www.openssh.com/releasenotes.html>

## Server packaging and sandboxing

### `sshd-auth` packaging and logs
Version boundary: Added in 10.0

Downstream packages must include the new `sshd-auth` binary alongside `sshd-session`. Some log messages previously emitted by `sshd-session` may now come from `sshd-auth`.

Source: <https://www.openssh.org/txt/release-10.0>

### Fatal Linux seccomp setup failures
Version boundary: Changed in 10.4

On Linux with the seccomp sandbox enabled, `sshd` treats failure to enable seccomp or `NO_NEW_PRIVS` as fatal. Systems that lack these features should disable the sandbox at build configuration time.

Source: <https://www.openssh.com/txt/release-10.4>

### Legacy platforms without file descriptor passing
Version boundary: Changed in 10.6

`sshd` forcibly disables `GatewayPorts` and `StreamLocalForwarding` on platforms that lack file descriptor passing and also require root for PTY allocation, including QNX 6 and SCO OpenServer 5. The release removes the `--disable-fd-passing` configure option and announces future removal of support for these platforms if no alternative to retaining root after authentication is found.

Source: <https://www.openssh.com/releasenotes.html>

### macOS SDK sandbox support
Version boundary: Removed in 10.6

`sshd` builds using macOS SDK 27 or later lack sandbox support because the SDK removed the sandbox API on which `sshd` depended.

Source: <https://www.openssh.com/releasenotes.html>
