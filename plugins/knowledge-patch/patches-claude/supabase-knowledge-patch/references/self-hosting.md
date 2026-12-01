# Self-hosting

## Contents

- [Stack upgrades and bootstrap secrets](#stack-upgrades-and-bootstrap-secrets)
- [API key and session signing migration](#api-key-and-session-signing-migration)
- [Functions, HTTPS, and MCP](#functions-https-and-mcp)
- [Auth templates, identity providers, and MFA](#auth-templates-identity-providers-and-mfa)
- [Storage backends, uploads, and data migration](#storage-backends-uploads-and-data-migration)
- [Studio, Realtime, and Analytics operations](#studio-realtime-and-analytics-operations)

## Stack upgrades and bootstrap secrets

### Docker upgrades include configuration

Merge the release’s `.env.example` changes into `.env` and update the Compose files, active overlays, and any mounted configuration called out in the Docker changelog. Then pull and recreate the stack with `docker compose pull && docker compose down && docker compose up -d`, using the same `-f` files throughout if you use overlays.

### Bootstrap secrets and rotate the database password

On a new stack, `sh utils/generate-keys.sh` generates and writes the initial secrets to `.env`. For a running stack, `sh utils/db-passwd.sh` changes the database role passwords and updates `.env` together, then `docker compose up -d --force-recreate` loads the new password into the services.

### Supavisor ports and tenant-qualified usernames

The Docker stack exposes Supavisor on `POSTGRES_PORT` (5432 by default) for session mode and `POOLER_PROXY_PORT_TRANSACTION` (6543) for transaction mode. Use `psql 'postgres://postgres.your-tenant-id:<password>@db.example.com:5432/postgres'`, replacing `your-tenant-id` with `POOLER_TENANT_ID`.

## API key and session signing migration

### Opt in to opaque API keys and ES256 sessions

With the legacy keys already configured, run `sh utils/add-new-auth-keys.sh --update-env` using OpenSSL and Node.js 16 or newer. When upgrading, take the updated `volumes/api/kong.yml` and `volumes/api/kong-entrypoint.sh` with the Compose changes, then enable these service environment entries and recreate the stack:

```yaml
services:
  auth:
    environment:
      GOTRUE_JWT_KEYS: '${JWT_KEYS:-[]}'
  realtime:
    environment:
      API_JWT_JWKS: '${JWT_JWKS:-{"keys":[]}}'
  storage:
    environment:
      JWT_JWKS: '${JWT_JWKS:-{"keys":[]}}'
```

PostgREST already selects `JWT_JWKS` when set. Both generated key sets embed the legacy `JWT_SECRET` for HS256 compatibility, so regenerate them if it changes. For external verifiers, `/auth/v1/.well-known/jwks.json` publishes only the EC public key.

### Gateway compatibility for new and legacy keys

Kong accepts the legacy keys alongside one opaque publishable key and one opaque secret key. It matches opaque keys as strings and supplies internal ES256 role tokens to services when a user JWT is absent. Existing user bearer JWTs pass through, and Realtime WebSocket requests carry the API key in `?apikey=`.

### Rotate opaque keys independently of session keys

Run `sh utils/rotate-new-api-keys.sh --update-env`, recreate the stack, and update clients to replace both opaque keys while preserving sessions. Running `sh utils/add-new-auth-keys.sh --update-env` again also replaces the EC pair and invalidates existing ES256 sessions. Legacy HS256 tokens keep working while `JWT_SECRET` is unchanged.

## Functions, HTTPS, and MCP

### Edge Functions hybrid verification

The Docker Edge Runtime upgrade adds `SUPABASE_PUBLISHABLE_KEYS`, `SUPABASE_SECRET_KEYS`, and `SUPABASE_PUBLIC_URL` to the `functions` environment. Apply the updated Compose file and `volumes/functions/main/index.ts` together for the optional hybrid verification path that supports asymmetric sessions alongside the legacy configuration.

### Edge Function code and environment changes

Put an entrypoint at `volumes/functions/<name>/index.ts`, then run `docker compose restart --no-deps functions` to load code changes. Pass custom variables through the `functions` service’s `env_file` or `environment` and apply changes with `docker compose up -d --force-recreate --no-deps functions`. Workers receive `SUPABASE_URL=http://kong:8000` for internal service calls and `SUPABASE_PUBLIC_URL` for links that clients can reach.

### Edge Function worker limits

The shipped dispatcher uses 150 MB of memory and a 60-second timeout by default. Change `memoryLimitMb` and `workerTimeoutMs` in `volumes/functions/main/index.ts` and restart `functions` to adjust the limits.

### HTTPS overlays and forwarded traffic

Set `PROXY_DOMAIN`, `CERTBOT_EMAIL` for Nginx, and the HTTPS values of `SUPABASE_PUBLIC_URL` and `API_EXTERNAL_URL`. Keep `SITE_URL` set to the HTTPS app redirect. Start the proxy with `docker compose -f docker-compose.yml -f docker-compose.caddy.yml up -d`, or use `docker-compose.nginx.yml`. For a custom proxy, forward `X-Forwarded-*` headers and Realtime WebSocket upgrades to Kong on port 8000, use the direct Storage route from the proxy design, and remove Kong's host bindings when the proxy shares its Docker network.

### Self-hosted MCP access over SSH

Kong blocks `/mcp` by default. In `volumes/api/kong.yml`, replace that route’s `request-termination` block with its bundled `cors` and `ip-restriction` configuration, retaining `deny: []` and adding only trusted local IPs, including the Docker bridge gateway used by the SSH tunnel. Restart Kong, run `ssh -L localhost:8080:localhost:8000 user@host`, and point the client at `http://localhost:8080/mcp`. Keep the route off public proxies.

## Auth templates, identity providers, and MFA

### Auth email templates over HTTP

Serve valid Go HTML templates at URLs reachable by the `auth` container. Auth falls back to its built-in template if fetching or parsing a custom template fails. For example, set these in the `auth` service’s environment and recreate it:

```yaml
GOTRUE_MAILER_TEMPLATES_INVITE: http://templates-server/invite.html
GOTRUE_MAILER_SUBJECTS_INVITE: You have been invited
GOTRUE_MAILER_NOTIFICATIONS_PASSWORD_CHANGED_ENABLED: 'true'
GOTRUE_MAILER_TEMPLATES_PASSWORD_CHANGED_NOTIFICATION: http://templates-server/password-changed.html
```

### OAuth provider configuration in Compose

Pass each provider’s values into the `auth` container as `GOTRUE_EXTERNAL_<PROVIDER>_ENABLED`, `_CLIENT_ID`, `_SECRET`, and `_REDIRECT_URI`, using `${API_EXTERNAL_URL}/auth/v1/callback` for the provider callback. Keycloak additionally needs `GOTRUE_EXTERNAL_KEYCLOAK_URL` set to the full realm URL, and the LinkedIn and Slack OIDC integrations use `LINKEDIN_OIDC` and `SLACK_OIDC` as the provider names.

### Phone signup and SMS codes

Compose enables phone signup by default, while OTP delivery needs an SMS provider such as `SMS_PROVIDER=twilio` and the matching `GOTRUE_SMS_*` mappings in `auth`. `SMS_OTP_EXP` is in seconds and defaults to 60, `SMS_OTP_LENGTH` defaults to 6 and accepts 6–10, and `SMS_MAX_FREQUENCY` defaults to `60s` per number. In development, map fixed OTPs with `SMS_TEST_OTP=16505551234:123456`, forward it as `GOTRUE_SMS_TEST_OTP`, and set `SMS_TEST_OTP_VALID_UNTIL` to an ISO 8601 expiry if needed.

### Self-hosted MFA defaults

TOTP enrollment and verification are enabled by default. For phone MFA, set `MFA_PHONE_ENROLL_ENABLED=true` and `MFA_PHONE_VERIFY_ENABLED=true`, pass them through as `GOTRUE_MFA_*`, and configure SMS delivery. `MFA_MAX_ENROLLED_FACTORS` defaults to 10 per user.

## Storage backends, uploads, and data migration

### S3 client endpoint and credentials

The Compose configuration exposes `/storage/v1/s3` even with the default filesystem backend. Set `REGION`, `S3_PROTOCOL_ACCESS_KEY_ID`, and `S3_PROTOCOL_ACCESS_KEY_SECRET` for S3 clients. For operations scoped by the signed-in user’s RLS policies, use `STORAGE_TENANT_ID` as the access key ID, `ANON_KEY` as the secret access key, and the user JWT as the session token with path-style addressing.

### S3 backend overlays and upgrades

To change where objects are stored, set `STORAGE_BACKEND: s3` in `storage` and configure `GLOBAL_S3_BUCKET`, `REGION`, `AWS_ACCESS_KEY_ID`, and `AWS_SECRET_ACCESS_KEY`. For a compatible provider that requires a custom endpoint, also set `GLOBAL_S3_ENDPOINT` and, when needed, `GLOBAL_S3_FORCE_PATH_STYLE: 'true'`. The MinIO and RustFS overlays are `docker-compose.s3.yml` and `docker-compose.rustfs.yml`. The March 2026 overlays switch to named volumes, so preserve existing data when migrating from older mounts.

### Proxied Storage and R2 resumable uploads

The March Storage configuration adds `STORAGE_PUBLIC_URL` for proxy deployments and requires updating `docker-compose.s3.yml` if you use it. If the R2 backend rejects TUS uploads with an `x-amz-tagging` error, set `TUS_ALLOW_S3_TAGS: 'false'` in the `storage` service environment.

### Copy hosted Storage objects through S3

After creating or restoring matching bucket definitions, configure both `/storage/v1/s3` endpoints as rclone S3 remotes with `provider = Other` and their own S3 credentials. Run `rclone copy platform:my-bucket self-hosted:my-bucket --progress` so the destination builds the Storage metadata for each object.

### Restore hosted data to older self-hosted services

For a Postgres 17 dump targeting Postgres 15, remove `SET transaction_timeout` from `data.sql` and reconcile unsupported `COPY` blocks such as `auth.oauth_clients` or newer `auth.flow_state` columns. Omit an unsupported table’s entire `COPY` block, from the `COPY` statement through the `\.` terminator, if its rows can be dropped. Restore over Supavisor’s session port. Auth accounts carry over, and users must sign in again when the destination uses different signing keys.

### Self-hosted image transforms

Run imgproxy on an internal network and set `ENABLE_IMAGE_TRANSFORMATION=true` and `IMGPROXY_URL` to the internal imgproxy URL on the Storage service. Set `IMGPROXY_ENABLE_WEBP_DETECTION=true` on imgproxy to enable WebP negotiation.

## Studio, Realtime, and Analytics operations

### Studio configuration and database role

The March Docker release adds **Integrations → Data API** to Studio. Pass `PGRST_DB_SCHEMAS`, `PGRST_DB_EXTRA_SEARCH_PATH`, and `PGRST_DB_MAX_ROWS` into the Studio service in `docker-compose.yml`. On older stacks, check `POSTGRES_USER_READ_WRITE=postgres` in Studio’s environment, since objects created with the historical `supabase_admin` role may still have that owner.

### Realtime metrics secret

The March Docker release makes `METRICS_JWT_SECRET` mandatory for Realtime. Apply the matching Compose configuration, including the updated `docker-compose.s3.yml` when using that overlay.

### Analytics ingress and Vector upgrade

The February Docker release disables Logflare’s public `0.0.0.0:4000` listener and removes `/analytics/v1` from Kong’s default routes. Upgrade `docker-compose.yml`, `volumes/api/kong.yml`, and `volumes/logs/vector.yml` together. The Vector 0.53 configuration sends the Postgres sink directly to Analytics, bypassing Kong.
