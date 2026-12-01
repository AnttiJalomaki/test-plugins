# Authentication and security

## Internal addresses and CSRF

### Internal address classification (1.33.0)

RFC1918 source addresses now require explicit `internal_address_config` to be treated as internal. The temporary compatibility setting is `envoy.reloadable_features.explicit_internal_address_config: false`.

### CSRF handling of missing origins (1.33.0)

The CSRF filter treats `Origin: null` as absent origin information. Requests with a missing source origin now increment only `missing_source_origin`.

## OAuth2 state and cookies

### OAuth2 refresh-token default (1.33.0)

`use_refresh_token` is enabled by default. The temporary compatibility setting is `envoy.reloadable_features.oauth2_use_refresh_token: false`.

### OAuth2 callback state (1.33.0)

OAuth2 authorization `state` is now a base64url-encoded JSON object holding the original request URL and a CSRF nonce. The filter uses its HMAC secret to sign and verify the nonce for the double-submit cookie check.

### OAuth2 CSRF cookie recovery (1.35.0)

When an existing CSRF cookie fails validation during a redirect to the authorization server, the filter issues a fresh token and continues the flow. This lets redirects recover from a stale cookie after an HMAC secret rotation.

### Token cookie encryption

(1.35.0) The filter now encrypts access, ID, and refresh tokens in cookies using the HMAC secret. Set `envoy.reloadable_features.oauth2_encrypt_tokens: false` to restore the previous behavior temporarily.

(1.36.0) Set `disable_token_encryption: true` on the OAuth2 filter to store ID and access tokens in cookies as plaintext.

(1.38.0) `envoy.reloadable_features.oauth2_encrypt_tokens` was removed. Access, ID, and refresh token cookies are encrypted by default. Use `disable_token_encryption: true` in the filter configuration to opt out.

(1.39.0) Once all instances can read GCM cookies, set `envoy.reloadable_features.oauth2_use_gcm_encryption` to `true` (default `false`) to issue `gcm.`-prefixed cookies. After `oauth_legacy_cbc_decrypt` stops incrementing, set `envoy.reloadable_features.oauth2_legacy_cbc_decrypt_compat` to `false` (default `true`) to require GCM and reauthenticate users with remaining legacy cookies.

### OAuth2 upstream cookie cleanup (1.35.0)

The filter now strips `oauth_hmac`, `oauth_expires`, `refresh_token`, `oauth_nonce`, and `code_verifier` from requests forwarded upstream. Set `envoy.reloadable_features.oauth2_cleanup_cookies: false` to retain the previous forwarding behavior temporarily.

### OAuth2 passthrough cookies (1.36.0)

Requests matched by `pass_through_matcher` retain their OAuth2 cookies, so a later OAuth2 filter instance can still read them.

### OAuth2 SameSite cookies (1.34.0)

OAuth2 cookie settings accept `strict`, `lax`, and `none` for SameSite. The default, `disabled`, omits the attribute.

### OAuth2 CSRF and PKCE cookie lifetimes (1.35.0)

Set `csrf_token_expires_in` and `code_verifier_token_expires_in` on the OAuth2 filter to control the two lifetimes independently. Both default to `600s`.

### OAuth2 token requests and cookies (1.37.0)

Use `endpoint_params` for additional form parameters in token requests. Set `CookieConfig.path` and `CookieConfig.partitioned` per cookie type to scope the cookie path or emit the `Partitioned` attribute for CHIPS.

## OAuth2 authentication, redirects, and logout

### OAuth2 PKCE (1.34.0)

The OAuth2 filter supports Proof Key for Code Exchange in the authorization-code flow.

### Per-route OAuth2 configuration (1.38.0)

The OAuth2 HTTP filter now supports route-level configuration. Its logout response also clears `OauthExpires`.

### OAuth2 mutual TLS client authentication (1.38.0)

Select `TLS_CLIENT_AUTH` for RFC 8705 client authentication and configure the token endpoint cluster for mTLS. `token_secret` is optional and ignored in this mode.

### OAuth2 private-key client authentication (1.39.0)

Select `PRIVATE_KEY_JWT` and supply the PEM private key through the `token_secret` SDS configuration. The filter signs a JWT and sends it as `client_assertion` in the token request.

### OAuth2 client assertions and credential injection (2026-10-envoyproxy-envoy-release-notes)

OAuth2 client assertions support configuring the audience and key ID. The credential injector supports TLS client authentication for OAuth2.

### OAuth2 forwarding of ID tokens (1.39.0)

Set `forward_id_token` to pass a validated ID token upstream, using the `Bearer ` prefix for `Authorization`, which is mutually exclusive with `forward_bearer_token` and `preserve_authorization_header`. A custom header receives the raw token, with client-supplied values stripped even on passthrough requests.

### OAuth2 redirect URL validation (1.39.0)

Set `original_request_uri` to format the post-login destination stored in OAuth2 state. A nonempty `allowed_redirect_domains` list checks the hosts in formatted `redirect_uri` and `original_request_uri` and in the destination decoded from state against case-insensitive exact hosts or `*.` wildcards, with HTTP 401 for a disallowed host or formatter output that fails to parse as an absolute URL.

