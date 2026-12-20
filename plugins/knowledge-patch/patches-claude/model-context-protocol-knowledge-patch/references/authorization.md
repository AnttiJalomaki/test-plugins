# Authorization, Registration, and Security

## Authorization server discovery

### OAuth metadata discovery
Version boundary: Added in 2025-03-26

Clients must try RFC 8414 discovery first at `/.well-known/oauth-authorization-server` on the MCP server's origin, discarding the MCP endpoint path, and should send `MCP-Protocol-Version` on the discovery request. Servers should implement discovery and, if they omit it, must provide `/authorize`, `/token`, and `/register` at that same origin, and clients must use those paths as the fallback.

```http
GET /.well-known/oauth-authorization-server HTTP/1.1
Host: api.example.com
MCP-Protocol-Version: 2025-03-26
```

Source: <https://modelcontextprotocol.io/specification/2025-03-26/basic/authorization>

### OAuth discovery through protected resource metadata
Version boundary: Changed in 2025-06-18

A protected MCP server must put the URL of its RFC 9728 metadata in the `resource_metadata` parameter of the 401 `WWW-Authenticate` header, and the metadata must contain at least one `authorization_servers` entry. Clients must use that metadata for discovery, select an authorization server if several are listed, and use the RFC 8414 metadata that the selected server must provide.

```http
WWW-Authenticate: Bearer resource_metadata="https://mcp.example.com/.well-known/oauth-protected-resource"
```

Source: <https://modelcontextprotocol.io/specification/2025-06-18/basic/authorization>

### OpenID Connect discovery
Version boundary: Added in 2025-11-25

Clients can use OpenID Connect Discovery 1.0 to discover OAuth authorization server metadata.

Source: <https://modelcontextprotocol.io/specification/2025-11-25/changelog>

### OAuth protected resource discovery fallback
Version boundary: Changed in 2025-11-25

The `WWW-Authenticate` header is optional for OAuth protected resource metadata discovery. When the header is absent, clients fall back to the RFC 9728 `.well-known` endpoint.

Source: <https://modelcontextprotocol.io/specification/2025-11-25/changelog>

### OAuth metadata lookup order
Version boundary: unversioned, documented as of 2025-11-25

Clients must support both protected-resource discovery mechanisms and must use the challenge's `resource_metadata` URL when present. For an MCP endpoint at `https://mcp.example.com/public/mcp`, the well-known fallback must try `/.well-known/oauth-protected-resource/public/mcp` before `/.well-known/oauth-protected-resource`.

For an authorization issuer at `https://auth.example.com/tenant`, clients must try these paths on that origin in order:

1. `/.well-known/oauth-authorization-server/tenant`
2. `/.well-known/openid-configuration/tenant`
3. `/tenant/.well-known/openid-configuration`

For a pathless issuer, clients must try `/.well-known/oauth-authorization-server` and then `/.well-known/openid-configuration`.

Source: <https://modelcontextprotocol.io/specification/2025-11-25/basic/authorization>

### PKCE discovery with OpenID Connect
Version boundary: unversioned, documented as of 2025-11-25

Clients must refuse to proceed when the discovered OAuth or OpenID Connect metadata lacks `code_challenge_methods_supported` and must use `S256` when technically capable. Authorization servers providing OpenID Connect discovery must include that field for MCP compatibility.

Source: <https://modelcontextprotocol.io/specification/2025-11-25/basic/authorization>

## Client registration

### Client registration fallback
Version boundary: Added in 2025-03-26

Clients and servers should support RFC 7591 dynamic registration. Servers without it need another way to issue client IDs and any applicable secrets, and clients need to either hardcode server-specific credentials or allow users to enter credentials they obtained by registering an OAuth client themselves.

Source: <https://modelcontextprotocol.io/specification/2025-03-26/basic/authorization>

### Client ID Metadata Documents
Version boundary: unversioned, documented as of 2025-11-25

Clients and authorization servers should support Client ID Metadata Documents, and clients supporting all registration options should prefer preregistered client information, then metadata documents advertised by `client_id_metadata_document_supported: true`, then Dynamic Client Registration if `registration_endpoint` is available, then user-entered client information. The `client_id` must be the exact HTTPS document URL with a path, and the authorization server should fetch the document for URL-form client IDs, must validate the JSON, required fields, exact ID and requested redirect URI, and should cache it according to HTTP cache headers.

