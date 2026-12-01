# Security, authentication, and TLS

Batch attributions qualify the guidance below. Later changes to defaults, APIs, and runtime controls are recorded alongside the related topics. Retired controls are also collected in [Upgrade and compatibility](upgrade-and-compatibility.md).

## OAuth2 state, CSRF, PKCE, and cookie settings

### OAuth2 refresh-token default (1.33.0)

`use_refresh_token` is enabled by default. The temporary compatibility setting is `envoy.reloadable_features.oauth2_use_refresh_token: false`.

### OAuth2 callback state (1.33.0)

OAuth2 authorization `state` is now a base64url-encoded JSON object holding the original request URL and a CSRF nonce. The filter uses its HMAC secret to sign and verify the nonce for the double-submit cookie check.

### OAuth2 PKCE (1.34.0)

The OAuth2 filter supports Proof Key for Code Exchange in the authorization-code flow.

### OAuth2 SameSite cookies (1.34.0)

OAuth2 cookie settings accept `strict`, `lax`, and `none` for SameSite. The default, `disabled`, omits the attribute.

### OAuth2 CSRF cookie recovery (1.35.0)

When an existing CSRF cookie fails validation during a redirect to the authorization server, the filter issues a fresh token and continues the flow. This lets redirects recover from a stale cookie after an HMAC secret rotation.

### OAuth2 CSRF and PKCE cookie lifetimes (1.35.0)

Set `csrf_token_expires_in` and `code_verifier_token_expires_in` on the OAuth2 filter to control the two lifetimes independently. Both default to `600s`.

### OAuth2 upstream cookie cleanup (1.35.0)

The filter now strips `oauth_hmac`, `oauth_expires`, `refresh_token`, `oauth_nonce`, and `code_verifier` from requests forwarded upstream. Set `envoy.reloadable_features.oauth2_cleanup_cookies: false` to retain the previous forwarding behavior temporarily.

### OAuth2 passthrough cookies (1.36.0)

Requests matched by `pass_through_matcher` retain their OAuth2 cookies, so a later OAuth2 filter instance can still read them.

### OAuth2 token requests and cookies (1.37.0)

Use `endpoint_params` for additional form parameters in token requests. Set `CookieConfig.path` and `CookieConfig.partitioned` per cookie type to scope the cookie path or emit the `Partitioned` attribute for CHIPS.

## OAuth2 token cookie encryption

### OAuth2 token cookie encryption (1.35.0)

The filter now encrypts access, ID, and refresh tokens in cookies using the HMAC secret. Set `envoy.reloadable_features.oauth2_encrypt_tokens: false` to restore the previous behavior temporarily.

### OAuth2 token cookie encryption control (1.36.0)

Set `disable_token_encryption: true` on the OAuth2 filter to store ID and access tokens in cookies as plaintext.

### OAuth2 cookie encryption runtime removal (1.38.0)

`envoy.reloadable_features.oauth2_encrypt_tokens` was removed. Access, ID, and refresh token cookies are encrypted by default. Use `disable_token_encryption: true` in the filter configuration to opt out.

### OAuth2 cookie migration to AES-GCM (1.39.0)

Once all instances can read GCM cookies, set `envoy.reloadable_features.oauth2_use_gcm_encryption` to `true` (default `false`) to issue `gcm.`-prefixed cookies. After `oauth_legacy_cbc_decrypt` stops incrementing, set `envoy.reloadable_features.oauth2_legacy_cbc_decrypt_compat` to `false` (default `true`) to require GCM and reauthenticate users with remaining legacy cookies.

## OAuth2 logout, redirects, and route handling

### OAuth2 OIDC logout (1.35.0)

Set `end_session_endpoint` and include `openid` in `auth_scopes` to have requests matching `signout_path` redirect to the provider’s RP-initiated logout endpoint.

### OIDC logout redirect control (1.39.0)

Use `post_logout_redirect_uri.uri` to format the OIDC logout redirect, or choose `post_logout_redirect_uri.disabled` to omit the parameter.

