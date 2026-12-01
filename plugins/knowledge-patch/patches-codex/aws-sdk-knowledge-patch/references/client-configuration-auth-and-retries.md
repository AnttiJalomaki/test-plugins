# Client configuration, authentication, and retries

## Client runtime, signing, and checksums

### Clock-skew correction (2026-10-aws-aws-sdk-js-v3-release-notes)

Starting in 3.1150.0, the SDK skips clock-skew sampling for event-stream outputs. Version 3.1161.0 also excludes server processing time from the skew calculation.

### CRC32C and SHA-1 implementations (2026-06)

The 3.1077.0 release adds CRC32C and SHA-1 implementations to `@aws-sdk/checksums`.

### EC2 metadata region fallback (2026-06)

The generated clients in 3.1077.0 gain an IMDSv2 fallback for region resolution.

### Generated client socket timeouts (2026-11-aws-aws-sdk-js-v3-release-notes-1)

Starting in 3.1162.0, generated clients set a service-specific default socket timeout. [Release change](https://github.com/aws/aws-sdk-js-v3/pull/8396)

### SNS message signature validation (2026-11-aws-aws-sdk-js-v3-release-notes-1)

Version 3.1176.0 adds a modernized `sns-validator` to `@aws-sdk/lib-sns`. [Release change](https://github.com/aws/aws-sdk-js-v3/pull/8397)

### W3C trace-header propagation (2026-07)

Starting in 3.1082.0, the JavaScript v3 client core propagates W3C Trace Context headers such as `traceparent` and `tracestate`.

### xxHash and SHA-512 checksums (2026-10-aws-aws-sdk-js-v3-release-notes)

Version 3.1160.0 adds xxHash and SHA-512 implementations to `@aws-sdk/checksums`.

## Identity, sessions, and access APIs

### Account Access credentials for users (2026-11-aws-aws-sdk-js-v3-release-notes-1)

Use `@aws-sdk/client-account-access-runtime` for user-portal operations that list role assignments and retrieve credentials for roles assigned through IAM Account Access Manager.

### Account Access throttling exceptions (2026-08-2)

The Account Access client models throttling exceptions on operations that previously omitted them.

### Cognito administrator TOTP removal (2026-08-2)

Use `AdminDeleteSoftwareToken` to remove a user's registered TOTP software token from a user pool.

### Cognito app client registration and secrets (2026-11-aws-aws-sdk-js-v3-release-notes-1)

User pools support dynamic client registration and OAuth Client ID Metadata Documents, which let a client use an HTTPS URL as its client ID without prior registration. App client secrets can be stored in Secrets Manager.

### Cognito app client tokens and terms (2026-08-3)

Call `GetClientToken` for machine-to-machine authentication through the SDK. Use `DescribeTermsByClient` to look up the terms associated with a user-pool app client from the client identifier.

### Cognito authentication context and step-up (2026-10-aws-aws-sdk-js-v3-release-notes)

User Pools can include the OIDC authentication context class reference (`acr`) and authentication methods reference (`amr`) claims in access and ID tokens. Use the existing authentication APIs for step-up authentication.

### Cognito point-in-time restore (2026-11-aws-aws-sdk-js-v3-release-notes-1)

User pools support restoring user data to a point in time.

### Cognito SMS delivery and authentication factors (2026-07-2)

Set `EumsSms` in `SmsConfigurationType` to deliver user pool MFA and verification texts through End User Messaging. Call `AdminGetUserAuthFactors` to inspect a user's configured factors, including password, SMS, email, and TOTP.

### Cognito User Pools provisioned rate limits (2026-07)

Use `GetProvisionedLimit` and `UpdateProvisionedLimit` to read and change provisioned User Pools API rate limits.

### Cognito user-pool session management (2026-11-aws-aws-sdk-js-v3-release-notes-1)

The user-pool APIs let users and administrators list and revoke active sessions. Configure session tracking, per-user session limits, and SSO session validity per app client.

### Cognito user-pool token exchange (2026-11-aws-aws-sdk-js-v3-release-notes-1)

Cognito user pools support RFC 8693 token exchange. A service can exchange a user's token for one with the scope and audience of a downstream service.

### IAM access troubleshooter preview (2026-08-2)

Supported access-denied messages include an identifier that the IAM access troubleshooter uses to retrieve detailed policy evaluations. The preview is available in US East (N. Virginia).

### IAM account access manager client (2026-08)

Use `@aws-sdk/client-account-access` to map IAM roles to users and groups in IAM Identity Center.

### IAM console session duration (2026-11-aws-aws-sdk-js-v3-release-notes-1)

Use `MaxSignInSessionDuration` on IAM roles and login profiles to limit a principal's console sign-in session. The role APIs expose it through `CreateRole`, `UpdateRole`, and `GetRole`.

### IAM CredentialBroker clients (2026-11-aws-aws-sdk-js-v3-release-notes-2)

Use `@aws-sdk/client-credentialbroker-control` to configure broker resources and `@aws-sdk/client-credentialbroker` to obtain OAuth access tokens or API keys for external systems, including on behalf of users.

### IAM Identity Center instance listing (2026-10-aws-aws-sdk-js-v3-release-notes)

Use `RegionScope` on `ListInstances` to select the current Region or all Regions.

### IAM Identity Center instance replication (2026-06)

`ListInstances` returns `PrimaryRegion` and `Regions` for discovering where an Identity Center instance is replicated.

### IAM Identity Center network controls (2026-11-aws-aws-sdk-js-v3-release-notes-1)

Require access to an Identity Center instance and its managed applications to come through VPC endpoints in your organization. The policy can narrow access by VPC or IP range and define application exceptions.

### IAM Policy Simulator SCP behavior (2026-07-2)

The simulator evaluates service control policy conditions and resource scoping, reports cross-account decisions, and returns `explicitDeny` for explicit SCP denials.

### Identity Center instance metadata (2026-09-aws-aws-sdk-js-v3-release-notes)

`DescribeInstance` now returns `PrimaryRegion` and `Regions` for replicated instances. Both `DescribeInstance` and `ListInstances` return `IdentityStoreArn`.

### Identity Center organization instances (2026-07-2)

Create an organization-level instance with or without multi-account permissions. Enabling multi-account permissions during creation or later provisions the required service-linked roles.

### Identity Store access and concurrency (2026-09-aws-aws-sdk-js-v3-release-notes)

Use network access controls to restrict Identity Store API and SCIM access to trusted networks. User and group resource revisions support optimistic locking, and requests can identify resources by ARN.

### Roles Anywhere certificate revocation checks (2026-11-aws-aws-sdk-js-v3-release-notes-1)

Enable `crlDpRevocationEnabled` to check revocation automatically using the CRL distribution points in X.509 certificates.

### Roles Anywhere resource aliases (2026-11-aws-aws-sdk-js-v3-release-notes-1)

Assign a unique alias to a trust anchor, profile, or certificate revocation list. Use the resulting alias ARN wherever the resource identifier is accepted, including `CreateSession`.

### Sign-In bearer tokens from IAM credentials (2026-11-aws-aws-sdk-js-v3-release-notes-1)

Use `CreateBearerToken` to exchange IAM credentials for a bearer token accepted by supported services.

### Sign-In OAuth operations authenticated with IAM (2026-07)

Use `CreateOAuth2TokenWithIAM` for the OAuth 2.0 client credentials grant, `IntrospectOAuth2TokenWithIAM` to inspect a token, and `RevokeOAuth2TokenWithIAM` to revoke one.

### Sign-In OAuth token exchange (2026-10-aws-aws-sdk-js-v3-release-notes)

The Sign-In client supports the RFC 8693 grant for exchanging an identity provider's JWT for a short-lived access token to supported services.

### STS scoped credentials (2026-11-aws-aws-sdk-js-v3-release-notes-1)

Use `GetScopedCredentials` to reduce the permissions and duration of an existing session.

### STS session token sizing (2026-09-aws-aws-sdk-js-v3-release-notes)

STS raises the maximum session token size to 4,096 bytes and removes the packed policy size limit. Use `MinimumSessionTokenSize` to request a minimum and read `SessionTokenSize` and `SessionTokenUtilization` from the response. `PackedPolicySize` is deprecated.

### SupportAuthZ client (2026-06)

The JavaScript v3 SDK adds `@aws-sdk/client-supportauthz` in 3.1077.0.

### Trusted identity propagation for IAM federation (2026-11-aws-aws-sdk-js-v3-release-notes-1)

STS expands trusted identity propagation to IAM federation and IAM Roles Anywhere. Configure it for IAM SAML or OIDC providers, or set `tipConfiguration` on a Roles Anywhere profile to include X.509 identities in sessions as origin identity condition keys.

## Credential caching and refresh

### In-flight SSO token refreshes (2026-10-aws-aws-sdk-js-v3-release-notes)

Starting in 3.1153.0, the token provider awaits a refresh already in flight when callers concurrently need a refreshed SSO token.

### Login refresh Region (2026-11-aws-aws-sdk-js-v3-release-notes-1)

Starting in 3.1167.0, `@aws-sdk/credential-provider-login` refreshes credentials in the sign-in Region recorded in the cache.

### Login token reads (2026-07-2)

Starting in 3.1102.0, `@aws-sdk/credential-provider-login` rereads the login token from disk whenever the provider needs it.

### Node credential provider caching (2026-07-2)

In 3.1086.0, `fromNodeProviderChain()` in `@aws-sdk/credential-providers` memoizes resolved credentials.

### Node passive credential refresh rejection handling (2026-08-3)

Version 3.1123.0 adds rejection handling for passive credential refreshes in `@aws-sdk/credential-provider-node`.

### S3 Express credential caching (2026-10-aws-aws-sdk-js-v3-release-notes)

Starting in 3.1159.0, the SDK scopes cached S3 Express sessions by caller identity. A client making requests under multiple identities keeps separate cached sessions for them.

### SSO token refresh throttling (2026-08)

Starting in 3.1113.0, the JavaScript v3 token providers scope SSO refresh throttling to each session.

## Endpoint resolution and URL signing

### Cloud Map dual-stack routing (2026-07-2)

Starting in 3.1087.0, `useDualstackEndpoint: true` routes Cloud Map requests to the dual-stack endpoint.

```js
import { ServiceDiscoveryClient } from '@aws-sdk/client-servicediscovery'

const cloudMap = new ServiceDiscoveryClient({ useDualstackEndpoint: true })
```

### CloudFront KeyValueStore sovereign endpoints (2026-11-aws-aws-sdk-js-v3-release-notes-1)

Starting in 3.1176.0, KeyValueStore requests in partition `aws-eusc` use account-based endpoints under `cloudfront-kvs.global.api.amazonwebservices.eu`.

### CloudFront signed URL paths (2026-11-aws-aws-sdk-js-v3-release-notes-1)

Starting in 3.1172.0, `@aws-sdk/cloudfront-signer` preserves percent-encoded sequences in the URL path when signing.

### CloudFront signed URL query strings (2026-09)

Starting in 3.1125.0, `@aws-sdk/cloudfront-signer` preserves literal `+` characters in query strings when signing URLs.

### DynamoDB account-based endpoints (2026-10-aws-aws-sdk-js-v3-release-notes)

The DynamoDB client generates account-based endpoints for existing China and GovCloud Regions starting in 3.1153.0.

### DynamoDB Streams account-based endpoints (2026-11-aws-aws-sdk-js-v3-release-notes-1)

Starting in 3.1170.0, `@aws-sdk/client-dynamodb-streams` generates account-based endpoints when the account ID is available.

### Kinesis account-based endpoints (2026-08-2)

Starting in 3.1116.0, the Kinesis Data Streams client generates an account-based endpoint when an account ID is available.

### Organizations dual-stack endpoint resolution (2026-10-aws-aws-sdk-js-v3-release-notes)

With dual stack enabled, 3.1152.0 resolves and signs Organizations requests in the partition's primary Region, regardless of the configured client Region. The commercial partition uses `organizations.us-east-1.api.aws`.

### Support endpoint resolution (2026-11-aws-aws-sdk-js-v3-release-notes-1)

Version 3.1172.0 updates endpoint resolution for `@aws-sdk/client-support`, including FIPS and dual-stack endpoints.

## Authentication schemes and TLS

### Authentication scheme preference

Set `auth_scheme_preference` in the shared config, `AWS_AUTH_SCHEME_PREFERENCE` in the environment, or `aws.authSchemePreference` as a JVM property in Java 2.x and Kotlin. The SDK tries the comma-separated choices `sigv4`, `sigv4a`, and `httpBearerAuth` in the order you list them, ignoring spaces and tabs. If the setting is unset or the service offers none of the preferred schemes, the SDK uses its service-model defaults.

```ini
[default]
auth_scheme_preference = sigv4a,sigv4
```

These signing settings are supported in CLI v2 and the Rust SDK. Go v1, Java 1.x, JavaScript 2.x, .NET 3.x, and Tools for PowerShell V4 lack support. Their newer major versions support the settings.

### Default SigV4a signing Region set

Set `sigv4a_signing_region_set` in the shared config or `AWS_SIGV4A_SIGNING_REGION_SET` in the environment. The comma-separated Region list supplies the default only when SigV4a is selected. If the setting is unset, the request determines the Region set.

```ini
[default]
sigv4a_signing_region_set = us-east-1,us-west-2
```

### Post-quantum TLS compatibility

The planned rollout for public HTTPS endpoints requires TLS 1.3 or later and a client TLS stack that supports hybrid ECDH and ML-KEM key agreement. SDK and CLI deployments may need updates to their TLS dependencies. The rollout plan also covers managed TLS termination in Elastic Load Balancing, API Gateway, and CloudFront, where existing certificates can be reused for hybrid key agreement.

## STS endpoints and retry behavior

### DynamoDB and long-poll retry behavior

DynamoDB and DynamoDB Streams default to four total attempts and a 25 ms transient-error base delay. Long-poll operations such as SQS `ReceiveMessage` apply a backoff delay before returning an error when the retry quota is depleted.

### JavaScript v3 retry default rollout (2026-11-aws-aws-sdk-js-v3-release-notes-1)

Version 3.1166.0 enables the 2026 retry behavior by default in JavaScript v3 clients.

### November 2026 retry defaults

The announced November 2026 rollout changes retry behavior for `standard` and `adaptive`, including when either mode is set explicitly. SDKs and tools that defaulted to `legacy`, including Java 2.x, Python, Ruby, PHP, C++, and the CLI, move to `standard` by default.

On releases with opt-in support, enable the update before the rollout with the environment variable below. After the rollout the flag is ignored, so override individual settings such as `max_attempts` or backoff, or set `AWS_RETRY_MODE=legacy` where supported to restore legacy behavior.

```sh
export AWS_NEW_RETRIES_2026=true
```

### Regional STS endpoint default

The July 31, 2025 rollout announcement set `regional` as the new STS endpoint default for the Python, PHP, C++, and .NET SDKs and Tools for PowerShell. Set the endpoint option to `legacy` where supported to keep the previous endpoint behavior. CLI v1 defaults to the global endpoint. [STS endpoint settings](https://docs.aws.amazon.com/sdkref/latest/guide/feature-sts-regionalized-endpoints.html)

### Retry quota and backoff

The updated retry quota has 500 tokens and charges 14 for a transient-error retry and 5 for a throttling retry. The respective jittered backoffs start from 50 ms and 1,000 ms base delays, and quota exhaustion can stop retries before the attempt limit.
