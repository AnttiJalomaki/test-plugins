# Security, TLS, and authentication

## ACME account and certificate configuration

### Per-resolver ACME account email (batch 3.2.0)

Set `certificatesResolvers.<name>.acme.email` independently for each resolver to use different ACME account email addresses.

### Per-resolver ACME CA certificates (batch 3.2.0)

Set `acme.caCertificates` on a certificate resolver to supply the CA certificate files it uses to trust its ACME server.

### 30-day ACME renewal tier (batch 3.2.0)

ACME now has a renewal scheduling tier for 30-day certificates. Set `acme.certificatesDuration: 720` to declare a 30-day lifetime in hours.

### ACME profiles and contact addresses (batch 3.4.0)

Set `acme.profile` on a certificate resolver to request a profile offered by its ACME CA. Use `acme.emailAddresses` to supply multiple account contact addresses.

```yaml
certificatesResolvers:
  example:
    acme:
      profile: tlsserver
      emailAddresses:
        - ops@example.com
        - security@example.com
      tlsChallenge: {}
```

### ACME private key reuse (November release notes[^november])

Set `certificatesResolvers.<name>.acme.reusePrivateKey: true` to reuse a certificate's private key on renewal. [Private key reuse](https://github.com/traefik/traefik/pull/13004)

### ACME OCSP stapling (batch 3.5.0)

