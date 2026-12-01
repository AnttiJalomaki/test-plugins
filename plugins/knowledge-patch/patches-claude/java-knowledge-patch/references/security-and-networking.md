# Security, Cryptography, and Networking

## JNDI remote loading and configuration

JNDI remote code downloading is permanently disabled in JDK 24
(batch `24-migration`). The `javax.naming.Context.APPLET` constant and the
`java.naming.rmi.security.manager` environment property are removed.

## Network clients and sockets

### Datagram socket construction

JDK 25 removes the ability to create datagram sockets through `java.net.Socket`
constructors (batch `25-migration`). Use `DatagramSocket` or `DatagramChannel`.

### Linux Sockets Direct Protocol

JDK 26 removes built-in InfiniBand Sockets Direct Protocol support on Linux
(batch `26-migration`).

### HTTP/3 in the standard HTTP client

`java.net.http.HttpClient` supports HTTP/3 as a permanent API feature in JDK 26
(batch `26`). Keep fallback available where appropriate because HTTP/3 selection
depends on server support, network reachability, TLS and QUIC configuration,
and client policy.

## PEM encoding and decoding

The JDK 25 preview PEM API handles certificate revocation lists as well as keys
and certificates (batch `25`). It supports both encoding to PEM and decoding
from it.

## Trust stores and cryptographic providers

### Default trust-store roots

In JDK 25, the default trust store no longer includes the Baltimore CyberTrust
root or two Camerfirma roots (batch `25-migration`). Check certificate chains
that relied on those roots when upgrading.

JDK 26 removes four AffirmTrust roots and the legacy JCE code-signing root from
the default trust store (batch `26-migration`). Check certificate chains that
relied on these roots.

### SunPKCS11 key factories

In JDK 25, the SunPKCS11 provider removes its PBE-related `SecretKeyFactory`
implementations (batch `25-migration`). Review explicit provider selections
for password-based key factories.

### Required cryptographic algorithms

JDK 26 drops older algorithm support requirements for `DESede` and `PKCS1Padding`
and adds requirements for `PBES2` (batch `26-migration`). Check that your
providers supply the transformations your application uses.

## Kerberos cross-realm transited-field check

JDK 27.0.1.1 validates the transited field of cross-realm Kerberos service tickets
that lack the `TRANSIT_POLICY_CHECKED` flag (batch `2026-11-java-release-notes`).
It uses explicit paths from `[capaths]` in `krb5.conf` when configured and falls
back to the realm-name hierarchy otherwise.

After assessing the security implications, you can disable the check by setting
the `sun.security.krb5.acceptor.checkTransitedPolicy` security property to
`false`. The JVM system property of the same name takes precedence over the
security property.

```text
-Dsun.security.krb5.acceptor.checkTransitedPolicy=false
```