### OAuth2 redirect URL validation (1.39.0)

Set `original_request_uri` to format the post-login destination stored in OAuth2 state. A nonempty `allowed_redirect_domains` list checks the hosts in formatted `redirect_uri` and `original_request_uri` and in the destination decoded from state against case-insensitive exact hosts or `*.` wildcards, with HTTP 401 for a disallowed host or formatter output that fails to parse as an absolute URL.

```yaml
original_request_uri: "%REQ(x-forwarded-proto)%://%REQ(x-forwarded-host)%%REQ(:path)%"
allowed_redirect_domains:
  - app.example.com
```

### Per-route OAuth2 configuration (1.38.0)

The OAuth2 HTTP filter now supports route-level configuration. Its logout response also clears `OauthExpires`.

### OAuth2 failure matching (1.38.0)

Use `allow_failed_matcher` to forward matching requests as unauthenticated when cookies or other OAuth credentials are missing, invalid, or expired. The filter strips OAuth cookies and adds `x-envoy-oauth-status: failed` and `x-envoy-oauth-failure-reason`. It evaluates `pass_through_matcher` first, then `allow_failed_matcher`, then `deny_redirect_matcher`.

## OAuth2 client authentication and token forwarding

### OAuth2 mutual TLS client authentication (1.38.0)

Select `TLS_CLIENT_AUTH` for RFC 8705 client authentication and configure the token endpoint cluster for mTLS. `token_secret` is optional and ignored in this mode.

### OAuth2 private-key client authentication (1.39.0)

Select `PRIVATE_KEY_JWT` and supply the PEM private key through the `token_secret` SDS configuration. The filter signs a JWT and sends it as `client_assertion` in the token request.

### OAuth2 client assertions and credential injection (2026-10-envoyproxy-envoy-release-notes)

OAuth2 client assertions support configuring the audience and key ID. The credential injector supports TLS client authentication for OAuth2.

### OAuth2 forwarding of ID tokens (1.39.0)

Set `forward_id_token` to pass a validated ID token upstream, using the `Bearer ` prefix for `Authorization`, which is mutually exclusive with `forward_bearer_token` and `preserve_authorization_header`. A custom header receives the raw token, with client-supplied values stripped even on passthrough requests.

## JWT, BasicAuth, API keys, and CSRF

### JWK fetch scheme (1.34.0)

The JWK fetcher uses the URI scheme for the `:scheme` pseudo-header. The temporary fallback is `envoy.reloadable_features.jwt_fetcher_use_scheme_from_uri: false`.

### JWT size limit (1.34.0)

Set `jwt_max_token_size` to configure the JWT authentication filter’s maximum token size.

### JWT claim extraction (1.37.0)

The JWT authentication requirement `extract_only_without_validation` forwards extracted claims as headers without verifying the token signature. Treat those claims as untrusted input.

### JWT extraction verification status (1.39.0)

With `ExtractOnlyWithoutValidation`, a forwarded JWT that fails signature verification sets `x-jwt-signature-verified` to `false` by default. Set `verification_status_header` to change the name of the failure indicator, which is omitted for verified or absent tokens.

### BasicAuth composition (1.39.0)

Set `allow_missing: true` to let requests with absent or non-Basic credentials reach later authentication filters. Invalid Basic credentials still fail, and `emit_dynamic_metadata: true` publishes the authenticated `username` under `envoy.filters.http.basic_auth` for authorization rules.

### API-key identity forwarding (1.35.0)

The API Key Auth filter can forward the authenticated client identity in a configured header and optionally remove the API key before forwarding.

### CSRF handling of missing origins (1.33.0)

The CSRF filter treats `Origin: null` as absent origin information. Requests with a missing source origin now increment only `missing_source_origin`.

### OAuth2 and JWT statistics prefixes (1.34.0)

Set different `stat_prefix` values on OAuth2 or JWT authentication filter instances to distinguish their statistics within a filter chain.

