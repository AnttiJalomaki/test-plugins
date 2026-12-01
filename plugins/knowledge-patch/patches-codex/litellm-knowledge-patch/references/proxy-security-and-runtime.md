# Proxy Security and Runtime Controls

## Upgrade, packaging, and deployment

### Disk cache removal

Source batch: `2026-11-litellm-release-notes-1`.

In v1.109.0, `cache_params.type: disk` prevents proxy startup. Set `cache_params.type` to `local` or `redis` before upgrading.

### Standalone Lens Helm chart

Source batch: `2026-11-litellm-release-notes-1`.

Remove `lensWorker.enabled` from Helm values before upgrading to v1.106.7 so the chart renders. In v1.109.0, deploy Lens from its own chart and configure the proxy chart's `lens.*` values to connect to it.

### Docker image signature verification

Source batch: `1.97.0`.

Docker release images are signed with Cosign. Verify the image against the public key pinned to the signing key’s original commit.

```sh
cosign verify \
  --key https://raw.githubusercontent.com/BerriAI/litellm/0112e53046018d726492c814b3644b7d376029d0/cosign.pub \
  ghcr.io/berriai/litellm:v1.97.0
```

### Signing key rotation for images and charts

Source batch: `2026-10-litellm-release-notes`.

Starting with v1.103.8, v1.104.6, v1.105.4, and v1.106.3, Docker images and Helm charts use the Cosign key from commit `e82a3c646908ba0a6ee0beddc4310d7a6cac4065`. Update CI verification and admission policies that pin `cosign.pub` to the new key, whose SHA-256 is `e3fe3e08c44b16407fe0b37c43b4f8b603b3a0f4ee74c29e647bc022d762c2c0`.

```sh
cosign verify \
  --key https://raw.githubusercontent.com/BerriAI/litellm/e82a3c646908ba0a6ee0beddc4310d7a6cac4065/cosign.pub \
  ghcr.io/berriai/litellm:v1.106.3
```

### Keyless verification for release images

Source batch: `2026-11-litellm-release-notes-1`.

Starting with v1.106.11, v1.108.10, v1.109.2, and v1.110.1, verify the release images against the release workflow's certificate identity and OIDC issuer. Apply the same flags to the database, non-root, and Docker Hub images.

```sh
cosign verify \
  --certificate-identity https://github.com/BerriAI/project-releaser/.github/workflows/release.yml@refs/heads/main \
  --certificate-oidc-issuer https://token.actions.githubusercontent.com \
  ghcr.io/berriai/litellm:v1.108.10
```

### Rolling LTS image tag

Source batch: `2026-11-litellm-release-notes-2`.

Run `docker pull ghcr.io/berriai/litellm:lts` to fetch the latest LTS patch.

### Root CA removal

Source batch: `2026-10-litellm-release-notes`.

The SDK, proxy, and container trust bundles drop the `eMudhra` root CA in v1.103.8, v1.104.6, v1.105.4, and v1.106.3. TLS verification can fail for endpoints that relied on that bundled root.

### Python 3.14 installs

Source batch: `1.93.0`.

The package now installs on Python 3.14. Its declared upper bound is `<3.15`.

### Python runtime for the v1.98.1 container image

Source batch: `2026-09-litellm-release-notes`.

The v1.98.1 container image pins its Python runtime to Python 3.13.

### SDK runtime requirements

Source batch: `2026-11-litellm-release-notes-1`.

Version v1.109.0 supports Python 3.15. `import litellm` now raises `ImportError` if the installation is missing the `_native` extension.

### Container OpenSSL runtime

Source batch: `2026-11-litellm-release-notes-2`.

The v1.108.19 Docker images bundle OpenSSL 3.5 LTS for Prisma.

### Utilities in the UI container

Source batch: `2026-11-litellm-release-notes-1`.

The slim UI image in v1.108.11, v1.109.2, and v1.110.1 removes `curl`. Use `wget` or `nc` for in-container probes.

### Offline operation

Source batch: `2026-11-litellm-release-notes-1`.

Set `LITELLM_OFFLINE_MODE=true` in v1.109.0 to disable the proxy's own outbound fetches. Set `LITELLM_DISABLE_LATEST_RELEASE_CHECK=true` to disable just the release check.

### Helm ingress backends

Source batch: `2026-11-litellm-release-notes-1`.

In v1.109.0, set `serviceName` and `servicePort` on entries in `ingress.extraPaths` to route those paths to custom Services.

## Authentication and browser access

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

### Auth and budgets during database outages

`general_settings.allow_requests_on_db_unavailable: true` allows requests to proceed even if the proxy cannot verify a virtual key against the database. The separate `general_settings.fail_closed_budget_enforcement` flag defaults to off, and enabling it checks budgeted requests against authoritative database spend and returns HTTP `503` when neither Redis nor the database can verify current spend.

