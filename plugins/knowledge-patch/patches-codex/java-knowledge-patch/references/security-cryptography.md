# Security and Cryptography

## JNDI remote loading and configuration

JNDI remote code downloading is permanently disabled in JDK 24.
The `javax.naming.Context.APPLET` constant and the
`java.naming.rmi.security.manager` environment property are removed.
(Batch `24-migration`.)

## Preview PEM encoding and decoding

The JDK 25 preview PEM API handles certificate revocation lists as well as keys
and certificates. It supports both encoding to PEM and decoding from it.
(Batch `25`.)

## Default trust-store roots

In JDK 25, the default trust store no longer includes the Baltimore CyberTrust
root or two Camerfirma roots. Check certificate chains that relied on those
roots when upgrading. (Batch `25-migration`.)

JDK 26 removes four AffirmTrust roots and the legacy JCE code-signing root from
the default trust store. Check certificate chains that relied on these roots.
(Batch `26-migration`.)

## Cryptographic providers

### SunPKCS11 key factories

JDK 25 removes the SunPKCS11 provider's PBE-related `SecretKeyFactory`
implementations. Review explicit provider selections for password-based key
factories. (Batch `25-migration`.)

### Required algorithms

JDK 26 drops older algorithm support requirements for `DESede` and `PKCS1Padding`
and adds requirements for `PBES2`. Check that your providers supply the
transformations your application uses. (Batch `26-migration`.)

## Kerberos cross-realm transited-field validation

JDK 27.0.1.1 validates the transited field of cross-realm Kerberos service tickets
that lack the `TRANSIT_POLICY_CHECKED` flag. It uses explicit paths from
`[capaths]` in `krb5.conf` when configured and falls back to the realm-name
hierarchy otherwise. (Batch `2026-11-java-release-notes`.)

After assessing the security implications, you can disable the check by setting
the `sun.security.krb5.acceptor.checkTransitedPolicy` security property to `false`.
The JVM system property of the same name takes precedence over the security property.

```text
-Dsun.security.krb5.acceptor.checkTransitedPolicy=false
```
