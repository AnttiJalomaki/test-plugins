# Operations, Observability, and Automation

## CI/CD visibility and hosted runners

### Redesigned project CI/CD analytics on Dedicated

(18.0)

The redesigned project CI/CD analytics view is in limited availability on Dedicated across all tiers. It shows pipeline performance trends and reliability metrics in the project UI.

### Inspect CI/CD Catalog component usage by project

(19.0)

On Ultimate, the component usage details on a catalog resource page show which projects use each component and which version each project uses. Projects on older versions appear first. Available on GitLab.com, Self-Managed, and Dedicated. [Component usage details](https://docs.gitlab.com/ci/components/#view-component-usage-details)

### Export Runner job telemetry through OTLP

(19.0-update-2)

Runner 19.0 adds an OTLP export client and a `job_execution` span for job tracing. [Runner instrumentation](https://gitlab.com/gitlab-org/gitlab-runner/-/work_items/39231)

### Manage Dedicated hosted runners in Switchboard

(19.2-update-2)

Hosted runners are generally available on Ultimate Dedicated and are created and managed in Switchboard. They run jobs in ephemeral single-tenant Linux x86-64 or Arm64 VMs in the instance's AWS region, connect through outbound PrivateLink, and report usage in the Credits dashboard. [Dedicated hosted runners](https://docs.gitlab.com/administration/dedicated/hosted_runners)

## Merge request titles and merge behavior

### Template default merge request titles

(19.0-update-2)

Set a project title template using placeholders for the source and target branches, first commit subject, linked issue ID and title, or human-readable source branch name. For example, `Resolve %{issue_id} "%{issue_title}"` can produce `Resolve 123 "Fix login bug"`. Users can edit the generated title before creation. [Title templates](https://docs.gitlab.com/user/project/merge_requests/title_templates/)

### Rebase automatically at merge time

(19.2-update-2)

For semi-linear or fast-forward merges, select **Enable automatic rebase prior to merge** in the project's merge request settings to rebase the source branch onto the target as part of merging. Leave it off when you need to preserve GPG signatures on individual commits. [Automatic rebase](https://docs.gitlab.com/user/project/merge_requests/methods/#automatic-rebase-before-merge)

## Code review configuration and fixes

### Enable automatic Duo Code Review

(18.0-update-2)

With Duo Enterprise, enable automatic reviews in the project's merge request settings. The reviewer skips drafts and merge requests with no changes.

### Share review instructions across a group

(19.0-update-2)

With Duo Enterprise, select a template project in the group and put shared instructions in its `.gitlab/duo/mr-review-instructions.yaml` file. Code Review Flow and Duo Code Review combine these instructions with each project's own instructions when reviewing merge requests in the group and its subgroups. [Group review instructions](https://docs.gitlab.com/user/gitlab_duo/customize_duo/review_instructions/#configure-custom-review-instructions-for-a-group)

### Set instance-wide review instructions

(19.2-update-2)

On Self-Managed or Dedicated, an administrator can select a template project and put instance-wide instructions in its `.gitlab/duo/mr-review-instructions.yaml`. Code Review Flow and Duo Code Review both combine these instructions with applicable group and project instructions. [Instance review instructions](https://docs.gitlab.com/user/duo_agent_platform/customize/review_instructions#configure-custom-review-instructions-for-an-instance)

### Route Enterprise-seat reviews to Code Review Flow

(19.2-update-2)

A top-level group Owner can route all Duo code reviews to Code Review Flow, including requests from Duo Enterprise seat holders. Reviews under this setting consume credits. [Code Review Flow for Enterprise seats](https://docs.gitlab.com/user/project/merge_requests/duo_in_merge_requests/#turn-on-code-review-flow-for-gitlab-duo-enterprise-seats)

### Exclude merge requests from automatic review

(19.2-update-2)

Create `.gitlab/duo/mr-review-automated-rules.yaml` for a project or group and exclude merge requests by author, source branch, or target branch using globs such as `dependabot/*` or `*-bot`. Manual review requests still work, and the beta's `duo_code_review_automated_rules` feature flag is enabled by default. [Automatic review exclusions](https://docs.gitlab.com/user/duo_agent_platform/flows/foundational_flows/code_review/#exclude-merge-requests-for-a-project)

### Resolve merge conflicts from a merge request

(19.0-update-2)

Trigger the beta from **Resolve conflicts** or the merge request widget. Duo resolves conflicts, pushes a commit to the source branch subject to branch protection rules, and posts a summary comment. The `mr_ai_resolve_conflicts` feature flag is enabled by default. [Conflict resolution](https://docs.gitlab.com/user/project/merge_requests/conflicts/#resolve-conflicts-with-gitlab-duo)

### Resolve a review discussion with a committed fix

(19.2-update-2)

Select **Resolve with GitLab Duo** on a merge request discussion to have the beta implement the requested change, commit it to the branch, post a summary, and resolve the thread. [Resolve a discussion](https://docs.gitlab.com/user/project/merge_requests/duo_in_merge_requests/#resolve-a-discussion-with-gitlab-duo)

## CLI, reusable flows, and pipeline assistance

### Run Duo CLI interactively or in CI/CD

(19.2)

Install Duo CLI through `glab` or as a standalone tool, then use interactive chat in the terminal or headless mode in CI/CD. The CLI supports MCP connections, tool approvals, skills, and `AGENTS.md` customization, and administrators can turn it on or off on Self-Managed and Dedicated.

### Define reusable custom flows

(19.2)

Define reusable multi-agent workflows in YAML with checkpoints for human approval or feedback. Create flows in a project or the AI Catalog, set their visibility, and attach event triggers to run them in CI/CD with service accounts and composite identity.

### Configure Developer Flow triggers and checks

(19.0-update-2)

Assign Duo Developer to an issue, select **Generate MR**, or mention it in an issue or merge request thread. Enabling Developer Flow at the top-level group or instance automatically configures mention and assignment triggers in eligible projects, and configuring `AGENTS.md` and `agent-config.yml` lets the flow run project tests and checks before committing. [Developer Flow](https://docs.gitlab.com/user/duo_agent_platform/flows/foundational_flows/developer/)

### Run a flow when a merge request becomes ready

(19.0-update-2)

In the project, go to **AI** > **Triggers** and select **Merge request ready** to run a flow or external agent when a draft is marked ready for review. The `merge_request_ready_flow_trigger` feature flag is disabled by default. [Flow triggers](https://docs.gitlab.com/user/duo_agent_platform/triggers/)

### Start foundational flows from Agentic Chat

(19.2)

In Agentic Chat in the web UI, ask for a code change, merge request review, or pipeline repair to start Developer Flow, Code Review Flow, or Fix CI/CD Pipeline Flow, respectively. Approve the handoff in chat and track the run there or under **AI** > **Sessions**.

### Add code graph context to the CI Expert Agent

(19.2)

The CI Expert Agent is generally available for repository-aware help creating or debugging pipelines. Enable Orbit and its Knowledge Graph, both in beta, to include graph context in the agent's pipeline recommendations. [Orbit](https://docs.gitlab.com/orbit/)

### Get inline pipeline fixes and diagnose child pipelines

(19.2)

Fix CI/CD Pipeline Flow posts code suggestions when the affected files already appear in the merge request diff and can diagnose failures across the child pipeline hierarchy. Put project-specific instructions in `AGENTS.md` to customize the flow.

### Schedule pipelines through security policies

(19.2)

Define the schedule in a security policy project to run a separate pipeline in each project in scope, independently of commits. Configure the cadence, time zone, and target branch centrally, and spread runs across a time window if needed.

## AI Catalog and MCP connections

### Enable public AI Catalog items across projects

(19.2-update-2)

On Premium and Ultimate, enable a public custom agent, external agent, or custom flow from the AI Catalog in up to 100 projects at once. [Custom agents](https://docs.gitlab.com/user/duo_agent_platform/agents/custom)

### Validate custom agent prompts before saving

(19.2-update-2)

AI Catalog validates the prompt configuration when you create or update a custom agent and surfaces validation errors before you save. [Custom agents](https://docs.gitlab.com/user/duo_agent_platform/agents/custom)

### Control the MCP server independently

(19.2-update-2)

Turn the MCP server on or off at the instance or group independently of the Agent Platform setting. External MCP clients can connect when the server is enabled even if Agent Platform is off. [MCP server settings](https://docs.gitlab.com/user/model_context_protocol/mcp_server/)

### Use the MCP server on Free

(19.2-update-2)

The MCP server is available on the Free tier on GitLab.com, Self-Managed, and Dedicated. [MCP server availability](https://docs.gitlab.com/user/model_context_protocol/mcp_server)

### Read and reply to merge request discussions through MCP

(19.2-update-2)

Duo and MCP-based agents can read merge request review conversations, including unresolved threads and discussion history, and post replies directly to those discussions. [MCP server tools](https://docs.gitlab.com/user/gitlab_duo/model_context_protocol/mcp_server_tools/)

## Duo usage, billing, and hosting

### Account for Duo Core usage and enable Chat

(19.0-update-2)

Code Suggestions in the Web IDE and desktop IDEs consume credits on Duo Core starting in 19.0. Duo Core Chat now runs on Duo Agent Platform, which must be enabled for the instance or top-level group to use Chat in the web UI or desktop IDEs. [Duo Core](https://docs.gitlab.com/subscriptions/subscription-add-ons/#gitlab-duo-core)

### Buy credits on Free Self-Managed instances

(19.0-update-2)

Free Self-Managed customers can activate Duo Agent Platform by purchasing a monthly credit allocation on an annual term. Credits refresh each month. [Buy credits](https://docs.gitlab.com/subscriptions/gitlab_credits/#buy-gitlab-credits)

### Audit credit usage across products and billing months

(19.0-update-2)

In the Credits dashboard beta, filter by product and date or navigate to prior billing months. Per-user attribution includes service accounts, and the dashboard also shows non-billable activity such as Secrets Manager open beta events. [Credits dashboard](https://docs.gitlab.com/subscriptions/gitlab_credits/#gitlab-credits-dashboard)

### Check billing connectivity for self-hosted models

(19.2-update-2)

For deployments with self-hosted models and an online license, the Duo health check verifies that the instance can reach the Customers Portal, AI Gateway, and Duo Workflow Service required for usage billing. [Duo health check](https://docs.gitlab.com/administration/gitlab_duo/configure/#run-a-health-check-for-gitlab-duo)

### Use the default Dedicated AI Gateway

(19.2-update-2)

On Ultimate Dedicated, the AI Gateway is enabled by default and processes Duo Agent Platform inference in the instance's AWS environment and region. Bring Your Own Model is available to connect your own cloud-hosted models. [Dedicated AI Gateway](https://docs.gitlab.com/releases/19/gitlab-19-2-released/#ai-gateway-for-gitlab-dedicated)

## Project and group lifecycle

### Filter groups and projects by active status

(18.0-update-2)

Use `active=false` in the Groups or Projects REST API to list archived resources or resources marked for deletion, as in `GET /api/v4/projects?active=false`. Use `active=true` to list the remaining resources or omit the parameter to include both.

### Delayed deletion on Free and in personal namespaces

(18.0-update-2)

Delayed deletion for groups and projects is available on Free and now covers projects in personal namespaces. A deleted personal project enters pending deletion and can be restored during the instance's retention window, which is seven days on GitLab.com.

### Scope contribution reassignment to claimed users

(18.0-update-2)

When a top-level group on GitLab.com uses Enterprise Users, post-import contribution reassignment accepts only users claimed by that group. The restriction applies to both the user picker and CSV reassignment.

### Clean up import placeholders when deleting a group

(18.0-update-2)

Deleting a top-level group also deletes its import placeholder users. Placeholders associated with other projects are removed only from the deleted group, preserving their attribution elsewhere.

### Configure work item types and visibility

(19.0-update-2)

On Premium and Ultimate, custom work item types support custom fields and status lifecycles. Types configured in a SaaS top-level group or a Self-Managed organization cascade to projects, where you can centrally control type visibility or let projects manage it. Disabling a type preserves existing work items of that type. [Work item types](https://docs.gitlab.com/user/work_items/configurable_work_item_types/)

### Disable built-in project templates

(19.2-update-2)

On Premium and Ultimate, disable built-in templates for a group hierarchy or, on Self-Managed and Dedicated, for the entire instance. Settings cascade and are available through REST and GraphQL, and administrators can enforce the value against group overrides. [Built-in project templates](https://docs.gitlab.com/administration/project_templates#built-in-project-templates)

## Integrations, search, and Markdown

### Connect multiple Slack workspaces

(18.0-update-2)

Configure the GitLab for Slack app as an unlisted distributed app to connect multiple Slack workspaces on Self-Managed or Dedicated. [Slack app configuration](https://docs.gitlab.com/administration/settings/slack_app/#enable-support-for-multiple-workspaces)

### GLQL date comparisons and column labels

(18.0-update-2)

GLQL views accept `>=` and `<=` for all date types and support field aliases and custom table column labels. [GLQL reference](https://docs.gitlab.com/user/glql/)

### Filter exact code search by repository

(19.0-update-2)

Use `repo:` with a full path, partial path, or pattern to scope an exact code search. For example, `def authenticate repo:my-group/my-project` searches only that repository. [Exact code search syntax](https://docs.gitlab.com/user/search/exact_code_search/#syntax)

### Use Mermaid 11 in Markdown

(19.0-update-2)

The Markdown renderer now supports Mermaid 11 diagram types and syntax. [Mermaid rendering](https://docs.gitlab.com/user/markdown/#mermaid)

### Reference personal snippets in Markdown

(19.2-update-2)

Use `$<id>` to link to a personal snippet anywhere GitLab Flavored Markdown is supported. Personal snippet descriptions and comments also render GitLab references. [GitLab-specific references](https://docs.gitlab.com/user/markdown/#gitlab-specific-references)
