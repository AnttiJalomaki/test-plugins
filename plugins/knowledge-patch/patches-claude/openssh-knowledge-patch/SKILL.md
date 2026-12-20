---
name: openssh-knowledge-patch
description: Version-specific OpenSSH guidance from 10.0 through 10.6p2. Use when upgrading OpenSSH or working with its configuration, authentication, connections, agents, keys, or file transfers.
---

# OpenSSH knowledge patch

## References

- [Configuration and Authentication](references/configuration-and-authentication.md)
- [Connections and Agents](references/connections-and-agents.md)
- [Cryptography, Certificates, and Keys](references/cryptography-and-keys.md)
- [File Transfer](references/file-transfer.md)

## Breaking changes

- [`sshd-auth` packaging and logs](references/configuration-and-authentication.md#sshd-auth-packaging-and-logs)
- [Finite-field Diffie–Hellman defaults and moduli](references/cryptography-and-keys.md#finite-field-diffiehellman-defaults-and-moduli)
- [Rekeying with older peers](references/cryptography-and-keys.md#rekeying-with-older-peers)
- [Fatal Linux seccomp setup failures](references/configuration-and-authentication.md#fatal-linux-seccomp-setup-failures)
- [Stricter post-authentication rekeying](references/cryptography-and-keys.md#stricter-post-authentication-rekeying)
- [Hybrid post-quantum signatures enabled](references/cryptography-and-keys.md#hybrid-post-quantum-signatures-enabled)
- [Command-line destination usernames](references/configuration-and-authentication.md#command-line-destination-usernames)
- [Legacy platforms without file descriptor passing](references/configuration-and-authentication.md#legacy-platforms-without-file-descriptor-passing)
- [macOS SDK sandbox support](references/configuration-and-authentication.md#macos-sdk-sandbox-support)

## Deprecations

- [Legacy `IPQoS` keywords](references/connections-and-agents.md#legacy-ipqos-keywords)
- [Remote-to-remote scp with -R](references/file-transfer.md#remote-to-remote-scp-with--r)

## Common workflows

- [Client and server configuration](references/configuration-and-authentication.md#client-and-server-configuration)
- [Authorization and authentication limits](references/configuration-and-authentication.md#authorization-and-authentication-limits)
- [Multiplexing and connection inspection](references/connections-and-agents.md#multiplexing-and-connection-inspection)
- [Forwarding and keepalives](references/connections-and-agents.md#forwarding-and-keepalives)
- [Channel and connection timeouts](references/connections-and-agents.md#channel-and-connection-timeouts)
- [Agent sockets and forwarding](references/connections-and-agents.md#agent-sockets-and-forwarding)
- [FIDO and PKCS#11 keys](references/cryptography-and-keys.md#fido-and-pkcs11-keys)
- [Transfer paths and permissions](references/file-transfer.md#transfer-paths-and-permissions)
- [SFTP commands and server behavior](references/file-transfer.md#sftp-commands-and-server-behavior)
