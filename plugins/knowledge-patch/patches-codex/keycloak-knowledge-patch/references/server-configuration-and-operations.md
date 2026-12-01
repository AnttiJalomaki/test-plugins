# Server Configuration and Operations

## Environment variables and runtime secrets

### Literal environment variable values

`KCRAW_` preserves literal `$` characters in environment variable values, including `$$` and `${…}`, while keeping normal configuration key mapping and precedence. Defining both `KC_` and `KCRAW_` for the same key causes startup to fail.

```bash
export KCRAW_DB_PASSWORD='my$$pa${vault}word'
```

### Explicit mapping for environment variable keys

Environment variable underscores normally map to hyphens, and underscores in a logging category map to dots. Pair `KC_<name>` with `KCKEY_<name>` to set the exact key when it contains an underscore or another character that automatic mapping would change.

```bash
export KC_CLASS_LOG_LEVEL=debug
export KCKEY_CLASS_LOG_LEVEL=log-level-package.class_name
```

### Plaintext persistence of build options

`kc.sh build` persists build options in plaintext even when they came from the Java KeyStore configuration source. Supply secrets such as `db-password` through runtime options.

### System variable allowlist for realm configuration

Realm settings that support system variable references can resolve environment variables and JVM system properties only for explicitly allowed keys. The allowlist is empty by default, and the guide notes that realm-level system variable references are slated for removal.

```text
--spi-admin--allowed-system-variables=FOO,BAR
```

### Vault keystore password in configuration output (26.7.2)

`kc.sh show-config` now hides the vault keystore password.

## Containers, optimized startup, and runtime

### Installing RPMs in a custom container image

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

Docker can change provider JAR modification times between build and runtime, causing `start --optimized` to report that a provider changed. Set a fixed whole-second timestamp after adding the JARs and before building.

```dockerfile
COPY --chown=keycloak:keycloak --chmod=644 provider.jar /opt/keycloak/providers/
RUN touch -m --date=@1743465600 /opt/keycloak/providers/*
RUN /opt/keycloak/bin/kc.sh build
```

### Optimized image startup in 26

Run `kc.sh build` before using `start --optimized`. Startup now fails if a supplied build-time option differs from the value persisted in the optimized image, so rebuild when those settings change.

### 26.6 Java 25 runtime

OpenJDK 25 is supported for running the server. The server container image still uses OpenJDK 21 to support FIPS mode.

### CLI usage error status in 25

Update scripts wrapping `kcadm` and `kcreg` to check exit code 2 for invalid options or parameters.

## HTTP startup, readiness, and shutdown

### Hostname v2 backchannel and Admin Console in 25

`hostname-backchannel-dynamic=true` replaces `hostname-strict-backchannel=false` and requires a full URL in `hostname`. With a fixed hostname, `${authAdminUrl}` defaults to the frontend URL, so set a full `hostname-admin` URL for an alternate Admin Console hostname and keep `/admin/master/console/*` as the `security-admin-console` redirect under the root URL `${authAdminUrl}`.

```bash
bin/kc.sh start --hostname=https://sso.example.com --hostname-backchannel-dynamic=true --hostname-admin=https://admin.example.com
```

### HTTP request queue limit

The pending HTTP request queue is unbounded by default. Set `http-max-queued-requests` to cap the queue and return HTTP 503 immediately for excess requests.

```properties
http-max-queued-requests=1000
```

### Readiness during asynchronous bootstrap

With health endpoints enabled, the server opens the HTTP(S) and management listeners during initialization, so startup and liveness probes can report `UP` while readiness remains `DOWN`. Point load balancer checks at `/health/ready`, or set `--server-async-bootstrap=false` to defer opening the listeners until initialization completes.

### Graceful shutdown in 26.7

Shutdown now allows ten seconds by default for in-flight HTTP requests and distributed cache rebalancing. Tune the interval with `--shutdown-timeout`.

### Datasource health check exclusions (26.7.0)

