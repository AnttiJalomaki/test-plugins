# Security, Access, and Integrations

## Privileges and access rules

### Invalid privilege revocations (2025.06)

Cypher 25 raises an error when `REVOKE` targets a privilege that cannot exist.

### Privileges for server management procedures

Since 5.23, grant `SERVER MANAGEMENT` to roles that call `dbms.cluster.cordonServer()`, `dbms.cluster.setAutomaticallyEnableFreeServers()`, or `dbms.cluster.uncordonServer()`. Relying on admin privilege for these calls is deprecated. For example, run `GRANT SERVER MANAGEMENT ON DBMS TO cluster_ops` for an existing role.

### Retrying temporal PBAC privilege commands (2026.04.0)

Repeating the same `GRANT` or `REVOKE` for a property-based access control privilege containing a temporal function now succeeds with a warning that no changes were made. The second command previously raised an error.

### User-defined functions in PBAC privileges (2026.06.0)

Privilege definitions for property-based access control now reject user-defined functions.

### PBAC reads in Infinigraph (2026.07.0)

Infinigraph supports property-based access control (PBAC) `READ` privileges on sharded property databases.

### ABAC for native and LDAP-linked users (2026.06.0)

Attribute-based access control now supports native users and native users linked to LDAP. Administrators can use DBMS user metadata management privileges to assign tags to native users and reference those tags in ABAC rules for dynamic role assignment.

### Time functions in auth rules (2026.05.0)

An invalid time function in an auth rule now raises an error when the rule is created.

## OIDC configuration

### OIDC Implicit flow deprecation (2026.06.0)

The Implicit option for `dbms.security.oidc.<provider>.auth_flow` is deprecated and will be removed. Configure OIDC SSO to use the default authorization code flow with PKCE.

### OIDC provider configuration

The per-provider setting `dbms.security.oidc.<provider>.auth_params` is deprecated as of 5.0, and `dbms.security.oidc.<provider>.client_id` is deprecated as of 5.19.

## TLS and private keys

### TLS hostname verification

`dbms.ssl.policy.*.verify_hostname` now defaults to `true`. Certificates must match the hostnames used to connect when verification is enabled.

### CBC cipher suite removal and explicit configuration

Update cipher lists for 2025.01, which drops `TLS_ECDHE_RSA_WITH_AES_256_CBC_SHA384`, `TLS_ECDHE_RSA_WITH_AES_128_CBC_SHA256`, `TLS_DHE_RSA_WITH_AES_256_CBC_SHA256`, and `TLS_DHE_RSA_WITH_AES_128_CBC_SHA256`.

In 2025.10, deployments that need the four Java 21 CBC cipher suites listed above can enable them by explicitly configuring the suites and referencing that configuration in their TLS setup. [SSL framework changes](https://neo4j.com/docs/operations-manual/current/changes-2025-2026/#ssl-framework-changes)

### Hybrid post-quantum TLS (2026.05.0)

The OpenSSL provider at version 3.5 or later supports the `X25519MLKEM768` hybrid TLS key exchange, which combines X25519 with ML-KEM-768.

### Legacy RSA private keys

PKCS #1 RSA private keys are deprecated as of 5.0. Identify them by the PEM header `-----BEGIN RSA PRIVATE KEY-----`.

## HTTP APIs and application error handling

### Transactional HTTP API

The HTTP Query API replaces the deprecated transactional HTTP API and is enabled by default from 5.26. To enable it on an earlier version that supports it, add `QUERY_API_ENDPOINTS` to the list in `server.http_enabled_modules`.

### Query API transaction ID length (2026.04.0)

The HTTP Query API now returns six-character transaction IDs in place of four-character IDs. Update clients that validate or store IDs at a fixed width.

### Programmatic error handling

Since 2025.04, branch on GQLSTATUS error codes in application code. Parsing human-readable error messages is deprecated.

## GenAI integrations

### GenAI text-call base URL (2026.04.0)

Set `GENAI_AZURE_OPENAI_BASE_URL` to override the base URL used by the corresponding `ai.text` calls.

### GenAI token functions (2026.04.0)

`ai.text.countToken` estimates the token count of a string. `ai.text.chunkByTokenLimit` splits a string into a list of strings that each fit within a specified token limit.

### File embeddings (2026.05.0)

The GenAI plugin's `ai.file.embedBatch` procedure reads text from a local or remote file, optionally splits it into chunks, and returns one row per chunk with its index, text, and embedding vector.

## Security logs and change data capture

### Fleet Manager security logs (2026.04.0)

To view a self-managed Enterprise Edition deployment’s security logs in the Aura console Security Log Analyzer, register the deployment with Fleet Manager and opt in to security log collection.

### CDC procedure namespace and commit time

The legacy `cdc.current()`, `cdc.earliest()`, and `cdc.query()` procedures are deprecated as of 5.17. Use `db.cdc.current()`, `db.cdc.earliest()`, and `db.cdc.query()`.

**2026.06.0:** `db.cdc.current()` now returns `txCommitTime` with the identifier so clients can read the most recent transaction's commit time.

## Bundled security dependencies

### Netty

**5.26.26:** Version 5.26.26 bundles Netty `4.1.133.Final` to address CVE-2026-42579.

Version 5.26.27 bundles Netty `4.1.135.Final`, which addresses multiple CVEs. [5.26.27 release notes](https://neo4j.com/release-notes/database/neo4j-5-26-27/)

**2026.06.0-update-2:** Version 2026.06.0 bundles Netty `4.2.15.Final` to address 22 CVEs. [Netty release advisory](https://netty.io/news/2026/06/01/4-2-15-Final.html)

### Log4j

**5.26.26:** Version 5.26.26 upgrades Log4j from `2.25.3` to `2.25.4` to mitigate CVE-2026-34480, CVE-2026-34478, CVE-2026-34477, and CVE-2026-34481.

Version 5.26.29 bundles Log4j `2.26.1` to address CVE-2026-49844. [5.26.29 release notes](https://neo4j.com/release-notes/database/neo4j-5-26-29/)

### Bouncy Castle in 5.26.30

Version 5.26.30 bundles Bouncy Castle `1.85` to address CVE-2025-14813, CVE-2026-0636, and CVE-2026-5588. [5.26.30 release notes](https://neo4j.com/release-notes/database/neo4j-5-26-30/)

### Shiro security upgrade (2026.07.0)

The distribution bundles Shiro `2.2.1` to address CVE-2026-49268. [Security advisory](https://github.com/advisories/GHSA-x96m-rh44-vgv8)

### Graph Data Science Guava security update (2026-11-neo4j-release-notes)

Graph Data Science 2026.10.2 upgrades Guava from `33.5.0-jre` to `33.7.2-jre` to address CVE-2026-102554.