### Generic SSO group mapping

Set `GENERIC_ROLE_MAPPINGS_GROUP_CLAIM=groups` and `GENERIC_ROLE_MAPPINGS_ROLES='{"proxy_admin":["admins"],"internal_user":["staff"]}'` to assign proxy roles from SSO group membership, and use `GENERIC_ROLE_MAPPINGS_DEFAULT_ROLE` for users with no match.

### SSO PKCE checks

Set `GENERIC_CLIENT_USE_PKCE=true` when a generic OAuth provider requires PKCE. Use `PKCE_STRICT_CACHE_MISS=true` to return HTTP `401` when an SSO callback's verifier is missing from cache.

### OIDC credential file paths

The `oidc/file/` provider reads tokens only from allowed directories. `LITELLM_OIDC_ALLOWED_CREDENTIAL_DIRS` accepts a comma-separated list of absolute paths and defaults to `/var/run/secrets,/run/secrets`.

### CLI SSO claim attribution

Set `CLI_SSO_CLAIM_MAP='employment_type->employment,org_info.department->department'` to copy allowlisted OIDC claims to user metadata. `/sso/cli/poll` also returns scalar values from that mapping under `attribution_metadata`, and `LITELLM_CLI_SSO_CLAIM_MAP` is an alias for the same setting.

### Admin UI failed sign-in limits

Under `general_settings`, `max_failed_login_attempts` defaults to `50` per username across all sources, and `max_failed_login_attempts_per_source` defaults to `250` per source address across all usernames. The `failed_login_window_seconds` window starts at the first failure and defaults to `900` seconds. Failed attempts receive escalating delays before the limit and HTTP `429` after it, and `LITELLM_DISABLE_LOGIN_RATE_LIMIT=true` disables failure accounting.

### Secure cookies behind TLS termination

Set `PROXY_BASE_URL` to the browser-facing HTTPS origin to let the proxy mark session, SSO, and SAML cookies `Secure` behind a TLS-terminating reverse proxy. If it is unset, the trusted-forwarding settings used for MCP OAuth also govern whether the proxy accepts `X-Forwarded-Proto` for cookies and `X-Forwarded-For` for the client IP.

### Browser origins and HTTPS headers

`LITELLM_CORS_ORIGINS` accepts a comma-separated list and defaults to `*`, which disables credentialed CORS unless `LITELLM_CORS_ALLOW_CREDENTIALS=true` is explicitly set. `LITELLM_ENABLE_HSTS=true` adds the `Strict-Transport-Security` header for HTTPS proxy and UI deployments.

### API documentation routes

Set `NO_DOCS=True` to disable the Swagger UI at the proxy root or `NO_REDOC=True` to disable `/redoc`, then restart the proxy.

## Input checks and resource ownership

### Request-parameter checks

Source batch: `1.97.0`.

The proxy now applies request-parameter checks consistently across body, path, and form inputs. Requests that previously passed because a check did not cover their input location may now be rejected.

### Credential-like request tags

Source batch: `2026-11-litellm-release-notes-1`.

In v1.106.9 and v1.108.6, model and pass-through routes reject top-level `tenant_id`, `client_id`, `client_secret`, `azure_username`, `azure_password`, and `azure_scope`. If you use those names as request tags, put them under `metadata`, for example `{"metadata":{"tenant_id":"tenant-label"}}`.

### Validation of user-supplied URLs

The proxy resolves user-controlled fetch URLs, such as image URLs and HTTP(S) OpenAPI specs, and blocks non-public addresses by default. To allow an internal service, list its hostname as it appears in the URL under `litellm_settings.user_url_allowed_hosts`, for example `[api.example.internal]`, and keep `user_url_validation` enabled.

### Request and upload validation

Under `litellm_settings`, `enable_json_schema_validation: true` validates requests against their JSON schemas, and `require_managed_files: true` makes `POST /v1/files` require `target_model_names` and return HTTP `400` for classic provider uploads. Enable `enable_key_alias_format_validation` to require aliases of 2–255 characters on key creation and update, with alphanumeric first and last characters and only ASCII letters, digits, or `_-/.@` anywhere in the alias.

### Batch file validation and accounting

Under `general_settings`, `disable_batch_input_file_rate_limiting: true` skips TPM and RPM accounting for batch input files on `POST /batches`. LiteLLM still reads the file when the API key has a model allowlist.

`general_settings.skip_batch_input_file_rate_limiting_for_models` is deprecated, has no effect, and emits a startup warning. Use `skip_batch_input_file_rate_limiting_for_providers` for provider-specific TPM/RPM exemptions, which still read the file for keys with a model allowlist. Set `max_batch_file_size_mb` under `general_settings` to reject `/v1/files` uploads with `purpose: batch` over the limit with HTTP `413` before forwarding them.

