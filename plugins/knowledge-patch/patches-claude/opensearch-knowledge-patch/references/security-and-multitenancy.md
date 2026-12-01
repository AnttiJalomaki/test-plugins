# Security and Multitenancy

## Audit logging and Security Analytics

### Audit log category sentinel (3.6.0-update-2)

Dynamic audit log configuration honors the `NONE` sentinel.

### Audit log time zone and delete contents (3.5.0)

Security supports a configurable audit log time zone. Auditing can also capture document contents for delete operations.

### Correlated findings visualization (3.2.0-update-2)

Security Analytics Dashboards removes the correlated findings bar chart.

### Custom threat intelligence formats (3.0.0-update-2)

Security Analytics accepts threat intelligence uploads in custom formats. In Dashboards, a threat intelligence source can use a custom indicator-of-compromise schema.

### Security Analytics rule compatibility (3.5.0-update-2)

Security Analytics Dashboards uses the same rule structure as the API and can render existing rules saved in the older format.

### Security audit logging (3.8.0-update-2)

Standalone audit logging is available in SSL-only mode without full Security authentication or role-based access control. Use the unified `disabled_categories` setting to suppress audit categories.

## Authentication, identity, and passwords

### Audit webhook authentication (3.4.0)

Configure HTTP Basic authentication for a Security audit webhook sink with `plugins.security.audit.config.username` and `plugins.security.audit.config.password`.

### Client certificate authentication (3.4.0)

Security supports authenticating clients using X.509 v3 Subject Alternative Name (SAN) extensions.

### FIPS password hashing (3.7.0-update-2)

Security validates the configured password hashing algorithm for FIPS compliance and provides utilities to generate BCFKS keystores.

### JWT and client certificate authentication (3.3.0)

The JWT authentication backend can accept a JSON Web Key Set directly. Set `clientcert_auth_domain.http_authenticator.config.skip_users` in the Security plugin's `config.yml` to skip specified users in the client certificate authenticator.

### JWT subject claims (3.2.0-update-2)

JWT authentication backends can extract the subject from a nested claim. The HTTP JWT authenticator now honors `jwt_clock_skew_tolerance_seconds`.

### Multiple Dashboards authentication methods (ersion-history)

Starting in 2.4.0, a Dashboards deployment can offer multiple authentication methods.

### Nested JWT claim paths (3.5.0)

Use dot notation to access nested JWT claims.

### On-behalf-of token authentication (3.6.0)

The on-behalf-of token authenticator makes `encryption_key` optional.

### Password hashing and workload identity (3.2.0-update-2)

Security supports Argon2 password hashing and accepts SPIFFE X.509 SVIDs through `SPIFFEPrincipalExtractor`.

### Salted Blake2b hashes (breaking-changes)

In 3.0, the Security plugin applies the supplied salt when computing Blake2b hashes. Recomputing a hash with the same inputs can yield a different value from earlier releases.

### Scoped API keys (3.7.0)

Create, list, and revoke API keys from the Dashboards security administration page. Grant cluster and index permissions directly on the key, set its expiration, and revoke it synchronously across the cluster.

### Security cache and JWT claims (3.1.0)

Flush the Security cache for an individual user or change `plugins.security.cache.ttl_minutes` through the cluster settings API. JWT authentication backends can read roles from nested claims.

### Security password validation (3.0.0)

The `plugins.security.restapi.password_score_based_validation_strength` setting accepts `good` as a password strength requirement.

## Authorization and system-index access

### Alerting and notification access (3.8.0-update-2)

Alerting and Notifications each expose a backend-role filtering strategy that controls which objects a user's backend roles match. Alerting and notification configuration requests also support automatic resource-level authorization.

### Authorization for sensitive settings (3.6.0-update-2)

Plugin authors can mark a dynamic setting with the `Sensitive` property so authorization can treat changes to it separately.

### Authorization plugin metadata (2026-11-opensearch-project-opensearch-release-notes)

In 3.10.0, REST route metadata identifies administrative routes for authorization plugins. Plugins can discover registered action names through `DynamicActionRegistry`.

### Direct REST access to system indexes (breaking-changes)

OpenSearch 3.0 removes direct REST access to system indexes.

### Document-level security for writes (3.5.0)

Set `plugins.security.dls.write_blocked` to `true` to block all writes when document-level security restrictions apply. The setting is dynamic.

