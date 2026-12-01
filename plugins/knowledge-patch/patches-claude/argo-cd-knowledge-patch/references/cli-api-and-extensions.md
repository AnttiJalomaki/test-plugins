# CLI, API, and Extensions

## CLI compatibility and plugins

### Source-integrity CLI migration

*Attribution: `2026-11-argoproj-argo-cd-release-notes-2`.*

`argocd proj list` shows `SOURCE-INTEGRITY` in place of `SIGNATURE-KEYS`. Using `--signature-keys` emits a deprecation warning. [Project output #28920](https://github.com/argoproj/argo-cd/pull/28920) · [Flag warning #28941](https://github.com/argoproj/argo-cd/pull/28941)

### Application deletion output

*Attribution: `2026-11-argoproj-argo-cd-release-notes-1`.*

Argo CD 3.4.13 and 3.5.7 print the Application deletion message only in text output, keeping structured output parseable. [Release notes](https://github.com/argoproj/argo-cd/releases/tag/v3.5.7)

### CLI plugins

*Attribution: `3.1.0`.*

The Argo CD CLI can run plugins as subcommands. Put an executable named `argocd-report` on `PATH` and invoke it with `argocd report`.

### Redis compression CLI flag

*Attribution: `3.0.0`.*

Use the global `--redis-compress` flag to match the cache compression used by the controller. For a cache using gzip, run `argocd --core --redis-compress gzip app resources storefront`.

### Status-free administrative exports

*Attribution: `2026-11-argoproj-argo-cd-release-notes-2`.*

`argocd admin export` can omit resource `status` fields from the exported state. [Change #29219](https://github.com/argoproj/argo-cd/pull/29219)

## Inspecting Applications and permissions

### Server-side diff from the CLI

*Attribution: `3.2.0`.*

`argocd app diff` supports server-side diff, so CLI comparisons can use Kubernetes server-side dry runs. [Change #23978](https://github.com/argoproj/argo-cd/pull/23978)

### Retrieving one managed resource

*Attribution: `3.2.0`.*

Use `argocd app get-resource` to retrieve a single resource managed by an Application. [Change #23609](https://github.com/argoproj/argo-cd/pull/23609)

### Checking write-repository RBAC

*Attribution: `2026-11-argoproj-argo-cd-release-notes-2`.*

The `argocd admin settings rbac can` command now accepts the `write-repositories` resource, so you can test policies for write repository access. [Change #30550](https://github.com/argoproj/argo-cd/pull/30550)

## CLI authentication and proxy connections

### Password input for CLI commands

*Attribution: `3.2.0`.*

The CLI can read an Argo CD password from standard input. For interactive hashing, run `argocd account bcrypt` without `--password` to get a password prompt. [Changes #23520](https://github.com/argoproj/argo-cd/pull/23520) and [#23906](https://github.com/argoproj/argo-cd/pull/23906)

### Configurable CLI SSO host

*Attribution: `3.2.0`.*

Use `--sso-host` on `argocd login --sso` to configure the host for the local OAuth2 callback. [Change #22784](https://github.com/argoproj/argo-cd/pull/22784)

```sh
argocd login argocd.example.com --sso --sso-host localhost
```

### Client certificates across CLI requests

*Attribution: `2026-11-argoproj-argo-cd-release-notes-2`.*

When you supply a client certificate to `argocd login`, the CLI persists and reuses it for later requests. [Change #29781](https://github.com/argoproj/argo-cd/pull/29781)

### Headers on CLI token refresh

*Attribution: `2026-11-argoproj-argo-cd-release-notes-1`.*

The Argo CD CLI in 3.4.13 and 3.5.7 sends the values supplied through `--header` when refreshing an expired auth token. [Release notes](https://github.com/argoproj/argo-cd/releases/tag/v3.5.7)

### Proxy environment for CLI gRPC-Web

*Attribution: `2026-11-argoproj-argo-cd-release-notes-1`.*

The Argo CD CLI honors `HTTP_PROXY`, `HTTPS_PROXY`, and `NO_PROXY` for gRPC-Web connections in 3.3.19, 3.4.13, and 3.5.7. [Release notes](https://github.com/argoproj/argo-cd/releases/tag/v3.5.7)

```sh
HTTPS_PROXY=http://proxy.example.com:3128 argocd --grpc-web app list
```

### Cluster registration through a proxy

*Attribution: `2026-11-argoproj-argo-cd-release-notes-2`.*

Use `--server-proxy-url` on `argocd cluster add` to set the proxy URL for a managed cluster's API server. [Change #28134](https://github.com/argoproj/argo-cd/pull/28134)

```sh
argocd cluster add staging --server-proxy-url http://proxy.example.com:3128
```

## API response and routing behavior

### Event-listing API response type

*Attribution: `3.5.0`.*

The event-listing APIs now return Argo CD's typed `EventList`. Generated clients need to account for the response type change. [Change #26322](https://github.com/argoproj/argo-cd/pull/26322)

### Kubernetes event counts and timestamps

*Attribution: `2026-10-argoproj-argo-cd-release-notes`.*

The Argo CD API server in 3.5.5 populates counts and timestamps for events from `events.k8s.io`. [Release notes](https://github.com/argoproj/argo-cd/releases/tag/v3.5.5)

### Cluster configuration hash

*Attribution: `2026-11-argoproj-argo-cd-release-notes-2`.*

The Cluster API includes a `configHash` field that clients can use to detect configuration changes. [Change #27657](https://github.com/argoproj/argo-cd/pull/27657)

### Manifest generation interruption status

*Attribution: `2026-11-argoproj-argo-cd-release-notes-1`.*

In Argo CD 3.5.7, the API server preserves the gRPC status code when manifest generation is interrupted, so clients can handle the interruption by status code. [Release notes](https://github.com/argoproj/argo-cd/releases/tag/v3.5.7)

### Escaped URLs in write-repository routes

*Attribution: `2026-10-argoproj-argo-cd-release-notes`.*

Argo CD 3.3.16 and 3.5.5 correct routing for escaped URLs on the write-repository and write-repository credential endpoints. [Release notes](https://github.com/argoproj/argo-cd/releases/tag/v3.5.5)

### API response caching

*Attribution: `2026-11-argoproj-argo-cd-release-notes-3`.*

The API server adds no-cache headers to API responses in 3.4.15, 3.5.9, and 3.6.3. [3.6.3 release notes](https://github.com/argoproj/argo-cd/releases/tag/v3.6.3)

## Extensions and web UI integration

### React 19 for UI extensions

*Attribution: `3.5.0`.*

The web UI moves to React 19, which changes the runtime that Argo CD UI extensions load into. [Change #27091](https://github.com/argoproj/argo-cd/pull/27091)

### Authenticated user identity for extensions

*Attribution: `3.2.0`.*

The API server forwards the authenticated user ID in a request header to proxy extensions. Extension backends can use that identity to associate requests with Argo CD users. [Change #24356](https://github.com/argoproj/argo-cd/pull/24356)

### Disabling Swagger UI

*Attribution: `2026-11-argoproj-argo-cd-release-notes-2`.*

The Argo CD server provides an option to disable its Swagger UI endpoint. [Change #28717](https://github.com/argoproj/argo-cd/pull/28717)

### Web UI subpaths

*Attribution: `2026-11-argoproj-argo-cd-release-notes-2`.*

Argo CD 3.6.1 restores `--rootpath` and `--basehref` handling in the web UI for installations served under a URL prefix. [Change #30768](https://github.com/argoproj/argo-cd/pull/30768)
