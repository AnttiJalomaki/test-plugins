# Platforms and Release Lifecycle

## Retirements and replacement targets

### Retirement scope, notices, and usage audits

Attribution: `model-deprecations`.

The published dates apply to the direct API, its hosted AWS API, and Foundry. Check Bedrock and Vertex AI separately because those platforms set their own retirement schedules.

Customers with active deployments receive at least 60 days’ notice before a publicly released target retires.

In the console, open **Usage** and select **Export**. Use the CSV’s breakdown by API key and model to find deployments that still call a deprecated target.

### Lower bounds and explicit retirement notices

Attribution: `model-deprecations`, `2026-09-anthropic-api-release-notes`, `2026-11-anthropic-api-release-notes`, `release-lifecycle`.

The status page lists these dates as lower bounds on retirement.

- 2027-02-05 for `claude-opus-4-6` and 2027-02-17 for `claude-sonnet-4-6`.
- 2027-04-16 for `claude-opus-4-7` and 2027-05-28 for `claude-opus-4-8`.
- 2027-06-09 for `claude-fable-5` and 2027-06-30 for `claude-sonnet-5`.
- 2027-07-24 for `claude-opus-5` and 2027-09-01 for `claude-fable-5-1`.

The page still lists `claude-haiku-4-5-20251001` as active after its published lower bound passed in 2026. For the other 4.5 targets, follow the explicit retirement notices below.

The direct API deprecated `claude-sonnet-4-5-20250929` on September 30, 2026. On November 30 it retired the snapshot and the `claude-sonnet-4-5` alias. Migrate to `claude-sonnet-5-5`.

The direct API deprecated `claude-opus-4-5-20251101` and its alias `claude-opus-4-5`, with retirement scheduled for January 22, 2027. Migrate to `claude-opus-5-5`.

The model lifecycle page lists `claude-mythos-preview` as deprecated.

### Retired request targets and replacements

Attribution: `2026-08-01-2026-08-19`, `model-deprecations`.

Requests to `claude-opus-4-1-20250805` now return an error on the direct API. Migrate to `claude-opus-5`, or apply for continued research access through the External Researcher Access Program.

For other retired IDs, use the following replacements in `model`.

- `claude-opus-4-8` replaces `claude-opus-4-20250514` (retired 2026-06-15), `claude-3-opus-20240229` (2026-01-05), and `claude-2.0` and `claude-2.1` (2025-07-21).
- `claude-sonnet-4-6` replaces `claude-sonnet-4-20250514` (2026-06-15), `claude-3-7-sonnet-20250219` (2026-02-19), `claude-3-5-sonnet-20240620` and `claude-3-5-sonnet-20241022` (2025-10-28), and `claude-3-sonnet-20240229` (2025-07-21).
- `claude-haiku-4-5-20251001` replaces `claude-3-haiku-20240307` (2026-04-20) and `claude-3-5-haiku-20241022` (2026-02-19). It also replaces `claude-1.0`, `claude-1.1`, `claude-1.2`, `claude-1.3`, `claude-instant-1.0`, `claude-instant-1.1`, and `claude-instant-1.2` (2024-11-06).

### Playground and experimental prompt API cutover

Attribution: `platform-release-notes`.

Playground supports every Messages API parameter and displays the full SDK request and API response. The legacy Workbench closed August 17, 2026, and Playground omits its saved prompts, variables, and evals.

Remove calls to `/v1/experimental/generate_prompt`, `/v1/experimental/improve_prompt`, and `/v1/experimental/templatize_prompt`. These endpoints return errors following their August 17, 2026 retirement.

## SDKs, Files, Skills, and developer tools

### API version and SDK defaults

Attribution: `2026-10-anthropic-api-release-notes`.

Python 2.0.0, TypeScript 1.0.0, C# 13.0.0, Go 2.0.0, Java 3.0.0, PHP 1.0.0, Ruby 2.0.0, and `ant` 2.0.0 send API version `2026-10-21` by default. These releases use Apache 2.0 and have breaking changes independent of the API version. [Migration guide](https://platform.claude.com/docs/en/api/migration-2026-10-21#sdk-changes)

### Python transport and client migration

Attribution: `platform-release-notes`.

Python SDK v1 requires Python 3.10 or later and uses `httpx2` for custom HTTP clients, timeouts, and transports. Call `httpx2.alias_httpx()` at startup if tracing or mocking libraries patch `httpx`.

Move legacy Text Completions calls to Messages and remove `compaction_control` from Python tool runner calls. For async `.with_raw_response` results use `await response.parse()`, and configure an AWS region explicitly for the Bedrock client, which now errors when none is configured.

### SDK API error codes

Attribution: `2026-11-anthropic-api-release-notes`.