## AWS and GCP credentials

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

### Metadata-server credential selection (1.39.0)

In the `gcp_authn` filter's `Audience` configuration, select `bound_access_token`, `bound_jwt`, or `access_token` for bound access tokens, bound JWTs, or unbound access tokens from the instance metadata server.

### GCP authentication credentials (2026-10-envoyproxy-envoy-release-notes)

The GCP authentication filter gains configurable scopes and audiences and can request IAM access tokens.

## External authorization services and failure behavior

### Per-route gRPC authorization services (1.36.0)

Set `check_settings.grpc_service` in the HTTP external-authorization filter’s per-route configuration to use a route-specific gRPC authorization backend. Routes without the override use the filter’s default service.

### Retries for HTTP authorization services (1.36.0)

Configure `retry_policy` for an HTTP external-authorization service to retry failed authorization requests.

### External authorization errors and retries (1.37.0)

An authorization service can return `error_response` using `DeniedHttpResponse` to supply a status, headers, and a body on internal errors. gRPC call failures honor `status_on_error`. The HTTP client now honors the configured `retry_policy.retry_on`; setting `envoy.reloadable_features.ext_authz_http_client_retries_respect_user_retry_on: false` restores the fixed retry conditions.

### HTTP authorization service path and errors (1.38.0)

Set `path_override` to replace the entire path sent to the authorization service. Config validation rejects using it with `path_prefix`. Authorization-service 5xx responses and HTTP call failures now honor `status_on_error`.

### Authorization denial body limit (1.36.0)

Set `max_denied_response_body_bytes` on the HTTP external-authorization filter to truncate denial bodies from the authorization service before forwarding them to downstream clients.

### TLS alerts on network authorization denial (1.36.0)

Set `send_tls_alert_on_denial: true` on the network external-authorization filter to send a TLS `access_denied` alert (49) before closing a denied connection.

### External-authorization shadow decisions (1.38.0)

Set `shadow_mode: true` to call the authorization service and let the request continue regardless of its decision. Read the typed `ShadowDecision` from filter state under the configured filter name with `.shadow` appended, by default `envoy.filters.http.ext_authz.shadow`. A later filter can enforce that decision.

### External authorization for network filters and routing (2026-10-envoyproxy-envoy-release-notes)

The network `ext_authz` filter supports shadow decisions. External authorization also supports clearing the route cache based on headers.

### UDP external authorization (1.39.0)

The UDP proxy's `ext_authz` session filter calls the gRPC Authorization API when a new UDP session is established.

## External authorization headers, metadata, and measurements

### Header count after external authorization (1.36.0)

The HTTP external-authorization filter checks the request header count after applying authorization-service mutations and rejects the authorization response if the count exceeds the configured limit.

### External authorization response headers (1.37.0)

HTTP ext-authz uses `allowed_client_headers` for denied responses and `allowed_client_headers_on_success` for successful responses. It checks header count and size after applying response mutations and can issue a local reply when limits are exceeded. Use `enforce_response_header_limits` to control the filter's response header limit enforcement.

### Network external authorization metadata (1.37.0)

Set `metadata_context_namespaces` or `typed_metadata_context_namespaces` in network ext-authz to forward connection metadata, including PROXY protocol values stored as connection metadata, to the authorization service.

### External authorization measurements in filter state (1.33.0)

The external-authorization filter exposes `latency_us`, `bytesSent` and `bytesReceived` in filter state for CEL expressions and logging.

### External-authorization gRPC status (1.35.0)

The HTTP external-authorization filter exposes `grpc_status` in `ExtAuthzLoggingInfo`.

### External-authorization logging API (1.38.0)

`ExtAuthzLoggingInfo` now exposes the request-header processing effect through `requestProcessingEffect()` and records fail-open outcomes through `failedOpen()`.

## RBAC and certificate forwarding

### RBAC metadata sources (1.33.0)

Migrate RBAC configurations that use the deprecated `metadata` matcher to `sourced_metadata`. It accepts a metadata matcher and an optional source.

