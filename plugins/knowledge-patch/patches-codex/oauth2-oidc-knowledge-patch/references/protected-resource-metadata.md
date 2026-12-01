# Protected-Resource Metadata and Discovery

## Well-known URLs for protected resources

Fetch metadata with `GET` at the URL derived from the fragment-free HTTPS resource
identifier by removing a terminating path slash and inserting
`/.well-known/oauth-protected-resource` after the authority and before the path
and any query. An application MUST specify its well-known suffix, which can be
the default or another registered suffix. A resource MAY publish at multiple such
locations (rfc9728 §§1.2, 3–3.1).

```text
Resource  https://api.example.com/orders?tenant=blue
Metadata  https://api.example.com/.well-known/oauth-protected-resource/orders?tenant=blue
```

## Binding metadata to the resource URL

The returned `resource` MUST match the original resource identifier for well-known
discovery and the exact URL of the request that elicited the challenge for
`WWW-Authenticate` discovery. After decoding any JSON escapes, compare Unicode
code points as supplied and discard the response on a mismatch
(rfc9728 §§3.3, 6).

## Challenge-based metadata refresh

`WWW-Authenticate` can carry `resource_metadata` with schemes such as `DPoP` and
extension parameters such as `max_age`. A new challenge with `resource_metadata`
signals a possible metadata change, so the client SHOULD fetch, validate, and use
the updated metadata (rfc9728 §§5.1–5.2).

```http
HTTP/1.1 401 Unauthorized
WWW-Authenticate: DPoP resource_metadata="https://api.example.com/.well-known/oauth-protected-resource/orders", max_age="300"
```

## Empty bearer method lists and general response rules

The general response rule uses arrays for multivalued parameters, omits parameters
with zero values, and requires consumers to ignore unknown members (rfc9728 §3.2).
Section 2 explicitly assigns `"bearer_methods_supported": []` the meaning of zero
supported bearer transports. An absent member leaves support unspecified.
The defined transport names are `header`, `body`, and `query` (rfc9728 §2).

## Resource response signing

The optional `jwks_uri` MUST be HTTPS. When the referenced JWK Set contains both
signing and encryption keys, every key MUST have a `use` value. The optional
`resource_signing_alg_values_supported` array advertises JWS `alg` values for
signing resource responses, excludes `none`, and implies no default algorithms
when omitted (rfc9728 §2).

## Token binding and authorization detail types

`tls_client_certificate_bound_access_tokens` advertises support for mutual-TLS
certificate-bound tokens. `dpop_bound_access_tokens_required` indicates whether
the resource always requires DPoP-bound tokens. Both default to `false`
(rfc9728 §2).

The resource can list JWS algorithms it accepts for DPoP proofs in
`dpop_signing_alg_values_supported` and supported `authorization_details` `type`
values in `authorization_details_types_supported`.

```json
{
  "resource": "https://api.example.com/orders",
  "dpop_signing_alg_values_supported": ["ES256"],
  "dpop_bound_access_tokens_required": true,
  "authorization_details_types_supported": ["read_order"]
}
```

## Localized metadata member names

Append `#<BCP47-tag>` to member names for human-readable values or URLs, and
interpret the language tags case-insensitively. Include an untagged fallback
where possible and display it as supplied, with its language and script
unspecified (rfc9728 §2.1).

```json
{
  "resource": "https://api.example.com/orders",
  "resource_name": "Orders",
  "resource_name#fr": "Commandes"
}
```

## Signed metadata precedence

`signed_metadata` is a JWT string signed or MACed with JWS that MUST include an
`iss` identifying the attester. Consumers that support it MUST validate it with
a key belonging to that issuer before giving its claims precedence over
corresponding plain JSON members. Consumers SHOULD treat an invalid signature
or untrusted issuer as an error and SHOULD reject a JWT containing a nested
`signed_metadata` claim (rfc9728 §§2.2, 3.3).

## Reciprocal authorization server metadata

An authorization server can advertise compatible resource identifiers with a
member such as `"protected_resources": ["https://api.example.com/orders"]`,
reciprocal to the resource's `authorization_servers` list of RFC 8414 issuer
identifiers. Either list may be partial or absent. Profiles using both should
cross-check them for consistency and apply their own rules for trusting an
authorization server (rfc9728 §§2, 4, 7.6).