Upgrade the SDK to handle errors by the API's error code without parsing the response body. API errors expose their code, message, and details, and each code has its own exception class or, in Go, a constant. [Handle errors](https://platform.claude.com/docs/en/api/handle-errors)

### Stable Files and Skills contracts

Attribution: `platform-release-notes`.

Omit `files-api-2025-04-14` on `/v1/files` and Messages requests that reference uploaded files. The stable format accepts `expires_in_seconds` on upload, reports `expires_at`, and lists files with the `page` cursor, `next_page` response field, and `ids[]` filter.

Omit `skills-2025-10-02` on `/v1/skills` and on Messages requests that load skills through `container`. Enable code execution when using skills.

Starting with Python 1.2.0, TypeScript 0.122.0, Go 1.68.0, Java 2.59.0, Ruby 1.67.0, and C# 12.44.0, `client.beta.files` and `client.beta.skills` use the stable response shapes, while explicitly sending the old headers still selects the beta contracts. `client.beta.skills.delete()` now deletes the skill and all its versions, and the beta Messages container reference type is now `BetaContainerSkill`.

### Coding CLI IDE and GitHub integrations (beta)

Attribution: `4`.

Run `claude` in the integrated terminal in VS Code or a JetBrains IDE to install the beta extension. You can review proposed edits inline in your files.

Run `/install-github-app` inside the coding CLI to install the beta integration. Tag the coding assistant on a pull request to address review feedback, fix CI errors, or make code changes.

### Swift Foundation Models integration (beta)

Attribution: `platform-release-notes`.

Install the beta Swift package to use the server-side model via `LanguageModelSession` on iOS 27, macOS 27, visionOS 27, and watchOS 27 betas.

### OpenTelemetry export (beta)

Attribution: `2026-10-anthropic-api-release-notes`.

In beta, add an OpenTelemetry destination in the console to receive API spans for Messages requests and Managed Agents sessions. Python, TypeScript, C#, Go, Java, PHP, and Ruby SDKs also emit spans.

## Authentication, administration, and hosted APIs

### Personal keys, service accounts, and expiration

Attribution: `platform-release-notes`.

These keys inherit the linked account's permissions and stop working when the account leaves the organization. Create a workspace-scoped key or one that reaches Admin API endpoints and any workspace the account can access.

Set a preset or custom lifetime, or choose **Never**, when creating an API key or Admin API key in the console. Check `expires_at` in the Admin API, and expect advance email to the creator for lifetimes of at least seven days.

### Resolved workspace response header

Attribution: `2026-08-01-2026-08-19`.

Read `anthropic-workspace-id` to identify the workspace that the API key or access token resolved to. The value is a `wrkspc_`-prefixed ID, including when the request uses the organization's Default Workspace.

### Admin namespaces and authentication

Attribution: `2026-09-anthropic-api-release-notes`, `platform-release-notes`.

Use `client.organization` and `ant organization` for organization info, members, invites, workspaces, API keys, rate limits, service accounts, workload identity federation, customer-managed encryption keys, and compliance settings. Both stable and beta namespaces ship in Python 1.10.0, TypeScript 0.130.0, C# 12.52.0, Go 1.77.0, Java 2.67.0, PHP 0.53.0, Ruby 1.75.0, and `ant` 1.37.0, so `client.beta.organization` and `ant beta:organization` also work in those versions.

Set `ANTHROPIC_API_KEY` to an Admin API key or `ANTHROPIC_AUTH_TOKEN` to an OAuth token with `org:admin`, and use raw HTTP for usage and cost reports and Enterprise user management and analytics.

### Enterprise user management and member sign-out

Attribution: `2026-08-01-2026-08-19`, `release-lifecycle`, `2026-11-anthropic-api-release-notes`.

The Admin API endpoints for Enterprise members, invites, groups, and custom roles are generally available. Group and custom-role requests can omit `anthropic-beta: ce-user-management-2026-07-13`, and the API still accepts the header from existing clients.

An Admin API key with the `read:org_audit` scope can call every Enterprise user-management `GET` endpoint.

