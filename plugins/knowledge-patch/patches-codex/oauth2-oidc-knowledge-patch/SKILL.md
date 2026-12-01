---
name: oauth2-oidc-knowledge-patch
description: OAuth 2.0 / OIDC
version: null
license: MIT
metadata:
  author: Nevaberry
---


# OAuth 2.0 and OpenID Connect

Load this skill when implementing or reviewing authorization-flow security,
token handling, browser interactions, or protected-resource metadata discovery.
Use the quick reference below for requirements and the topic references for
the complete guidance, examples, and section attributions.

## Reference index

| Reference | Topics |
| --- | --- |
| [Authorization-flow security](references/authorization-security.md) | PKCE, nonce validation, issuer binding, redirects, CORS, audience restriction, refresh tokens, identity claims, framing, and browser response origins |
| [Protected-resource metadata and discovery](references/protected-resource-metadata.md) | Discovery URLs, resource matching, bearer transports, signing, token binding, localization, signed metadata, reciprocal metadata, and challenge refresh |

## Security checks and rejection requirements

### Reject PKCE downgrade requests

The token endpoint MUST reject a request containing `code_verifier` when the
corresponding authorization request had no `code_challenge`.
Clients MUST confirm server support before relying on PKCE for CSRF protection.
Authorization servers MUST make support detectable, preferably through
authorization-server metadata:

```json
{"code_challenge_methods_supported":["S256"]}
```

### Validate the token-endpoint nonce before using tokens

Confidential OpenID Connect clients MAY use a transaction-specific `nonce`
bound to the browser session to prevent code injection; public clients MUST
use PKCE.

The client MUST validate the nonce in the ID Token from the token endpoint,
even if an ID Token arrived in the authorization response. The client MUST defer
all use of ID Tokens and the access token until this check succeeds.

### Bind issuer checks to the browser transaction

For clients using multiple authorization servers, bind the expected issuer to
each browser transaction. Require the response issuer to match before exchanging
the code, using the authorization response's `iss` parameter or its equivalent
in a JARM response or front-channel ID Token.

If there is no issuer identifier, bind the authorization and token endpoint
pair or a unique identifier for that pair. Use distinct redirect URIs as a
fallback when response issuer checks are unavailable.

### Bind discovered metadata to its resource

The returned `resource` MUST match the original resource identifier for
well-known discovery. For `WWW-Authenticate` discovery, it MUST match the exact
URL of the request that elicited the challenge.

After decoding any JSON escapes, compare Unicode code points as supplied.
Discard the response on a mismatch.

### Validate signed metadata before giving it precedence

`signed_metadata` is a JWT string signed or MACed with JWS. It MUST contain an
`iss` identifying the attester. Consumers supporting it MUST validate it with a
key belonging to that issuer before giving its claims precedence over
corresponding plain JSON members.

Consumers SHOULD treat an invalid signature or untrusted issuer as an error,
and SHOULD reject a JWT containing a nested `signed_metadata` claim.

## Redirects and browser interactions

### Apply redirect trust and authentication rules

An authorization server MAY trust a `redirect_uri` without further checks when
it can verify the origin and integrity of the authorization request carrying
it, for example through JAR or PAR with client authentication.

The authorization server MUST authenticate the user before redirecting,
prompting for credentials when required outside silent authentication. It
SHOULD redirect automatically only if it trusts the callback, even when the
URI is already registered, and MAY let the user decide whether to continue
to an untrusted callback.

A server issuing a redirect MAY add a fragment such as `#_` to the `Location`
URL to keep the browser from reattaching a fragment from the original URL:

```http
Location: https://client.example/continue#_
```

### Configure CORS and framing

The token, authorization-server metadata, `jwks_uri`, and dynamic client
registration endpoints MAY support CORS for direct browser access. Keep CORS
disabled at the authorization endpoint, which clients reach through browser
navigation.

Authorization servers SHOULD use CSP level 2 or later across the authorization
endpoint and applicable login, device authorization, consent, and error pages.
They SHOULD support per-client configuration of allowed framing origins through
administrator settings, dynamic registration, or both.

### Match browser response origins exactly

When sending an authorization response with `postMessage`, the authorization
server MUST use an explicit, trusted `targetOrigin` and exact matching against
registered receiver origins. The client MUST match `event.origin` exactly
against the authorization server's origin.
The protections for redirect-based authorization responses still apply.

## Access tokens and refresh tokens

### Restrict the audience to the actual destination

For audience restriction to protect against a counterfeit resource server,
use the actual resource server URL to which the client sends requests. Verify
the audience at the resource server on every request.
The client can identify the destination to the authorization server with the
RFC 8707 `resource` parameter or a deployment-defined `scope`.

### Bind refresh tokens to consent and consider inactivity

Bind each refresh token to the scopes and resource servers the resource owner
consented to. Refresh tokens SHOULD expire after a period without use.
The authorization server chooses the timeout globally or according to client
or grant policy.

### Distinguish client-only grants from resource-owner grants

If clients and users share a subject namespace, the authorization server SHOULD
prevent clients from influencing identifiers or claims that could be mistaken
for a resource owner's identity. When it cannot prevent this, it MUST give the
resource server another way to distinguish access tokens for client-only grants
from tokens for grants involving a resource owner.

## Protected-resource discovery and capabilities

### Construct the well-known URL

Fetch metadata with `GET`. Derive the URL from the fragment-free HTTPS resource
identifier by removing a terminating path slash and inserting
`/.well-known/oauth-protected-resource` after the authority and before the path
and any query.

```text
Resource  https://api.example.com/orders?tenant=blue
Metadata  https://api.example.com/.well-known/oauth-protected-resource/orders?tenant=blue
```

An application MUST specify its well-known suffix, which can be the default or
another registered suffix. A resource MAY publish at multiple such locations.

### Interpret bearer transport declarations

The general response rule uses arrays for multivalued parameters, omits
parameters with zero values, and requires consumers to ignore unknown members.
The explicit meaning of `"bearer_methods_supported": []` is zero supported
bearer transports; an absent member leaves support unspecified.
The transport names are `header`, `body`, and `query`.

### Read signing and token-binding capabilities

The optional `jwks_uri` MUST be HTTPS. If the referenced JWK Set contains both
signing and encryption keys, every key MUST have a `use` value.
The optional `resource_signing_alg_values_supported` array advertises JWS `alg`
values for signing resource responses, excludes `none`, and implies no default
algorithms when omitted.

`tls_client_certificate_bound_access_tokens` advertises support for mutual-TLS
certificate-bound tokens. `dpop_bound_access_tokens_required` indicates whether
the resource always requires DPoP-bound tokens. Both default to `false`.
`dpop_signing_alg_values_supported` can list accepted DPoP proof JWS algorithms;
`authorization_details_types_supported` can list supported
`authorization_details` `type` values.

### Use localized and reciprocal metadata

Append `#<BCP47-tag>` to member names for human-readable values or URLs, and
interpret language tags case-insensitively. Include an untagged fallback where
possible and display it as supplied, with its language and script unspecified.

An authorization server can advertise compatible resource identifiers with
`protected_resources`, reciprocal to the resource's `authorization_servers`
list of RFC 8414 issuer identifiers. Either list may be partial or absent.
Profiles using both should cross-check them for consistency and apply their
own rules for trusting an authorization server.

### Refresh metadata after a challenge

`WWW-Authenticate` can carry `resource_metadata` with schemes such as `DPoP`
and extension parameters such as `max_age`. A new challenge containing
`resource_metadata` signals a possible metadata change: the client SHOULD
fetch, validate, and use the updated metadata.