### Filter-state matching in RBAC (1.35.0)

Use `FilterStateInput` in an xDS matcher for either HTTP or network RBAC.

### Upstream HTTP RBAC (1.39.0)

Use upstream HTTP RBAC with `upstream_ip_port` to authorize the selected host before connecting, including for dynamic forward proxy subclusters, static, EDS, and strict DNS clusters. Custom upstream HTTP filters can perform similar checks in `UpstreamCallbacks::onHostSelected()` and reject through `sendLocalReply()`.

### Per-request client certificate forwarding (1.37.0)

Set `HttpConnectionManager.forward_client_cert_matcher` to select XFCC header handling by request properties. A match uses the action's forwarding configuration. A miss uses `forward_client_cert_details` and `set_current_client_cert_details`.

### XFCC JSON format (1.38.0)

Set the XFCC forwarding configuration's `format` field to emit JSON in `x-forwarded-client-cert`.

## TLS certificates, curves, and compliance

### TLS server certificate curves (1.33.0)

TLS server certificates can now use elliptic curves P-384 and P-521.

### TLS compliance policies (1.34.0)

TLS parameters can specify a compliance policy to enforce its restrictions, such as a FIPS policy.

### TLS compliance policies and negotiated groups (1.39.0)

`CNSA1_202603` and `CNSA2_202603` are accepted compliance policies. Use `%DOWNSTREAM_TLS_GROUP%` and `%UPSTREAM_TLS_GROUP%` to log the negotiated group.

### Default hybrid TLS key exchange (2026-10-envoyproxy-envoy-release-notes)

The upstream and downstream TLS defaults now include `X25519MLKEM768`, including in FIPS builds. To restore the earlier defaults, set `envoy.reloadable_features.pqc_default_ecdh_curves` to `false`.

### Empty trusted CA configuration (1.35.0)

An empty trusted CA file or inline string is rejected during configuration. The temporary compatibility guard is `envoy.reloadable_features.reject_empty_trusted_ca_file`.

### RSA certificate key usage (1.38.0)

`enforce_rsa_key_usage` now defaults to `true`. A TLS handshake fails if an RSA certificate has a `keyUsage` extension that is incompatible with its TLS use.

### Mandatory RSA certificate key usage (1.39.0)

`enforce_rsa_key_usage` is deprecated and ignored. TLS always enforces the `keyUsage` extension when an RSA peer certificate specifies it.

### TLS certificate compression (1.38.0)

Brotli and zlib certificate compression are now available for both QUIC and TCP TLS. Setting `envoy.reloadable_features.tls_certificate_compression_brotli` to `false` leaves QUIC with zlib and disables TCP TLS certificate compression.

### TLS certificate-compression default (1.39.0)

`envoy.reloadable_features.tls_certificate_compression_brotli` now defaults to `false`, so QUIC defaults to zlib and TCP TLS defaults to uncompressed certificates.

### TLS certificate configuration (2026-10-envoyproxy-envoy-release-notes)

TLS parameters can be configured per certificate, and an upstream TLS context can use a certificate selector with multiple certificates. SPIFFE validation supports upstream SAN checks, SDS can poll certificate files, and the upstream TLS session cache is scoped by SNI.

## SPIFFE, SDS, and certificate selection

### SPIFFE trust bundles (1.34.0)

The SPIFFE certificate validator accepts a trust bundle mapping as a `DataSource` in `trust_bundles`. It takes precedence over `trust_domains` when both are supplied.

### Dynamic SDS backing clusters (1.33.0)

Secret Discovery Service can now use a dynamically discovered backing cluster. Set `envoy.restart_features.skip_backing_cluster_check_for_sds: false` to require a bootstrap-defined, non-EDS cluster again.

### File-backed SDS generic secrets (1.34.0)

SDS watches the file that supplies a `GenericSecret` for changes.

### SDS certificate loading (1.37.0)

