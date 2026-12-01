# Security, Secrets, and Governance

## Secrets and scoped credentials

### Secrets Manager open beta

(19.0)

Premium and Ultimate customers on GitLab.com and Self-Managed can use the built-in Secrets Manager in open beta. When enabled, project and group Owners can manage CI/CD secrets at their respective scope. A job must explicitly request a secret to access it. [Secrets Manager documentation](https://docs.gitlab.com/ci/secrets/secrets_manager/)

### Fine-grained job token permissions in beta

(18.0)

On SaaS and Self-Managed across all tiers, the beta lets projects restrict which resources a CI/CD job token can access. Grant only the resource permissions the pipeline needs.

### Scope personal access tokens to resources and actions

(19.2-update-2)

Fine-grained personal access tokens are generally available across all tiers. Scope a token to the resources and actions its integration needs, with coverage for all REST endpoints and commonly used GraphQL types and mutations. [Fine-grained access tokens](https://docs.gitlab.com/auth/tokens/fine_grained_access_tokens/)

### Authenticate flows with OIDC ID tokens

(19.2-update-2)

Add the `id_tokens` keyword to the agent configuration and configure the external OIDC service to trust tokens issued by Duo Agent Platform. Flows can use those tokens for tasks such as fetching secrets or signing binaries without storing long-lived credentials. [Configure ID tokens](https://docs.gitlab.com/user/duo_agent_platform/flows/execution/#configure-id-tokens)

## Dependency scanning and remediation

### Resolve transitive dependencies in SBOM scans

(19.0-update-2)

On Ultimate, include the v2 Dependency Scanning template for default automatic dependency resolution in Maven, Gradle, and Python projects when a lockfile or dependency graph is absent. The analyzer can generate `gradle.graph.txt` for Gradle. If resolution fails, manifest scanning covers direct dependencies only. Supply a lockfile or graph export when you need transitive coverage and automatic resolution is unavailable. [SBOM dependency scanning](https://docs.gitlab.com/user/application_security/dependency_scanning/dependency_scanning_sbom/)

### Apply dependency scanning through security profiles

(19.0-update-2)

Apply the Ultimate **Dependency Scanning - Default** profile to configure scans without changing project CI/CD YAML. Commits pushed to a branch with an open merge request trigger scans that report newly introduced vulnerabilities. Pushes and merges to the default branch trigger scans with full results. [Security configuration profiles](https://docs.gitlab.com/user/application_security/configuration/security_configuration_profiles/)

### Open dependency remediation merge requests automatically

(19.0-update-2)

The Ultimate SaaS experiment uses the `dependency_management_auto_remediation` project feature flag, which requires enablement by the service team. After each pipeline it selects the highest-severity Ruby dependency vulnerability with a patch or minor upgrade and opens a merge request through a service account, subject to normal review and a maximum of three open remediation merge requests per project. [Automatic remediation](https://docs.gitlab.com/user/application_security/remediate/auto_remediation/)

### Expand dependency remediation to major upgrades

(19.2)

Dependency scanning auto-remediation is in beta on GitLab.com, Self-Managed, and Dedicated. The optional, credit-consuming Agentic Breaking Change Resolution adds major version bumps and, when an upgrade breaks the pipeline, commits fixes to the same remediation merge request and reruns the pipeline. [Auto-remediation setup](https://docs.gitlab.com/user/application_security/remediate/dependency_scanning_auto_remediation/)

## Vulnerability reports and security reviews

### Inspect security findings in merge request reports

(19.0-update-2)

On Ultimate, open the merge request's **Reports** tab to see all pipeline security findings, license compliance results, and code quality reports. Check bot comments in the activity feed for policy violations that block merging. [Merge request reports](https://docs.gitlab.com/user/project/merge_requests/reports/)

### Track vulnerabilities on release branches

(19.2-update-2)

On Ultimate, add long-lived non-default branches in the project's security configuration. The beta allows up to twice the namespace's project count in tracked branches and supports filtering the Vulnerability Report and project security dashboard by branch, updating statuses for all vulnerability types, and carrying status metadata into the default branch on merge. [Vulnerability Report](https://docs.gitlab.com/user/application_security/vulnerability_report/)

### Export filtered vulnerability reports

(19.2-update-2)

The Vulnerability Report's CSV export now includes only records that match the active report filters. [Vulnerability Report](https://docs.gitlab.com/user/application_security/vulnerability_report/)

### Configure Jira issue creation for vulnerabilities by API

(18.0-update-2)

On Ultimate, use the project integrations API to configure the Jira integration to create issues from vulnerabilities. [Project integrations API](https://docs.gitlab.com/api/project_integrations/#jira-issues)

### Request a merge request security review

(19.2-update-2)

On Ultimate, assign the **Duo Security Review** service account as a merge request reviewer to run the beta flow. It consumes credits and posts line-level findings with severity, CWE classification, and an inline fix when available. [Security Review Flow](https://docs.gitlab.com/user/duo_agent_platform/flows/foundational_flows/security_review/)

### Delegate configuration of agentic security flows

(19.2-update-2)

On Ultimate, users with the Security Manager role can configure project-level vulnerability resolution for SAST and dependency scanning, and false-positive flows for SAST and secrets. [Agentic vulnerability resolution](https://docs.gitlab.com/user/application_security/vulnerabilities/agentic_vulnerability_resolution/)

## Approval policies and protected environments

### Package exceptions in license approval policies

(18.0-update-2)

In an Ultimate merge request approval policy, choose license allowlist or denylist mode and use the visual editor to include or exclude packages for each license. Identify a package or specific version by Package URL, such as `pkg:npm/lodash@4.17.21`. [License rule reference](https://docs.gitlab.com/user/application_security/policies/merge_request_approval_policies/#license_finding-rule-type)

### Delegate management of protected environments

(18.0-update-2)

Add **Manage protected environments** to an Ultimate custom role to delegate control of protected environments.

## Identity, invitations, and sessions

### Disable group and project invitations

(18.0-update-2)

On GitLab.com, owners of top-level groups with Enterprise Users can disable invitations for everyone throughout the group, its subgroups, and its projects. Self-Managed administrators can disable them instance-wide and retain the ability to invite users directly.

### Authenticate LDAP requests with a GitLab username

(18.0-update-2)

On Self-Managed, LDAP users can authenticate requests using their GitLab username even when their LDAP username differs.

### SHA-256 fingerprints for Group SAML

(18.0-update-2)

Group SAML automatically detects SHA-1 and SHA-256 certificate fingerprints.

### Set an absolute session lifetime

(18.0-update-2)

Dedicated administrators can make sessions expire a fixed time after sign-in, regardless of subsequent activity. This setting is disabled by default. [Session expiration setting](https://docs.gitlab.com/administration/settings/account_and_limit_settings/#set-sessions-to-expire-from-creation-date)

### Account for asynchronous SCIM deprovisioning

(19.0-update-2)

On SaaS, group SCIM deprovisioning via `DELETE` or `PATCH` returns success immediately and removes membership asynchronously. Check for completion before starting any automation that depends on the removal. [Group SCIM API](https://docs.gitlab.com/development/internal_api/#group-scim-api)

## Webhook authentication

### Verify webhook signing tokens

(19.0-update-2)

Set a signing token on a webhook and verify the `webhook-signature` header using HMAC-SHA256 over `webhook-id`, `webhook-timestamp`, and the request body in Standard Webhooks format. Reject timestamps outside your receiver's acceptance window to limit replay. [Signing tokens](https://docs.gitlab.com/user/project/integrations/webhooks/#signing-tokens) · [Standard Webhooks](https://www.standardwebhooks.com/)

## Agent permissions, network policy, and audits

### Set per-session tool approvals

(19.0-update-2)

Agentic Chat can remember approval for a particular tool for the current session. Set the instance policy to **On by default**, **Off by default** (the default, with approval for each invocation), or **Always off** to lock out group and subgroup overrides. The setting cascades from instance to group to project. [Tool approvals](https://docs.gitlab.com/user/gitlab_duo_chat/agentic_chat/#tool-approvals)

### Restrict AI Catalog visibility and activation

(19.0-update-2)

A top-level group Owner can constrain the catalog to the group's hierarchy. With the restriction enabled, group users can see and enable only agents, external agents, and flows owned by projects within that hierarchy. [AI Catalog restrictions](https://docs.gitlab.com/user/duo_agent_platform/ai_catalog/#restrict-the-ai-catalog-to-a-group-hierarchy)

### Control network access for remote flows

(19.0-update-2)

On Ultimate, set domain allowlists and denylists in the top-level group's settings on SaaS or the instance settings on Self-Managed and Dedicated. Projects inherit the policy, which is enforced at runtime for all remote flows, and administrators can control whether projects may add allowed domains. [Network policy settings](https://docs.gitlab.com/user/duo_agent_platform/environment_sandbox/#configure-a-network-policy)

### Lock Duo off for selected subgroups

(19.2-update-2)

On Ultimate Dedicated and Dedicated for Government, an instance administrator can set **Always off (locked)** for a subgroup to prevent its descendants from enabling Duo or Agent Platform. Only instance administrators can apply or remove the lock. [Subgroup locks](https://docs.gitlab.com/user/gitlab_duo/turn_on_off/#lock-gitlab-duo-off-for-selected-subgroups)

### Download agent session audit reports

(19.2-update-2)

On Premium and Ultimate, filter AI audit events by agent or session on the **Governance** page and download the session artifact. The beta report includes inputs, model and configuration context, a chronological event timeline, and outputs. [AI audit events](https://docs.gitlab.com/user/duo_agent_platform/ai-audit-events/)

## Product usage collection

### Event-level product usage collection

(18.0-update-2)

Self-Managed and Dedicated enable event-level product usage collection in 18.0. Administrators can adjust data sharing in event data settings. [Event data settings](https://docs.gitlab.com/administration/settings/event_data/)
