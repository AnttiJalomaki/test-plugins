# Duo Agents and Flows

## CLI, reusable flows, and triggers

### Run Duo CLI interactively or in CI/CD (19.2)

Install Duo CLI through `glab` or as a standalone tool, then use interactive chat in the terminal or headless mode in CI/CD. The CLI supports MCP connections, tool approvals, skills, and `AGENTS.md` customization, and administrators can turn it on or off on Self-Managed and Dedicated.

### Define reusable custom flows (19.2)

Define reusable multi-agent workflows in YAML with checkpoints for human approval or feedback. Create flows in a project or the AI Catalog, set their visibility, and attach event triggers to run them in CI/CD with service accounts and composite identity.

### Configure Developer Flow triggers and checks (19.0-update-2)

Assign Duo Developer to an issue, select **Generate MR**, or mention it in an issue or merge request thread. Enabling Developer Flow at the top-level group or instance automatically configures mention and assignment triggers in eligible projects, and configuring `AGENTS.md` and `agent-config.yml` lets the flow run project tests and checks before committing. [Developer Flow](https://docs.gitlab.com/user/duo_agent_platform/flows/foundational_flows/developer/)

### Run a flow when a merge request becomes ready (19.0-update-2)

In the project, go to **AI** > **Triggers** and select **Merge request ready** to run a flow or external agent when a draft is marked ready for review. The `merge_request_ready_flow_trigger` feature flag is disabled by default. [Flow triggers](https://docs.gitlab.com/user/duo_agent_platform/triggers/)

### Start foundational flows from Agentic Chat (19.2)

In Agentic Chat in the web UI, ask for a code change, merge request review, or pipeline repair to start Developer Flow, Code Review Flow, or Fix CI/CD Pipeline Flow, respectively. Approve the handoff in chat and track the run there or under **AI** > **Sessions**.

## Pipeline assistance and repair

### Add code graph context to the CI Expert Agent (19.2)

The CI Expert Agent is generally available for repository-aware help creating or debugging pipelines. Enable Orbit and its Knowledge Graph, both in beta, to include graph context in the agent's pipeline recommendations. [Orbit](https://docs.gitlab.com/orbit/)

### Get inline pipeline fixes and diagnose child pipelines (19.2)

Fix CI/CD Pipeline Flow posts code suggestions when the affected files already appear in the merge request diff and can diagnose failures across the child pipeline hierarchy. Put project-specific instructions in `AGENTS.md` to customize the flow.

## Code review configuration

### Enable automatic Duo Code Review (18.0-update-2)

With Duo Enterprise, enable automatic reviews in the project's merge request settings. The reviewer skips drafts and merge requests with no changes.

### Share review instructions across a group (19.0-update-2)

With Duo Enterprise, select a template project in the group and put shared instructions in its `.gitlab/duo/mr-review-instructions.yaml` file. Code Review Flow and Duo Code Review combine these instructions with each project's own instructions when reviewing merge requests in the group and its subgroups. [Group review instructions](https://docs.gitlab.com/user/gitlab_duo/customize_duo/review_instructions/#configure-custom-review-instructions-for-a-group)

### Set instance-wide review instructions (19.2-update-2)

On Self-Managed or Dedicated, an administrator can select a template project and put instance-wide instructions in its `.gitlab/duo/mr-review-instructions.yaml`. Code Review Flow and Duo Code Review both combine these instructions with applicable group and project instructions. [Instance review instructions](https://docs.gitlab.com/user/duo_agent_platform/customize/review_instructions#configure-custom-review-instructions-for-an-instance)

### Route Enterprise-seat reviews to Code Review Flow (19.2-update-2)

A top-level group Owner can route all Duo code reviews to Code Review Flow, including requests from Duo Enterprise seat holders. Reviews under this setting consume credits. [Code Review Flow for Enterprise seats](https://docs.gitlab.com/user/project/merge_requests/duo_in_merge_requests/#turn-on-code-review-flow-for-gitlab-duo-enterprise-seats)

### Exclude merge requests from automatic review (19.2-update-2)

Create `.gitlab/duo/mr-review-automated-rules.yaml` for a project or group and exclude merge requests by author, source branch, or target branch using globs such as `dependabot/*` or `*-bot`. Manual review requests still work, and the beta's `duo_code_review_automated_rules` feature flag is enabled by default. [Automatic review exclusions](https://docs.gitlab.com/user/duo_agent_platform/flows/foundational_flows/code_review/#exclude-merge-requests-for-a-project)

## Merge conflicts and review discussions

### Resolve merge conflicts from a merge request (19.0-update-2)

Trigger the beta from **Resolve conflicts** or the merge request widget. Duo resolves conflicts, pushes a commit to the source branch subject to branch protection rules, and posts a summary comment. The `mr_ai_resolve_conflicts` feature flag is enabled by default. [Conflict resolution](https://docs.gitlab.com/user/project/merge_requests/conflicts/#resolve-conflicts-with-gitlab-duo)

### Resolve a review discussion with a committed fix (19.2-update-2)

Select **Resolve with GitLab Duo** on a merge request discussion to have the beta implement the requested change, commit it to the branch, post a summary, and resolve the thread. [Resolve a discussion](https://docs.gitlab.com/user/project/merge_requests/duo_in_merge_requests/#resolve-a-discussion-with-gitlab-duo)

## AI Catalog visibility, activation, and validation

### Restrict AI Catalog visibility and activation (19.0-update-2)

A top-level group Owner can constrain the catalog to the group's hierarchy. With the restriction enabled, group users can see and enable only agents, external agents, and flows owned by projects within that hierarchy. [AI Catalog restrictions](https://docs.gitlab.com/user/duo_agent_platform/ai_catalog/#restrict-the-ai-catalog-to-a-group-hierarchy)

### Enable public AI Catalog items across projects (19.2-update-2)

On Premium and Ultimate, enable a public custom agent, external agent, or custom flow from the AI Catalog in up to 100 projects at once. [Custom agents](https://docs.gitlab.com/user/duo_agent_platform/agents/custom)

### Validate custom agent prompts before saving (19.2-update-2)

AI Catalog validates the prompt configuration when you create or update a custom agent and surfaces validation errors before you save. [Custom agents](https://docs.gitlab.com/user/duo_agent_platform/agents/custom)

## Tool approvals, network policy, and governance

### Set per-session tool approvals (19.0-update-2)

Agentic Chat can remember approval for a particular tool for the current session. Set the instance policy to **On by default**, **Off by default** (the default, with approval for each invocation), or **Always off** to lock out group and subgroup overrides. The setting cascades from instance to group to project. [Tool approvals](https://docs.gitlab.com/user/gitlab_duo_chat/agentic_chat/#tool-approvals)

### Control network access for remote flows (19.0-update-2)

On Ultimate, set domain allowlists and denylists in the top-level group's settings on SaaS or the instance settings on Self-Managed and Dedicated. Projects inherit the policy, which is enforced at runtime for all remote flows, and administrators can control whether projects may add allowed domains. [Network policy settings](https://docs.gitlab.com/user/duo_agent_platform/environment_sandbox/#configure-a-network-policy)

### Lock Duo off for selected subgroups (19.2-update-2)

On Ultimate Dedicated and Dedicated for Government, an instance administrator can set **Always off (locked)** for a subgroup to prevent its descendants from enabling Duo or Agent Platform. Only instance administrators can apply or remove the lock. [Subgroup locks](https://docs.gitlab.com/user/gitlab_duo/turn_on_off/#lock-gitlab-duo-off-for-selected-subgroups)

### Download agent session audit reports (19.2-update-2)

On Premium and Ultimate, filter AI audit events by agent or session on the **Governance** page and download the session artifact. The beta report includes inputs, model and configuration context, a chronological event timeline, and outputs. [AI audit events](https://docs.gitlab.com/user/duo_agent_platform/ai-audit-events/)

## OIDC authentication and MCP access

### Authenticate flows with OIDC ID tokens (19.2-update-2)

Add the `id_tokens` keyword to the agent configuration and configure the external OIDC service to trust tokens issued by Duo Agent Platform. Flows can use those tokens for tasks such as fetching secrets or signing binaries without storing long-lived credentials. [Configure ID tokens](https://docs.gitlab.com/user/duo_agent_platform/flows/execution/#configure-id-tokens)

### Control the MCP server independently (19.2-update-2)

Turn the MCP server on or off at the instance or group independently of the Agent Platform setting. External MCP clients can connect when the server is enabled even if Agent Platform is off. [MCP server settings](https://docs.gitlab.com/user/model_context_protocol/mcp_server/)

### Use the MCP server on Free (19.2-update-2)

The MCP server is available on the Free tier on GitLab.com, Self-Managed, and Dedicated. [MCP server availability](https://docs.gitlab.com/user/model_context_protocol/mcp_server)

### Read and reply to merge request discussions through MCP (19.2-update-2)

Duo and MCP-based agents can read merge request review conversations, including unresolved threads and discussion history, and post replies directly to those discussions. [MCP server tools](https://docs.gitlab.com/user/gitlab_duo/model_context_protocol/mcp_server_tools/)

## Credits, Chat, and model infrastructure

### Account for Duo Core usage and enable Chat (19.0-update-2)

Code Suggestions in the Web IDE and desktop IDEs consume credits on Duo Core starting in 19.0. Duo Core Chat now runs on Duo Agent Platform, which must be enabled for the instance or top-level group to use Chat in the web UI or desktop IDEs. [Duo Core](https://docs.gitlab.com/subscriptions/subscription-add-ons/#gitlab-duo-core)

### Buy credits on Free Self-Managed instances (19.0-update-2)

Free Self-Managed customers can activate Duo Agent Platform by purchasing a monthly credit allocation on an annual term. Credits refresh each month. [Buy credits](https://docs.gitlab.com/subscriptions/gitlab_credits/#buy-gitlab-credits)

### Check billing connectivity for self-hosted models (19.2-update-2)

For deployments with self-hosted models and an online license, the Duo health check verifies that the instance can reach the Customers Portal, AI Gateway, and Duo Workflow Service required for usage billing. [Duo health check](https://docs.gitlab.com/administration/gitlab_duo/configure/#run-a-health-check-for-gitlab-duo)

### Use the default Dedicated AI Gateway (19.2-update-2)

On Ultimate Dedicated, the AI Gateway is enabled by default and processes Duo Agent Platform inference in the instance's AWS environment and region. Bring Your Own Model is available to connect your own cloud-hosted models. [Dedicated AI Gateway](https://docs.gitlab.com/releases/19/gitlab-19-2-released/#ai-gateway-for-gitlab-dedicated)
