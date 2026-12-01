# Authorization-Flow Security

Source attribution: rfc9700. Section numbers below refer to that source.

## Code integrity and issuer binding

### PKCE downgrade rejection and support discovery

The token endpoint MUST reject a request with `code_verifier` if the corresponding
authorization request had no `code_challenge`. Clients MUST confirm server
support before relying on PKCE for CSRF protection. Authorization servers MUST
make support detectable, preferably through authorization-server metadata
(§§2.1.1, 4.7.1, 4.8.2).

```json
{"code_challenge_methods_supported":["S256"]}
```

### Nonce validation at the token endpoint

Confidential OpenID Connect clients MAY use a transaction-specific `nonce` bound
to the browser session to prevent code injection, while public clients MUST use
PKCE. The client MUST validate the nonce in the ID Token from the token endpoint,
even if an ID Token arrived in the authorization response, and defer all use of
ID Tokens and the access token until the check succeeds (§§2.1.1, 4.5.3.2).

### Issuer binding with multiple authorization servers

Bind the expected issuer to each browser transaction and require the response
issuer to match before exchanging the code. Use the authorization response's
`iss` parameter or its equivalent in a JARM response or front-channel ID Token.
If there is no issuer identifier, bind the authorization and token endpoint pair
or a unique identifier for that pair. Use distinct redirect URIs as a fallback
when response issuer checks are unavailable (§§2.1, 4.4.2).

## Redirect handling

### Authentication and callback trust

The authorization server MUST authenticate the user before redirecting, prompting
for credentials when required outside silent authentication. It SHOULD redirect
automatically only if it trusts the callback, even when the URI is already
registered, and MAY let the user decide whether to continue to an untrusted
callback (§4.11.2).

### Redirect URIs in verified authorization requests

An authorization server MAY trust a `redirect_uri` without further checks when
it can verify the origin and integrity of the authorization request carrying it,
for example through JAR or PAR with client authentication (§4.1.3).

### Preventing fragment inheritance

A server issuing a redirect MAY add a fragment such as `#_` to the `Location`
URL to keep the browser from reattaching a fragment from the original URL
(§4.1.3).

```http
Location: https://client.example/continue#_
```

## Browser access, framing, and response origins

### CORS on OAuth endpoints

The token, authorization-server metadata, `jwks_uri`, and dynamic client
registration endpoints MAY support CORS for direct browser access. Keep CORS
disabled at the authorization endpoint, which clients reach through browser
navigation (§2.6).

### Per-client framing policy

Authorization servers SHOULD use CSP level 2 or later across the authorization
endpoint and applicable login, device authorization, consent, and error pages.
They SHOULD support per-client configuration of allowed framing origins through
administrator settings, dynamic registration, or both (§4.16).

```http
Content-Security-Policy: frame-ancestors https://embed.example; script-src 'self'
```

### Origin checks for in-browser authorization responses

When sending an authorization response with `postMessage`, the authorization
server MUST use an explicit, trusted `targetOrigin` and exact matching against
registered receiver origins. The client MUST match `event.origin` exactly
against the authorization server's origin. Protections for redirect-based
authorization responses still apply (§§2.6, 4.17.2).

## Token restrictions and identity claims

### Audience restriction against counterfeit APIs

For audience restriction to protect against a counterfeit resource server, use
the actual resource server URL to which the client sends requests and verify
the audience at the resource server on every request. The client can identify
the destination to the authorization server with the RFC 8707 `resource`
parameter or a deployment-defined `scope` (§§2.3, 4.10.2).

### Refresh token scope and inactivity

Bind each refresh token to the scopes and resource servers the resource owner
consented to. Refresh tokens SHOULD expire after a period without use, with the
authorization server choosing the timeout globally or according to client or
grant policy (§4.14.2).

### Client and user identifiers in access tokens

If clients and users share a subject namespace, the authorization server SHOULD
prevent clients from influencing identifiers or claims that could be mistaken
for a resource owner's identity. When it cannot prevent this, it MUST give the
resource server another way to distinguish access tokens for client-only grants
from tokens for grants involving a resource owner (§§2.6, 4.15.1).