```yaml
original_request_uri: "%REQ(x-forwarded-proto)%://%REQ(x-forwarded-host)%%REQ(:path)%"
allowed_redirect_domains:
  - app.example.com
```

### OAuth2 failure matching (1.38.0)

Use `allow_failed_matcher` to forward matching requests as unauthenticated when cookies or other OAuth credentials are missing, invalid, or expired. The filter strips OAuth cookies and adds `x-envoy-oauth-status: failed` and `x-envoy-oauth-failure-reason`. It evaluates `pass_through_matcher` first, then `allow_failed_matcher`, then `deny_redirect_matcher`.

### OAuth2 OIDC logout (1.35.0)

Set `end_session_endpoint` and include `openid` in `auth_scopes` to have requests matching `signout_path` redirect to the provider’s RP-initiated logout endpoint.

### OIDC logout redirect control (1.39.0)

Use `post_logout_redirect_uri.uri` to format the OIDC logout redirect, or choose `post_logout_redirect_uri.disabled` to omit the parameter.

## JWT authentication and claims

### JWK fetch scheme (1.34.0)

The JWK fetcher uses the URI scheme for the `:scheme` pseudo-header. The temporary fallback is `envoy.reloadable_features.jwt_fetcher_use_scheme_from_uri: false`.

### JWT size limit (1.34.0)

Set `jwt_max_token_size` to configure the JWT authentication filter’s maximum token size.

### JWT claim extraction (1.37.0)

The JWT authentication requirement `extract_only_without_validation` forwards extracted claims as headers without verifying the token signature. Treat those claims as untrusted input.

### JWT extraction verification status (1.39.0)

With `ExtractOnlyWithoutValidation`, a forwarded JWT that fails signature verification sets `x-jwt-signature-verified` to `false` by default. Set `verification_status_header` to change the name of the failure indicator, which is omitted for verified or absent tokens.

### JWT claims in authentication and rate limits (2026-10-envoyproxy-envoy-release-notes)

JWT authentication supports claim paths. A JWT-claim rate-limit descriptor can use a claim value for rate-limit decisions.

### OAuth2 and JWT statistics prefixes (1.34.0)

Set different `stat_prefix` values on OAuth2 or JWT authentication filter instances to distinguish their statistics within a filter chain.

## BasicAuth and API keys

### BasicAuth composition (1.39.0)

Set `allow_missing: true` to let requests with absent or non-Basic credentials reach later authentication filters. Invalid Basic credentials still fail, and `emit_dynamic_metadata: true` publishes the authenticated `username` under `envoy.filters.http.basic_auth` for authorization rules.

### API-key identity forwarding (1.35.0)

The API Key Auth filter can forward the authenticated client identity in a configured header and optionally remove the API key before forwarding.

## RBAC policy matching and upstream authorization

### RBAC metadata sources (1.33.0)

Migrate RBAC configurations that use the deprecated `metadata` matcher to `sourced_metadata`. It accepts a metadata matcher and an optional source.

### Filter-state matching in RBAC (1.35.0)

Use `FilterStateInput` in an xDS matcher for either HTTP or network RBAC.

### Stable matcher APIs (1.37.0)

The listener's `filter_chain_matcher` and the HTTP and network RBAC filters' `matcher` and `shadow_matcher` are now stable.

### Upstream HTTP RBAC (1.39.0)

Use upstream HTTP RBAC with `upstream_ip_port` to authorize the selected host before connecting, including for dynamic forward proxy subclusters, static, EDS, and strict DNS clusters. Custom upstream HTTP filters can perform similar checks in `UpstreamCallbacks::onHostSelected()` and reject through `sendLocalReply()`.

## AWS credentials and signing

### Request-signing credential sources (1.33.0)

The `aws_request_signing` filter’s `credential_provider` selects a credential source explicitly and can override credential-file and `AssumeRoleWithWebIdentity` settings.

### Credential lookup during signing (1.34.0)

Request-signing and Lambda extensions wait for pending asynchronous credentials. Signing fails if the providers exhaust their credential sources.

### AWS signing credentials and role chaining (1.35.0)

`AwsCredentialProvider` can now use any of the defined providers to customize the AWS request-signing credential chain. Configure `assume_role_credential_provider` to assume an additional role before SigV4 signing.

### IAM Roles Anywhere (1.35.0)

The AWS Lambda and AWS Request Signing extensions can obtain credentials through IAM Roles Anywhere.

### AssumeRole credential parameters (1.36.0)

The `AssumeRole` credentials provider now includes the configured session name, session duration, and `external_id` in its role-assumption request.

### AWS signing controls and token rotation (1.37.0)

Use `match_included_headers` to include only matching optional headers in SigV4 signing while retaining mandatory signing headers. AWS signing components now pick up rotated web identity token files.

## GCP credentials

### Metadata-server credential selection (1.39.0)

In the `gcp_authn` filter's `Audience` configuration, select `bound_access_token`, `bound_jwt`, or `access_token` for bound access tokens, bound JWTs, or unbound access tokens from the instance metadata server.

### GCP authentication credentials (2026-10-envoyproxy-envoy-release-notes)

The GCP authentication filter gains configurable scopes and audiences and can request IAM access tokens.