### Request and response size limits

Set `general_settings.max_request_size_mb` and `max_response_size_mb` to reject oversized requests and withhold oversized LLM responses, or set `REALTIME_WEBSOCKET_MAX_MESSAGE_SIZE_BYTES` to cap realtime WebSocket messages.

### URL image size and malformed JSON

`MAX_IMAGE_URL_DOWNLOAD_SIZE_MB` defaults to 50 MB and accepts `0` to disable image URL handling. `MAX_REQUEST_BODY_SIZE_TO_REPAIR_MB` defaults to 1 MB and returns HTTP `400` for larger malformed JSON bodies without attempting repair, with `0` allowing repair at any size.

### File ownership on native pass-through routes

Source batch: `2026-11-litellm-release-notes-2`.

In v1.110.3, `/gemini` pass-through file retrieval, download, and deletion enforce the same file ownership requirement as `/v1/files`.

### Response ID ownership

On `/v1/responses`, the proxy encrypts response IDs with user information by default to enforce ownership. `general_settings.disable_responses_id_security: true` disables that check.

### Unmanaged Responses API IDs

`/v1/responses` returns HTTP `403` by default for unmanaged IDs, such as raw provider IDs or IDs issued before encryption was enabled. Set `general_settings.allow_unmanaged_response_ids: true` to accept those IDs while retaining ownership checks on IDs issued with encryption by the proxy.

### Responses session lookup retries

When a follow-up with `previous_response_id` arrives before the preceding turn's spend log is committed, `/v1/responses` retries the session lookup. Set `RESPONSES_SESSION_LOOKUP_MAX_ATTEMPTS` and `RESPONSES_SESSION_LOOKUP_RETRY_INTERVAL` to tune it from the defaults of three attempts and 0.2 seconds between attempts.

## Admission, networking, and request lifetime

### Per-worker request admission

Set `general_settings.max_in_flight_requests_per_worker` to enable a concurrency cap with a bounded wait queue. `max_queued_requests_per_worker` defaults to the concurrency cap and `admission_queue_timeout_seconds` defaults to one second. A full queue returns HTTP `503` with `Retry-After: 1`, and a queue wait that times out also returns `503`.

```yaml
general_settings:
  max_in_flight_requests_per_worker: 100
  max_queued_requests_per_worker: 25
  admission_queue_timeout_seconds: 0.5
```

### Graceful shutdown drain

Set `general_settings.enable_drain_endpoint: true` to expose `GET /health/drain` for a Kubernetes `preStop` hook, and set `DRAIN_ENDPOINT_TOKEN` or `general_settings.drain_endpoint_token` to require a matching `X-Drain-Token`. `GRACEFUL_SHUTDOWN_TIMEOUT` bounds draining on the hook or `SIGTERM` and defaults to 30 seconds.

### Cancellation on client disconnect

Set `general_settings.cancel_on_disconnect: true` to cancel an in-flight non-streaming provider call on client disconnect and log it as a `499`.

### Pass-through timeout

Set `general_settings.pass_through_request_timeout` in seconds to bound upstream requests on custom and native pass-through routes. It defaults to `600`, and each endpoint can override it with `timeout`.

### SSE keepalive pings

Set `general_settings.sse_keepalive_ping_interval_seconds: 15` to send `: ping` comments during upstream silence, including before the first upstream response and on pass-through streams. A deployment can set its own `keepalive_seconds` with positive intervals clamped to 1–300 seconds, and `allow_client_keepalive_override: true` lets request bodies override it, including with `0` to disable pings. A deployment value of `0` disables pings even when client overrides are enabled.

### First-token and stream stall timeouts

Set `ttft_timeout` and `stream_idle_timeout` under `router_settings` or per deployment to bound time to the first token and gaps between tokens, respectively. A first-token timeout makes upstream calls stream internally even for non-streaming clients, who still receive a regular response.

### Process-wide streaming deadlines

`LITELLM_STREAM_INACTIVITY_TIMEOUT_SECONDS` limits the wait for another async stream chunk despite transport keepalives, and `LITELLM_MAX_STREAMING_DURATION_SECONDS` caps total stream time. Both are off by default.

### Outbound proxy environment defaults

LiteLLM resolves `HTTP_PROXY`, `HTTPS_PROXY`, and `NO_PROXY` for its aiohttp transport by default. Set `DISABLE_AIOHTTP_TRUST_ENV=True` to turn off this proxy resolution. `AIOHTTP_TRUST_ENV=True` separately sets `trust_env=True` on the aiohttp session, which can read `.netrc`, `SSL_CERT_FILE`, and `SSL_CERT_DIR`. The httpx transport honors the proxy variables regardless of `DISABLE_AIOHTTP_TRUST_ENV`.

`DISABLE_AIOHTTP_TRANSPORT=True` switches to httpx.