```json
{
  "client_id": "https://app.example.com/client.json",
  "client_name": "Example Client",
  "redirect_uris": ["https://app.example.com/callback"]
}
```

Source: <https://modelcontextprotocol.io/specification/2025-11-25/basic/authorization>

### Dynamic registration application type
Version boundary: Changed in 2026-07-28

Clients using Dynamic Client Registration must specify an appropriate `application_type` to avoid OpenID Connect redirect URI conflicts.

Source: <https://raw.githubusercontent.com/modelcontextprotocol/modelcontextprotocol/2026-07-28/docs/specification/2026-07-28/changelog.mdx>

### Dynamic Client Registration
Version boundary: Deprecated in 2026-07-28

OAuth 2.0 Dynamic Client Registration (RFC 7591) is deprecated in favor of Client ID Metadata Documents. It remains available for compatibility with authorization servers that do not support Client ID Metadata Documents.

Source: <https://raw.githubusercontent.com/modelcontextprotocol/modelcontextprotocol/2026-07-28/docs/specification/2026-07-28/changelog.mdx>

## Grants and scopes

### OAuth Client Credentials grant
Version boundary: Added in 2025-03-26

Servers should support the grants that suit their intended clients, such as Client Credentials for an application acting on its own behalf or Authorization Code for a client acting on behalf of an end user.

Source: <https://modelcontextprotocol.io/specification/2025-03-26/basic/authorization>

### OAuth scope selection and step-up
Version boundary: unversioned, documented as of 2025-11-25

Clients must treat the challenge's `scope` as authoritative for the current request without assuming a set relationship to `scopes_supported`. For initial authorization, clients should use the 401 challenge's `scope` when provided and otherwise request all protected-resource `scopes_supported`, omitting `scope` if that field is undefined.

For a token with insufficient scope, the server should return HTTP 403 with a Bearer challenge carrying `error="insufficient_scope"`, the scope needed for the request, and `resource_metadata`. Clients acting for a user should attempt step-up authorization, then retry the original operation with the new token and cap retries at a few attempts, while `client_credentials` clients may attempt step-up or abort immediately.

Source: <https://modelcontextprotocol.io/specification/2025-11-25/basic/authorization>

## Token binding, audience, and consent

### Third-party authorization token binding
Version boundary: Added in 2025-03-26

An MCP server may act as a client of a third-party authorization server while issuing its own MCP access token bound to the third-party session. It must securely map third-party tokens to issued MCP tokens, validate the third-party token's status before honoring the MCP token, and manage the token lifecycle, including third-party expiration and renewal.

Source: <https://modelcontextprotocol.io/specification/2025-03-26/basic/authorization>

### OAuth resource indicators
Version boundary: Added in 2025-06-18

Clients must send the RFC 8707 `resource` parameter in both authorization and token requests, even if the authorization server lacks support, using the MCP server's canonical absolute URI without a fragment. Clients should use the most specific URI they can, and implementations should consistently omit a trailing slash unless it is semantically significant and accept uppercase schemes and hosts alongside the lowercase canonical form.

```text
resource=https%3A%2F%2Fmcp.example.com%2Fserver%2Fmcp
```

Source: <https://modelcontextprotocol.io/specification/2025-06-18/basic/authorization>

### Access token audience and forwarding
Version boundary: Changed in 2025-06-18

An MCP server must verify that each inbound token was issued specifically for that server. It must not pass the inbound token through to upstream APIs, where it uses a separate token issued by the upstream authorization server.

Source: <https://modelcontextprotocol.io/specification/2025-06-18/basic/authorization>

### Consent for OAuth proxy clients
Version boundary: unversioned, documented as of 2025-06-18

An MCP proxy using a static client ID must obtain user consent for each dynamically registered client before forwarding to a third-party authorization server, which may require additional consent.

Source: <https://modelcontextprotocol.io/specification/2025-06-18/basic/authorization>

### OAuth issuer binding
Version boundary: Changed in 2026-07-28

Authorization servers should include `iss` in authorization responses per RFC 9207, and clients must validate it against the recorded issuer when present before redeeming the authorization code. Clients must key persisted credentials by issuer identifier, must not reuse them with another authorization server, and must re-register when the authorization server changes.

Source: <https://raw.githubusercontent.com/modelcontextprotocol/modelcontextprotocol/2026-07-28/docs/specification/2026-07-28/changelog.mdx>
