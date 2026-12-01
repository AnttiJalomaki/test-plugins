# Providers and operations

## Docker, Swarm, and label-based backends

### Docker and Swarm endpoint authentication

*Attribution: 3.2.0.*

The Docker and Swarm providers can use HTTP Basic authentication when connecting to a remote Docker API endpoint.

### Docker and Swarm API negotiation

*Attribution: 3.7.0.*

The Docker and Swarm providers negotiate the Docker API version with the daemon. [Docker](https://github.com/traefik/traefik/pull/12256) · [Docker and Swarm](https://github.com/traefik/traefik/pull/12262)

### Docker discovery of non-running containers

*Attribution: 3.6.0.*

The Docker provider can include non-running containers in service discovery. [Docker discovery](https://github.com/traefik/traefik/pull/10645)

### Backend URLs from labels

*Attribution: 3.4.0.*

The Docker, Swarm, ECS, Consul Catalog, and Nomad providers accept explicit backend URLs in labels. For example, set `traefik.http.services.reports.loadbalancer.server.url=http://reports.internal:8080`.

### ECS IPv6 backends

*Attribution: 3.6.0.*

The ECS provider supports routing to backends with IPv6 addresses. [ECS IPv6 support](https://github.com/traefik/traefik/pull/12179)

## Configuration discovery and update controls

### Nomad service watching

*Attribution: 3.2.0.*

Set `providers.nomad.watch: true` to watch Nomad for service changes.

### HTTP provider Host header

*Attribution: 3.3.0.*

Set `providers.http.headers.Host: config.example.com` to select the upstream virtual host when the HTTP provider fetches its configuration.

### HTTP provider response limit

*Attribution: 3.7.0.*

Set `providers.http.maxResponseBodySize` to bound the response body fetched from the HTTP configuration provider. [HTTP provider limit](https://github.com/traefik/traefik/pull/12788)

### Redis configuration updates

*Attribution: 3.7.11.*

Enable Redis keyspace notifications when using Redis as a configuration provider so it can detect changes. [Redis notification requirement](https://github.com/traefik/traefik/pull/13691)

### File provider configuration errors

*Attribution: releases.*

Starting in 3.7.12, file provider configuration errors identify the file that produced the error. [Filename in errors](https://github.com/traefik/traefik/pull/13527)

## Knative workloads

### Experimental Knative provider

*Attribution: 3.6.0.*

Enable `experimental.knative` and configure `providers.knative` to discover and route traffic to Knative Serving workloads as they scale. Set `namespaces` to limit discovery to specific namespaces. [Knative provider](https://doc.traefik.io/traefik/v3.6/reference/install-configuration/providers/kubernetes/knative/)

```yaml
experimental:
  knative: true
providers:
  knative:
    namespaces: [serverless-apps]
```

### Knative compatibility

*Attribution: 3.7.0.*

The Knative provider supports Knative Serving v1.20.0. [Knative support](https://github.com/traefik/traefik/pull/12441)

## Plugin configuration and runtime

### Startup on plugin failure

*Attribution: 3.3.0.*

Set `experimental.abortOnPluginFailure: true` to fail startup if a configured plugin fails to load.

### Plugin manifest unsafe support

*Attribution: 3.5.0.*

A Go plugin can opt in to Yaegi support for the `unsafe` package through its plugin manifest. [Plugin manifest change](https://github.com/traefik/traefik/pull/11589)

### Go plugin syscall support

*Attribution: 3.6.0.*

Go plugins can use the `syscall` package. [Plugin syscall support](https://github.com/traefik/traefik/pull/11939)

### Kubernetes ConfigMap references in plugins

*Attribution: 2026-11-traefik-traefik-release-notes.*

The CRD provider resolves `urn:k8s:configmap:` references in plugin configuration. Use them to source plugin configuration values from a ConfigMap. [Plugin ConfigMap references](https://github.com/traefik/traefik/pull/14118)

### Experimental Yaegi v2 plugin runtime

*Attribution: 2026-11-traefik-traefik-release-notes.*

Version 3.8 makes Yaegi v2 available as an experimental plugin runtime. Its configuration includes `fileMapping` and `mounts` settings. [Yaegi v2](https://github.com/traefik/traefik/pull/14276) · [Runtime settings](https://github.com/traefik/traefik/pull/14303)

## Proxy mode and WebSocket compatibility

### Experimental FastProxy

*Attribution: 3.2.0.*

Set `experimental.fastProxy.enabled: true` to opt in to the FastProxy mode for HTTP proxying.

### Invalid backend status codes in FastProxy

*Attribution: 3.7.11.*

FastProxy now rejects backend responses with out-of-range HTTP status codes. [Backend status validation](https://github.com/traefik/traefik/pull/13635)

### WebSocket upgrade workaround

*Attribution: 3.3.0.*

Set `GODEBUG=http2xconnect=0` in the proxy process environment to work around the WebSocket upgrade issue in this release.

### WebSocket upgrades on h2c backends

*Attribution: 3.7.0.*

Version 3.7.6 fixes WebSocket upgrades when the backend server URL uses the `h2c` scheme. [h2c upgrades](https://github.com/traefik/traefik/pull/12967)

## Socket activation

### systemd socket activation

*Attribution: 3.1.0.*

A systemd socket unit can open a TCP listener and pass it to the proxy at activation time, allowing an entry point to use the inherited socket.

### UDP systemd socket activation

*Attribution: 3.4.0.*

A systemd socket unit can pass a UDP listener to a UDP entry point. For example, pair `ListenDatagram=5353` with an entry point address of `:5353/udp`.

## Diagnostics, API, and dashboard

### Support dump API

*Attribution: 3.3.0.*

Request `GET /api/support-dump` to download a diagnostic archive for the running instance.

### API and dashboard base path

*Attribution: 3.3.0.*

Set the static option `api.basePath: /proxy` to serve the API and dashboard under `/proxy/api` and `/proxy/dashboard/`. Include those prefixes in the router rule when exposing `api@internal`.

### Automatic dashboard theme

*Attribution: 3.4.0.*

The dashboard now defaults to its `auto` theme, which follows the client’s light or dark preference.

### Certificate dashboard

*Attribution: 3.7.0.*

Open **Certificates** in the dashboard to inspect in-use certificates, covered domains, expiration, and associated HTTP and TCP routers. [Certificate view](https://github.com/traefik/traefik/pull/12628)
