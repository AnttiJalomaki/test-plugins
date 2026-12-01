---
name: aws-sdk-knowledge-patch
description: AWS SDK
version: null
license: MIT
metadata:
  author: Nevaberry
---


# AWS SDK compatibility guidance

Use this skill when updating AWS SDK dependencies, configuring authentication
or retries, or implementing the service APIs described in the references.
Load the reference matching the task for full API names, conditions, and examples.

## Reference index

| Reference | Topics |
| --- | --- |
| [Lifecycle, runtimes, and packaging](references/lifecycle-runtimes-and-packaging.md) | Maintenance and retirement, .NET migration, JavaScript packaging, language runtimes, wire protocols |
| [Client configuration, authentication, and retries](references/client-configuration-auth-and-retries.md) | Credential refresh, signing, TLS, retry defaults, endpoints, identity and session APIs |
| [Compute, deployment, and networking](references/compute-deployment-and-networking.md) | EC2, Auto Scaling, containers, CloudFormation, deployment, routing, edge delivery, recovery |
| [Observability, security, and governance](references/observability-security-and-governance.md) | Metrics, logs, traces, security services, certificates, keys, organization controls |
| [Serverless, AI runtimes, storage, and CDK](references/serverless-ai-storage-and-cdk.md) | Lambda durable execution, AgentCore, Agent Registry, Bedrock, SageMaker, S3, storage transfers, CDK |
| [Data, marketplace, and customer services](references/data-marketplace-and-customer-services.md) | Databases, analytics, streaming, customer engagement, media, health, billing, licensing |

## Breaking changes and deprecations

### Dependency and packaging changes

Maintenance releases contain only critical bug fixes and security updates;
support for new Regions and service API changes freezes when maintenance starts.
End of support stops releases, while published versions remain available
through public package managers.

Upgrade every `AWSSDK.*` package to 4.0.0 or later together. Mixing .NET V3 and V4
service packages causes conflicts through their shared `AWSSDK.Core` dependency.
V4 request and response collections default to `null`; check before iterating.
Set `Amazon.AWSConfigs.InitializeCollections = true;` to retain V3 initialization
during migration.

Starting in 3.1076.0, configure JavaScript v3 bundlers to resolve `dist-es`.
The `dist-cjs` build dropped bundler support, and 3.1077.0 removes its remaining
React Native bundling instructions.

The SDK release removes `@aws-sdk/client-iot-events`,
`@aws-sdk/client-iot-events-data`, `@aws-sdk/client-panorama`, and
`@aws-sdk/client-simspaceweaver` in 3.1077.0. Version 3.1155.0 drops
`@aws-sdk/client-finspace`, `@aws-sdk/client-finspace-data`, and
`@aws-sdk/client-tnb` following their service shutdowns.
Lookout for Equipment operations are deprecated starting in 3.1162.0;
the service reached end of support on October 7, 2026.

### Changed response shapes, limits, and defaults

- Entity Resolution deletes return HTTP 404 with `ResourceNotFoundException`
  for missing resources. Workflows treating absence as success must handle it.
- Inspector2 removes `Tags` from code security integration and scan configuration
  list results. RTB Fabric `GetResponderGateway` replaces `inboundLinksCount`
  with `linksRequestedCount`.
- GuardDuty AI Protection findings use a guardrails list; singular
  `GuardrailArn` and `GuardrailVersion` fields are deprecated.
- EKS deprecates `EncryptionConfig.resources`. Clusters running Kubernetes 1.28
  or later apply envelope encryption to all Kubernetes API data by default.
- EMR on EKS lowers the upper limit for both `maxInQueueDepth` and
  `maxConcurrency` from 10,000 to 1,000.
- Auto Scaling describe requests include managed resources by default.
  Set `IncludeManagedResources` to `false` to exclude them.
- CloudWatch `EnableTagEnrichment` defaults to `true`, adding resource ARN and
  tag labels to vended metrics for PromQL. Set it to `false` for basic enrichment
  without resource tags.
- STS raises maximum session token size to 4,096 bytes and removes the packed
  policy size limit. `PackedPolicySize` is deprecated.
- Network Firewall introduces the Firewall Proxy API and deprecates the
  Egress Proxy API in 3.1169.0.

### Marketplace and protocol compatibility

For new SaaS integrations, `ResolveCustomer` omits `CustomerIdentifier`.
Use `CustomerAWSAccountId` and `LicenseArn` in `BatchMeterUsage`.
Metering records are accepted up to 24 hours after the event; the separate
6-hour grace period at the end of a billing cycle still applies.

Smithy RPC v2 CBOR is added alongside existing JSON protocols for multiple
clients. Account for CBOR when inspecting, decoding, or mocking their traffic.
The packaging reference records the affected clients and the removal of CBOR
from Pricing Calculator and Recommended Actions.

## Retry and client configuration

The announced November 2026 rollout changes `standard` and `adaptive` retry
behavior even when either mode is explicitly configured. SDKs and tools that
defaulted to `legacy`, including Java 2.x, Python, Ruby, PHP, C++, and the CLI,
move to `standard`. JavaScript v3 enables this behavior in 3.1166.0.

On releases with opt-in support, `AWS_NEW_RETRIES_2026=true` enables the change
before rollout. After rollout the flag is ignored. Override individual settings
such as `max_attempts` or backoff, or use `AWS_RETRY_MODE=legacy` where supported
to restore legacy behavior.

The updated quota contains 500 tokens. Transient retries cost 14 tokens and
start from a jittered 50 ms base delay; throttling retries cost 5 tokens and
start from a jittered 1,000 ms base delay. Quota exhaustion can stop retries
before the attempt limit.

