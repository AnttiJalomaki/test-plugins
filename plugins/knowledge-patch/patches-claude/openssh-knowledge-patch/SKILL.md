---
name: openssh-knowledge-patch
description: Use for version-specific OpenSSH guidance when upgrading or configuring clients, servers, agents, keys, or file transfers. Covers changes from 10.0 through 10.6p2.
---

# OpenSSH

## References

- [Configuration and Authentication](references/configuration-and-authentication.md)
- [Connections and Agents](references/connections-and-agents.md)
- [Cryptography, Certificates, and Keys](references/cryptography-and-keys.md)
- [File Transfer](references/file-transfer.md)

## Breaking changes and deprecations

- [`sshd-auth` packaging and logs](references/configuration-and-authentication.md#sshd-auth-packaging-and-logs), [Mixed-case server configuration dumps](references/configuration-and-authentication.md#mixed-case-server-configuration-dumps), [Client configuration dump casing](references/configuration-and-authentication.md#client-configuration-dump-casing), [Fatal Linux seccomp setup failures](references/configuration-and-authentication.md#fatal-linux-seccomp-setup-failures), [Legacy platforms without file descriptor passing](references/connections-and-agents.md#legacy-platforms-without-file-descriptor-passing), [macOS SDK sandbox support](references/configuration-and-authentication.md#macos-sdk-sandbox-support)
- [Finite-field Diffie–Hellman defaults and moduli](references/cryptography-and-keys.md#finite-field-diffiehellman-defaults-and-moduli), [Rekeying with older peers](references/cryptography-and-keys.md#rekeying-with-older-peers), [Stricter post-authentication rekeying](references/cryptography-and-keys.md#stricter-post-authentication-rekeying), [Legacy `IPQoS` keywords](references/connections-and-agents.md#legacy-ipqos-keywords)
- [Hybrid post-quantum signatures enabled](references/cryptography-and-keys.md#hybrid-post-quantum-signatures-enabled)
- [Multiplexing in `scp` and `sftp`](references/file-transfer.md#multiplexing-in-scp-and-sftp), [Remote-to-remote scp with -R](references/file-transfer.md#remote-to-remote-scp-with--r)

## Common workflows

- [Match local version, session type, or remote command](references/configuration-and-authentication.md#match-local-version-session-type-or-remote-command), [Authorization and authentication policy](references/configuration-and-authentication.md#authorization-and-authentication-policy)
- [Inspect live connections and channels](references/connections-and-agents.md#inspect-live-connections-and-channels), [QoS and connection timeouts](references/connections-and-agents.md#qos-and-connection-timeouts)
- [Agent lifecycle and sockets](references/connections-and-agents.md#agent-lifecycle-and-sockets), [Agent forwarding](references/connections-and-agents.md#agent-forwarding)
- [Keys and signing](references/cryptography-and-keys.md#keys-and-signing), [FIDO enrollment and resident keys](references/cryptography-and-keys.md#fido-enrollment-and-resident-keys), [Certificates and authentication algorithms](references/cryptography-and-keys.md#certificates-and-authentication-algorithms)
- [Transfer sessions and scp](references/file-transfer.md#transfer-sessions-and-scp), [SFTP commands and server behavior](references/file-transfer.md#sftp-commands-and-server-behavior)