```http
PUT /_cluster/settings
{
  "persistent": {"plugins.security.dls.write_blocked": true}
}
```

### Document-level security lookups (3.8.0-update-2)

Document-level security rules support query-based terms lookups.

### Field filtering for plugins (2026-11-opensearch-project-opensearch-release-notes)

In 3.10.0, plugins can access the extended `getFieldFilter()` contract through `FieldFilterProvider` and `PluginComponentRegistry`.

### Permission checks without request execution (3.2.0-update-2)

Security accepts a query parameter that checks permissions for the supplied request without executing it.

### Plugin-subject action declarations (3.2.0-update-2)

Plugin authors can declare the actions their assigned `PluginSubject` needs to perform.

### Precomputed security privileges (3.2.0-update-2)

Configure precomputed privilege evaluation with `plugins.security.privileges_evaluation.precomputed_privileges.enabled`.

### Security system-index access (3.8.0-update-2)

Grant the `own_index` role explicitly where needed, since its default role mapping was removed. System indexes marked with `UnrestrictedSystemIndexDescriptor` allow read access.

### Security variable fallbacks (3.7.0)

Document- and field-level security rules support fallback values for variables.

### Shard listing permission (3.0.0)

Grant `cluster:monitor/shards` to roles that call `/_cat/shards`.

### Star-tree access restrictions (3.2.0-update-2)

Document-level security, field-level security, and field masking disable star-tree optimization for affected searches.

### Thread-context permissions (3.0.0-update-2)

The Java agent checks `ThreadContextPermission` for `stashAndMergeHeaders`, `stashWithOrigin`, and `markAsSystemContext`. Review the policy grants for custom plugins that call these methods.

## Certificates and transport security

### Arrow Flight caller TLS sessions (2026-11-opensearch-project-opensearch-release-notes)

In 3.10.0, Arrow Flight server channels expose the caller's TLS session to server-side integrations.

### Auxiliary transport TLS (3.2.0-update-2)

Security supports SSL-only configuration for auxiliary transports.

### Certificate hot reload (2.19.0)

The Security plugin supports reloading TLS certificates without restarting. Hot reload supports authority certificate validation and can be configured to skip the distinguished-name check.

### Node certificate validity checks (3.0.0-update-2)

The Security plugin scopes its node-certificate validity check to certificates in the node certificate chain.

### Remote cluster TLS server names (3.5.0-update-2)

The value of `cluster.remote.<cluster_alias>.server_name` is sent as the TLS Server Name Indication (SNI) on the connection to that remote cluster.

### Streaming transport certificate reload (3.6.0-update-2)

TLS certificate hot reload applies to the Arrow Flight and stream transports.

## Security configuration and runtime controls

### Experimental security configuration versioning (3.2.0-update-2)

The Security plugin adds an experimental feature for managing versioned security configurations.

### FIPS enforcement at runtime (3.6.0-update-2)

Set `OPENSEARCH_FIPS_MODE` in the node's environment to enable enforced FIPS mode. The environment variable controls enforcement independently of the presence of Bouncy Castle FIPS JARs.

### JVM argument redaction (2026-11-opensearch-project-opensearch-release-notes)

OpenSearch 3.10.0 masks secret values when reporting JVM arguments.

### Security administration (3.4.0)

Set the `securityadmin.sh` timeout with `--timeout` or `-to`. When static and custom security configurations overlap, the static configuration takes precedence.

### Security configuration removals (3.0.0)

Replace Security plugin `whitelist` settings with their `allowlist` equivalents. The plugin also removes the OpenSSL provider.

### Security configuration without metadata (3.0.0-update-2)

Security configuration documents without a `_meta` section are interpreted using the version 7 configuration model.

### Security host filters (3.0.0)

The Security plugin's `ignore_hosts` setting accepts CIDR ranges such as `192.0.2.0/24`.

### Security package migration (3.0.0-update-2)

Security classes in `com.amazon.dlic` move under `org.opensearch.security`. Update Java imports for integrations that reference those classes.

### Security request validation (3.8.0-update-2)

Security PUT and PATCH requests cap text inputs at 256 characters. Security Dashboards applies the same length limit to its text fields.

### Security settings and health (3.3.0)

