# Pipeline Configuration

## Inputs and pipeline variable limits

### Select multiple values for pipeline inputs (19.0)

Declare an input with `type: array` and `options` to offer a multi-select dropdown when running a pipeline from the UI. The selected values are passed as one array. [Array inputs with options](https://docs.gitlab.com/ci/inputs/#array-inputs-with-options)

```yaml
spec:
  inputs:
    targets:
      type: array
      options: [staging, production]
      default: [staging]
```

### Index into array inputs (19.0)

Use `[]` inside a CI/CD input expression to interpolate an individual array element. For example, `$[[ inputs.targets[0] ]]` resolves to the first value of the `targets` array. [Array indexing](https://docs.gitlab.com/ci/inputs/#access-individual-array-elements)

### Limit pipeline variables (2026-11-gitlab-ci-cd-release-notes)

In 19.6, administrators can cap the number of variables in a pipeline and the size of each value. SaaS limits are 1,200 variables per pipeline, 128 KiB per ordinary value, and 1 MiB per file-type value. Self-Managed and Dedicated disable these limits by default. [Pipeline variable limits](https://docs.gitlab.com/administration/cicd/limits/#limit-pipeline-variables)

## Security pipeline sources and policy schedules

### Control security scans in merge request pipelines (18.0)

Stable security scanning templates default to branch pipelines. Set `AST_ENABLE_MR_PIPELINES` to `"true"` in `.gitlab-ci.yml` to use merge request pipelines when a merge request is open, or set it to `"false"` to restore branch pipelines in Latest templates, which default to merge request pipelines for open merge requests.

```yaml
variables:
  AST_ENABLE_MR_PIPELINES: "true"
```

### API Discovery defaults to branch pipelines (18.0)

`API-Discovery.gitlab-ci.yml` moves from merge request pipelines to branch pipelines by default in 18.0. The template is outside the `AST_ENABLE_MR_PIPELINES` rollout.

### Schedule pipelines through security policies (19.2)

Define the schedule in a security policy project to run a separate pipeline in each project in scope, independently of commits. Configure the cadence, time zone, and target branch centrally, and spread runs across a time window if needed.

## Merge trains and merge request settings

### Set merge train concurrency limits (19.0)

On Premium and Ultimate for Self-Managed and Dedicated, set the parallel pipeline limit for merge trains per project or instance-wide. A limit of `1` runs merge requests one at a time against the clean target branch. [Merge train pipeline limit](https://docs.gitlab.com/administration/cicd/limits/#merge-train-parallel-pipeline-limit)

### Supply a commit SHA when merging via API in new groups

In 19.2, new groups enable `require_sha_for_merge` by default, so send a valid source commit `sha` to the merge endpoint for these groups. Existing groups retain their settings, and new groups inherit a value locked by an ancestor group or the instance, so administrators can disable the default for all new groups by setting `require_sha_for_merge` to `false` and `lock_require_sha_for_merge` to `true` through the application settings API. [Application settings API](https://docs.gitlab.com/api/settings/#available-settings)

### Rebase automatically at merge time (19.2-update-2)

For semi-linear or fast-forward merges, select **Enable automatic rebase prior to merge** in the project's merge request settings to rebase the source branch onto the target as part of merging. Leave it off when you need to preserve GPG signatures on individual commits. [Automatic rebase](https://docs.gitlab.com/user/project/merge_requests/methods/#automatic-rebase-before-merge)

### Template default merge request titles (19.0-update-2)

Set a project title template using placeholders for the source and target branches, first commit subject, linked issue ID and title, or human-readable source branch name. For example, `Resolve %{issue_id} "%{issue_title}"` can produce `Resolve 123 "Fix login bug"`. Users can edit the generated title before creation. [Title templates](https://docs.gitlab.com/user/project/merge_requests/title_templates/)

## Workspace agent configuration

### Share a Kubernetes namespace across workspaces (18.0-update-2)

Set `shared_namespace` in the workspace agent configuration, for example `shared_namespace: workspaces`. The agent uses that namespace for every workspace and no longer needs elevated `ClusterRole` permissions to create namespaces. [Workspace setting](https://docs.gitlab.com/user/workspace/settings/#shared_namespace)
