# Server, Operator, and Observability

Load this reference for the topics below. Release-specific behavior is attributed beside the guidance.

## Environment variables and configuration sources

### Literal environment variable values

Attribution: `quarkus-distribution` — Literal environment variable values.

`KCRAW_` preserves literal `$` characters in environment variable values, including `$$` and `${…}`, while keeping normal configuration key mapping and precedence. Defining both `KC_` and `KCRAW_` for the same key causes startup to fail.

```bash
export KCRAW_DB_PASSWORD='my$$pa${vault}word'
```

### Explicit mapping for environment variable keys

Attribution: `quarkus-distribution` — Explicit mapping for environment variable keys.

Environment variable underscores normally map to hyphens, and underscores in a logging category map to dots. Pair `KC_<name>` with `KCKEY_<name>` to set the exact key when it contains an underscore or another character that automatic mapping would change.

```bash
export KC_CLASS_LOG_LEVEL=debug
export KCKEY_CLASS_LOG_LEVEL=log-level-package.class_name
```

### Plaintext persistence of build options

Attribution: `quarkus-distribution` — Plaintext persistence of build options.

`kc.sh build` persists build options in plaintext even when they came from the Java KeyStore configuration source. Supply secrets such as `db-password` through runtime options.

### System variable allowlist for realm configuration

Attribution: `quarkus-distribution` — System variable allowlist for realm configuration.

Realm settings that support system variable references can resolve environment variables and JVM system properties only for explicitly allowed keys. The allowlist is empty by default, and the guide notes that realm-level system variable references are slated for removal.

```text
--spi-admin--allowed-system-variables=FOO,BAR
```

### Vault keystore password in configuration output

Attribution: `26.7.2` — Vault keystore password in configuration output.

`kc.sh show-config` now hides the vault keystore password.

### CLI usage error status in 25

Attribution: `major-version-migrations` — CLI usage error status in 25.

Update scripts wrapping `kcadm` and `kcreg` to check exit code 2 for invalid options or parameters.

## Container images and runtime

### Optimized image startup in 26

Attribution: `major-version-migrations` — Optimized image startup in 26.

Run `kc.sh build` before using `start --optimized`. Startup now fails if a supplied build-time option differs from the value persisted in the optimized image, so rebuild when those settings change.

### Installing RPMs in a custom container image

Attribution: `quarkus-distribution` — Installing RPMs in a custom container image.

The server image omits `dnf`, `microdnf`, and `rpm`. Install needed packages into an isolated filesystem tree in a UBI 9 build stage, remove the `setup` package from that tree, and copy the tree into the final image.

```dockerfile
FROM registry.access.redhat.com/ubi9 AS packages
ARG RPM_PACKAGE
RUN dnf install --installroot /mnt/rootfs --releasever 9 --setopt install_weak_deps=false --nodocs -y "$RPM_PACKAGE" && \
    dnf --installroot /mnt/rootfs clean all && \
    rpm --root /mnt/rootfs -e --nodeps setup

FROM quay.io/keycloak/keycloak
COPY --from=packages /mnt/rootfs /
```

### Provider JAR timestamps in optimized containers

Attribution: `quarkus-distribution` — Provider JAR timestamps in optimized containers.

Docker can change provider JAR modification times between build and runtime, causing `start --optimized` to report that a provider changed. Set a fixed whole-second timestamp after adding the JARs and before building.

```dockerfile
COPY --chown=keycloak:keycloak --chmod=644 provider.jar /opt/keycloak/providers/
RUN touch -m --date=@1743465600 /opt/keycloak/providers/*
RUN /opt/keycloak/bin/kc.sh build
```

### 26.6 Java 25 runtime

Attribution: `releases` — 26.6 Java 25 runtime.

OpenJDK 25 is supported for running the server. The server container image still uses OpenJDK 21 to support FIPS mode.

## HTTP listeners, readiness, and outbound requests

### Hostname v2 backchannel and Admin Console in 25