ACME-managed certificates support OCSP stapling, which lets the proxy send a revocation-status response to clients during the TLS handshake. [OCSP stapling](https://github.com/traefik/traefik/pull/8393)

### ACME provider HTTP timeout (batch 3.5.0)

The ACME provider exposes a configurable HTTP client timeout for requests to the ACME server. [ACME provider timeout](https://github.com/traefik/traefik/pull/11637)

### ACME certificate timeout (batch 3.7.0)

Set `certificatesResolvers.<name>.acme.certificateTimeout` to bound certificate acquisition. [Certificate timeout](https://github.com/traefik/traefik/pull/12278)

## ACME challenges and rule domain extraction

### ACME DNS propagation checks (batch 3.3.0)

Use `certificatesResolvers.<name>.acme.dnsChallenge.propagation.delayBeforeChecks: 30s` to wait before checking for the challenge TXT record. Set `propagation.disableChecks: true` under the DNS challenge to skip the local propagation checks.

### ACME DNS-01 propagation default (batch 2.11.57; release notes)

In 2.11.57 and 3.7.13, ACME DNS-01 no longer waits by default for the challenge record to propagate to recursive nameservers.

[Propagation change](https://github.com/traefik/traefik/pull/13830) · [Migration guide](https://doc.traefik.io/traefik/v2.11/migration/v2/#v21157) · [Propagation change](https://github.com/traefik/traefik/pull/13710) · [v3.7.13 migration guide](https://doc.traefik.io/traefik/v3.7/migrate/v3/#v3713)

### ACME HTTP challenge delay (batch 3.5.0)

Set `acme.httpChallenge.delay` on a certificate resolver to wait before triggering HTTP-01 validation. [HTTP challenge delay](https://github.com/traefik/traefik/pull/11643)

```yaml
certificatesResolvers:
  example:
    acme:
      httpChallenge:
        entryPoint: web
        delay: 5s
```

### ACME and TLS domains in negated rules (batch 3.7.13; October release notes[^october])

In 3.7.13 and 2.11.58, domain extraction for ACME and TLS skips negated matchers in router rules.

[Rule domain parsing](https://github.com/traefik/traefik/pull/13725) · [Rule domain parsing](https://github.com/traefik/traefik/pull/13863)

## TLS options and backend identity

### Default TLS resource namespace restriction and warnings (batch 2.11.55; release notes; batch 3.7.13)

In 2.11.55 and 3.7.11, the Kubernetes CRD provider can restrict the default TLS resources it loads to a specified namespace. In 3.7.13, it logs a warning when a default TLS resource is outside the configured namespace.

[Namespace option](https://github.com/traefik/traefik/pull/13665) · [Log severity](https://github.com/traefik/traefik/pull/13780)

### Default TLS options fallback (batch 2.11.55; release notes)

In 2.11.55 and 3.7.11, TLS configuration can disable fallback to the default TLS options.

[Fallback option](https://github.com/traefik/traefik/pull/13639)

### Router TLS precedence (batch 3.7.11)

A router's own `tls` configuration replaces the defaults from its entry point's `http.tls` configuration. [Router TLS precedence](https://github.com/traefik/traefik/pull/13630)

### TLS options across entry points (batch 3.7.0)

In 3.7.5, routers for the same host can use different TLS options on different entry points, and SNI checks account for routers with no host matcher. [Entry point TLS options](https://github.com/traefik/traefik/pull/13329) · [Hostless routers](https://github.com/traefik/traefik/pull/13333)

### TLS option conflicts and trailing dots (November release notes[^november])

Versions 2.11.64, 3.7.20, and 3.8.0 detect conflicting TLS options when a hostname appears both with and without a trailing dot. [TLS conflict detection](https://github.com/traefik/traefik/pull/14192)

### TLS session tickets (batch 3.4.0)

Set `disableSessionTickets: true` on a TLS option to disable ticket-based session resumption for connections using that option.

### Hybrid post-quantum TLS (batch 3.5.0)

Add `X25519MLKEM768` to a TLS option's `curvePreferences` to allow hybrid X25519 and ML-KEM-768 key exchange with compatible clients. [TLS group support](https://github.com/traefik/traefik/pull/11731)

### Backend TLS cipher suites (batch 3.7.0)

Set `cipherSuites` on an HTTP `ServersTransport` to control the suites offered to HTTPS backends. Omitting the field uses the default suites. [Transport cipher suites](https://github.com/traefik/traefik/pull/11965) · [Default suites](https://github.com/traefik/traefik/pull/12974)

### Fragmented TLS handshakes (batch 3.7.0)

TLS ClientHello parsing handles fragmented messages, including when SNI is needed to route the connection. [Fragmented ClientHello](https://github.com/traefik/traefik/pull/12787)

### TLS certificate SAN validation (November release notes[^november])

TLS configuration and Gateway API `BackendTLSPolicy` support validating peer certificates against expected Subject Alternative Names. [SAN validation](https://github.com/traefik/traefik/pull/13249)

### SPIFFE over TCP (November release notes[^november])

In 3.7.18 and 3.8.0, a TCP `ServersTransport` applies its SPIFFE configuration to backend TLS connections. [TCP SPIFFE configuration](https://github.com/traefik/traefik/pull/14200)

## ForwardAuth and connection authentication

### ForwardAuth redirect location (batch 3.3.0)

Set `forwardAuth.preserveLocationHeader: true` to return the authentication server's `Location` header unchanged, preserving relative redirect targets.

### ForwardAuth request bodies (batch 3.3.0)

Set `forwardAuth.forwardBody: true` when the authorization server needs to inspect the request body. Traefik buffers the body before forwarding it, which prevents request streaming.

### ForwardAuth request body limit warning (batch 3.6.0)

ForwardAuth warns about an unset `maxBodySize`. Set `forwardAuth.maxBodySize` to bound the request body size when forwarding bodies to the auth service. [Body size warning](https://github.com/traefik/traefik/pull/12085)

### ForwardAuth request method (batch 3.4.0)

Set `forwardAuth.preserveRequestMethod: true` to send the original HTTP method to the authorization server.

### ForwardAuth sign-in and response controls (batch 3.7.0)

Set `forwardAuth.authSignInURL` to redirect unauthenticated clients to a sign-in page and `forwardAuth.maxResponseBodySize` to cap auth-server response bodies. The `forwardAuth.trustForwardHeader` setting is deprecated. [Sign-in redirects](https://github.com/traefik/traefik/pull/12293) · [Response limit](https://github.com/traefik/traefik/pull/12694) · [Deprecation](https://github.com/traefik/traefik/pull/13012)

### NTLM and Kerberos in external authentication (October release notes[^october])

ForwardAuth supports NTLM and Kerberos starting in 2.11.60 and 3.7.16. In 3.7.16 the same support applies to Ingress NGINX external authentication configured with `nginx.ingress.kubernetes.io/auth-url`. [ForwardAuth](https://github.com/traefik/traefik/pull/14084) · [Ingress NGINX](https://github.com/traefik/traefik/pull/14091)

### Authenticated backend connections (October release notes[^october])

Traefik 2.11.58 and 3.7.14 isolate preauthenticated NTLM and Kerberos backend connections. In 3.7.14, FastProxy also isolates NTLM and Negotiate backend connections. [Backend isolation](https://github.com/traefik/traefik/pull/13902) · [FastProxy isolation](https://github.com/traefik/traefik/pull/13914)

### Connection-bound proxy authentication (November release notes[^november])

In 2.11.62, 3.7.18, and 3.8.0, the proxy supports connection-bound authentication schemes when credentials are passed in `Proxy-Authorization`. [Proxy authentication support](https://github.com/traefik/traefik/pull/14203)

### Concurrent authentication checks (batch 3.6.25)

Concurrent authentication checks that were incorrectly grouped by a key collision now receive separate results. [Authentication fix](https://github.com/traefik/traefik/pull/13572)

### BasicAuth validation (November release notes[^november])

Version 2.11.62 and 3.7.18 impose a maximum password length in BasicAuth, which also applies in 3.8.0. The 3.8.0 release notes also record that building a BasicAuth middleware with an empty user list fails. [Password limit](https://github.com/traefik/traefik/pull/14168) · [Empty user list](https://github.com/traefik/traefik/pull/13195)

## Response security policy

### Report-only Content Security Policy (batch 3.1.0)

Set `headers.contentSecurityPolicyReportOnly` to emit a `Content-Security-Policy-Report-Only` response header and monitor policy violations.

```yaml
http:
  middlewares:
    observe-csp:
      headers:
        contentSecurityPolicyReportOnly: "default-src 'self'"
```

## Security fixes and upgrade guidance

### Security update (batch 3.6.21)

Upgrade to 3.6.21 to address `CVE-2026-54761`. [Security advisory](https://github.com/traefik/traefik/security/advisories/GHSA-3g6v-2r68-prfc)

### GHSA-3ccp-42pg-hgv6 (batch 3.7.9; batch 2.11.53; batch 3.6.24)

`GHSA-3ccp-42pg-hgv6` is fixed in 2.11.53 on the v2.11 line and 3.6.24 on the v3.6 line. Upgrade to 3.7.9 for the fix on the v3.7 line.

[Security advisory](https://github.com/traefik/traefik/security/advisories/GHSA-3ccp-42pg-hgv6)

### GHSA-62fc-8686-hfmq and other advisories (batch 2.11.54; batch 3.6.25; batch 3.7.10; release notes)

Upgrade the v2.11 line to 2.11.54 for `GHSA-62fc-8686-hfmq`. Upgrade the v3.6 line to 3.6.25 for `GHSA-fgjj-px3w-67xx`, `GHSA-6765-c87h-8mrf`, and `GHSA-62fc-8686-hfmq`. On the 3.7 line, 3.7.10 fixes all three advisories.

[Security advisory](https://github.com/traefik/traefik/security/advisories/GHSA-62fc-8686-hfmq) · [GHSA-fgjj-px3w-67xx](https://github.com/traefik/traefik/security/advisories/GHSA-fgjj-px3w-67xx) · [GHSA-6765-c87h-8mrf](https://github.com/traefik/traefik/security/advisories/GHSA-6765-c87h-8mrf)

### GHSA-5w68-77r2-r64c and other advisories (batch 2.11.55; batch 3.7.11-update-2)

Upgrade the v2.11 line to 2.11.55 for `GHSA-5w68-77r2-r64c` and `GHSA-g55h-rg46-x9c5`. Upgrade the 3.7 line to 3.7.11 for those two fixes plus `GHSA-j994-9gqj-9hwq` and `GHSA-m6wx-622r-48r9`. Review the corresponding migration guide before upgrading.

[GHSA-5w68-77r2-r64c](https://github.com/traefik/traefik/security/advisories/GHSA-5w68-77r2-r64c) · [GHSA-g55h-rg46-x9c5](https://github.com/traefik/traefik/security/advisories/GHSA-g55h-rg46-x9c5) · [Migration guide](https://doc.traefik.io/traefik/v2.11/migration/v2/#v21155) · [GHSA-j994-9gqj-9hwq](https://github.com/traefik/traefik/security/advisories/GHSA-j994-9gqj-9hwq) · [GHSA-m6wx-622r-48r9](https://github.com/traefik/traefik/security/advisories/GHSA-m6wx-622r-48r9) · [Migration guide](https://doc.traefik.io/traefik/v3.7/migrate/v3/#v3711)

### 3.7.8 security update (batch 3.7.11)

Version 3.7.8 fixes the issue in `GHSA-8rxv-jg7p-wvg3`. [Security advisory](https://github.com/traefik/traefik/security/advisories/GHSA-8rxv-jg7p-wvg3)

### GHSA-7ghq-v6jf-g56c and other advisories (batch 2.11.56; batch 3.7.12; release notes)

Upgrade the v2.11 line to 2.11.56 for `GHSA-7ghq-v6jf-g56c` and `GHSA-rf44-j88r-hh8c`. Both are also fixed in 3.7.12. Upgrade the 3.7 line to 3.7.12 for `GHSA-cjr6-pf59-jq29`. Review the corresponding migration guide before upgrading.

[GHSA-7ghq-v6jf-g56c](https://github.com/traefik/traefik/security/advisories/GHSA-7ghq-v6jf-g56c) · [GHSA-rf44-j88r-hh8c](https://github.com/traefik/traefik/security/advisories/GHSA-rf44-j88r-hh8c) · [Migration guide](https://doc.traefik.io/traefik/v2.11/migration/v2/#v21156) · [Security advisory](https://github.com/traefik/traefik/security/advisories/GHSA-cjr6-pf59-jq29) · [Migration guide](https://doc.traefik.io/traefik/v3.7/migrate/v3/#v3712)

### BasicAuth security update (batch 3.7.13)

Version 3.7.13 fixes a BasicAuth issue that could disclose whether a username exists. Review the migration guide before upgrading. [BasicAuth fix](https://github.com/traefik/traefik/pull/13816) · [Migration guide](https://doc.traefik.io/traefik/v3.7/migrate/v3/#v3713)

### October security updates (October release notes[^october])

The October 6 advisory fixes shipped in 2.11.58 and 3.7.14. Version 3.7.15 carries additional fixes, and 2.11.60 and 3.7.16 both fix `GHSA-hrpp-p4fc-wwf8`. [2.11.58 advisories](https://github.com/traefik/traefik/releases/tag/v2.11.58) · [3.7.14 advisories](https://github.com/traefik/traefik/releases/tag/v3.7.14) · [3.7.15 advisories](https://github.com/traefik/traefik/releases/tag/v3.7.15) · [GHSA-hrpp-p4fc-wwf8](https://github.com/traefik/traefik/security/advisories/GHSA-hrpp-p4fc-wwf8)

Upgrade to 2.11.61 or 3.7.17 on the corresponding release line for the fix in `GHSA-xv5x-242w-7hf7`. [GHSA-xv5x-242w-7hf7](https://github.com/traefik/traefik/security/advisories/GHSA-xv5x-242w-7hf7)

### November security updates (November release notes[^november])

Versions 2.11.62 and 3.7.18 contain the November 10 advisory fixes for their release lines. [2.11.62 advisories](https://github.com/traefik/traefik/releases/tag/v2.11.62) · [3.7.18 advisories](https://github.com/traefik/traefik/releases/tag/v3.7.18)

The November 23 releases 2.11.64, 3.7.20, and 3.8.0 fix `GHSA-9657-c2gv-wjpj`. The two v3 releases also fix `GHSA-3rh5-223h-cpwr` and `GHSA-42x2-976f-ph52`. [GHSA-9657-c2gv-wjpj](https://github.com/traefik/traefik/security/advisories/GHSA-9657-c2gv-wjpj) · [GHSA-3rh5-223h-cpwr](https://github.com/traefik/traefik/security/advisories/GHSA-3rh5-223h-cpwr) · [GHSA-42x2-976f-ph52](https://github.com/traefik/traefik/security/advisories/GHSA-42x2-976f-ph52)

[^october]: Source batch: 2026-10-traefik-traefik-release-notes.

[^november]: Source batch: 2026-11-traefik-traefik-release-notes.