Exclude individual optional datasources from health checks so their outages do not mark the deployment unhealthy. [Configure multiple datasources](https://www.keycloak.org/server/db#multiple-datasources)

### Preview HTTP JSON serializers

Enable the preview JSON request and response serializers with `--features=http-optimized-serializers`.

## HTTPS, FIPS truststores, and certificate forwarding

### TLS store type detection in 26

File extensions `.p12`, `.pkcs12`, and `.pfx` select PKCS12, `.jks`, `.keystore`, and `.truststore` select JKS, and `.pem`, `.crt`, and `.key` select PEM. For an explicit type, set `https-key-store-type`, `https-trust-store-type`, or `https-management-key-store-type` as appropriate.

### Encrypted PEM keys for HTTPS (2026-10-keycloak-keycloak-release-notes)

HTTPS now accepts encrypted PKCS#8 private keys in PEM format. Supply their decryption passwords with `--https-certificate-key-file-password` for the main listener and `--https-management-certificate-key-file-password` for the management listener.

### Generated truststore in strict FIPS mode (26.7.0)

**26.7.0:**

Strict FIPS mode now generates a BCFKS system truststore from `conf/truststores` or `--truststore-paths` so the BCFIPS provider can load it in approved mode.

Update automation that reads the generated strict-FIPS truststore directly to use `data/keycloak-truststore.bcfks` and type `BCFKS`.

### 26.8.2 PEM trust bundles in BCFIPS (2026-11-keycloak-keycloak-release-notes)

BCFIPS mode imports all certificates from a multi-certificate PEM trust bundle. [PEM bundle import fix](https://github.com/keycloak/keycloak/issues/53612)

### 26.8.2 custom truststores in kcadm (2026-11-keycloak-keycloak-release-notes)

When `kcadm` uses a custom truststore, a self-signed server certificate must be trusted by that store. [CLI truststore fix](https://github.com/keycloak/keycloak/issues/54704)

### HAProxy client certificate chain in 26.7

Configure the complete chain with `--spi-x509cert-lookup--haproxy--ssl-cert-chain` in place of the deprecated `--spi-x509cert-lookup--haproxy--ssl-cert-chain-prefix` to support multiple intermediates.

### 26.8.1 SMTP STARTTLS (2026-10-keycloak-keycloak-release-notes)

With `starttls=true`, SMTP requires TLS before sending credentials or mail. [STARTTLS fix](https://github.com/keycloak/keycloak/issues/53674)

## Caches, metrics, and outbound HTTP

### Cache options move to startup in 25

Set `cache`, `cache-stack`, and `cache-config-file` when starting the server. Supplying these options only at image build time leaves startup on the default settings.

### Embedded cache names (2026-10-keycloak-keycloak-release-notes)

Use `--cache-embedded-cluster-name` and `--cache-embedded-node-name` in place of low-level SPI options. The Operator sets the node name to the pod name, while standalone deployments can supply a stable, unique node name through `KC_CACHE_EMBEDDED_NODE_NAME` or the CLI flag.

### 26.6.3 optional FD_SOCK2 failure detection

The clustering SPI has an option to disable the `FD_SOCK2` failure detector. [Failure-detection option](https://github.com/keycloak/keycloak/issues/49148)

### Cache metric labels in 24

Embedded Infinispan metrics now use `cache` and `cache_manager` labels, so queries for `vendor_cache_manager_keycloak_cache_sessions_statistics_approximate_entries_in_memory` should use `vendor_statistics_approximate_entries_in_memory{cache="sessions",cache_manager="keycloak"}`. Set `<metrics names-as-tags="false"/>` in a custom Infinispan configuration to retain the older names.

### HTTP and cache metrics in 25

With metrics enabled, embedded cache and HTTP server metrics are included by default. Use `cache-metrics-histograms-enabled=true` for cache latencies and `http-metrics-histograms-enabled` or `http-metrics-slos` for HTTP latency buckets.

### Outbound HTTP response limit in 25

Outbound HTTP integrations such as identity brokering now have a default response limit of 10 MB. Set the limit in bytes with the HTTP client provider option.

```text
--spi-connections-http-client-default-max-consumed-response-size=1000000
```

### Outbound TLS hostname verification in 25

`tls-hostname-verifier` now defaults to `DEFAULT` and deprecates the `WILDCARD` and `STRICT` values. Check integrations with wildcard certificates that span multiple subdomain levels or cover a public suffix, since the default rejects those matches.

### Experimental outbound HTTP client (2026-10-keycloak-keycloak-release-notes)

Enable `--features=http-client:v2` to use Vert.x for all outbound HTTP traffic with the existing outbound HTTP configuration options. [Outbound HTTP configuration](https://www.keycloak.org/server/outgoinghttp)

## Directory pooling and key rotation

### LDAP connection pool configuration in 26

The server now configures LDAP connection pooling exclusively through JVM system properties. Move per-provider pool authentication, sizing, timeout, protocol, and logging settings to the JVM configuration.

### AES key rotation in 26.7

New `aes-generated` providers default to 256-bit keys. To rotate an existing realm, create a higher-priority `aes-generated` provider with key size `32` and retire the old provider after all sessions using its key expire.
