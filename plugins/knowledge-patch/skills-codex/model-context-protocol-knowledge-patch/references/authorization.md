# Authorization

Each entry is scoped to its attributed revision; later revision changes are stated explicitly.

## Discover protected resources and authorization servers

### Origin-level OAuth metadata discovery (`2025-03-26-compat`)

Clients must first fetch `/.well-known/oauth-authorization-server` at the MCP server’s origin, dropping any path from the MCP URL, and should send `MCP-Protocol-Version` on that request. When the server omits metadata support, clients must use the root-level `/authorize`, `/token`, and `/register` paths for authorization, token exchange, and registration, respectively.

```http
GET /.well-known/oauth-authorization-server HTTP/1.1
Host: api.example.com
MCP-Protocol-Version: 2025-03-26
```

### Protected resource metadata and 401 challenges (`2025-06-18`, `2025-06-18-compat`)

The MCP endpoint acts as an OAuth resource server. Clients use its protected resource metadata to discover the authorization server.

A protected MCP server must include the resource metadata URL as `resource_metadata` in the `WWW-Authenticate` header of a 401 response, and clients must be able to parse it. The metadata must list at least one entry in `authorization_servers`, and the client chooses an entry and uses its RFC 8414 metadata to locate the OAuth endpoints.

```http
WWW-Authenticate: Bearer resource_metadata="https://mcp.example.com/.well-known/oauth-protected-resource"
```

### OpenID Connect and protected resource discovery fallback (`2025-11-25`, `2025-11-25-compat`)

MCP authorization-server discovery now supports OpenID Connect Discovery 1.0 metadata for locating OAuth endpoints.

A `WWW-Authenticate` challenge is optional for protected resource metadata discovery. Use the RFC 9728 `.well-known` endpoint when the challenge does not supply a metadata URL.

If a challenge omits `resource_metadata`, the client must try `/.well-known/oauth-protected-resource` with the MCP endpoint path appended, then at the origin root. For an authorization-server issuer such as `https://auth.example.com/tenant`, try the paths below in order, using only the first two with `/tenant` removed for an issuer without a path.

1. `/.well-known/oauth-authorization-server/tenant`
2. `/.well-known/openid-configuration/tenant`
3. `/tenant/.well-known/openid-configuration`

### Verify PKCE support (`2025-11-25-compat`)

Clients must verify PKCE support in the discovered authorization server metadata before authorizing, requiring `code_challenge_methods_supported` in both supported metadata formats. Use `S256` when technically capable.

## Select grants, register clients, and bind tokens

### Client Credentials and dynamic registration (`2025-03-26-compat`)

This revision lists Client Credentials for application-to-application calls and recommends RFC 7591 dynamic registration for clients and servers. Servers without dynamic registration must provide another way to obtain a client ID and any required secret, which clients can preconfigure per server or accept from the user.

### Client ID Metadata Documents and registration order (`2025-11-25`, `2025-11-25-compat`)

OAuth Client ID Metadata Documents are a recommended client registration mechanism in this revision.

Clients supporting all registration options should try pre-registered credentials first, then a metadata document when `client_id_metadata_document_supported` is true, then dynamic registration when `registration_endpoint` is available, then user-entered credentials. Host the document at an HTTPS URL with a path and use that exact URL as `client_id` both in the OAuth request and in the document.

```json
{"client_id":"https://app.example/client.json","client_name":"Reports","redirect_uris":["https://app.example/callback"]}
```

### Dynamic Client Registration deprecation (`2026-07-28`)

Prefer Client ID Metadata Documents. OAuth Dynamic Client Registration remains available for authorization servers without document support. When registering dynamically, the client must set the appropriate `application_type` for its redirect URIs.

### Delegated token binding (`2025-03-26-compat`)

An MCP server that delegates authorization to a third party issues its own access token bound to the upstream session. It must keep a secure mapping between the tokens, check the upstream token’s status before honoring the MCP token, and handle upstream expiration and renewal.

### Authorization issuer binding (`2026-07-28`)

Authorization servers should include `iss` on authorization responses. Clients must validate it against the recorded issuer when present before redeeming the code. Key stored client credentials by issuer, use them only with that issuer, and register again when the authorization server changes.

## Target resources and obtain scope consent

### Resource Indicators and the resource parameter (`2025-06-18`, `2025-06-18-compat`)

MCP clients must implement RFC 8707 Resource Indicators to obtain access tokens for the intended MCP resource.

Send `resource` in both the authorization and token requests, even if the authorization server lacks Resource Indicators support. Use the most specific canonical MCP URI available, including the path when it identifies a particular server, and omit a trailing slash unless it changes the resource's meaning.

```text
resource=https%3A%2F%2Fmcp.example.com%2Fserver%2Fmcp
```

### Incremental consent and challenge scope selection (`2025-11-25`, `2025-11-25-compat`)

Use `WWW-Authenticate` to convey the scopes a protected operation requires so the client can request additional consent.

Treat a `WWW-Authenticate` challenge's `scope` as authoritative for the current request, even if it differs from protected resource metadata. If the challenge omits scopes, use all of the resource's `scopes_supported` when present and omit the scope parameter otherwise.

### Step-up authorization (`2025-11-25-compat`)

At runtime, servers should send HTTP 403 with a Bearer challenge carrying `error="insufficient_scope"`, `scope`, and `resource_metadata`. Clients acting for a user should try reauthorization and limit retries of the original request.
