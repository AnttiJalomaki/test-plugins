# Managed Agents and Administration

## Repository resources, Files, and Skills

### Apply repository-managed resources

Attribution: `platform-release-notes`.

With `ant` 1.30.0 or later, describe agents, environments, skills, memory stores, and deployments in files, run `ant apply`, and approve the printed plan. Commit the generated `claude-lock.json` so later runs, including CI, update the same resources.

### Stable Files and Skills contracts

Attribution: `platform-release-notes`.

Omit `files-api-2025-04-14` on `/v1/files` and Messages requests that reference uploaded files. The stable format accepts `expires_in_seconds` on upload, reports `expires_at`, and lists files with the `page` cursor, `next_page` response field, and `ids[]` filter.

Omit `skills-2025-10-02` on `/v1/skills` and on Messages requests that load skills through `container`. Enable code execution when using skills.

Starting with Python 1.2.0, TypeScript 0.122.0, Go 1.68.0, Java 2.59.0, Ruby 1.67.0, and C# 12.44.0, `client.beta.files` and `client.beta.skills` use the stable response shapes, while explicitly sending the old headers still selects the beta contracts. `client.beta.skills.delete()` now deletes the skill and all its versions, and the beta Messages container reference type is now `BetaContainerSkill`.

### Skills from mounted repositories

Attribution: `2026-08-01-2026-08-19`.

Put skills in `.claude/skills` at the root of a GitHub repository mounted by a session. The session discovers those skills at startup and makes them available to the agent for that session.

## Configure agents and sessions

### Agent effort and inference geography

Attribution: `platform-release-notes`; `2026-08-01-2026-08-19`.

Set `effort` inside the agent's `model` object at creation.

Set `inference_geo` inside the `model` object when creating an agent, or override the agent's geography for a single session.

### Seed a managed session

Attribution: `platform-release-notes`.

Pass up to 50 `user.message` and `user.define_outcome` events in `initial_events` on `POST /v1/sessions`. A nonempty array starts the agent loop in the creation call.

### Managed agent update concurrency

Attribution: `platform-release-notes`.

Include `version` in an agent update for optimistic concurrency and handle HTTP 409 when it differs from the current version. Omit the field for an unconditional update.

### Managed session overrides

Attribution: `platform-release-notes`.

Pass `agent` with `type: "agent_with_overrides"` at session creation to replace the model, system prompt, tools, MCP servers, or skills for that session. Active sessions also support updates to their tool and MCP server configurations.

### Managed session spend caps

Attribution: `2026-08-01-2026-08-19`.

Set a budget on a session or on a deployment to cap each session's spend at public list rates. At the cap, the session pauses with `budget_reached` before starting another model request, and changing or removing the budget resumes it.

### Managed session advisors

Attribution: `2026-08-01-2026-08-19`.

Add an entry with `"type": "advisor"` to the agent's `multiagent` roster and specify a model at least as capable as the agent's own. The primary thread can consult that model mid-turn.

### Server-evaluated tool permissions

Attribution: `2026-09-anthropic-api-release-notes`.

Set the managed agent permission policy to `auto` for server evaluation of each agent or MCP tool call. The server runs the call, denies it, or pauses for approval, and `agent.tool_use` and `agent.mcp_tool_use` events report `evaluation` alongside `evaluated_permission`.

### Managed session and thread preview deltas

Attribution: `platform-release-notes`.

Use `event_deltas[]` on `GET /v1/sessions/{session_id}/events/stream` to receive `event_start` and `event_delta` previews before the complete `agent.message`. The same query parameter works on `GET /v1/sessions/{session_id}/threads/{thread_id}/stream` for previews limited to that thread.

### Session pagination and filtering

Attribution: `platform-release-notes`.

Pass `prev_page` from `GET /v1/sessions` as the next request's `page` to move backward. Session lists support filtering by status, and event lists support filtering by type and creation time.

### Managed lifecycle webhooks

Attribution: `platform-release-notes`.

Subscribe to session, vault, agent, environment, memory-store, deployment, and deployment-run lifecycle events. Read `session_thread_id` on `session.thread_*` events to identify the affected thread.

### Scheduled deployments and AWS availability

Attribution: `platform-release-notes`; `2026-10-anthropic-api-release-notes`.

Configure a deployment with a cron schedule to start managed sessions without a separate scheduler.

Managed Agents scheduled deployments are available on the IAM-authenticated platform API hosted on AWS.

### Dynamic workflows in Managed Agents

Attribution: `2026-10-anthropic-api-release-notes`.

With the `managed-agents-2026-04-01` beta header, enable agent-authored workflows that run in the background. Set `multiagent` on the agent and follow `workflow_run.*` events on the session's event stream.

```json
{"multiagent": {"type": "multiagent_20261001", "workflows": {"type": "enabled"}}}
```

