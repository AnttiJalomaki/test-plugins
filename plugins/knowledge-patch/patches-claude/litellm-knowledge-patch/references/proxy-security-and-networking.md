# Proxy security and networking

## Request validation, files, and payload limits

### Request-parameter checks

(1.97.0) The proxy now applies request-parameter checks consistently across body, path, and form inputs. Requests that previously passed because a check did not cover their input location may now be rejected.

### Credential-like request tags

In v1.106.9 and v1.108.6, model and pass-through routes reject top-level `tenant_id`, `client_id`, `client_secret`, `azure_username`, `azure_password`, and `azure_scope`. If you use those names as request tags, put them under `metadata`, for example `{"metadata":{"tenant_id":"tenant-label"}}`.

### Validation of user-supplied URLs

The proxy resolves user-controlled fetch URLs, such as image URLs and HTTP(S) OpenAPI specs, and blocks non-public addresses by default. To allow an internal service, list its hostname as it appears in the URL under `litellm_settings.user_url_allowed_hosts`, for example `[api.example.internal]`, and keep `user_url_validation` enabled.

### Request and upload validation

Under `litellm_settings`, `enable_json_schema_validation: true` validates requests against their JSON schemas, and `require_managed_files: true` makes `POST /v1/files` require `target_model_names` and return HTTP `400` for classic provider uploads. Enable `enable_key_alias_format_validation` to require aliases of 2–255 characters on key creation and update, with alphanumeric first and last characters and only ASCII letters, digits, or `_-/.@` anywhere in the alias.

### Batch input checks, exemptions, and upload limits

Under `general_settings`, `disable_batch_input_file_rate_limiting: true` skips TPM and RPM accounting for batch input files on `POST /batches`. LiteLLM still reads the file when the API key has a model allowlist.

`general_settings.skip_batch_input_file_rate_limiting_for_models` is deprecated, has no effect, and emits a startup warning. Use `skip_batch_input_file_rate_limiting_for_providers` for provider-specific TPM/RPM exemptions, which still read the file for keys with a model allowlist. Set `max_batch_file_size_mb` under `general_settings` to reject `/v1/files` uploads with `purpose: batch` over the limit with HTTP `413` before forwarding them.

### File ownership on native pass-through routes

In v1.110.3, `/gemini` pass-through file retrieval, download, and deletion enforce the same file ownership requirement as `/v1/files`.

### Request and response size limits

Set `general_settings.max_request_size_mb` and `max_response_size_mb` to reject oversized requests and withhold oversized LLM responses, or set `REALTIME_WEBSOCKET_MAX_MESSAGE_SIZE_BYTES` to cap realtime WebSocket messages.

### URL image size and malformed JSON

`MAX_IMAGE_URL_DOWNLOAD_SIZE_MB` defaults to 50 MB and accepts `0` to disable image URL handling. `MAX_REQUEST_BODY_SIZE_TO_REPAIR_MB` defaults to 1 MB and returns HTTP `400` for larger malformed JSON bodies without attempting repair, with `0` allowing repair at any size.

## Authentication, response ownership, and credential handling

### Custom virtual-key header

Set `general_settings.litellm_key_header_name` to a custom header and send the virtual key as a bearer token in it. The proxy reads that header for key authentication, freeing `Authorization` for an outer gateway.

```yaml
general_settings:
  litellm_key_header_name: X-Proxy-Key
```

### Shared virtual-key authentication cache

Set `litellm_settings.enable_redis_auth_cache: true` to share virtual-key authentication lookups across workers and pods via the response-cache Redis client, which requires `cache: true` and `cache_params.type: redis` even for Redis Cluster. Set `general_settings.user_api_key_cache_ttl` in seconds to use the same TTL in memory and Redis.

### Checks with custom authentication

Set `general_settings.custom_auth_run_common_checks: true` to run the proxy's standard model allowlists, budget checks, and rate limits alongside custom authentication. These checks default to off for custom auth.

