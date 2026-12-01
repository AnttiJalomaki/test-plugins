# Keys, Budgets, and Governance

## Ownership and permissions

### Virtual key ownership

`user_id` identifies the key's owner. For callers without the proxy admin role, `POST /key/generate` fills in the caller's user ID automatically, while proxy admins must supply `user_id` explicitly to assign an owner.

### Management routes for owned keys

Management routes such as `/key/*`, `/user/*`, and `/team/*` use the owner's role, so a key owned by a `proxy_admin` can call admin endpoints. Set `allowed_routes` on the key to restrict routes for any role, including `proxy_admin`.

### Model access for personal and team keys

For a key without a team, the proxy applies the owner's `models` list alongside the key's list, and `no-default-models` on the owner denies model access. Team keys use their own model permissions and can set `{"models": ["all-team-models"]}` to use the team's list.

### Owner budgets and rate limits

A key inherits the owner's `tpm_limit` and `rpm_limit` when set, and inherits the owner's `max_budget` when it has no team. Set those fields on the key to override them, or use a service account key (whose `user_id` is always `null`) to apply team limits only.

### Role restrictions for key generation

Use `team_key_generation` for `/key/generate` requests with a `team_id` and `personal_key_generation` for requests without one. Either policy can require request fields with `required_params`.

```yaml
litellm_settings:
  key_generation_settings:
    team_key_generation:
      allowed_team_member_roles: [admin]
      required_params: [tags]
    personal_key_generation:
      allowed_user_roles: [proxy_admin]
```

### Budget field permissions

Source batch: `2026-11-litellm-release-notes-1`.

In v1.109.0, `budget_duration` and `budget_id` on `/key/update` require admin rights. An opt-in allows key owners to edit `max_budget` and `budget_limits`.

### Removing a virtual key's spend cap

Source batch: `2026-11-litellm-release-notes-2`.

In v1.108.17, a non-admin key owner who tries to clear `max_budget` through `/key/update` receives HTTP `403`. An administrator must remove the cap.

### Assign a project to an existing key

Source batch: `2026-11-litellm-release-notes-1`.

In v1.109.0, a key with no project can be assigned a `project_id` through `/key/update` without rotating the key.

### Team key access to batches

Source batch: `2026-10-litellm-release-notes`.

Team keys can retrieve, cancel, and download their own batches in v1.104.4, v1.105.2, and v1.106.1. Earlier patches could return HTTP `403` for these operations.

### Customer list pagination

Source batch: `2026-11-litellm-release-notes-1`.

In v1.109.0, customer list routes return 50 customers per page by default and accept page sizes from 1 to 100. Clients that need all customers must fetch subsequent pages.

## Key creation, updates, and rotation

### Key generation defaults and caps

`default_key_generate_params` fills omitted `/key/generate` fields, and `upperbound_key_generate_params` clamps values above the configured caps. This example defaults the budget to $10 and clamps a requested $200 budget to $100.

```yaml
litellm_settings:
  default_key_generate_params:
    max_budget: 10
  upperbound_key_generate_params:
    max_budget: 100
    duration: 30d
```

On `/key/generate`, `default_key_generate_params` fills explicit `null` values other than `budget_duration`. An explicit `{"budget_duration": null}` gives the key the reset interval set by `upperbound_key_generate_params.budget_duration` if configured and creates a budget that never resets otherwise.

### Aliases set at key creation

In `POST /key/generate`, map the name clients send to a configured model group with `aliases` and allow that group in `models`.

```json
{"models": ["free-tier"], "aliases": {"chat": "free-tier"}}
```

### Key and team model aliases

Source batch: `1.97.0`.

The proxy applies `router_settings.model_group_alias` from key and team settings when resolving model groups.

### Custom key creation checks

Set `general_settings.custom_key_generate: custom_auth.custom_generate_key_fn` for a `custom_auth.py` alongside the proxy config. The async function receives one `GenerateKeyRequest` and returns a dictionary with a Boolean `decision` and an optional rejection `message`.

```python
async def custom_generate_key_fn(data):
    if data.team_id:
        return {"decision": True}
    return {"decision": False, "message": "A team ID is required."}
```

### Custom key update checks

Set `general_settings.custom_key_update` to validate edits through `/key/update` (including dashboard edits), `/key/bulk_update`, and `/team/key/bulk_update`. The async hook receives an `UpdateKeyRequest` and can use `data.model_fields_set` to detect an explicit `duration: null`, returning a false `decision` and an optional `message` to reject the update with HTTP `403`.

```yaml
general_settings:
  custom_key_update: custom_auth.custom_update_key_fn
```

```python
async def custom_update_key_fn(data):
    if "duration" in data.model_fields_set and data.duration is None:
        return {"decision": False, "message": "Keys must keep an expiration date."}
    return {"decision": True}
```

### Block and unblock a key

With master-key authentication, send `{"key": "sk-example"}` to `POST /key/block` to disable a key or `POST /key/unblock` to re-enable it. The response includes the resulting `blocked` state.

### Manual key rotation with a grace period

