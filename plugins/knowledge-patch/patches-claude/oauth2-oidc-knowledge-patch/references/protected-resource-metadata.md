# Protected-Resource Metadata and Discovery

Source attribution: rfc9728. Section numbers below refer to that source.

## Discovery and refresh

### Well-known URLs for protected resources

Fetch metadata with `GET` at the URL derived from the fragment-free HTTPS
resource identifier by removing a terminating path slash and inserting
`/.well-known/oauth-protected-resource` after the authority and before the path
and any query. An application MUST specify its well-known suffix, which can be
the default or another registered suffix. A resource MAY publish at multiple
such locations (§§1.2, 3–3.1).

```text
Resource  https://api.example.com/orders?tenant=blue
Metadata  https://api.example.com/.well-known/oauth-protected-resource/orders?tenant=blue
```

### Bind metadata to the resource URL

The returned `resource` MUST match the original resource identifier for
well-known discovery and the exact URL of the request that elicited the challenge
for `WWW-Authenticate` discovery. After decoding any JSON escapes, compare
Unicode code points as supplied and discard the response on a mismatch
(§§3.3, 6).

### Challenge-based refresh

`WWW-Authenticate` can carry `resource_metadata` with schemes such as `DPoP`
and extension parameters such as `max_age`. A new challenge with
`resource_metadata` signals a possible metadata change, so the client SHOULD
fetch, validate, and use the updated metadata (§§5.1–5.2).

```http
HTTP/1.1 401 Unauthorized
WWW-Authenticate: DPoP resource_metadata="https://api.example.com/.well-known/oauth-protected-resource/orders", max_age="300"
```

## Metadata trust and authorization-server relationships

### Signed metadata precedence

`signed_metadata` is a JWT string signed or MACed with JWS that MUST include an
`iss` identifying the attester. Consumers that support it MUST validate it with
a key belonging to that issuer before giving its claims precedence over
corresponding plain JSON members. Consumers SHOULD treat an invalid signature
or untrusted issuer as an error and SHOULD reject a JWT containing a nested
`signed_metadata` claim (§§2.2, 3.3).

### Reciprocal authorization server metadata

An authorization server can advertise compatible resource identifiers with a
member such as `"protected_resources": ["https://api.example.com/orders"]`,
reciprocal to the resource's `authorization_servers` list of RFC 8414 issuer
identifiers. Either list may be partial or absent. Profiles using both should
cross-check them for consistency and apply their own rules for trusting an
authorization server (§§2, 4, 7.6).

## Capability fields and defaults

### Empty bearer method lists

The general response rule uses arrays for multivalued parameters, omits
parameters with zero values, and requires consumers to ignore unknown members
(§3.2). Section 2 explicitly assigns `"bearer_methods_supported": []` the
meaning of zero supported bearer transports, leaves support unspecified when
the member is absent, and defines `header`, `body`, and `query` as the transport
names.

### Resource response signing

The optional `jwks_uri` MUST be HTTPS, and every key in the referenced JWK Set
MUST have a `use` value when it contains both signing and encryption keys. The
optional `resource_signing_alg_values_supported` array advertises JWS `alg`
values for signing resource responses, excludes `none`, and implies no default
algorithms when omitted (§2).

### Token binding and authorization detail types

`tls_client_certificate_bound_access_tokens` advertises support for mutual-TLS
certificate-bound tokens. `dpop_bound_access_tokens_required` indicates whether
the resource always requires DPoP-bound tokens. Both default to `false`.

The resource can also list JWS algorithms it accepts for DPoP proofs in
`dpop_signing_alg_values_supported` and supported `authorization_details` `type`
values in `authorization_details_types_supported` (§2).

```json
{
  "resource": "https://api.example.com/orders",
  "dpop_signing_alg_values_supported": ["ES256"],
  "dpop_bound_access_tokens_required": true,
  "authorization_details_types_supported": ["read_order"]
}
```

## Localized display values

### Localized metadata member names

Append `#<BCP47-tag>` to member names for human-readable values or URLs, and
interpret the language tags case-insensitively. Include an untagged fallback
where possible and display it as supplied, with its language and script
unspecified (§2.1).

```json
{
  "resource": "https://api.example.com/orders",
  "resource_name": "Orders",
  "resource_name#fr": "Commandes"
}
```
