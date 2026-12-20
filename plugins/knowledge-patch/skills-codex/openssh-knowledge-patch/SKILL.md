---
name: openssh-knowledge-patch
description: "OpenSSH"
---

# OpenSSH

## References

- [Configuration and Authentication](references/configuration-and-authentication.md)
- [Connections and Agents](references/connections-and-agents.md)
- [Cryptography, Certificates, and Keys](references/cryptography-and-keys.md)
- [File Transfer](references/file-transfer.md)

## Breaking changes and deprecations

- **10.0** · [`sshd-auth` packaging and logs](references/configuration-and-authentication.md#sshd-auth-packaging-and-logs), [Finite-field Diffie–Hellman defaults and moduli](references/cryptography-and-keys.md#finite-field-diffiehellman-defaults-and-moduli), [Multiplexing in `scp` and `sftp`](references/file-transfer.md#multiplexing-in-scp-and-sftp).
- **10.1** · [Legacy `IPQoS` keywords](references/connections-and-agents.md#legacy-ipqos-keywords), [Agent socket location and cleanup](references/connections-and-agents.md#agent-socket-location-and-cleanup), [Client username and URI validation](references/configuration-and-authentication.md#client-username-and-uri-validation).
- **10.3** · [Rekeying with older peers](references/connections-and-agents.md#rekeying-with-older-peers), [Certificate principal matching](references/cryptography-and-keys.md#certificate-principal-matching), [Jump-host and early command-line validation](references/configuration-and-authentication.md#jump-host-and-early-command-line-validation), [ECDSA authentication allow-lists](references/cryptography-and-keys.md#ecdsa-authentication-allow-lists).
- **10.4** · [Mixed-case server configuration dumps](references/configuration-and-authentication.md#mixed-case-server-configuration-dumps), [Fatal Linux seccomp setup failures](references/configuration-and-authentication.md#fatal-linux-seccomp-setup-failures), [Stricter post-authentication rekeying](references/connections-and-agents.md#stricter-post-authentication-rekeying), [DisableForwarding covers tunnel forwarding](references/connections-and-agents.md#disableforwarding-covers-tunnel-forwarding), [Cipher and MAC list validation](references/cryptography-and-keys.md#cipher-and-mac-list-validation).
- **10.6** · [Hybrid post-quantum signatures enabled](references/cryptography-and-keys.md#hybrid-post-quantum-signatures-enabled), [Remote-to-remote scp with -R](references/file-transfer.md#remote-to-remote-scp-with--r), [Command-line destination usernames](references/configuration-and-authentication.md#command-line-destination-usernames), [Client configuration dump casing](references/configuration-and-authentication.md#client-configuration-dump-casing), [Legacy platforms without file descriptor passing](references/configuration-and-authentication.md#legacy-platforms-without-file-descriptor-passing), [macOS SDK sandbox support](references/configuration-and-authentication.md#macos-sdk-sandbox-support).

## Common workflows

- Configure clients and servers with [Token and environment expansion in `User` and `SetEnv`](references/configuration-and-authentication.md#token-and-environment-expansion-in-user-and-setenv), [Match local version, session type, or remote command](references/configuration-and-authentication.md#match-local-version-session-type-or-remote-command), and [Globs in authorization file paths](references/configuration-and-authentication.md#globs-in-authorization-file-paths).
- Review authentication with [Public-key probes and authentication limits](references/configuration-and-authentication.md#public-key-probes-and-authentication-limits), [Disabling authorization files inside Match blocks](references/configuration-and-authentication.md#disabling-authorization-files-inside-match-blocks), and [Password authentication on musl Linux without PAM](references/configuration-and-authentication.md#password-authentication-on-musl-linux-without-pam).
- Manage live connections with [Inspect live connections and channels](references/connections-and-agents.md#inspect-live-connections-and-channels), [TCP keepalives for forwarded connections](references/connections-and-agents.md#tcp-keepalives-for-forwarded-connections), and [Channel timeout matching](references/connections-and-agents.md#channel-timeout-matching).
- Set up agents with [Agent socket activation](references/connections-and-agents.md#agent-socket-activation), [Forwarded agent socket paths](references/connections-and-agents.md#forwarded-agent-socket-paths), and [Local agent socket directories](references/connections-and-agents.md#local-agent-socket-directories).
- Work with security keys and certificates using [FIDO key enrollment without attestation](references/cryptography-and-keys.md#fido-key-enrollment-without-attestation), [User verification for resident FIDO keys](references/cryptography-and-keys.md#user-verification-for-resident-fido-keys), and [Hybrid post-quantum CA signatures](references/cryptography-and-keys.md#hybrid-post-quantum-ca-signatures).
- Check file transfers with [Permissions on `scp` transfers](references/file-transfer.md#permissions-on-scp-transfers), [Remote-to-remote scp destinations](references/file-transfer.md#remote-to-remote-scp-destinations), [Parent directory creation in SFTP](references/file-transfer.md#parent-directory-creation-in-sftp), and [Recursive SFTP download paths](references/file-transfer.md#recursive-sftp-download-paths).