### Updating agents and fallbacks after the Opus 4.8 fast-mode cutoff

Attribution: `2026-11-anthropic-api-release-notes`.

To keep an agent on `claude-opus-4-8`, send a replacement `model` object that omits `speed` and repeats the settings you want to keep, then use the newly created agent version. Review the fallback entry's `speed` if fast-mode requests can still fall back to Opus 4.8. [Fast-mode fallback settings](https://platform.claude.com/docs/en/build-with-claude/refusals-and-fallback#falling-back-from-fast-mode)

## Web tools, sandbox output, and credentials

### Managed web tool configuration

Attribution: `platform-release-notes`.

Set `allowed_domains` or `blocked_domains` on the named tool entry in the `agent_toolset_20260401` `configs` array. The optional `type` identifies the per-tool configuration type, with `max_content_tokens` for `web_fetch` and `user_location` for `web_search`.

```json
{"name": "web_search", "allowed_domains": ["example.org"]}
```

### Limited-networking host and domain restrictions

Attribution: `2026-10-anthropic-api-release-notes`.

In Managed Agents cloud environments with `limited` networking, `web_fetch` returns `url_not_allowed` and `web_search` drops results for hosts outside `allowed_hosts`. Both tools require an `allowed_hosts` match even when `allow_package_managers` or `allow_mcp_servers` is enabled.

Under `limited` networking, creating or updating a session returns HTTP 400 if an enabled web tool's `allowed_domains` includes a host outside `allowed_hosts`. An entry of `example.com` matches only that exact host, so list `docs.example.com` explicitly or use a `*.` wildcard entry to cover subdomains.

### Prior URL context for managed web fetch

Attribution: `2026-10-anthropic-api-release-notes`.

`web_fetch` returns `url_not_in_prior_context` unless the URL already appeared in eligible session context, such as a user message, search result, or earlier fetched page. To fetch a URL found in an attachment, system prompt, agent output, or sandbox or MCP tool result, pass it in the text of a `user.message` event.

### Organization web tool settings

Attribution: `2026-10-anthropic-api-release-notes`.

Admins can disable web fetch or configure domain restrictions under **Capabilities** in the console. Disabling web fetch makes Messages API requests that include the tool fail with HTTP 400 and makes Managed Agents fetch calls return a tool error.

Managed Agents also honor the organization's **Allow web search** setting. Search results and fetch URLs, including redirect targets, must satisfy both the organization's domain restrictions and the tool's `allowed_domains` or `blocked_domains` rules.

### Managed tool result spillover

Attribution: `platform-release-notes`.

Outputs over 100,000 characters from `agent_toolset` or MCP tools are written to a sandbox file. The result passed to the model contains a truncated preview and the path to the full output.

### Managed vault credentials

Attribution: `platform-release-notes`.

Vaults can inject environment variable credentials for programs running in a sandbox, and `injection_location` controls egress substitution in headers, the body, or both. Vaults can refresh `mcp_oauth` credentials in the background.

## Memory stores and Dreams

### Memory mounts in self-hosted sandboxes

Attribution: `platform-release-notes`.

Attach memory stores to self-hosted sessions and specify their `mount_path`. The Python, TypeScript, and Go SDK workers download the stores to those paths and sync changes back.

### Memory headers and list migration

Attribution: `release-lifecycle`; `platform-release-notes`.

If your code sets `betas` explicitly on memory-store calls, replace `managed-agents-2026-04-01` with `agent-memory-2026-07-22` in that list. The SDKs send the new header on memory-store calls starting with Python 0.116.0, TypeScript 0.110.0, Go 1.56.0, Java 2.48.0, Ruby 1.55.0, PHP 0.36.0, C# 12.35.0, and CLI 1.16.0. The old header adopted the new memory-list behavior on July 22, 2026.

For `GET /v1/memory_stores/{memory_store_id}/memories`, restart pagination when moving to `agent-memory-2026-07-22` because older cursors are incompatible. The order is server-defined, `order_by` and `order` are ignored, `depth` accepts only `0`, `1`, or omission, and `path_prefix` must end in `/` and matches whole path segments.

### Dreams memory consolidation (research preview)

Attribution: `platform-release-notes`; `2026-10-anthropic-api-release-notes`; `2026-11-anthropic-api-release-notes`.

Request access to Dreams and send `dreaming-2026-04-21` on dream endpoints. A dream combines an existing memory store and past session transcripts into a reorganized output memory store.

The Dreams research preview accepts `claude-opus-5-5`, `claude-fable-5-1`, `claude-sonnet-5-5`, and `claude-fable-5-2`.

## Administration, authentication, and identity

### Admin API namespaces and authentication

Attribution: `platform-release-notes`; `2026-09-anthropic-api-release-notes`.

