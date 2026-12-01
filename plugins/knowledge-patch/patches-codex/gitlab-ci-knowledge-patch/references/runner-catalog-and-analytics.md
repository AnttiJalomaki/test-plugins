# Runner, Catalog, and Analytics

## Runner configuration and installation

### Configure direct artifact downloads per runner (2026-11-gitlab-ci-cd-release-notes)

In Runner 19.6, use `direct_download` in `[runners.artifact]` in place of the deprecated `FF_USE_DIRECT_DOWNLOAD` flag. Add the setting to the runner's existing entry in `config.toml`. [Direct download setting](https://gitlab.com/gitlab-org/gitlab-runner/-/work_items/39682)

```toml
[[runners]]
  [runners.artifact]
    direct_download = true
```

### Enable HTTP/2 for Runner API requests (2026-11-gitlab-ci-cd-release-notes)

Set `allow_http2 = true` to enable HTTP/2 for Runner API requests. HTTP/2 is disabled by default. [HTTP/2 setting](https://gitlab.com/gitlab-org/gitlab-runner/-/work_items/28862)

### Configure the Runner prepare stage timeout (19.0)

Runner 19.0 makes the prepare stage timeout configurable in the runner configuration. [Runner configuration change](https://gitlab.com/gitlab-org/gitlab-runner/-/work_items/26583)

### Install Runner on Ubuntu 26.04 (2026-11-gitlab-ci-cd-release-notes)

Runner 19.6 provides a native package for Ubuntu 26.04 (Resolute). [Ubuntu package](https://gitlab.com/gitlab-org/gitlab-runner/-/work_items/39449)

## Failure classifications and job requests

### Runner configuration error classifications (18.0)

Runner 18.0 adds `ConfigurationError` and `ExitCodeInvalidConfiguration` to its build error classifications for configuration failures.

### Runner reclassifies secret resolution failures (19.2)

Runner 19.2 stops classifying secret resolution failures as `runner_system_failure`, which affects CI/CD retry rules keyed to that failure reason. [Runner fix](https://gitlab.com/gitlab-org/gitlab-runner/-/work_items/39573)

### Distinguish source-fetch failures in retry rules (2026-11-gitlab-ci-cd-release-notes)

Runner now classifies runner-controlled source-fetch failures separately from user script failures. Review retry rules that depend on the failure reason. [Source-fetch failure classification](https://gitlab.com/gitlab-org/gitlab-runner/-/work_items/39695)

### Runner falls back to Rails when KAS job requests fail (19.2)

Runner 19.2 automatically requests jobs from Rails after consecutive failures requesting jobs through KAS. [Runner change](https://gitlab.com/gitlab-org/gitlab-runner/-/work_items/39389)

## Image, shell, and clone behavior

### Runner enforces cached image restrictions (18.0)

Runner 18.0 fixes a case where a job could use a cached image even when that use was disallowed.

### Use the configured shell with FF_CONCRETE (2026-11-gitlab-ci-cd-release-notes)

Jobs with `FF_CONCRETE` enabled now use the runner's configured shell. If `shell = "sh"`, use portable shell syntax or configure Bash for jobs that use Bash-only features such as arrays or `[[ ... ]]`. [Shell behavior](https://gitlab.com/gitlab-org/gitlab-runner/-/work_items/39955)

### Keep native clones pinned to the pipeline SHA (2026-11-gitlab-ci-cd-release-notes)

With `FF_USE_GIT_NATIVE_CLONE` enabled, merged results pipelines now clone the pipeline SHA and stay pinned to that commit when the target branch advances. [Native clone fix](https://gitlab.com/gitlab-org/gitlab-runner/-/work_items/39641)

## Kubernetes executor behavior

### Configure Kubernetes pause pods (2026-11-gitlab-ci-cd-release-notes)

Pause pods support labels and annotations and now use the same node affinity and scheduler as job pods. Enable experimental `preemptive_mode` to request jobs only when capacity is available. [Pause pod metadata](https://gitlab.com/gitlab-org/gitlab-runner/-/work_items/39844) · [Scheduling and preemptive mode](https://gitlab.com/gitlab-org/gitlab-runner/-/work_items/39615)

### Use an unmasked proc mount with the Kubernetes executor (2026-11-gitlab-ci-cd-release-notes)

Runner now enables user namespaces for Kubernetes jobs that use an unmasked `/proc` mount. Kubernetes requires user namespaces for these mounts. [Unmasked proc mounts](https://gitlab.com/gitlab-org/gitlab-runner/-/work_items/39399)

### Honor Kubernetes service commands with entrypoint handling enabled (2026-11-gitlab-ci-cd-release-notes)

With `FF_KUBERNETES_HONOR_ENTRYPOINT=true`, the Kubernetes executor now honors commands configured for services. [Service command fix](https://gitlab.com/gitlab-org/gitlab-runner/-/work_items/40237)

## Dedicated hosted runners

### Manage Dedicated hosted runners in Switchboard (19.2-update-2)

Hosted runners are generally available on Ultimate Dedicated and are created and managed in Switchboard. They run jobs in ephemeral single-tenant Linux x86-64 or Arm64 VMs in the instance's AWS region, connect through outbound PrivateLink, and report usage in the Credits dashboard. [Dedicated hosted runners](https://docs.gitlab.com/administration/dedicated/hosted_runners)

## Component adoption and job telemetry

### Inspect CI/CD Catalog component usage by project (19.0)

On Ultimate, the component usage details on a catalog resource page show which projects use each component and which version each project uses. Projects on older versions appear first. Available on GitLab.com, Self-Managed, and Dedicated. [Component usage details](https://docs.gitlab.com/ci/components/#view-component-usage-details)

### Export Runner job telemetry through OTLP (19.0-update-2)

Runner 19.0 adds an OTLP export client and a `job_execution` span for job tracing. [Runner instrumentation](https://gitlab.com/gitlab-org/gitlab-runner/-/work_items/39231)

### Redesigned project CI/CD analytics on Dedicated (18.0)

The redesigned project CI/CD analytics view is in limited availability on Dedicated across all tiers. It shows pipeline performance trends and reliability metrics in the project UI.

## Credits and product usage analytics

### Audit credit usage across products and billing months (19.0-update-2)

In the Credits dashboard beta, filter by product and date or navigate to prior billing months. Per-user attribution includes service accounts, and the dashboard also shows non-billable activity such as Secrets Manager open beta events. [Credits dashboard](https://docs.gitlab.com/subscriptions/gitlab_credits/#gitlab-credits-dashboard)

### Event-level product usage collection (18.0-update-2)

Self-Managed and Dedicated enable event-level product usage collection in 18.0. Administrators can adjust data sharing in event data settings. [Event data settings](https://docs.gitlab.com/administration/settings/event_data/)