Attribution: `major-version-migrations` — Hostname v2 backchannel and Admin Console in 25.

`hostname-backchannel-dynamic=true` replaces `hostname-strict-backchannel=false` and requires a full URL in `hostname`. With a fixed hostname, `${authAdminUrl}` defaults to the frontend URL, so set a full `hostname-admin` URL for an alternate Admin Console hostname and keep `/admin/master/console/*` as the `security-admin-console` redirect under the root URL `${authAdminUrl}`.

```bash
bin/kc.sh start --hostname=https://sso.example.com --hostname-backchannel-dynamic=true --hostname-admin=https://admin.example.com
```

### HTTP request queue limit

Attribution: `quarkus-distribution` — HTTP request queue limit.

The pending HTTP request queue is unbounded by default. Set `http-max-queued-requests` to cap the queue and return HTTP 503 immediately for excess requests.

```properties
http-max-queued-requests=1000
```

### Readiness during asynchronous bootstrap

Attribution: `quarkus-distribution` — Readiness during asynchronous bootstrap.

With health endpoints enabled, the server opens the HTTP(S) and management listeners during initialization, so startup and liveness probes can report `UP` while readiness remains `DOWN`. Point load balancer checks at `/health/ready`, or set `--server-async-bootstrap=false` to defer opening the listeners until initialization completes.

### Datasource health check exclusions

Attribution: `26.7.0` — Datasource health check exclusions.