Security adds an explicit list of protected resources, makes user custom attribute serialization dynamically configurable, and checks whether authorization initialization completed in its health API. Plugin system requests are allowed when `plugins.security.system_indices.enabled` is `false`.

### System call filter restrictions (2026-11-opensearch-project-opensearch-release-notes)

In 3.10.0 and 2.19.8, the system call filter blocks `ptrace` and process-memory access system calls.

### Versioned security configuration APIs (3.3.0)

The experimental security configuration feature adds APIs to view a saved configuration version and roll back to it.

## Tenant metadata and resource sharing

### Anomaly Detection permissions (3.4.0)

The Anomaly Detection read-access role includes the Suggest API. Anomaly Detection falls back to its legacy access controls when the model group is excluded from protected resources.

### Dashboards workspace authorization (3.7.0-update-2)

Dashboards checks workspace access when handling Alerting, Monitor, and Notifications API requests. Anomaly Detection Dashboards also enforces workspace access for multi-tenant data sources and returns HTTP 501 for unsupported routes there.

### Experimental resource sharing (3.1.0)

The Security plugin can manage resource sharing and access for onboarded plugins. Anomaly Detection uses this opt-in framework in 3.1.

### Forecaster resource access and sharing migration (3.2.0-update-2)

Forecasters can use centralized resource access control. The Security plugin provides a migration API that moves existing resource-sharing information into the plugin.

### Multi-tenant alert trigger evaluation (3.8.0)

With multi-tenant trigger evaluation enabled, a search input failure that prevents remote trigger evaluation also prevents fallback to local script evaluation.

### Multi-tenant plugin constraints (3.7.0)

Multi-tenant Alerting disables email, findings, chained alert actions, and Job Scheduler indexes, and uses the standard `bucket_selector` for bucket-level triggers. Anomaly Detection Dashboards uses core `_search` when the backend plugin is unavailable and disables default and flattened result indexes and historical analysis on multi-tenant data sources.

### Protected resource configuration (3.4.0)

Security resource settings can change dynamically. The `plugins.security.system_indices.indices` setting is deprecated.

### Remote metadata encryption (3.4.0)

The Remote Metadata SDK accepts customer-managed keys to encrypt and decrypt customer data, with support for assuming a role to use the key.

### Remote Metadata SDK writes (3.3.0)

`Put` and `Delete` accept a sequence number and primary term for conditional writes, and `Put`, `Update`, `Delete`, and `Bulk` accept refresh policies and timeouts. The SDK and ML Commons also support global resources alongside tenant-scoped resources.

### Resource access management (3.3.0)

ML model groups can use centralized resource access control, and Security Dashboards adds a resource access management view. Resource sharing tracks the requested tenant and uses document-level security to filter search results according to `all_shared_principals`.

### Resource Access Management data sources (3.5.0-update-2)

Resource Access Management in Dashboards supports multiple data sources.

### Resource authorization configuration (3.6.0)

A `ResourceProvider` can declare a parent resource type and the field containing the parent ID for parent-child authorization. Set default access levels in `resource-access-levels.yml`, which replaces `resource-action-groups.yml` in Reporting and ML Commons.

### Resource sharing API changes (3.4.0)

Supply a default access level and `default_owner` when calling the `resource/migrate` API. The sharing information update endpoint accepts `POST`, which Dashboards now uses, and the Java share and revoke APIs are removed.

### Shared resource types (3.4.0)

Flow Framework workflows can use centralized resource sharing. Multiple shareable resource types can reside in a single backing index, and sharing records identify the type through `resource_type`.

### Tenant IDs for inline connectors (2.19.1)

When a tenant-scoped model registration defines an inline connector, ML Commons now passes the registration's tenant ID to that connector.

### Tenant preferences and login redirects (3.7.0)

Change `opensearch_security.multitenancy.tenants.preferred` through the Security configuration API to update tenant preferences without a restart. Set the default automatic authentication redirect with `opensearch_security.auth.default_redirect_auth_type` and use `?auto_login=false` to show the login page for an individual visit.

### Tenant-scoped plugin metadata (2.19.0)

ML Commons and Flow Framework can isolate resources by tenant ID through the Remote Metadata SDK, which supports external storage such as a remote OpenSearch cluster. In ML Commons this applies to connector, model, model group, task, and agent operations, including search for connectors, models, model groups, and agents.