The Enterprise endpoint `POST /key/{key}/regenerate` rotates an existing key and can update its settings in the same request. For example, send `{"grace_period": "48h", "max_budget": 100}` to keep both credentials valid during cutover. An omitted or empty `grace_period` revokes the old credential immediately.

### Scheduled key rotation

With a connected database, set `LITELLM_KEY_ROTATION_ENABLED=true` and send `{"auto_rotate": true, "rotation_interval": "30d"}` on `/key/generate` or with the key on `/key/update`. `LITELLM_KEY_ROTATION_CHECK_INTERVAL_SECONDS` controls how often the worker checks for due keys and defaults to `86400`. Set `LITELLM_KEY_ROTATION_GRACE_PERIOD=48h` to keep old credentials valid for 48 hours after scheduled rotation. The default is immediate revocation.

### Virtual key expiry filter

Source batch: `1.93.0`.

`GET /key/list` accepts an `expires` query filter.

### Virtual key list filters

Source batch: `1.97.0`.

`/key/list` applies `key_alias` and `key_hash` filters across all caller visibility scopes.

## Budgets, tags, and accounting policy

### Spend-limit throttling

Source batch: `1.93.0`.

A virtual key remains active after it exceeds its spend limit. The gateway throttles subsequent requests from that key.

### Tag spend budgets

With Postgres configured, create a tag with `POST /tag/new`. Set `max_budget` in USD, `budget_duration` to a reset interval, and optionally `soft_budget` for warnings.

```json
{"name": "engineering", "max_budget": 500, "budget_duration": "30d"}
```

Attach it with `{"tags": ["engineering"]}` in `/key/generate` or `/key/update`. Key `metadata.tags` also works. Requests inherit the key's tags automatically. To tag individual requests, use `metadata.tags` or the `x-litellm-tags` header. The proxy rejects a request with `budget_exceeded` if any of its tags is over budget.

`POST /tag/info` with `{"names": ["engineering"]}` returns `spend` and `budget_reset_at`. Use `POST /tag/update` with the tag's `name` and new limits, or `POST /tag/delete` with `{"name": "engineering"}`.

### Per-tag request limits

Source batch: `1.93.0`.

A virtual key can enforce separate requests-per-minute limits by tag.

### Server-assigned budget tags

Set `general_settings.reject_clientside_metadata_tags: true` to reject requests with `metadata.tags` in the client input. This keeps those requests from choosing their own budget tags while allowing tags inherited from virtual-key metadata.

### Temporary key budget increase

Send `{"key": "sk-example", "temp_budget_increase": 100, "temp_budget_expiry": "10d"}` to `POST /key/update` to add $100 to an existing key's budget for ten days.

### Wall-clock budget resets

Set `litellm_settings.budget_reset_time: "09:00"` to reset day, week, and month budgets at 09:00 in the configured `timezone`. The proxy accepts quoted 24-hour `HH:MM` or `HH:MM:SS`, defaults to midnight, ignores this setting for sub-day durations, and fails to load invalid values at startup.

### Cost reservation before requests

The proxy reserves estimated cost before each request by default. `general_settings.disable_budget_reservation: true` turns off that reservation and logs a warning. Concurrent requests can overspend a budget with room left, and an already exhausted budget continues to reject requests.

## Teams and user attribution

### Team updates through JSON Merge Patch

Source batch: `1.93.0`.

Organization admins can update individual team fields with `PATCH /team/{team_id}` and a JSON merge patch body.

### Team creation defaults

Set `litellm_settings.default_team_params` to fill omitted `max_budget`, `budget_duration`, `tpm_limit`, `rpm_limit`, or `team_member_permissions` when `/team/new` or SSO creates a team. Its `models` list applies only to teams created automatically by SSO.

### Default organization for new teams

Source batch: `1.97.0`.

The proxy applies the organization from the default team settings when creating new teams.

### Team creator membership

Set `general_settings.disable_auto_add_proxy_admin_to_teams: true` to make `/team/new` add a proxy admin caller to the team only if that admin appears in `members_with_roles`. Non-admin creators continue to be added automatically.

### Team metadata validation

Source batch: `1.97.0`.

Register a custom metadata validation hook to check team metadata on both create and update.

### JWT team membership fallback

Source batch: `1.93.0`.

When an authenticated JWT contains no team claims, the proxy looks up the user's team memberships in the database.

### JWT email attribution

Source batch: `1.97.0`.

JWT authentication fills in a missing `user_email` for an existing user and carries `user_email` through JWT attribution.

### Key-derived upstream user identity

Set `litellm_settings.overwrite_user_with_key_hash: true` to set outgoing Chat Completions `user` values from proxy-validated keys, including when the client omits `user`. Virtual keys use their SHA-256 hash, which matches `user_api_key_hash` in spend logs, and master-key calls use `litellm_proxy_master_key`. The setting defaults to off and applies only to virtual-key and master-key authentication. Forwarding the field depends on the provider.

### Management audit logging

Enterprise deployments record audit entries for creates, updates, and deletes of management objects such as keys, teams, and users by default. Set `litellm_settings.store_audit_logs` to control it, or use `LITELLM_STORE_AUDIT_LOGS` when the YAML setting is unset.
