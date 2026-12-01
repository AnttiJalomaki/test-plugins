# ApplicationSets and Generators

## Generator templates and inputs

### Pull request generator values

*Attribution: `3.0.0`.*

An ApplicationSet pull request generator can supply custom `values` to its Application template.

```yaml
spec:
  goTemplate: true
  generators:
    - pullRequest:
        github:
          owner: my-org
          repo: storefront
        values:
          channel: preview
  template:
    metadata:
      labels:
        channel: '{{ .values.channel }}'
```

### Evaluating template strings in ApplicationSets

*Attribution: `2026-11-argoproj-argo-cd-release-notes-2`.*

ApplicationSets with Go templating enabled support the `tpl` function, which evaluates a string as a Go template. [Change #26614](https://github.com/argoproj/argo-cd/pull/26614)

### Repository IDs in ApplicationSet templates

*Attribution: `3.1.0`.*

ApplicationSet generators can expose a repository's ID as `repository_id`. With Go templating enabled, use `{{ .repository_id }}` where a generated Application needs the ID.

### Reserved cluster annotations in ApplicationSets

*Attribution: `2026-11-argoproj-argo-cd-release-notes-1`.*

Argo CD 3.3.19, 3.4.13, and 3.5.7 exclude reserved cluster annotations from ApplicationSet generator parameters. Use non-reserved annotations for values consumed by ApplicationSet templates. [Release notes](https://github.com/argoproj/argo-cd/releases/tag/v3.5.7)

## Repository and registry selection

### Git file generator exclusions

*Attribution: `3.1.0`.*

An ApplicationSet Git file generator can exclude files that match an include pattern. Mark the exclusion with `exclude: true`.

```yaml
spec:
  generators:
    - git:
        repoURL: https://git.example.com/platform/configs.git
        revision: HEAD
        files:
          - path: "clusters/*/config.json"
          - path: "clusters/sandbox/config.json"
            exclude: true
```

### Archived repository filtering

*Attribution: `3.5.0`.*

The ApplicationSet SCM provider generator can filter repositories by archive status so an archived repository can be excluded from generation. [Change #21505](https://github.com/argoproj/argo-cd/pull/21505)

### ApplicationSet OCI generator

*Attribution: `2026-11-argoproj-argo-cd-release-notes-2`.*

ApplicationSets can generate Applications from an OCI registry. The generator supports GitHub Container Registry webhooks. [Generator #26121](https://github.com/argoproj/argo-cd/pull/26121) · [Webhook support #30548](https://github.com/argoproj/argo-cd/pull/30548)

## Pull request selection and repository lookup

### Pull request title filters

*Attribution: `3.2.0`.*

The ApplicationSet pull request generator can select pull requests by title. Use a title filter to control which pull requests get preview Applications. [Change #23569](https://github.com/argoproj/argo-cd/pull/23569)

### Gitea pull request label filters

*Attribution: `3.1.0`.*

Set `labels: [preview]` under `pullRequest.gitea` to generate Applications from pull requests with the `preview` label.

### Bitbucket Cloud pull request target branch

*Attribution: `3.1.0`.*

The Bitbucket Cloud pull request generator supplies the destination branch of each pull request. Reference it as `{{ .target_branch }}` in an ApplicationSet with Go templating enabled.

### GitLab pull request generators configured by project path

*Attribution: `2026-11-argoproj-argo-cd-release-notes-1`.*

ApplicationSet GitLab pull request generators refresh when configured with the GitLab project path in 3.3.19, 3.4.13, and 3.5.7. [Release notes](https://github.com/argoproj/argo-cd/releases/tag/v3.5.7)

### Missing repositories in the pull request generator

*Attribution: `3.2.0`.*

A repository-not-found response can yield zero generated Applications for that repository. An ApplicationSet that allows deletions can then remove its previously generated Applications for that repository. [Change #23447](https://github.com/argoproj/argo-cd/pull/23447)

## Progressive Sync and Application lifecycle

### Ordered deletion with Progressive Sync

*Attribution: `3.2.0`.*

ApplicationSets using Progressive Sync can delete generated Applications in order. Use ordered deletion when Applications have teardown dependencies. [Change #23465](https://github.com/argoproj/argo-cd/pull/23465)

### Progressive Sync reconciliation and conditions

*Attribution: `2026-11-argoproj-argo-cd-release-notes-2`.*

Progressive Sync annotates Applications to request reconciliation before proceeding. ApplicationSet condition reasons and messages surface why a progressive sync is in its current state. [Reconciliation #27467](https://github.com/argoproj/argo-cd/pull/27467) · [Conditions #27820](https://github.com/argoproj/argo-cd/pull/27820)

### ApplicationSet teardown finalizer

*Attribution: `2026-11-argoproj-argo-cd-release-notes-2`.*

The ApplicationSet controller keeps the parent finalizer while child Applications are still terminating. [Change #28999](https://github.com/argoproj/argo-cd/pull/28999)

### ApplicationSet creation after a missing patch target

*Attribution: `3.4.6`.*

If the Kubernetes API returns `NotFound` when the ApplicationSet controller patches a generated Application, the controller falls back to creating that Application.

### ApplicationSet refresh annotation updates

*Attribution: `2026-11-argoproj-argo-cd-release-notes-2`.*

In 3.5.8, the ApplicationSet controller updates the refresh annotation with a targeted patch, preserving concurrent edits to other fields. [Change #31028](https://github.com/argoproj/argo-cd/pull/31028)

## Namespaces, status, UI, and controller options

### ApplicationSets and Applications in other namespaces

*Attribution: `3.5.0`.*

ApplicationSets outside the Argo CD namespace are stable. Use `--appset-namespace` with `argocd appset` to select the ApplicationSet namespace. The `--app-namespace` flag also reaches more `argocd app` subcommands. [Stability #27417](https://github.com/argoproj/argo-cd/pull/27417), [ApplicationSets #27022](https://github.com/argoproj/argo-cd/pull/27022), [Applications #27942](https://github.com/argoproj/argo-cd/pull/27942)

```sh
argocd appset get storefront --appset-namespace team-a
```

### ApplicationSet resource counts

*Attribution: `3.2.0`.*

Read `status.resourcesCount` for the total resource count when the status resource list is capped. This release also changes the default limit on that list. [Changes #24698](https://github.com/argoproj/argo-cd/pull/24698) and [#24711](https://github.com/argoproj/argo-cd/pull/24711)

```sh
kubectl -n argocd get applicationset storefront -o jsonpath='{.status.resourcesCount}'
```

### ApplicationSet UI

*Attribution: `3.5.0`.*

Use the ApplicationSet UI's **Preview Apps** tab to inspect generated Applications. The Application resource tree can also show the owning ApplicationSet. [ApplicationSet UI #26666](https://github.com/argoproj/argo-cd/pull/26666), [Preview #27799](https://github.com/argoproj/argo-cd/pull/27799), [Resource tree #26601](https://github.com/argoproj/argo-cd/pull/26601)

### ApplicationSet proxy flag

*Attribution: `3.5.0`.*

The ApplicationSet controller exposes its proxy URL as a native `--proxy-url` flag. [Change #27788](https://github.com/argoproj/argo-cd/pull/27788)

### ApplicationSet queue rate limits

*Attribution: `2026-11-argoproj-argo-cd-release-notes-2`.*

The ApplicationSet controller exposes workqueue rate-limiter flags for configuring its reconciliation queue. [Change #28286](https://github.com/argoproj/argo-cd/pull/28286)

### ApplicationSet controller profiling

*Attribution: `3.2.0`.*

The ApplicationSet controller supports pprof endpoints for collecting runtime profiles. [Change #25051](https://github.com/argoproj/argo-cd/pull/25051)