Use `client.organization` and `ant organization` for organization info, members, invites, workspaces, API keys, rate limits, service accounts, workload identity federation, customer-managed encryption keys, and compliance settings. Both stable and beta namespaces ship in Python 1.10.0, TypeScript 0.130.0, C# 12.52.0, Go 1.77.0, Java 2.67.0, PHP 0.53.0, Ruby 1.75.0, and `ant` 1.37.0, so `client.beta.organization` and `ant beta:organization` also work in those versions.

Set `ANTHROPIC_API_KEY` to an Admin API key or `ANTHROPIC_AUTH_TOKEN` to an OAuth token with `org:admin`. Use raw HTTP for usage and cost reports and Enterprise user management and analytics.

### Personal and service account keys

Attribution: `platform-release-notes`.

These keys inherit the linked account's permissions and stop working when the account leaves the organization. Create a workspace-scoped key or one that reaches Admin API endpoints and any workspace the account can access.

### API key expiration

Attribution: `platform-release-notes`.

Set a preset or custom lifetime, or choose **Never**, when creating an API key or Admin API key in the console. Check `expires_at` in the Admin API, and expect advance email to the creator for lifetimes of at least seven days.

### Workload Identity Federation

Attribution: `platform-release-notes`.

Configure an OIDC issuer and federation rules for workloads that authenticate to the direct API. The SDK exchanges and refreshes the short-lived credentials.

### MCP tunnel management migration

Attribution: `platform-release-notes`.

Move tunnel management calls from the Admin API's `/v1/organizations/tunnels` to the direct API's `/v1/tunnels` and grant the `workspace:manage_tunnels` federation scope.

### Enterprise user management and read-only access

Attribution: `2026-08-01-2026-08-19`; `release-lifecycle`.

The Admin API endpoints for Enterprise members, invites, groups, and custom roles are generally available. Group and custom-role requests can omit `anthropic-beta: ce-user-management-2026-07-13`, and the API still accepts the header from existing clients.

An Admin API key with the `read:org_audit` scope can call every Enterprise user-management `GET` endpoint.

### Enterprise member sign-out

Attribution: `2026-11-anthropic-api-release-notes`.