Exclude individual optional datasources from health checks so their outages do not mark the deployment unhealthy. [Configure multiple datasources](https://www.keycloak.org/server/db#multiple-datasources)

### Graceful shutdown in 26.7

Attribution: `major-version-migrations` — Graceful shutdown in 26.7.

Shutdown now allows ten seconds by default for in-flight HTTP requests and distributed cache rebalancing. Tune the interval with `--shutdown-timeout`.

### Preview HTTP JSON serializers

Attribution: `quarkus-distribution` — Preview HTTP JSON serializers.

Enable the preview JSON request and response serializers with `--features=http-optimized-serializers`.

### Outbound HTTP response limit in 25

Attribution: `major-version-migrations` — Outbound HTTP response limit in 25.

Outbound HTTP integrations such as identity brokering now have a default response limit of 10 MB. Set the limit in bytes with the HTTP client provider option.

```text
--spi-connections-http-client-default-max-consumed-response-size=1000000
```

### Experimental outbound HTTP client

Attribution: `2026-10-keycloak-keycloak-release-notes` — Experimental outbound HTTP client.

Enable `--features=http-client:v2` to use Vert.x for all outbound HTTP traffic with the existing outbound HTTP configuration options. [Outbound HTTP configuration](https://www.keycloak.org/server/outgoinghttp)

## TLS, FIPS, and mail transport

### TLS store type detection in 26

Attribution: `major-version-migrations` — TLS store type detection in 26.

File extensions `.p12`, `.pkcs12`, and `.pfx` select PKCS12, `.jks`, `.keystore`, and `.truststore` select JKS, and `.pem`, `.crt`, and `.key` select PEM. For an explicit type, set `https-key-store-type`, `https-trust-store-type`, or `https-management-key-store-type` as appropriate.

### Encrypted PEM keys for HTTPS

Attribution: `2026-10-keycloak-keycloak-release-notes` — Encrypted PEM keys for HTTPS.

HTTPS now accepts encrypted PKCS#8 private keys in PEM format. Supply their decryption passwords with `--https-certificate-key-file-password` for the main listener and `--https-management-certificate-key-file-password` for the management listener.

### Outbound TLS hostname verification in 25

Attribution: `major-version-migrations` — Outbound TLS hostname verification in 25.

`tls-hostname-verifier` now defaults to `DEFAULT` and deprecates the `WILDCARD` and `STRICT` values. Check integrations with wildcard certificates that span multiple subdomain levels or cover a public suffix, since the default rejects those matches.

### Generated strict-FIPS truststore and its filename

Attribution: `26.7.0` — Generated truststore in strict FIPS mode.

Strict FIPS mode now generates a BCFKS system truststore from `conf/truststores` or `--truststore-paths` so the BCFIPS provider can load it in approved mode.

Attribution: `major-version-migrations` — Generated BCFKS truststore filename in 26.7.

Update automation that reads the generated strict-FIPS truststore directly to use `data/keycloak-truststore.bcfks` and type `BCFKS`.

### 26.8.2 PEM trust bundles in BCFIPS

Attribution: `2026-11-keycloak-keycloak-release-notes` — 26.8.2 PEM trust bundles in BCFIPS.

BCFIPS mode imports all certificates from a multi-certificate PEM trust bundle. [PEM bundle import fix](https://github.com/keycloak/keycloak/issues/53612)

### HAProxy client certificate chain in 26.7

Attribution: `major-version-migrations` — HAProxy client certificate chain in 26.7.

Configure the complete chain with `--spi-x509cert-lookup--haproxy--ssl-cert-chain` in place of the deprecated `--spi-x509cert-lookup--haproxy--ssl-cert-chain-prefix` to support multiple intermediates.

### 26.8.2 custom truststores in kcadm

Attribution: `2026-11-keycloak-keycloak-release-notes` — 26.8.2 custom truststores in kcadm.

When `kcadm` uses a custom truststore, a self-signed server certificate must be trusted by that store. [CLI truststore fix](https://github.com/keycloak/keycloak/issues/54704)

### 26.8.1 SMTP STARTTLS

Attribution: `2026-10-keycloak-keycloak-release-notes` — 26.8.1 SMTP STARTTLS.

With `starttls=true`, SMTP requires TLS before sending credentials or mail. [STARTTLS fix](https://github.com/keycloak/keycloak/issues/53674)

## Databases and schema maintenance

### XA transaction settings in 25 and 26

Attribution: `major-version-migrations` — XA transaction settings in 25 and 26.

In 25, `transaction-xa-enabled` defaults to false and XA recovery logs default to `data/transaction-logs` under the server home. From 26, a deployment with multiple datasources may have at most one non-XA datasource. Enable XA for the primary with `--transaction-xa-enabled=true` and configure each additional XA datasource in `quarkus.properties`.

```properties
quarkus.datasource.audit.jdbc.transactions=xa
```

### PostgreSQL commits in 26.7

Attribution: `major-version-migrations` — PostgreSQL commits in 26.7.

Writes limited to ephemeral tables, such as sessions, login failures, or events, can now commit asynchronously, while logouts force synchronous commits. Disable asynchronous commits with `--spi-connections-jpa--quarkus--async-commit=false`.

### 26.7.4 startup with the Oracle Database 19c OCI driver

Attribution: `2026-09-keycloak-keycloak-release-notes` — 26.7.4 startup with the Oracle Database 19c OCI driver.

26.7.4 restores startup with the Oracle Database 19c full-client OCI driver after the `setNetworkTimeout` failure introduced in 26.6.0. [OCI startup fix](https://github.com/keycloak/keycloak/issues/52233)

### Missing indexes and background index creation

Attribution: `releases` — 26.6.3 missing database indexes.

The server now checks for missing indexes at startup. [Index check](https://github.com/keycloak/keycloak/issues/48695)

Attribution: `2026-10-keycloak-keycloak-release-notes` — Background index creation after an upgrade.

On PostgreSQL, Oracle, MySQL/MariaDB, and SQL Server editions that support non-blocking creation, indexes skipped during schema migration are created in the background after startup. PostgreSQL also recreates invalid indexes, while databases without non-blocking support still log SQL for manual execution. [Background index creation](https://github.com/keycloak/keycloak/issues/46555)

### 26.7.5 upgrade after a database restore

Attribution: `2026-09-keycloak-keycloak-release-notes` — 26.7.5 upgrade after a database restore.

26.7.5 fixes a 26.7.0 upgrade failure that could raise `LazyInitializationException` during realm loading after a database dump and restore. [Upgrade fix](https://github.com/keycloak/keycloak/issues/51304)

## Clustering and cache configuration

### Multi-cluster topology and migration

Attribution: `26.7.0` — Multi-cluster v2 high availability.

Enable `--features=stateless` to try the multi-cluster v2 preview. The topology removes external cache and fencing requirements by using embedded Infinispan caches, a synchronously replicated database as the source of truth, and load-balancer detection of site outages. [Multi-cluster v2 deployment guide](https://www.keycloak.org/high-availability/multi-cluster-v2/introduction)

Attribution: `2026-10-keycloak-keycloak-release-notes` — Multi-cluster migration.

Multi-cluster v2 and `stateless` are now supported, with `stateless` disabled by default. Multi-cluster v1 (`--features=multi-site`) is deprecated in favor of `--features=stateless`. [Migration guide](https://www.keycloak.org/high-availability/multi-cluster-v2/migrate-from-v1-to-v2)

### Remote Infinispan configuration in 26

Attribution: `major-version-migrations` — Remote Infinispan configuration in 26.

With `multi-site`, configure external Infinispan via `cache-remote-*` options or the Keycloak CR and remove `remote-store` definitions from cache XML. The topology requires persistent sessions and monitoring that disconnects sites on replication failure, while single-site external cache configurations require the experimental `cache-embedded-remote-store` flag to start.

### Cache options move to startup in 25

Attribution: `major-version-migrations` — Cache options move to startup in 25.

Set `cache`, `cache-stack`, and `cache-config-file` when starting the server. Supplying these options only at image build time leaves startup on the default settings.

### 26.6.3 optional FD_SOCK2 failure detection

Attribution: `releases` — 26.6.3 optional FD_SOCK2 failure detection.

The clustering SPI has an option to disable the `FD_SOCK2` failure detector. [Failure-detection option](https://github.com/keycloak/keycloak/issues/49148)

### Embedded cache names

Attribution: `2026-10-keycloak-keycloak-release-notes` — Embedded cache names.

Use `--cache-embedded-cluster-name` and `--cache-embedded-node-name` in place of low-level SPI options. The Operator sets the node name to the pod name, while standalone deployments can supply a stable, unique node name through `KC_CACHE_EMBEDDED_NODE_NAME` or the CLI flag.

### 26.7.4 single-use artifacts with stateless clustering

Attribution: `2026-09-keycloak-keycloak-release-notes` — 26.7.4 single-use artifacts with stateless clustering.

Use 26.7.4 or later for stateless deployments on MySQL or MariaDB. This patch enforces single-use artifacts with the default database settings. [Stateless replay protection fix](https://github.com/keycloak/keycloak/issues/52834)

### Upgrades with the stateless cluster provider

Attribution: `26.7.2` — Upgrades with the stateless cluster provider.

26.7.2 fixes the upgrade failure introduced in 26.7.0 when the preview stateless cluster provider is enabled.

### 26.6.2 cluster discovery and the 26.7 schema

Attribution: `releases` — 26.6.2 cluster discovery and the 26.7 schema.

The 26.6.2 update to `JDBC_PING` makes cluster discovery compatible with the 26.7 schema changes. [Cluster discovery change](https://github.com/keycloak/keycloak/issues/48329)

### 26.7.5 cache readiness during rolling restarts

Attribution: `2026-09-keycloak-keycloak-release-notes` — 26.7.5 cache readiness during rolling restarts.

26.7.5 fixes the `ISPN000136` errors that could occur during rolling restarts when a joining node received cache commands before its cache components were ready. [Rolling restart fix](https://github.com/keycloak/keycloak/issues/52088)

### 26.7.5 persistent client session locking

Attribution: `2026-09-keycloak-keycloak-release-notes` — 26.7.5 persistent client session locking.

26.7.5 preserves persistent client session locking when DEBUG logging is enabled. [Session locking fix](https://github.com/keycloak/keycloak/issues/52153)

## Operator installation and lifecycle

### Kustomize installation and cluster-wide reconciliation

Attribution: `26.7.0` — Operator installation with Kustomize.

The Operator now supports declarative installation with Kustomize on vanilla Kubernetes.

Attribution: `26.7.0` — Cluster-wide Operator installation.

Use the preview `AllNamespaces` OLM install mode or the `cluster-wide` Kustomize overlay for a non-OLM installation. A single Operator can then reconcile `Keycloak` resources across all namespaces.

Attribution: `releases` — 26.7.1 cluster-wide Kustomize permissions.

Use 26.7.1 or later for a cluster-wide Kustomize installation. This patch corrects the Role and RoleBinding in the overlay. [Kustomize fix](https://github.com/keycloak/keycloak/issues/50836)

### 26.6.2 in-place Operator upgrade

Attribution: `releases` — 26.6.2 in-place Operator upgrade.

26.6.2 fixes the 26.6.0 Operator upgrade regression that required deleting existing objects. [Operator upgrade fix](https://github.com/keycloak/keycloak/issues/48030)

### Experimental Helm installation and version labels

Attribution: `2026-10-keycloak-keycloak-release-notes` — Helm installation for the Operator.

An experimental Helm chart is available for installing the Operator. [Operator guides](https://www.keycloak.org/guides#operator)

Attribution: `2026-11-keycloak-keycloak-release-notes` — 26.8.2 Operator Helm version labels.

The Operator Helm chart now populates version labels from its chart metadata. [Helm labels fix](https://github.com/keycloak/keycloak/issues/53804)

### Realm Operator end of life

Attribution: `2026-10-keycloak-keycloak-release-notes` — Realm Operator end of life.

The Realm Operator has reached end of life. [Realm Operator end of life](https://github.com/keycloak/keycloak/issues/52480)

## Metrics and events

### Cache metric labels in 24

Attribution: `major-version-migrations` — Cache metric labels in 24.

Embedded Infinispan metrics now use `cache` and `cache_manager` labels, so queries for `vendor_cache_manager_keycloak_cache_sessions_statistics_approximate_entries_in_memory` should use `vendor_statistics_approximate_entries_in_memory{cache="sessions",cache_manager="keycloak"}`. Set `<metrics names-as-tags="false"/>` in a custom Infinispan configuration to retain the older names.

### HTTP and cache metrics in 25

Attribution: `major-version-migrations` — HTTP and cache metrics in 25.

With metrics enabled, embedded cache and HTTP server metrics are included by default. Use `cache-metrics-histograms-enabled=true` for cache latencies and `http-metrics-histograms-enabled` or `http-metrics-slos` for HTTP latency buckets.

### Temporary lockout event in 24

Attribution: `major-version-migrations` — Temporary lockout event in 24.

Monitor `USER_DISABLED_BY_TEMPORARY_LOCKOUT` in place of log message `KC-SERVICES0053`. The built-in logging listener emits this success event at DEBUG by default, with the level configurable through `spi-events-listener-jboss-logging-success-level`.

### Refresh token event fields in 25

Attribution: `major-version-migrations` — Refresh token event fields in 25.

`REFRESH_TOKEN` reports the session user's ID even when token `sub` differs. On `REFRESH_TOKEN_ERROR`, `userId` is null and token subject information is available from the `refresh_token_sub` event detail.

### Credential update and removal events in 26

Attribution: `major-version-migrations` — Credential update and removal events in 26.

Use `UPDATE_CREDENTIAL` and `REMOVE_CREDENTIAL` with the `credential_type` detail in place of the deprecated password- and TOTP-specific events. The email event listener supports both generalized events.

### 26.7.5 event delivery when reusing an EventBuilder

Attribution: `2026-09-keycloak-keycloak-release-notes` — 26.7.5 event delivery when reusing an EventBuilder.

Event listeners receive the original event type when an `EventBuilder` is reused. For example, identity linking is reported as `FEDERATED_IDENTITY_LINK`. [Event delivery fix](https://github.com/keycloak/keycloak/issues/52257)
