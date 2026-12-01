# Notifications, Receivers, and Traces

## Notification API migration and transport

### Notification APIs v1

(2026-10-fluxcd-flux2-release-notes)

Use `notification.toolkit.fluxcd.io/v1` for `Event`, `Alert`, and `Provider`. When migrating from `v1beta3`, move `Alert.spec.summary` to `Alert.spec.eventMetadata.summary` and use `Provider.spec.certSecretRef` and `Provider.spec.proxySecretRef` for TLS and proxy settings previously configured through `Provider.spec.secretRef`. The migration also drops `Provider.spec.interval` and support for static Azure Event Hubs JWTs.

### Notification provider transport

(2.7.0)

Use `Provider.spec.proxySecretRef` to configure a proxy and `Provider.spec.certSecretRef` to configure mutual TLS for notifications.

## Event metadata and commit statuses

### Event metadata from resource annotations

(2.5.0)

Annotations named `event.toolkit.fluxcd.io/<key>` on a Kustomization or HelmRelease supply event metadata for notifications. An image automation marker can keep an annotation in sync with the deployed image.

```yaml
metadata:
  annotations:
    event.toolkit.fluxcd.io/image: docker.io/org/my-app:1.0.0 # {"$imagepolicy": "apps:my-app"}
```

### Git commit statuses from OCI-backed Kustomizations

(2.5.0)

The notification controller can update Git commit statuses from events emitted by Kustomizations that use an OCIRepository as their source.

### Custom Git commit status identifiers

(2.6.0)

Set `spec.commitStatusExpr` on a notification Provider to compute the Git commit status identifier with CEL. Including a cluster name from event metadata gives each cluster its own status in a shared repository.

```yaml
apiVersion: notification.toolkit.fluxcd.io/v1beta3
kind: Provider
metadata:
  name: github-status
  namespace: flux-system
spec:
  type: github
  address: https://github.com/my-gh-org/my-gh-repo
  secretRef:
    name: github-app-auth
  commitStatusExpr: "event.involvedObject.kind + '/' + event.involvedObject.name + '/' + event.metadata.clusterName"
```

### Commit status reporting from any Flux API

(2.8.0)

Annotate a Flux object such as a HelmRelease with `event.toolkit.fluxcd.io/commit` set to the commit SHA so a commit status provider can report its deployment status on that commit.

### Kustomization commit status events

(2026-10-fluxcd-flux2-release-notes)

In Flux 2.9.6, set `--feature-gates=DisableCommitStatusEvent=true` on kustomize-controller to suppress commit status events from Kustomizations.

## GitHub authentication and deployment comments

### GitHub App authentication for notifications

(2.6.0)

The `github` and `githubdispatch` notification providers can authenticate with a GitHub App to post commit statuses and trigger workflows, respectively.

### Pull and merge request comment providers

(2.8.0)

Set a notification Provider's `spec.type` to `githubpullrequestcomment`, `gitlabmergerequestcomment`, or `giteapullrequestcomment` and annotate the Flux object that emits the event with the PR or MR number. The provider updates its status comment on subsequent deployments.

```yaml
metadata:
  annotations:
    event.toolkit.fluxcd.io/change_request: "42"
```

## Event delivery providers

### Zulip notifications

(2.7.0)

Notification Providers can send Flux events to Zulip.

### New notification providers

(2026-10-fluxcd-flux2-release-notes)

Notification controller can deliver Flux events through Zoom, incident.io, and Mastodon providers.

## Receiver authentication, filtering, and ingress

### GCR Receiver Secret requirements

(2.9.0)

GCR Receivers now require the `email` and `audience` keys in the referenced Secret.

### OIDC-secured Receivers

(2.9.0)

Generic webhook Receivers can authenticate calls with an OIDC ID token presented by the caller.

### Receiver filtering with CEL

(2.5.0)

A webhook Receiver can use a CEL expression to reconcile only matching objects from its declared resources.

### Per-resource Receiver filters

(2.9.0)

Configure filters on individual Receiver resource entries to control which objects the webhook reconciles.

### Trigger Receivers from the CLI

(2.9.0)

Use `flux trigger receiver` to invoke a Receiver webhook from the CLI or CI.

### Webhook network policy

(2.9.4)

The CLI-generated `allow-webhooks` NetworkPolicy now allows ingress only to the receiver port. Use a separate policy rule for ingress to any other notification-controller port you need to expose.

## OpenTelemetry traces

### OpenTelemetry reconciliation traces

(2.7.0)

Use an `otel` notification Provider with an OTLP HTTP traces endpoint and reference it from an Alert. Events from GitRepository, HelmChart, OCIRepository, and Bucket form root spans, with related Kustomization and HelmRelease events forming child spans.

```yaml
apiVersion: notification.toolkit.fluxcd.io/v1beta3
kind: Provider
metadata:
  name: traces
  namespace: flux-system
spec:
  type: otel
  address: http://otel-collector.monitoring:4318/v1/traces
```

### Identifying reconciliation spans

(2.7.0-update-2)

The OpenTelemetry service identifier comes from the Flux Alert's name and namespace. Use that identifier to find its spans, and use Flux event metadata to filter by span attributes.