Use the Admin API beta to sign an Enterprise member out everywhere while retaining their membership and ability to sign in again. [Sign a member out everywhere](https://platform.claude.com/docs/en/manage-claude/user-management#sign-a-member-out-everywhere)

### Workload Identity Federation and tunnel migration

Attribution: `platform-release-notes`.

Configure an OIDC issuer and federation rules for workloads that authenticate to the direct API. The SDK exchanges and refreshes the short-lived credentials.

Move tunnel management calls from the Admin API's `/v1/organizations/tunnels` to the direct API's `/v1/tunnels` and grant the `workspace:manage_tunnels` federation scope.

### IAM-authenticated API on AWS

Attribution: `platform-release-notes`.

The hosted platform supports Files, Batches, Skills, and Managed Agents alongside Messages under IAM authentication and AWS billing. Grant `ListComplianceActivities` for `GET /v1/compliance/activities` and `GetEnvironment` for `GET /v1/environments/{id}/work`, and use the `AnthropicSelfHostedEnvironmentAccess` managed policy for self-hosted workers.

### Bedrock Messages endpoint

Attribution: `platform-release-notes`.

Use `/anthropic/v1/messages` on Bedrock with the direct Messages request shape. The endpoint is open to Bedrock customers and offers both global and regional endpoints.

### First-party-managed API access on GCP

Attribution: `2026-10-anthropic-api-release-notes`.

Call the first-party-operated API through your GCP project. Cloud IAM controls access and Marketplace handles billing.

### End-customer profiles, enforcement webhooks, and linked billing

Attribution: `2026-10-anthropic-api-release-notes`, `2026-11-anthropic-api-release-notes`.

Manage end-customer identities with the SDK or `ant` CLI through `/v1/user_profiles` so enforcement can apply to the individual customer. Read `enforcement_status` and `enforcement_actions` on each profile, or filter the list with `enforcement_status[]` to find open restrictions or bans.

Request access to the Admin API beta and send `webhooks-2026-10-07` to `/v1/organizations/webhooks` to register for events when a user profile is restricted or banned and when that enforcement ends.

After a customer links an organization that pays directly for API usage, send `anthropic-beta: user-profiles-billing-2026-10-01` and set `billing_policy` on each `/v1/messages` or `/v1/chat/completions` request to select the payer. [Linked billing](https://platform.claude.com/docs/en/manage-claude/oauth-apps/linked-billing)

## Compliance transcripts and activity

### Cloud and local session endpoints and surfaces

Attribution: `platform-release-notes`, `2026-08-01-2026-08-19`, `2026-09-anthropic-api-release-notes`.

Cowork and coding CLI session transcript endpoints are generally available. The Enterprise local transcript beta also returns science sessions as `claude_science` in `product_surface`, using the existing Compliance Access Key with `read:compliance_user_data`.

List Cowork sessions started on web or mobile with `GET /v1/compliance/apps/sessions/remote` and fetch a transcript with `GET /v1/compliance/apps/sessions/remote/{session_id}/messages`. Use a Compliance Access Key with the `read:compliance_user_data` scope for both cloud and local sessions.

For Cowork and Claude Code sessions that run on users' machines, use `GET /v1/compliance/apps/sessions/local` to list sessions across the organization, `GET /v1/compliance/apps/sessions/local/{session_id}` for session metadata, and `GET /v1/compliance/apps/sessions/local/{session_id}/messages` for the transcript.

The Compliance API's local session endpoints return Chrome session transcripts in beta for Enterprise organizations, using a Compliance Access Key with `read:compliance_user_data` and `product_surface: "claude_in_chrome"`. Office session transcripts for Excel, PowerPoint, Word, and Outlook are generally available, with `product_surface` values beginning with `office_agents` (`office_agents*`).

### Chats, documents, and new projects (beta)

Attribution: `2026-10-anthropic-api-release-notes`, `2026-11-anthropic-api-release-notes`.

Enterprise organizations can use the existing Compliance Access Key to retrieve chats from the unified experience through the Compliance API chat endpoints in beta. The Compliance API can also download Docs documents as Word files in beta.

In the Enterprise beta, project endpoints return projects from the new experience with `is_coordinated: true` and a `chan_` ID prefix. Their sessions appear in the remote session endpoints, and the remote session list accepts `project_ids[]` with these IDs to filter by project.

### Saved user instructions (beta)

Attribution: `2026-10-anthropic-api-release-notes`.

Enterprise organizations can read members' saved chat and Cowork instructions in beta with a Compliance Access Key scoped to `read:compliance_user_data`. Call `GET /v1/compliance/organizations/{org_uuid}/user_preferences`.

### Activity resource names and domain verification

Attribution: `2026-09-anthropic-api-release-notes`, `2026-11-anthropic-api-release-notes`.

Expect empty or omitted `filename` and `title` fields for file, project document, and artifact activity, including historical records. Look up names and titles by the activity's resource ID using a Compliance Access Key with `read:compliance_user_data`.

The Compliance Activity Feed now records account-level actions such as sign-outs, account deletions, and email-link or social sign-ins only for members whose email domain the parent organization has verified. Existing records remain available and SSO sign-ins continue to be recorded.

### Security posture and key/storage events

Attribution: `2026-11-anthropic-api-release-notes`, `platform-release-notes`.

In the Enterprise Compliance API beta, call `GET /v1/compliance/organizations/{organization_id}/security_posture` for current results. The Activity Feed records changes to security posture attestations.

Handle `policy_violation_investigation` and `csae_report` as reason codes on `cmek_preserve` events. Both manual and automated preservation produce events.

Handle `external_key.failed` when the key management service repeatedly refuses a customer-managed encryption key and `external_key.recovered` when the key works again. Handle `external_storage.failed` and `external_storage.recovered` when a customer-owned storage bucket fails its daily check and when it passes again.

## Organization governance

### Inference hooks

Attribution: `2026-10-anthropic-api-release-notes`, `platform-release-notes`.

Inference hooks are generally available for Enterprise organizations.

Register your organization's server to receive signed requests and return an allow or deny verdict before inference on governed prompts across the web app, Cowork, and the coding CLI. This supports configurable failure handling and records denials in the Compliance Activity Feed.

### IP allowlisting (beta)

Attribution: `2026-11-anthropic-api-release-notes`.

Configure the organization IP allowlist in the console beta to reject requests to covered services from addresses outside the list. An organization can add up to 1,000 IPv4 or IPv6 addresses and CIDR ranges. [IP allowlisting](https://platform.claude.com/docs/en/manage-claude/ip-allowlist)

### Organization web tool settings

Attribution: `2026-10-anthropic-api-release-notes`.

Admins can disable web fetch or configure domain restrictions under **Capabilities** in the console. Disabling web fetch makes Messages API requests that include the tool fail with HTTP 400 and makes Managed Agents fetch calls return a tool error.

Managed Agents also honor the organization's **Allow web search** setting. Search results and fetch URLs, including redirect targets, must satisfy both the organization's domain restrictions and the tool's `allowed_domains` or `blocked_domains` rules.

### Tag settings API (beta)

Attribution: `2026-10-anthropic-api-release-notes`.

Enterprise organizations can use `/v1/organizations/claude_tag/` with the `experimental-claude-tag-2026-10-21` beta header to manage Slack channel and workspace settings, trace their effective values to their sources, and attach Access bundles. Use an Admin API key created by the primary owner in the chat app with `read:claude_tag` or `write:claude_tag`.

### Zero data retention with customer-owned storage (beta)

Attribution: `2026-11-anthropic-api-release-notes`.

Eligible organizations can use the Enterprise Frontier Safeguards beta for zero data retention on the direct platform, its IAM-authenticated AWS offering, and its first-party-managed Google Cloud offering. The service sends encrypted copies of prompts and responses as Sealed Safety Data to a bucket in your cloud account, so the workspace must use customer-owned storage. [Setup guide](https://platform.claude.com/docs/en/manage-claude/enterprise-frontier-safeguards/setup-console)

## Usage, cost, and Enterprise analytics

### Usage and Cost Analytics API

Attribution: `2026-10-anthropic-api-release-notes`.

Send the `analytics-usage-cost-2026-08-24` beta header to `/v1/organizations/analytics/usage` or `/v1/organizations/analytics/cost` to filter and group reports by model, workspace, API key, user, or service account in console and Enterprise organizations. The previous Usage and Cost API and Enterprise Analytics `usage_report`, `cost_report`, `user_usage_report`, and `user_cost_report` endpoints remain supported as legacy interfaces.

### Chat and Cowork session counting

Attribution: `2026-11-anthropic-api-release-notes`.

As the new rule rolls out, a unified Chat and Cowork chat counts as a session from its first successful Bash command, file creation, or file edit until the end of that UTC day. In `chat_cowork_unified_metrics`, messages count under `chat` before that point and `sessions` afterward, the chat's distinct conversation count includes each UTC day with a message, and skill and plugin use can count under `sessions` even on days without a session.

The API exposes no per-chat rollout flag and leaves historical activity under the rule that applied when it occurred. After rollout to a chat, some third-party skills can be missing from `distinct_skills_used_count` and skill spend attribution, and some plugins appear with `plugin_name` set to `third-party`.

### Revised November counts

Attribution: `2026-11-anthropic-api-release-notes`.

Re-fetch List User Activity from November 17 UTC for corrected top-level `web_search_count`, and Get Connector Usage from November 19 UTC for revised `individual_auth_distinct_user_count` and `managed_auth_distinct_user_count`, which can now be numeric where they were `null`. Re-fetch Get Chat Project Usage and List User Activity filtered by `project_id` from November 20 UTC for a broader count of project chat messages, including messages sent after a move to a Cowork cloud session.

### Daily analytics for new projects (beta)

Attribution: `2026-11-anthropic-api-release-notes`.

Call `GET /v1/organizations/analytics/projects` in the Enterprise beta for daily usage of projects in the new experience. Keep using the classic project usage endpoint for classic projects.