DynamoDB and DynamoDB Streams default to four total attempts and a 25 ms
transient-error base delay. Long-poll operations such as SQS `ReceiveMessage`
apply backoff before returning an error when the retry quota is depleted.

Generated JavaScript clients set a service-specific default socket timeout
starting in 3.1162.0. SSO refresh throttling is scoped to each session, and
the token provider awaits a refresh already in flight for concurrent callers.
Login refreshes use the sign-in Region recorded in the cache from 3.1167.0.

## Authentication and endpoint selection

Set `auth_scheme_preference`, `AWS_AUTH_SCHEME_PREFERENCE`, or, in Java 2.x and
Kotlin, `aws.authSchemePreference` to order `sigv4`, `sigv4a`, and `httpBearerAuth`.
Choices are comma-separated; spaces and tabs are ignored. Unset preferences,
or a service offering none of the preferred schemes, use service-model defaults.

Set `sigv4a_signing_region_set` or `AWS_SIGV4A_SIGNING_REGION_SET` for a default
comma-separated Region set only when SigV4a is selected. If unset, the request
determines the Region set. The authentication reference gives SDK support limits.

The regional STS endpoint default applies to the Python, PHP, C++, and .NET SDKs
and Tools for PowerShell. Use `legacy` where supported to retain the previous
endpoint behavior. CLI v1 defaults to the global endpoint.

The planned public HTTPS rollout requires TLS 1.3 or later and hybrid ECDH and
ML-KEM key agreement support in the client TLS stack. SDK and CLI deployments
may need TLS dependency updates. Existing certificates can be reused for hybrid
key agreement on the managed TLS termination covered by the rollout plan.

## S3 transfers, vectors, and DynamoDB

`@aws-sdk/lib-transfer-manager` supports local directory uploads, file downloads,
worker-thread downloads, and directory downloads. Version 3.1152.0 publishes it
as a preview package. Its file-download `O_DIRECT` path is opt-in.
Upload handling honors a file read stream's byte range; workers honor the
declared checksum algorithm and retry `UploadPart`.

`@aws-sdk/lib-storage` corrects symlink stream sizing and aborts uploads when
the part count does not match. Multipart abort handling includes
`CompleteMultipartUpload` failures; CRC64NVME checksums are preserved through
completion. The storage reference gives the respective release conditions.

Create an S3 Vectors bucket and index through `s3vectors`. Set dimension to the
embedding model's output length and choose cosine or Euclidean distance.
An index supports up to 2 billion vectors, and `--top-k` accepts up to 100.
A vector can have up to 50 metadata keys; up to 10 can be designated
non-filterable at index creation. Query embeddings use a `float32` JSON array.
Metadata prefiltering for filtered queries can improve recall.

DynamoDB `ExportTableToPointInTime` accepts `FilterExpression`,
`ProjectionExpression`, and `KeyConditionExpression`. Use `StartBulkPutItems`
to load an S3 dataset asynchronously into an existing table.
Batch-get paginators in the low-level and document clients iterate results
across requests when a batch has unprocessed keys.

## Lambda durable execution

Durable execution is a creation-time setting. Bundle the durable execution SDK
with the deployment and use a supported runtime. Invoke a published function
version to keep replay on the same code. Reusing the durable execution name
makes repeated invocations return the existing execution.

Replay starts at the handler entry point and skips completed steps. Exceptions
inside a step trigger its retry strategy; unhandled exceptions outside a step
fail the execution. `context.logger` suppresses duplicate logs during replay.

Use `context.wait()` for duration-based suspension and `context.wait_for_condition()`
for polling. For external completion, create a callback, send its `callback_id`
from a durable step, and call `callback.result()` to suspend. Complete it through
`SendDurableExecutionCallbackSuccess` or `SendDurableExecutionCallbackFailure`.

Checkpoints, callback completion payloads, and error details can be up to 1 MB.
Use `PauseDurableExecution`, `ResumeDurableExecution`, and `DeleteDurableExecution`
to administer individual executions. The separate durable testing SDK supports
local pytest runs without cloud credentials; use SAM CLI for integration testing.

## AgentCore and infrastructure workflows

The `bedrock-agentcore-starter-toolkit` provides the CLI. `configure` can provision
the IAM execution role and ECR repository. A `BedrockAgentCoreApp` handler with
`@app.entrypoint` receives the JSON payload from `invoke`.

Use `MemoryClient.create_memory_and_wait` with `strategies=[]` for short-term
storage. Adding a strategy to an existing store applies it to new events.
`IngestData` writes directly to long-term memory.

Gateway exposes Smithy service models, Lambda functions, and OpenAPI
specifications through MCP. Configure inbound caller authorization independently
from outbound target authentication. Gateway MCP tool listing can disable
pagination and return the entire list in one response in limited preview.

The starter toolkit enables observability in its generated configuration by
default. Runtime trace delivery to CloudWatch requires account-wide Transaction
Search and execution-role telemetry permissions.

CloudFormation `CreateStack` and `UpdateStack` automatically run pre-deployment
validation unless `DisableValidation: true` is passed. Set `DeploymentConfig`
to opt into Express mode, which completes stack operations once resource
configuration is applied. `ForceRollback` in `ContinueUpdateRollback` can complete
a rollback when individual resources cannot be reverted, recording them as skipped.

CDK `aws-cdk-lib` composes reusable behavior on L1, L2, and custom constructs with
`construct.with(mixin)`. Use `Mixins.of()` to select constructs within a scope
by resource type or path pattern before applying a mixin.
