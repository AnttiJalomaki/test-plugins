---
name: openssh-knowledge-patch
description: "OpenSSH"
---

# OpenSSH knowledge patch

## References

- [Configuration and Authentication](references/configuration-and-authentication.md)
- [Connections and Agents](references/connections-and-agents.md)
- [Cryptography, Certificates, and Keys](references/cryptography-and-keys.md)
- [File Transfer](references/file-transfer.md)

## Breaking changes

- [`sshd-auth` packaging and logs](references/configuration-and-authentication.md#sshd-auth-packaging-and-logs) and [platform and sandbox changes](references/configuration-and-authentication.md#packaging-platforms-and-sandboxing)
- [Key exchange and rekeying changes](references/cryptography-and-keys.md#key-exchange-and-transport-algorithms) and [changes to experimental hybrid keys](references/cryptography-and-keys.md#hybrid-post-quantum-signatures)
- [Transfer multiplexing](references/file-transfer.md#transfer-multiplexing) and [agent socket location and cleanup](references/connections-and-agents.md#agent-socket-location-and-cleanup)
- [Client destination handling](references/configuration-and-authentication.md#client-destination-handling) and [configuration matching and dumps](references/configuration-and-authentication.md#configuration-matching-and-dumps)

## Deprecations

- [Legacy `IPQoS` keywords](references/connections-and-agents.md#legacy-ipqos-keywords)
- [Remote-to-remote `scp` with `-R`](references/file-transfer.md#remote-to-remote-scp-with--r)

## Common workflows

- Review [authorization and revocation files](references/configuration-and-authentication.md#authorization-and-revocation-files), [authentication limits and PAM](references/configuration-and-authentication.md#authentication-limits-and-pam), and [GSSAPI authentication and credentials](references/configuration-and-authentication.md#gssapi-authentication-and-credentials).
- Manage [agent sockets and lifecycle](references/connections-and-agents.md#agent-sockets-and-lifecycle), [agent forwarding](references/connections-and-agents.md#agent-forwarding), and [FIDO and PKCS#11 keys](references/cryptography-and-keys.md#fido-and-pkcs11-keys).
- Inspect [connections and multiplexed sessions](references/connections-and-agents.md#multiplexing-and-connection-inspection) and configure [forwarding and sockets](references/connections-and-agents.md#forwarding-and-socket-settings) or [channel and connection timeouts](references/connections-and-agents.md#channel-and-connection-timeouts).
- Work with [certificate and authentication rules](references/cryptography-and-keys.md#certificate-and-authentication-rules) and [signing and key formats](references/cryptography-and-keys.md#signing-and-key-formats).
- Review [SCP transfers](references/file-transfer.md#scp-transfers) and [SFTP transfers and server operations](references/file-transfer.md#sftp-transfers-and-server-operations).
