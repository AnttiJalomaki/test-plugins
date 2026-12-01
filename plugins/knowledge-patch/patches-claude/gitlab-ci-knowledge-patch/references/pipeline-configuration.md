# Pipeline Configuration and Credentials

## Pipeline inputs and variable limits

### Index into array inputs

(19.0)

Use `[]` inside a CI/CD input expression to interpolate an individual array element. For example, `$[[ inputs.targets[0] ]]` resolves to the first value of the `targets` array. [Array indexing](https://docs.gitlab.com/ci/inputs/#access-individual-array-elements)

### Select multiple values for pipeline inputs

(19.0)

Declare an input with `type: array` and `options` to offer a multi-select dropdown when running a pipeline from the UI. The selected values are passed as one array. [Array inputs with options](https://docs.gitlab.com/ci/inputs/#array-inputs-with-options)

```yaml
spec:
  inputs:
    targets:
      type: array
      options: [staging, production]
      default: [staging]
```

### Limit pipeline variables

(2026-11-gitlab-ci-cd-release-notes)

In 19.6, administrators can cap the number of variables in a pipeline and the size of each value. SaaS limits are 1,200 variables per pipeline, 128 KiB per ordinary value, and 1 MiB per file-type value. Self-Managed and Dedicated disable these limits by default. [Pipeline variable limits](https://docs.gitlab.com/administration/cicd/limits/#limit-pipeline-variables)

## Security scanning pipeline selection

### Control security scans in merge request pipelines

(18.0)

Stable security scanning templates default to branch pipelines. Set `AST_ENABLE_MR_PIPELINES` to `"true"` in `.gitlab-ci.yml` to use merge request pipelines when a merge request is open, or set it to `"false"` to restore branch pipelines in Latest templates, which default to merge request pipelines for open merge requests.

```yaml
variables:
  AST_ENABLE_MR_PIPELINES: "true"
```

### API Discovery defaults to branch pipelines

(18.0)

`API-Discovery.gitlab-ci.yml` moves from merge request pipelines to branch pipelines by default in 18.0. The template is outside the `AST_ENABLE_MR_PIPELINES` rollout.

## Job token pushes and merge pipelines

### Push across projects with a CI/CD job token

(19.0)

A job can use `CI_JOB_TOKEN` to push to another project's repository when the target opts in to pushes from allowlisted projects, the source project is allowlisted, and the user who starts the pipeline has at least the Developer role in the target. An administrator must enable the `allow_push_to_allowlisted_projects` feature flag, which is disabled by default in 19.0. [Cross-project job token pushes](https://docs.gitlab.com/ci/jobs/ci_job_token/#allow-cross-project-git-push-requests-from-allowlisted-projects)

### Set merge train concurrency limits

(19.0)

On Premium and Ultimate for Self-Managed and Dedicated, set the parallel pipeline limit for merge trains per project or instance-wide. A limit of `1` runs merge requests one at a time against the clean target branch. [Merge train pipeline limit](https://docs.gitlab.com/administration/cicd/limits/#merge-train-parallel-pipeline-limit)

### Supply a commit SHA when merging via API in new groups

(upgrade-notes-19)

In 19.2, new groups enable `require_sha_for_merge` by default, so send a valid source commit `sha` to the merge endpoint for these groups. Existing groups retain their settings, and new groups inherit a value locked by an ancestor group or the instance, so administrators can disable the default for all new groups by setting `require_sha_for_merge` to `false` and `lock_require_sha_for_merge` to `true` through the application settings API. [Application settings API](https://docs.gitlab.com/api/settings/#available-settings)

## Runner configuration and installation

### Configure direct artifact downloads per runner

(2026-11-gitlab-ci-cd-release-notes)

In Runner 19.6, use `direct_download` in `[runners.artifact]` in place of the deprecated `FF_USE_DIRECT_DOWNLOAD` flag. Add the setting to the runner's existing entry in `config.toml`. [Direct download setting](https://gitlab.com/gitlab-org/gitlab-runner/-/work_items/39682)

```toml
[[runners]]
  [runners.artifact]
    direct_download = true
```

### Configure the Runner prepare stage timeout

(19.0)

Runner 19.0 makes the prepare stage timeout configurable in the runner configuration. [Runner configuration change](https://gitlab.com/gitlab-org/gitlab-runner/-/work_items/26583)

### Enable HTTP/2 for Runner API requests

(2026-11-gitlab-ci-cd-release-notes)

Set `allow_http2 = true` to enable HTTP/2 for Runner API requests. HTTP/2 is disabled by default. [HTTP/2 setting](https://gitlab.com/gitlab-org/gitlab-runner/-/work_items/28862)

### Install Runner on Ubuntu 26.04

(2026-11-gitlab-ci-cd-release-notes)

Runner 19.6 provides a native package for Ubuntu 26.04 (Resolute). [Ubuntu package](https://gitlab.com/gitlab-org/gitlab-runner/-/work_items/39449)

## Runner failure classifications and job requests

### Runner configuration error classifications

(18.0)

Runner 18.0 adds `ConfigurationError` and `ExitCodeInvalidConfiguration` to its build error classifications for configuration failures.

### Runner reclassifies secret resolution failures

(19.2)

Runner 19.2 stops classifying secret resolution failures as `runner_system_failure`, which affects CI/CD retry rules keyed to that failure reason. [Runner fix](https://gitlab.com/gitlab-org/gitlab-runner/-/work_items/39573)

### Distinguish source-fetch failures in retry rules

(2026-11-gitlab-ci-cd-release-notes)

Runner now classifies runner-controlled source-fetch failures separately from user script failures. Review retry rules that depend on the failure reason. [Source-fetch failure classification](https://gitlab.com/gitlab-org/gitlab-runner/-/work_items/39695)

### Runner falls back to Rails when KAS job requests fail

(19.2)

Runner 19.2 automatically requests jobs from Rails after consecutive failures requesting jobs through KAS. [Runner change](https://gitlab.com/gitlab-org/gitlab-runner/-/work_items/39389)

## Runner shell, source checkout, and image restrictions

### Use the configured shell with FF_CONCRETE

(2026-11-gitlab-ci-cd-release-notes)

Jobs with `FF_CONCRETE` enabled now use the runner's configured shell. If `shell = "sh"`, use portable shell syntax or configure Bash for jobs that use Bash-only features such as arrays or `[[ ... ]]`. [Shell behavior](https://gitlab.com/gitlab-org/gitlab-runner/-/work_items/39955)

### Keep native clones pinned to the pipeline SHA

(2026-11-gitlab-ci-cd-release-notes)

With `FF_USE_GIT_NATIVE_CLONE` enabled, merged results pipelines now clone the pipeline SHA and stay pinned to that commit when the target branch advances. [Native clone fix](https://gitlab.com/gitlab-org/gitlab-runner/-/work_items/39641)

### Runner enforces cached image restrictions

(18.0)

Runner 18.0 fixes a case where a job could use a cached image even when that use was disallowed.

## Kubernetes jobs and workspace namespaces

### Configure Kubernetes pause pods

(2026-11-gitlab-ci-cd-release-notes)

Pause pods support labels and annotations and now use the same node affinity and scheduler as job pods. Enable experimental `preemptive_mode` to request jobs only when capacity is available. [Pause pod metadata](https://gitlab.com/gitlab-org/gitlab-runner/-/work_items/39844) · [Scheduling and preemptive mode](https://gitlab.com/gitlab-org/gitlab-runner/-/work_items/39615)

### Use an unmasked proc mount with the Kubernetes executor

(2026-11-gitlab-ci-cd-release-notes)

Runner now enables user namespaces for Kubernetes jobs that use an unmasked `/proc` mount. Kubernetes requires user namespaces for these mounts. [Unmasked proc mounts](https://gitlab.com/gitlab-org/gitlab-runner/-/work_items/39399)

### Honor Kubernetes service commands with entrypoint handling enabled

(2026-11-gitlab-ci-cd-release-notes)

With `FF_KUBERNETES_HONOR_ENTRYPOINT=true`, the Kubernetes executor now honors commands configured for services. [Service command fix](https://gitlab.com/gitlab-org/gitlab-runner/-/work_items/40237)

### Share a Kubernetes namespace across workspaces

(18.0-update-2)

Set `shared_namespace` in the workspace agent configuration, for example `shared_namespace: workspaces`. The agent uses that namespace for every workspace and no longer needs elevated `ClusterRole` permissions to create namespaces. [Workspace setting](https://docs.gitlab.com/user/workspace/settings/#shared_namespace)
