# Client configuration, authentication, retries, and transport

## Endpoint and Region resolution

### Cloud Map dual-stack routing (2026-07-2)

Starting in 3.1087.0, `useDualstackEndpoint: true` routes Cloud Map requests to the dual-stack endpoint.

```js
import { ServiceDiscoveryClient } from '@aws-sdk/client-servicediscovery'

const cloudMap = new ServiceDiscoveryClient({ useDualstackEndpoint: true })
```

### CloudFront KeyValueStore sovereign endpoints (2026-11-aws-aws-sdk-js-v3-release-notes-1)

Starting in 3.1176.0, KeyValueStore requests in partition `aws-eusc` use account-based endpoints under `cloudfront-kvs.global.api.amazonwebservices.eu`.

### DynamoDB account-based endpoints (2026-10-aws-aws-sdk-js-v3-release-notes)

The DynamoDB client generates account-based endpoints for existing China and GovCloud Regions starting in 3.1153.0.

### DynamoDB Streams account-based endpoints (2026-11-aws-aws-sdk-js-v3-release-notes-1)

Starting in 3.1170.0, `@aws-sdk/client-dynamodb-streams` generates account-based endpoints when the account ID is available.

### EC2 metadata region fallback (2026-06)

The generated clients in 3.1077.0 gain an IMDSv2 fallback for region resolution.

### Kinesis account-based endpoints (2026-08-2)

Starting in 3.1116.0, the Kinesis Data Streams client generates an account-based endpoint when an account ID is available.

### Organizations dual-stack endpoint resolution (2026-10-aws-aws-sdk-js-v3-release-notes)

With dual stack enabled, 3.1152.0 resolves and signs Organizations requests in the partition's primary Region, regardless of the configured client Region. The commercial partition uses `organizations.us-east-1.api.aws`.

### Regional STS endpoint default