### Response ID ownership

On `/v1/responses`, the proxy encrypts response IDs with user information by default to enforce ownership. `general_settings.disable_responses_id_security: true` disables that check.

### Unmanaged Responses API IDs

`/v1/responses` returns HTTP `403` by default for unmanaged IDs, such as raw provider IDs or IDs issued before encryption was enabled. Set `general_settings.allow_unmanaged_response_ids: true` to accept those IDs while retaining ownership checks on IDs issued with encryption by the proxy.

### Credential redaction in logs

(1.97.0) The proxy redacts credential headers in request-log copies. Secret redaction also covers log records emitted outside the library’s own logger.

### Admin UI failed sign-in limits

Under `general_settings`, `max_failed_login_attempts` defaults to `50` per username across all sources, and `max_failed_login_attempts_per_source` defaults to `250` per source address across all usernames. The `failed_login_window_seconds` window starts at the first failure and defaults to `900` seconds. Failed attempts receive escalating delays before the limit and HTTP `429` after it, and `LITELLM_DISABLE_LOGIN_RATE_LIMIT=true` disables failure accounting.

### Generic SSO group mapping

Set `GENERIC_ROLE_MAPPINGS_GROUP_CLAIM=groups` and `GENERIC_ROLE_MAPPINGS_ROLES='{"proxy_admin":["admins"],"internal_user":["staff"]}'` to assign proxy roles from SSO group membership, and use `GENERIC_ROLE_MAPPINGS_DEFAULT_ROLE` for users with no match.

### SSO PKCE checks

Set `GENERIC_CLIENT_USE_PKCE=true` when a generic OAuth provider requires PKCE. Use `PKCE_STRICT_CACHE_MISS=true` to return HTTP `401` when an SSO callback's verifier is missing from cache.

### OIDC credential file paths

The `oidc/file/` provider reads tokens only from allowed directories. `LITELLM_OIDC_ALLOWED_CREDENTIAL_DIRS` accepts a comma-separated list of absolute paths and defaults to `/var/run/secrets,/run/secrets`.

## Network origins, cookies, and upstream transport

### Browser origins and HTTPS headers

`LITELLM_CORS_ORIGINS` accepts a comma-separated list and defaults to `*`, which disables credentialed CORS unless `LITELLM_CORS_ALLOW_CREDENTIALS=true` is explicitly set. `LITELLM_ENABLE_HSTS=true` adds the `Strict-Transport-Security` header for HTTPS proxy and UI deployments.

### Secure cookies behind TLS termination

Set `PROXY_BASE_URL` to the browser-facing HTTPS origin to let the proxy mark session, SSO, and SAML cookies `Secure` behind a TLS-terminating reverse proxy. If it is unset, the trusted-forwarding settings used for MCP OAuth also govern whether the proxy accepts `X-Forwarded-Proto` for cookies and `X-Forwarded-For` for the client IP.

### Outbound proxy variables and transport selection

LiteLLM resolves `HTTP_PROXY`, `HTTPS_PROXY`, and `NO_PROXY` for its aiohttp transport by default. Set `DISABLE_AIOHTTP_TRUST_ENV=True` to turn off this proxy resolution. `AIOHTTP_TRUST_ENV=True` separately sets `trust_env=True` on the aiohttp session, which can read `.netrc`, `SSL_CERT_FILE`, and `SSL_CERT_DIR`. The httpx transport honors the proxy variables regardless of `DISABLE_AIOHTTP_TRUST_ENV`.

`DISABLE_AIOHTTP_TRANSPORT=True` switches to httpx.

### Pass-through timeout

Set `general_settings.pass_through_request_timeout` in seconds to bound upstream requests on custom and native pass-through routes. It defaults to `600`, and each endpoint can override it with `timeout`.

## Source attribution

Versioned source batches represented here: `1.97.0`, `2026-11-litellm-release-notes-1`, `2026-11-litellm-release-notes-2`.
