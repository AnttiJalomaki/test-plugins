# Providers and operations

## Container and service discovery

### Docker and Swarm endpoint authentication (batch 3.2.0)

The Docker and Swarm providers can use HTTP Basic authentication when connecting to a remote Docker API endpoint.

### Docker and Swarm API negotiation (batch 3.7.0)

The Docker and Swarm providers negotiate the Docker API version with the daemon. [Docker](https://github.com/traefik/traefik/pull/12256) · [Docker and Swarm](https://github.com/traefik/traefik/pull/12262)

### Docker discovery of non-running containers (batch 3.6.0)

The Docker provider can include non-running containers in service discovery. [Docker discovery](https://github.com/traefik/traefik/pull/10645)

### ECS IPv6 backends (batch 3.6.0)

The ECS provider supports routing to backends with IPv6 addresses. [ECS IPv6 support](https://github.com/traefik/traefik/pull/12179)

### Backend URLs from labels (batch 3.4.0)

The Docker, Swarm, ECS, Consul Catalog, and Nomad providers accept explicit backend URLs in labels. For example, set `traefik.http.services.reports.loadbalancer.server.url=http://reports.internal:8080`.

### Nomad service watching (batch 3.2.0)

Set `providers.nomad.watch: true` to watch Nomad for service changes.

## Configuration providers

### HTTP provider Host header (batch 3.3.0)

Set `providers.http.headers.Host: config.example.com` to select the upstream virtual host when the HTTP provider fetches its configuration.

### HTTP provider response limit (batch 3.7.0)

Set `providers.http.maxResponseBodySize` to bound the response body fetched from the HTTP configuration provider. [HTTP provider limit](https://github.com/traefik/traefik/pull/12788)

### Redis configuration updates (batch 3.7.11)

Enable Redis keyspace notifications when using Redis as a configuration provider so it can detect changes. [Redis notification requirement](https://github.com/traefik/traefik/pull/13691)

### File provider configuration errors (release notes)

Starting in 3.7.12, file provider configuration errors identify the file that produced the error. [Filename in errors](https://github.com/traefik/traefik/pull/13527)

## Knative workloads

### Experimental Knative provider (batch 3.6.0)

Enable `experimental.knative` and configure `providers.knative` to discover and route traffic to Knative Serving workloads as they scale. Set `namespaces` to limit discovery to specific namespaces. [Knative provider](https://doc.traefik.io/traefik/v3.6/reference/install-configuration/providers/kubernetes/knative/)

```yaml
experimental:
  knative: true
providers:
  knative:
    namespaces: [serverless-apps]
```

### Knative compatibility (batch 3.7.0)

The Knative provider supports Knative Serving v1.20.0. [Knative support](https://github.com/traefik/traefik/pull/12441)

## Plugin startup and runtimes

### Startup on plugin failure (batch 3.3.0)

Set `experimental.abortOnPluginFailure: true` to fail startup if a configured plugin fails to load.

### Plugin manifest unsafe support (batch 3.5.0)

A Go plugin can opt in to Yaegi support for the `unsafe` package through its plugin manifest. [Plugin manifest change](https://github.com/traefik/traefik/pull/11589)

### Go plugin syscall support (batch 3.6.0)

Go plugins can use the `syscall` package. [Plugin syscall support](https://github.com/traefik/traefik/pull/11939)

### Experimental Yaegi v2 plugin runtime (November release notes[^november])

Version 3.8 makes Yaegi v2 available as an experimental plugin runtime. Its configuration includes `fileMapping` and `mounts` settings. [Yaegi v2](https://github.com/traefik/traefik/pull/14276) · [Runtime settings](https://github.com/traefik/traefik/pull/14303)

## Inherited sockets

### systemd socket activation (batch 3.1.0)

A systemd socket unit can open a TCP listener and pass it to the proxy at activation time, allowing an entry point to use the inherited socket.

### UDP systemd socket activation (batch 3.4.0)

A systemd socket unit can pass a UDP listener to a UDP entry point. For example, pair `ListenDatagram=5353` with an entry point address of `:5353/udp`.

## Entry point limits and protocol settings

### Entry point request-header limit (batch 3.2.0)

Set `entryPoints.<name>.http.maxHeaderBytes` to cap request headers in bytes for an entry point, for example `--entrypoints.web.http.maxheaderbytes=32768`.

### Request header value limits (October release notes[^october])

Traefik 2.11.61 and 3.7.17 add an entry point setting that limits the number of request header values independently of the existing byte limit. [Entry point option](https://github.com/traefik/traefik/pull/14111) · [v2.11 migration](https://doc.traefik.io/traefik/v2.11/migration/v2/#v21161) · [v3.7 migration](https://doc.traefik.io/traefik/v3.7/migrate/v3/#v3717)

### HTTP/3 timeouts and request header limit (batch 2.11.56; release notes)

In 2.11.56 and 3.7.12, the entry point's read timeout, idle timeout, and maximum request header size apply to HTTP/3 connections.

[HTTP/3 limits](https://github.com/traefik/traefik/pull/13717)

### Request header aliases (batch 2.11.56; release notes)

In 2.11.56 and 3.7.12, an option lets you configure how each entry point handles aliasing request header names.

[Entry point option](https://github.com/traefik/traefik/pull/13720)

### Global request header aliasing default (October release notes[^october])

In 3.7.17, a global `aliasHeadersStrategy` default can supply the strategy for entry points that omit their own. [Global default](https://github.com/traefik/traefik/pull/13919)

### HTTP/2 HPACK table sizes (batch 3.6.0)

HTTP/2 exposes options to configure HPACK header compression table sizes. [HPACK configuration](https://github.com/traefik/traefik/pull/12050)

### Per-router responding timeouts (November release notes[^november])

Version 3.8 can apply distinct responding timeouts to routers sharing the same entry point. The change includes support for Docker, Kubernetes Ingress, Kubernetes CRD, and Gateway API configurations. [Per-router timeouts](https://github.com/traefik/traefik/pull/13537)

## Proxy mode and WebSocket compatibility

### Experimental FastProxy (batch 3.2.0)

Set `experimental.fastProxy.enabled: true` to opt in to the FastProxy mode for HTTP proxying.

### Invalid backend status codes in FastProxy (batch 3.7.11)

FastProxy now rejects backend responses with out-of-range HTTP status codes. [Backend status validation](https://github.com/traefik/traefik/pull/13635)

### WebSocket upgrade workaround (batch 3.3.0)

Set `GODEBUG=http2xconnect=0` in the proxy process environment to work around the WebSocket upgrade issue in this release.

### WebSocket upgrades on h2c backends (batch 3.7.0)

Version 3.7.6 fixes WebSocket upgrades when the backend server URL uses the `h2c` scheme. [h2c upgrades](https://github.com/traefik/traefik/pull/12967)

[^october]: Source batch: 2026-10-traefik-traefik-release-notes.

[^november]: Source batch: 2026-11-traefik-traefik-release-notes.