The July 31, 2025 rollout announcement set `regional` as the new STS endpoint default for the Python, PHP, C++, and .NET SDKs and Tools for PowerShell. Set the endpoint option to `legacy` where supported to keep the previous endpoint behavior. CLI v1 defaults to the global endpoint. [STS endpoint settings](https://docs.aws.amazon.com/sdkref/latest/guide/feature-sts-regionalized-endpoints.html)

### Support endpoint resolution (2026-11-aws-aws-sdk-js-v3-release-notes-1)

Version 3.1172.0 updates endpoint resolution for `@aws-sdk/client-support`, including FIPS and dual-stack endpoints.

## Checksums, URL signing, and signature validation

### CloudFront signed URL paths (2026-11-aws-aws-sdk-js-v3-release-notes-1)

Starting in 3.1172.0, `@aws-sdk/cloudfront-signer` preserves percent-encoded sequences in the URL path when signing.

### CloudFront signed URL query strings (2026-09)

Starting in 3.1125.0, `@aws-sdk/cloudfront-signer` preserves literal `+` characters in query strings when signing URLs.

### CRC32C and SHA-1 implementations (2026-06)

The 3.1077.0 release adds CRC32C and SHA-1 implementations to `@aws-sdk/checksums`.

### SNS message signature validation (2026-11-aws-aws-sdk-js-v3-release-notes-1)

Version 3.1176.0 adds a modernized `sns-validator` to `@aws-sdk/lib-sns`. [Release change](https://github.com/aws/aws-sdk-js-v3/pull/8397)

### xxHash and SHA-512 checksums (2026-10-aws-aws-sdk-js-v3-release-notes)

Version 3.1160.0 adds xxHash and SHA-512 implementations to `@aws-sdk/checksums`.

## Protocols, tracing, and transport

### Clock-skew correction (2026-10-aws-aws-sdk-js-v3-release-notes)

Starting in 3.1150.0, the SDK skips clock-skew sampling for event-stream outputs. Version 3.1161.0 also excludes server processing time from the skew calculation.

### Mail Manager protocol support (2026-07)

The Mail Manager client adds Smithy RPC v2 CBOR alongside JSON 1.0. Account for CBOR when inspecting or decoding SDK traffic.

### Post-quantum TLS compatibility

The planned rollout for public HTTPS endpoints requires TLS 1.3 or later and a client TLS stack that supports hybrid ECDH and ML-KEM key agreement. SDK and CLI deployments may need updates to their TLS dependencies. The rollout plan also covers managed TLS termination in Elastic Load Balancing, API Gateway, and CloudFront, where existing certificates can be reused for hybrid key agreement.

### Smithy RPC protocols (2026-10-aws-aws-sdk-js-v3-release-notes)

Version 3.1148.0 adds Smithy RPC v2 CBOR alongside the existing JSON protocols for Performance Insights, Marketplace Agreement, Health, Translate, Firewall Manager, CodeConnections, and Keyspaces. Version 3.1160.0 adds Smithy RPC v2 JSON support to client generation.

### Smithy RPC v2 CBOR client expansion (2026-11-aws-aws-sdk-js-v3-release-notes-1)

Version 3.1167.0 adds CBOR alongside JSON 1.1 for ACM Private CA, Direct Connect, Directory Service, CloudHSM v2, Comprehend, MemoryDB, Shield, DataSync, Service Catalog, Textract, WorkSpaces, CodeBuild, Transcribe, CodeDeploy, Route 53 Domains, Resource Groups Tagging API, Cloud Map, and CodePipeline. Network Firewall gains CBOR alongside JSON 1.0. Account for CBOR when decoding or mocking traffic from these clients.

### Smithy RPC v2 CBOR client support (2026-07-2)

Version 3.1094.0 adds Smithy RPC v2 CBOR alongside the existing JSON protocols for Kendra Ranking, WorkSpaces Instances, AppStream, Backup Gateway, Billing and Cost Management Pricing Calculator, and Billing and Cost Management Recommended Actions. Application Insights gains CBOR in 3.1095.0, and 3.1100.0 removes CBOR from the Pricing Calculator and Recommended Actions clients.

### W3C trace-header propagation (2026-07)

Starting in 3.1082.0, the JavaScript v3 client core propagates W3C Trace Context headers such as `traceparent` and `tracestate`.

## Credential and token refresh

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

## Authentication and signing settings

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

## Retries and timeouts

### DynamoDB and long-poll retry behavior

DynamoDB and DynamoDB Streams default to four total attempts and a 25 ms transient-error base delay. Long-poll operations such as SQS `ReceiveMessage` apply a backoff delay before returning an error when the retry quota is depleted.

### Generated client socket timeouts (2026-11-aws-aws-sdk-js-v3-release-notes-1)

Starting in 3.1162.0, generated clients set a service-specific default socket timeout. [Release change](https://github.com/aws/aws-sdk-js-v3/pull/8396)

### JavaScript v3 retry default rollout (2026-11-aws-aws-sdk-js-v3-release-notes-1)

Version 3.1166.0 enables the 2026 retry behavior by default in JavaScript v3 clients.

### November 2026 retry defaults

The announced November 2026 rollout changes retry behavior for `standard` and `adaptive`, including when either mode is set explicitly. SDKs and tools that defaulted to `legacy`, including Java 2.x, Python, Ruby, PHP, C++, and the CLI, move to `standard` by default.

On releases with opt-in support, enable the update before the rollout with the environment variable below. After the rollout the flag is ignored, so override individual settings such as `max_attempts` or backoff, or set `AWS_RETRY_MODE=legacy` where supported to restore legacy behavior.

```sh
export AWS_NEW_RETRIES_2026=true
```

### Retry quota and backoff

The updated retry quota has 500 tokens and charges 14 for a transient-error retry and 5 for a throttling retry. The respective jittered backoffs start from 50 ms and 1,000 ms base delays, and quota exhaustion can stop retries before the attempt limit.