Use the on-demand certificate selector in the downstream TLS transport socket to fetch certificates via SDS when needed. File-backed SDS TLS certificates can now recover automatically when files missing at initial load appear.

### TLS certificate selection (1.38.0)

The upstream TLS transport socket can use the on-demand certificate selector to fetch certificates via SDS. The SPIFFE validator can select a workload trust domain using per-connection filter state.

### Watched-directory updates on in-place writes (1.39.0)

Set `WatchedDirectory.watch_modify` to `true` to receive both in-place modification and move events. This permits SDS rotation when a writer updates certificate files directly.

### Suppressing client CA names in TLS handshakes (1.39.0)

Set `CertificateValidationContext.suppress_client_ca_list` to `true` to omit CA names from the handshake while the built-in or SPIFFE validator continues to use the configured CAs.

## TLS inspection and certificate diagnostics

### TLS ClientHello JA4 fingerprinting (1.35.0)

Set `enable_ja4_fingerprinting: true` on the TLS inspector to compute a JA4 fingerprint from the client hello.

### TLS inspection and failure details (1.37.0)

TLS inspector can cap the accepted ClientHello size and extracts SNI before the handshake completes, enabling SNI logging when a later handshake step fails. Inspector errors are available in `%DOWNSTREAM_TRANSPORT_FAILURE_REASON%`. That formatter and `%UPSTREAM_TRANSPORT_FAILURE_REASON%` now include specific certificate verification reasons.

### TLS Inspector version checks (1.39.0)

The TLS Inspector checks the client version against the range TLS 1.0 through 1.3. Set `envoy.reloadable_features.tls_inspector_enforce_client_tls_version` to `false` for the temporary compatibility behavior.

### TLS issuer and peer certificate data (1.38.0)

Log the verified downstream issuer with `%DOWNSTREAM_PEER_ISSUER_FINGERPRINT_256%` and `%DOWNSTREAM_PEER_ISSUER_SERIAL%`. Lua exposes the same data with `sha256PeerCertificateIssuerDigest()` and `serialNumberPeerCertificateIssuer()` on `downstreamSslConnection()`. The `connection.peer_certificate` and `upstream.peer_certificate` attributes expose the PEM-encoded downstream and upstream peer certificates.

### TLS revocation diagnostics (1.38.0)

For CRL verification failures, `%DOWNSTREAM_TRANSPORT_FAILURE_REASON%` and `%UPSTREAM_TRANSPORT_FAILURE_REASON%` now include the certificate's CRL distribution points.

### TLS validation and connection attributes (1.39.0)

Use `connection.peer_certificate_valid` in CEL to require a downstream peer certificate that was both presented and validated, including under `trust_chain_verification: ACCEPT_UNTRUSTED`. Read the established upstream TLS SNI through `upstream.server_name` in CEL or `%UPSTREAM_SERVER_NAME%` in access logs.

### TLS certificate expiration metrics (1.35.0)

TLS and CA certificate expiration times are emitted as seconds since the Unix epoch. Look for each certificate’s metrics under `cluster.<cluster_name>.ssl.certificate.<cert_name>.` or `listener.<address>.ssl.certificate.<cert_name>.`.

## QUIC authentication and session secrets

### HTTP/3 and QUIC certificates (2026-10-envoyproxy-envoy-release-notes)

HTTP/3 is stable in 1.40.0 for upstream and downstream use, including the QUIC extensions. QUIC listeners can authenticate clients with mTLS, upstream QUIC connections can present client certificates, and QUIC supports P-384 and P-521 ECDSA curves.

### QUIC key logging (1.39.0)

Configure `key_log` and enable the restart guard `envoy.restart_features.quic_keylog_support` to write QUIC secrets in NSS key log format. The local and remote IP filters work as for TCP TLS.

### QUIC session tickets (1.39.0)

Enable `envoy.reloadable_features.quic_session_ticket_support` and configure `session_ticket_keys` to resume QUIC sessions using shared TLS ticket keys.
