# Security, Secrets, and Job Tokens

## Job tokens, personal access tokens, and secrets

### Fine-grained job token permissions in beta (18.0)

On SaaS and Self-Managed across all tiers, the beta lets projects restrict which resources a CI/CD job token can access. Grant only the resource permissions the pipeline needs.

### Push across projects with a CI/CD job token (19.0)

A job can use `CI_JOB_TOKEN` to push to another project's repository when the target opts in to pushes from allowlisted projects, the source project is allowlisted, and the user who starts the pipeline has at least the Developer role in the target. An administrator must enable the `allow_push_to_allowlisted_projects` feature flag, which is disabled by default in 19.0. [Cross-project job token pushes](https://docs.gitlab.com/ci/jobs/ci_job_token/#allow-cross-project-git-push-requests-from-allowlisted-projects)

### Scope personal access tokens to resources and actions (19.2-update-2)

Fine-grained personal access tokens are generally available across all tiers. Scope a token to the resources and actions its integration needs, with coverage for all REST endpoints and commonly used GraphQL types and mutations. [Fine-grained access tokens](https://docs.gitlab.com/auth/tokens/fine_grained_access_tokens/)

### Secrets Manager open beta (19.0)

Premium and Ultimate customers on GitLab.com and Self-Managed can use the built-in Secrets Manager in open beta. When enabled, project and group Owners can manage CI/CD secrets at their respective scope. A job must explicitly request a secret to access it. [Secrets Manager documentation](https://docs.gitlab.com/ci/secrets/secrets_manager/)

## Protected environments, webhooks, and license policies

### Delegate management of protected environments (18.0-update-2)

Add **Manage protected environments** to an Ultimate custom role to delegate control of protected environments.

### Verify webhook signing tokens (19.0-update-2)

Set a signing token on a webhook and verify the `webhook-signature` header using HMAC-SHA256 over `webhook-id`, `webhook-timestamp`, and the request body in Standard Webhooks format. Reject timestamps outside your receiver's acceptance window to limit replay. [Signing tokens](https://docs.gitlab.com/user/project/integrations/webhooks/#signing-tokens) · [Standard Webhooks](https://www.standardwebhooks.com/)

### Package exceptions in license approval policies (18.0-update-2)

In an Ultimate merge request approval policy, choose license allowlist or denylist mode and use the visual editor to include or exclude packages for each license. Identify a package or specific version by Package URL, such as `pkg:npm/lodash@4.17.21`. [License rule reference](https://docs.gitlab.com/user/application_security/policies/merge_request_approval_policies/#license_finding-rule-type)

## Dependency scanning and remediation

### Resolve transitive dependencies in SBOM scans (19.0-update-2)

On Ultimate, include the v2 Dependency Scanning template for default automatic dependency resolution in Maven, Gradle, and Python projects when a lockfile or dependency graph is absent. The analyzer can generate `gradle.graph.txt` for Gradle. If resolution fails, manifest scanning covers direct dependencies only. Supply a lockfile or graph export when you need transitive coverage and automatic resolution is unavailable. [SBOM dependency scanning](https://docs.gitlab.com/user/application_security/dependency_scanning/dependency_scanning_sbom/)

### Apply dependency scanning through security profiles (19.0-update-2)

Apply the Ultimate **Dependency Scanning - Default** profile to configure scans without changing project CI/CD YAML. Commits pushed to a branch with an open merge request trigger scans that report newly introduced vulnerabilities. Pushes and merges to the default branch trigger scans with full results. [Security configuration profiles](https://docs.gitlab.com/user/application_security/configuration/security_configuration_profiles/)

### Open dependency remediation merge requests automatically (19.0-update-2)

The Ultimate SaaS experiment uses the `dependency_management_auto_remediation` project feature flag, which requires enablement by the service team. After each pipeline it selects the highest-severity Ruby dependency vulnerability with a patch or minor upgrade and opens a merge request through a service account, subject to normal review and a maximum of three open remediation merge requests per project. [Automatic remediation](https://docs.gitlab.com/user/application_security/remediate/auto_remediation/)

### Expand dependency remediation to major upgrades (19.2)

Dependency scanning auto-remediation is in beta on GitLab.com, Self-Managed, and Dedicated. The optional, credit-consuming Agentic Breaking Change Resolution adds major version bumps and, when an upgrade breaks the pipeline, commits fixes to the same remediation merge request and reruns the pipeline. [Auto-remediation setup](https://docs.gitlab.com/user/application_security/remediate/dependency_scanning_auto_remediation/)

## Vulnerability reports and integrations

### Track vulnerabilities on release branches (19.2-update-2)

On Ultimate, add long-lived non-default branches in the project's security configuration. The beta allows up to twice the namespace's project count in tracked branches and supports filtering the Vulnerability Report and project security dashboard by branch, updating statuses for all vulnerability types, and carrying status metadata into the default branch on merge. [Vulnerability Report](https://docs.gitlab.com/user/application_security/vulnerability_report/)

### Inspect security findings in merge request reports (19.0-update-2)

On Ultimate, open the merge request's **Reports** tab to see all pipeline security findings, license compliance results, and code quality reports. Check bot comments in the activity feed for policy violations that block merging. [Merge request reports](https://docs.gitlab.com/user/project/merge_requests/reports/)

### Export filtered vulnerability reports (19.2-update-2)

The Vulnerability Report's CSV export now includes only records that match the active report filters. [Vulnerability Report](https://docs.gitlab.com/user/application_security/vulnerability_report/)

### Configure Jira issue creation for vulnerabilities by API (18.0-update-2)

On Ultimate, use the project integrations API to configure the Jira integration to create issues from vulnerabilities. [Project integrations API](https://docs.gitlab.com/api/project_integrations/#jira-issues)

## Security review and flow delegation

### Request a merge request security review (19.2-update-2)

On Ultimate, assign the **Duo Security Review** service account as a merge request reviewer to run the beta flow. It consumes credits and posts line-level findings with severity, CWE classification, and an inline fix when available. [Security Review Flow](https://docs.gitlab.com/user/duo_agent_platform/flows/foundational_flows/security_review/)

### Delegate configuration of agentic security flows (19.2-update-2)

On Ultimate, users with the Security Manager role can configure project-level vulnerability resolution for SAST and dependency scanning, and false-positive flows for SAST and secrets. [Agentic vulnerability resolution](https://docs.gitlab.com/user/application_security/vulnerabilities/agentic_vulnerability_resolution/)