Use the Admin API beta to sign an Enterprise member out everywhere while retaining their membership and ability to sign in again. [Sign a member out everywhere](https://platform.claude.com/docs/en/manage-claude/user-management#sign-a-member-out-everywhere)

### End-customer profiles and enforcement webhooks

Attribution: `2026-10-anthropic-api-release-notes`.

Manage end-customer identities with the SDK or `ant` CLI through `/v1/user_profiles` so enforcement can apply to the individual customer. Read `enforcement_status` and `enforcement_actions` on each profile, or filter the list with `enforcement_status[]` to find open restrictions or bans.

Request access to the Admin API beta and send `webhooks-2026-10-07` to `/v1/organizations/webhooks` to register for events when a user profile is restricted or banned and when that enforcement ends.

### Organization IP allowlisting

Attribution: `2026-11-anthropic-api-release-notes`.

Configure the organization IP allowlist in the console beta to reject requests to covered services from addresses outside the list. An organization can add up to 1,000 IPv4 or IPv6 addresses and CIDR ranges. [IP allowlisting](https://platform.claude.com/docs/en/manage-claude/ip-allowlist)

### Tag settings API

Attribution: `2026-10-anthropic-api-release-notes`.

Enterprise organizations can use `/v1/organizations/claude_tag/` with the `experimental-claude-tag-2026-10-21` beta header to manage Slack channel and workspace settings, trace their effective values to their sources, and attach Access bundles. Use an Admin API key created by the primary owner in the chat app with `read:claude_tag` or `write:claude_tag`.

## Compliance transcripts and activity

### Cloud, local, Chrome, science, and Office transcripts

Attribution: `2026-08-01-2026-08-19`; `platform-release-notes`; `2026-09-anthropic-api-release-notes`.

Cowork and coding CLI session transcript endpoints are generally available. For Enterprise organizations, list Cowork sessions started on web or mobile with `GET /v1/compliance/apps/sessions/remote` and fetch a transcript with `GET /v1/compliance/apps/sessions/remote/{session_id}/messages`. Use a Compliance Access Key with `read:compliance_user_data` for both cloud and local sessions.

For Cowork and Claude Code sessions on users' machines, use `GET /v1/compliance/apps/sessions/local` to list sessions across the organization, `GET /v1/compliance/apps/sessions/local/{session_id}` for session metadata, and `GET /v1/compliance/apps/sessions/local/{session_id}/messages` for the transcript.

The Enterprise local transcript beta also returns science sessions as `claude_science` in `product_surface`. Local session endpoints return Chrome transcripts in beta for Enterprise organizations, using the same Compliance Access Key and scope with `product_surface: "claude_in_chrome"`. Office session transcripts for Excel, PowerPoint, Word, and Outlook are generally available, with `product_surface` values beginning with `office_agents` (the `office_agents*` family).

### Compliance chat and document retrieval

Attribution: `2026-10-anthropic-api-release-notes`.

Enterprise organizations can use the existing Compliance Access Key to retrieve chats from the unified experience through the Compliance API chat endpoints in beta. The Compliance API can also download Docs documents as Word files in beta.

### Compliance user preferences

Attribution: `2026-10-anthropic-api-release-notes`.

Enterprise organizations can read members' saved chat and Cowork instructions in beta with a Compliance Access Key scoped to `read:compliance_user_data`. Call `GET /v1/compliance/organizations/{org_uuid}/user_preferences`.

### Activity Feed names and titles

Attribution: `2026-09-anthropic-api-release-notes`.

Expect empty or omitted `filename` and `title` fields for file, project document, and artifact activity, including historical records. Look up names and titles by the activity's resource ID using a Compliance Access Key with `read:compliance_user_data`.

### Activity Feed domain verification

Attribution: `2026-11-anthropic-api-release-notes`.

The Compliance Activity Feed now records account-level actions such as sign-outs, account deletions, and email-link or social sign-ins only for members whose email domain the parent organization has verified. Existing records remain available and SSO sign-ins continue to be recorded.

### Compliance security posture

Attribution: `2026-11-anthropic-api-release-notes`.

In the Enterprise Compliance API beta, call `GET /v1/compliance/organizations/{organization_id}/security_posture` for current results. The Activity Feed records changes to security posture attestations.

### Compliance API support for new projects

Attribution: `2026-11-anthropic-api-release-notes`.

In the Enterprise beta, project endpoints return projects from the new experience with `is_coordinated: true` and a `chan_` ID prefix. Their sessions appear in the remote session endpoints, and the remote session list accepts `project_ids[]` with these IDs to filter by project.

## Inference hooks and preservation events

### Enterprise inference hooks

Attribution: `platform-release-notes`; `2026-10-anthropic-api-release-notes`.

Inference hooks are generally available for Enterprise organizations.

Register your organization's server to receive signed requests and return an allow or deny verdict before inference on governed prompts across the web app, Cowork, and the coding CLI. Inference hooks support configurable failure handling and record denials in the Compliance Activity Feed.

### CMEK preservation events

Attribution: `platform-release-notes`.

Handle `policy_violation_investigation` and `csae_report` as reason codes on `cmek_preserve` events. Both manual and automated preservation produce events.

### Organization webhook events for keys and storage

Attribution: `2026-11-anthropic-api-release-notes`.

Handle `external_key.failed` when the key management service repeatedly refuses a customer-managed encryption key and `external_key.recovered` when the key works again. Handle `external_storage.failed` and `external_storage.recovered` when a customer-owned storage bucket fails its daily check and when it passes again.

## Usage, cost, and Enterprise analytics

### Usage and Cost Analytics API

Attribution: `2026-10-anthropic-api-release-notes`.

Send the `analytics-usage-cost-2026-08-24` beta header to `/v1/organizations/analytics/usage` or `/v1/organizations/analytics/cost` to filter and group reports by model, workspace, API key, user, or service account in console and Enterprise organizations. The previous Usage and Cost API and Enterprise Analytics `usage_report`, `cost_report`, `user_usage_report`, and `user_cost_report` endpoints remain supported as legacy interfaces.

### Analytics session counting

Attribution: `2026-11-anthropic-api-release-notes`.

As the new rule rolls out, a unified Chat and Cowork chat counts as a session from its first successful Bash command, file creation, or file edit until the end of that UTC day. In `chat_cowork_unified_metrics`, messages count under `chat` before that point and `sessions` afterward, the chat's distinct conversation count includes each UTC day with a message, and skill and plugin use can count under `sessions` even on days without a session.

The API exposes no per-chat rollout flag and leaves historical activity under the rule that applied when it occurred. After rollout to a chat, some third-party skills can be missing from `distinct_skills_used_count` and skill spend attribution, and some plugins appear with `plugin_name` set to `third-party`.

### Revised Analytics counts for November data

Attribution: `2026-11-anthropic-api-release-notes`.

Re-fetch List User Activity from November 17 UTC for corrected top-level `web_search_count`, and Get Connector Usage from November 19 UTC for revised `individual_auth_distinct_user_count` and `managed_auth_distinct_user_count`, which can now be numeric where they were `null`. Re-fetch Get Chat Project Usage and List User Activity filtered by `project_id` from November 20 UTC for a broader count of project chat messages, including messages sent after a move to a Cowork cloud session.

### Daily analytics for new projects

Attribution: `2026-11-anthropic-api-release-notes`.

Call `GET /v1/organizations/analytics/projects` in the Enterprise beta for daily usage of projects in the new experience. Keep using the classic project usage endpoint for classic projects.
