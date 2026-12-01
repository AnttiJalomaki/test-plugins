# Serverless, AI runtimes, storage, and CDK

## S3 transfers and multipart uploads

### Multipart completion failure and checksum handling (2026-11-aws-aws-sdk-js-v3-release-notes-1)

Starting in 3.1166.0, `@aws-sdk/lib-storage` includes failures from `CompleteMultipartUpload` in its multipart abort handling. Version 3.1170.0 preserves CRC64NVME checksums through multipart completion.

### Multipart uploads from symlink paths (2026-09-aws-aws-sdk-js-v3-release-notes)

In 3.1128.0, `@aws-sdk/lib-storage` corrects stream sizing when uploading through a symlink and aborts the upload if the part count does not match.

### S3 multipart object version IDs (2026-11-aws-aws-sdk-js-v3-release-notes-1)

On versioned buckets, `AbortMultipartUpload`, `CreateMultipartUpload`, `ListParts`, `UploadPart`, and `UploadPartCopy` return the object version ID in a response header. `ListMultipartUploads` returns version IDs in the response body.

### S3 multipart part retrieval (2026-11-aws-aws-sdk-js-v3-release-notes-2)

Call `GetPart` to retrieve an individual part from a multipart upload that is still in progress or has completed.

### S3 Transfer Manager direct file downloads (2026-10-aws-aws-sdk-js-v3-release-notes)

Version 3.1147.0 adds an opt-in `O_DIRECT` path for file downloads. [Release change](https://github.com/aws/aws-sdk-js-v3/pull/8319)

### S3 Transfer Manager directory downloads (2026-09)

Version 3.1126.0 adds directory downloads from S3 to `@aws-sdk/lib-transfer-manager`.

### S3 Transfer Manager directory uploads (2026-06)

In 3.1077.0, `@aws-sdk/lib-transfer-manager` adds `uploadDirectory` for uploading a local directory to S3.

### S3 Transfer Manager file downloads (2026-08-2)

Version 3.1114.0 adds a file-based download API and support for worker-thread downloads to `@aws-sdk/lib-transfer-manager`.

### S3 Transfer Manager preview (2026-10-aws-aws-sdk-js-v3-release-notes)

Version 3.1152.0 publishes `@aws-sdk/lib-transfer-manager` as a preview package.

### S3 Transfer Manager upload handling (2026-10-aws-aws-sdk-js-v3-release-notes)

Starting in 3.1145.0, an upload from a file read stream honors its byte range. Workers honor the declared checksum algorithm starting in 3.1148.0 and retry `UploadPart` starting in 3.1149.0.

## Lambda functions, runtimes, and connectivity

### Lambda authentication for self-managed Kafka (2026-10-aws-aws-sdk-js-v3-release-notes)

Self-managed Kafka event source mappings support OAuth 2.0 (`OAUTHBEARER`), IAM, and IAM with `OAUTHBEARER`. OAuth 2.0 is also available for Confluent Schema Registry.

### Lambda code in a self-managed S3 bucket (2026-06)

Lambda can reference function code in an S3 bucket you manage, allowing you to keep a single copy of the code and manage its storage limits.

### Lambda customer-managed runtimes (2026-11-aws-aws-sdk-js-v3-release-notes-1)

Publish, version, and alias customer-managed runtimes through Lambda Core. Select a custom runtime through `CreateFunction` or `UpdateFunctionConfiguration` and use the runtime controls to follow updates or pin a version.

### Lambda dependency failure reason (2026-07-2)

Handle `DependencyError` in `StateReasonCode` and `LastUpdateStatusReasonCode` for function failures caused by an upstream dependency or service.

### Lambda Event Function timeout (2026-11-aws-aws-sdk-js-v3-release-notes-1)

Lambda Event Functions now support a timeout of up to 30 minutes.

### Lambda function policies as JSON (2026-08-2)

Create, retrieve, update, and delete Lambda function resource-based policies as complete JSON documents.

### Lambda Managed Instances GPU memory (2026-11-aws-aws-sdk-js-v3-release-notes-1)

On Lambda Managed Instances with GPU capacity, use `AcceleratorConfig` on `CreateFunction` or `UpdateFunctionConfiguration` to set accelerator memory.

### Lambda managed-instance logging (2026-07-2)

Set `TelemetryConfig` on a Lambda Managed Instances capacity provider to configure the system log level and a custom log group.

### Lambda MicroVM errors and image statuses (2026-08-2)

Handle `InsufficientCapacityException` from `RunMicrovm` and `ConflictException` from `CreateMicrovmAuthToken` or `CreateMicrovmShellAuthToken` for an unregistered MicroVM. `ListManagedMicrovmImageVersions` reports `AVAILABLE` or `DEPRECATED` lifecycle status.

### Lambda Network Connector internet access (2026-11-aws-aws-sdk-js-v3-release-notes-1)

Lambda Network Connectors support service-managed Elastic IP addresses for public internet egress without a NAT gateway.

### Lambda Network Connector versions (2026-10-aws-aws-sdk-js-v3-release-notes)

Network Connectors can give Lambda Web Functions access to private VPC resources. Each connector update creates an immutable version, and function revisions pin to a version so networking changes can roll out separately.

### Lambda queue consumption for self-managed Kafka (2026-10-aws-aws-sdk-js-v3-release-notes)

When creating a self-managed Kafka event source mapping, set `SelfManagedKafkaEventSourceConfig.ConsumptionMode` to `"Queue"` to consume the topic as a queue.

### Lambda runtime identifiers (2026-07-2)

Lambda adds `java8.al2023`, `java11.al2023`, and `java17.al2023` in 3.1086.0 and adds `python3.15` and `nodejs26.x` in 3.1099.0.

### Lambda S3 direct access (2026-09)

Explicitly enable or disable S3 direct access for function file reads independently of the function's memory size.

### Lambda Web Functions client (2026-10-aws-aws-sdk-js-v3-release-notes)

Version 3.1147.0 removes operations that were unavailable for general use, and 3.1150.0 announces general availability through `@aws-sdk/client-lambda-web`.

## SageMaker

### SageMaker accelerator partitions (2026-10-aws-aws-sdk-js-v3-release-notes)

Set `AcceleratorPartitionLayouts` on an endpoint's `ProductionVariant`, then use `ComputeResourceRequirements.AcceleratorPartitionType` when deploying an inference component. The partition layout lets multiple models share a GPU in hardware-isolated MIG partitions on supported P4d, P5, G7, and G7e instances.

### SageMaker Batch Transform G6e instances (2026-08-3)

G6e instances are available for SageMaker Batch Transform jobs.

### SageMaker Feature Store partial updates (2026-09)

Select the Standard V2 online store when creating a feature group, or change the storage type of an existing feature group with `UpdateFeatureGroup`. Use the Feature Store Runtime client's `UpdateRecord` operation to update individual features of an existing online record.

### SageMaker Feature Store record operations (2026-06)

The Feature Store Runtime client adds `ListRecords` to enumerate records and `BatchWriteRecord` to write records in batches.

### SageMaker G7 capacity (2026-08)

HyperPod supports `g7.2xlarge`, `g7.4xlarge`, `g7.8xlarge`, `g7.12xlarge`, `g7.24xlarge`, and `g7.48xlarge`. The G7 family is also available for SageMaker Training and Processing.

### SageMaker G7 model optimization (2026-08-2)

SageMaker model optimization jobs can run on `ml.g7` instances in supported Regions.

### SageMaker HyperPod multi-Region inference (2026-11-aws-aws-sdk-js-v3-release-notes-1)

Use a HyperPod Global Inference Gateway to route inference across clusters in multiple Regions. Send requests with `InvokeGlobalInferenceGateway` or `InvokeGlobalInferenceGatewayWithResponseStream` from `@aws-sdk/client-sagemaker-gateway-runtime`.

### SageMaker inference optimization inputs (2026-07-2)

`CreateAIRecommendationJob` accepts `AdapterSource` for LoRA adapters. `CreateOptimizationJob` accepts `TrainingPlanArns` and supports the `ml.g7e` and `ml.p6-b200` families.

### SageMaker instance preferences (2026-09-aws-aws-sdk-js-v3-release-notes)

SageMaker Training and Processing accept an `InstancePreferences` list for specifying multiple instance types.

### SageMaker model customization sequence length (2026-08)

SageMaker Training accepts `SequenceLength` for model customization.

### SageMaker notebook maintenance statuses (2026-08)

Notebook instance status handlers need to accept the maintenance lifecycle statuses returned by SageMaker.

### SageMaker Partner App identity and MLflow encryption (2026-08-2)

`CreatePartnerApp` and `UpdatePartnerApp` support IAM Identity Center. `CreateMlflowApp` and `DescribeMlflowApp` support customer-managed KMS keys.

### SageMaker prefix-aware endpoint routing (2026-08)

Select prefix-aware routing in `CreateEndpointConfig` and set `PrefixLength` and `ConcurrencyThreshold` in `PrefixAwareRoutingConfig` to route requests sharing a prompt prefix to the same instance. `InvokeEndpoint` and `InvokeEndpointWithResponseStream` accept the optional `PrefixAwareId` routing hint to differentiate requests sharing a prefix.

### SageMaker training session clients (2026-10-aws-aws-sdk-js-v3-release-notes)

Use the SageMaker client to manage the training session lifecycle and `@aws-sdk/client-sagemakertrainingsessionruntime` for operations within an active session, including asynchronous training, sampling, and streaming inference.

## AgentCore Gateway

### AgentCore Gateway authorizer scope mapping (2026-07)

The Gateway inbound authorizer can map the scopes it allows to a separate set of scopes it advertises.

### AgentCore Gateway connector versions (2026-07-2)

Specify a connector version on a Gateway target to pin its tool schema. The web-search connector version `1.2.0` adds agent-side domain and publication-date filtering and administrator-managed domain allowlists.

### AgentCore Gateway MCP tool listing (2026-09-aws-aws-sdk-js-v3-release-notes)

In limited preview, an AgentCore Gateway can disable pagination on MCP tool listing and return the entire list in one response.

### AgentCore Gateway model routing (2026-10-aws-aws-sdk-js-v3-release-notes)

Gateway rules can match the requested model, route to a specific model, and fall back across inference targets with an optional circuit breaker.

### AgentCore Gateway private certificate authorities (2026-09-aws-aws-sdk-js-v3-release-notes)

Pass `certificateConfigurations` on `CreateGatewayTarget` or `UpdateGatewayTarget` to trust a private CA for a target. Reference its PEM-encoded CA certificate in S3 or Secrets Manager.

### AgentCore Gateway rate limits (2026-08)

Configure scoped Gateway limits for request rates, token consumption rates, and active connections.

### AgentCore Gateway rate-limit scope (2026-10-aws-aws-sdk-js-v3-release-notes)

Gateway rate limits can use a request header or a request body field to determine which requests share a limit.

### AgentCore Gateway target compatibility

Gateway exposes Smithy service models, Lambda functions, and OpenAPI specifications through MCP. Inbound caller authorization and outbound authentication to the target are configured independently.

### AgentCore Gateway web ACLs (2026-06)

WAF accepts Bedrock AgentCore Gateway resources in `AssociateWebACL`, `DisassociateWebACL`, `GetWebACLForResource`, and `ListResourcesForWebACL`.

### AgentCore streaming gateway interception (2026-11-aws-aws-sdk-js-v3-release-notes-1)

Set `responseInterceptionMode: "STREAM"` with `responseStreamingConfiguration` to let a gateway response interceptor process streaming events in batches for HTTP and inference targets.

## Lambda durable execution

### Lambda durable execution administration (2026-11-aws-aws-sdk-js-v3-release-notes-1)

Manage individual durable executions with `PauseDurableExecution`, `ResumeDurableExecution`, and `DeleteDurableExecution`.

### Lambda durable execution encryption (2026-07)

Configure a customer-managed KMS key in a function's durable configuration to encrypt its durable execution data.

### Lambda durable execution payloads (2026-10-aws-aws-sdk-js-v3-release-notes)

Checkpoints, callback completion payloads, and error details can be up to 1 MB. Chained invocations can pass an optional X-Ray trace header to link a child invocation to the initiating span.

### Lambda durable function compatibility

Durable execution is a creation-time setting. Bundle the durable execution SDK with the deployment and use a supported runtime, such as the launch runtimes Node.js 22/24 and Python 3.13/3.14.

### Lambda durable invocation and status events

Invoke a published function version to keep replay on the same code, and reuse the same durable execution name to make repeated invocations return the existing execution. Match status changes on the default EventBridge bus with `{"source":["aws.lambda"],"detail-type":["Durable Execution Status Change"]}`.

### Lambda durable local testing

The separate durable testing SDK supports local pytest runs without cloud credentials. Use the SAM CLI for integration testing.

### Lambda durable steps and replay

Replay starts at the handler entry point and skips completed steps. Exceptions inside a step trigger its retry strategy, unhandled exceptions outside a step fail the execution, and `context.logger` suppresses duplicate logs during replay.

```python
from aws_durable_execution_sdk_python import durable_execution, durable_step
from aws_durable_execution_sdk_python.config import StepConfig
from aws_durable_execution_sdk_python.retries import RetryStrategyConfig, create_retry_strategy

@durable_step
def confirm(step_context, order_id):
    return {"order_id": order_id, "status": "confirmed"}

@durable_execution
def lambda_handler(event, context):
    retry = create_retry_strategy(RetryStrategyConfig(max_attempts=3, backoff_rate=2.0))
    return context.step(confirm(event["order_id"]), config=StepConfig(retry_strategy=retry))
```

### Lambda durable suspension and callbacks

`context.wait()` suspends for a duration, and `context.wait_for_condition()` supports polling. For external completion, create a callback with `context.create_callback(name="approval", config=CallbackConfig(timeout=Duration.from_minutes(3)))`, send its `callback_id` from a durable step, and call `callback.result()` to suspend. The external system uses that ID with `SendDurableExecutionCallbackSuccess` or `SendDurableExecutionCallbackFailure`.

## S3 access, lifecycle, and replication

### Cross-account S3 Access Grants (2026-11-aws-aws-sdk-js-v3-release-notes-1)

Supply `InstanceScope` to `GetDataAccess` or `ListCallerAccessGrants` to use cross-account access grants.

### S3 Access Grants by directory name or claim (2026-11-aws-aws-sdk-js-v3-release-notes-2)

Directory user and directory group grants accept usernames and group names alongside IAM Identity Center IDs. Use the `ATTRIBUTE` grantee type to grant access based on runtime claims from the identity provider.

### S3 backup recovery-point access (2026-08)

Create a read-only access point for an S3 recovery point in AWS Backup to access the data through S3 APIs without initiating a restore.

### S3 bucket default storage class (2026-11-aws-aws-sdk-js-v3-release-notes-2)

Set a bucket's default storage class to Intelligent-Tiering to apply it to newly stored objects.

### S3 Intelligent-Tiering inventory dates (2026-09-aws-aws-sdk-js-v3-release-notes)

Include `IntelligentTieringReferenceDate` as an optional S3 Inventory field to report the reference date used for tier-transition eligibility. Rows for objects outside the Intelligent-Tiering storage class leave the field blank.

### S3 lifecycle transition timing (2026-07-2)

S3 removed the 30-day minimum before a lifecycle transition to `STANDARD_IA` or `ONEZONE_IA`.

### S3 Object Lock variable retention (2026-09-aws-aws-sdk-js-v3-release-notes)

S3 and S3 Control Object Lock APIs accept `EventHold` and `EventHoldDuration` at the object level and `DefaultEventHoldDuration` at the bucket level.

### S3 replication exclusions and multi-Region keys (2026-11-aws-aws-sdk-js-v3-release-notes-1)

Use `Not` in a replication rule filter to exclude prefixes or object tags. Set `Destination.EncryptionConfiguration.UseSourceMultiRegionKey` to encrypt replicas with the related replica of the source KMS multi-Region key in the destination Region.

## AgentCore Runtime and Harness

### AgentCore Browser and Code Interpreter storage (2026-07-2)

Browser and Code Interpreter can mount S3 Files and EFS file systems through access points.

### AgentCore harness endpoint identifiers (2026-07-2)

Use the `harness-endpoint` resource segment in `HarnessEndpointArn` values.

### AgentCore Harness lifecycle configuration (2026-09-aws-aws-sdk-js-v3-release-notes)

The AgentCore Harness supports invocation and tool-call lifecycle hooks with Lambda, SNS, or EventBridge targets. Set `apiBase` for a custom compatible endpoint.

### AgentCore Harness MCP signing (2026-11-aws-aws-sdk-js-v3-release-notes-1)

The Harness MCP connector tool supports SigV4 signing for tool requests.

### AgentCore harness request and stream metadata (2026-07-2)

`InvokeHarness` accepts `traceparent`, `tracestate`, `baggage`, and `X-Amzn-Trace-Id`. Read `toolResultMetadata` from streaming content block deltas for MCP tool result metadata.

### AgentCore Runtime S3 mounts and privilege mode (2026-11-aws-aws-sdk-js-v3-release-notes-1)

Mount S3 in a runtime using `s3BucketMount` with an optional per-session key prefix. Capacity providers accept `operatingSystemConfiguration.privilegeMode` values of `STANDARD` and `PRIVILEGED`.

### AgentCore Runtime session endpoints (2026-10-aws-aws-sdk-js-v3-release-notes)

`InvokeAgentRuntime` can return `sessionEndpointUrl` for the runtime session.

### AgentCore Runtime starter toolkit

The `bedrock-agentcore-starter-toolkit` package provides the CLI, and `configure` can provision the IAM execution role and ECR repository. A `BedrockAgentCoreApp` handler decorated with `@app.entrypoint` receives the JSON payload from `invoke`.

```sh
agentcore configure --entrypoint my_agent.py
agentcore launch --local
agentcore invoke --local '{"prompt":"Hello"}'
agentcore launch
agentcore status
agentcore invoke '{"prompt":"Hello"}'
```

### AgentCore Runtime warmup and memory (2026-11-aws-aws-sdk-js-v3-release-notes-1)

Configure warmup lifecycle hooks through `hooksConfiguration` and runtime memory through `resourceConfigurations`.

### AgentCore Runtime x86 CPU configuration (2026-11-aws-aws-sdk-js-v3-release-notes-2)

AgentCore Runtime CPU configurations support x86 through the AgentCore control client.

### AgentCore runtimes on customer EC2 instances (2026-08)

Create a capacity provider to launch AgentCore runtimes on your EC2 instances. AgentCore supports deleting an active session on a runtime instance launched through the provider.

### AgentCore trace delivery

The starter toolkit enables observability in the generated configuration by default. To deliver Runtime traces to CloudWatch, enable account-wide Transaction Search and grant the execution role telemetry permissions.

```sh
aws xray update-trace-segment-destination --destination CloudWatchLogs
aws xray update-indexing-rule --name Default --rule '{"Probabilistic":{"DesiredSamplingPercentage":1}}'
```

### AgentCore web search (2026-11-aws-aws-sdk-js-v3-release-notes-1)

`InvokeWebSearch` returns ranked results with page-text extracts and supports domain and publication-time filters. Starting in 3.1177.0, it accepts non-English queries and a `userLocation` value containing a two-letter ISO 3166-1 country code.

## AgentCore identity and payments

### AgentCore and Agent Registry OAuth discovery (2026-11-aws-aws-sdk-js-v3-release-notes-1)

Custom JWT authorizers in AgentCore and Agent Registry accept OAuth 2.0 Authorization Server Metadata discovery URLs (RFC 8414). AgentCore also supports discovery URLs and private CAs for custom OAuth 2.0 credential providers, private CAs for custom JWT authorizers, and `domainOverride` on JWT-authorized gateways behind a proxy or custom domain.

### AgentCore Identity consent portals (2026-09)

Manage Consent Portals through the AgentCore control-plane client so end users can grant agents OAuth authorization to access resources.

### AgentCore Identity credentials

Use `bedrock_agentcore.services.identity.IdentityClient.create_workload_identity(name="my-agent")` to establish a workload identity. `create_oauth2_credential_provider` takes a dictionary with `name`, `credentialProviderVendor`, and the vendor-specific configuration under `oauth2ProviderConfigInput`, while `create_api_key_credential_provider` takes `{"name": "service-key", "apiKey": api_key}`. Use `@requires_access_token` with the OAuth provider name and scopes on functions that need a token.

### AgentCore OAuth Private Key JWT (2026-07-2)

Configure an OAuth 2.0 credential provider to authenticate to the token endpoint with a JWT client assertion signed by a customer-managed asymmetric KMS key.

### AgentCore Payments configuration and protocols (2026-08)

AgentCore Payments supports customer-managed KMS keys, Marketplace subscriptions, and QuickCreate. The runtime supports Machine Payments Protocol (MPP) and the x402 `upto` payment scheme.

### AgentCore payments through an application payment provider (2026-11-aws-aws-sdk-js-v3-release-notes-2)

AgentCore Payments supports buyer-approved payments through your own payment service provider. AgentCore handles credentials, buyer approval, and the audit trail.

### AgentCore x402 billing (2026-11-aws-aws-sdk-js-v3-release-notes-1)

Use the service-managed payment instrument `aws.agentcorepayments.awsbilling.v1` with `ProcessPayment` for eligible x402 Marketplace purchases billed to your account.

## AgentCore evaluations

### AgentCore batch evaluation trace selection (2026-09-aws-aws-sdk-js-v3-release-notes)

A batch evaluation can select specific traces within a session. Specify up to 100 trace IDs per session.

### AgentCore evaluation limits (2026-09)

An online evaluation configuration can use up to 25 evaluators. CloudWatch Logs sources support up to 10 log groups for online evaluation and up to 10 per `CloudWatchLogsSource` for batch evaluation.

### AgentCore evaluation log and metric routing (2026-09)

Select trace sources by CloudWatch log group name prefix. Send results to a custom log group or to the source log group, and configure the metrics namespace.

### AgentCore OpenResponses evaluators (2026-07-2)

`CreateEvaluator` and `UpdateEvaluator` accept an OpenResponses model configuration for model-graded evaluations.

### AgentCore recommendation evaluation input (2026-08)

The AgentCore recommendation API accepts an online evaluation ARN as input.

### AgentCore third-party evaluation dataset schema (2026-08-2)

Use the `THIRDPARTYEVALUATIONV1` dataset schema for third-party evaluations.

### AgentCore third-party evaluators (2026-08)

AgentCore supports managed third-party evaluators and third-party templates for custom evaluators.

## Bedrock retrieval and inference

### Agentic retrieval with AgentCore Memory (2026-08)

Pass `memoryConfiguration` to `AgenticRetrieveStream` to continue a session from short-term memory and retrieve from long-term memory.

### Bedrock Agentic Retrieve endpoint configuration (2026-09-aws-aws-sdk-js-v3-release-notes)

Agentic Retrieve supports the Mantle Responses endpoint through `MantleFoundationModel`, with an optional `projectId`.

### Bedrock Knowledge Bases document ACLs (2026-08)

Use `CheckIngestedDocumentAcl` to check a user's access to an ingested document and `GetIngestedDocumentAcl` to read its allow and deny entries.

### Bedrock managed knowledge base sync schedules (2026-08-3)

Set the optional `syncSchedule` on `CreateDataSource` or `UpdateDataSource` to run a managed knowledge base connector sync daily, weekly, or monthly.

### Bedrock mid-conversation tool changes (2026-07-2)

`Converse` and `ConverseStream` allow the tool configuration to change during a conversation.

### Bedrock model data retention (2026-09)

Bedrock adds AWS REVIEW as a supported data retention mode for models.

### Bedrock project context for inference (2026-11-aws-aws-sdk-js-v3-release-notes-1)

Pass a project ID or ARN as `projectIdentifier` to `InvokeModel`, `InvokeModelWithResponseStream`, `Converse`, or `ConverseStream`. Bedrock also supports project context for model and inference profile discovery.

### Bedrock prompt optimization inference profiles (2026-08-2)

`CreateAdvancedPromptOptimizationJob` accepts an inference profile ID, an inference profile ARN, or an application inference profile ARN as the target model.

### Bedrock retrieval instructions (2026-10-aws-aws-sdk-js-v3-release-notes)

Create and version retrieval instructions for a Bedrock Knowledge Base, then select an instruction and optionally its version in `AgenticRetrieveStream`. The trace reports the instruction and version applied to the request.

## Storage, backup, and data movement

### Backup for external workloads (2026-11-aws-aws-sdk-js-v3-release-notes-2)

Backup supports on-premises and self-managed workloads. The SDK adds the `@aws-sdk/client-backup-external` package for external workloads.

### DataSync Enhanced mode locations (2026-07-2)

Enhanced mode supports agentless EFS and FSx for Lustre locations and agent-based HDFS with TDE, Azure Blob, and object storage locations. It also supports multiple HDFS NameNodes for high availability and agent deployment on Hyper-V.

### DataSync federated storage identity (2026-11-aws-aws-sdk-js-v3-release-notes-1)

DataSync Azure Blob Storage and object storage locations can use OIDC workload identity federation to authenticate to Azure and Google Cloud Storage.

### EFS and S3 Files mounts outside a VPC (2026-11-aws-aws-sdk-js-v3-release-notes-2)

EFS and S3 Files support mounting file systems from outside your VPC.

### Transfer Family SFTP credential rotation (2026-09)

Configure an ordered list of Secrets Manager version stages for secret retrieval by an SFTP connector. This supports rotation when the remote server changes credentials on a different schedule.

### Transfer Family SFTP host keys (2026-10-aws-aws-sdk-js-v3-release-notes)

Transfer Family supports storing SFTP server host keys in Secrets Manager in the server owner's account. This allows the server identity to be carried across migrations and failovers.

### Transfer Family SFTP listener options (2026-09-aws-aws-sdk-js-v3-release-notes)

Transfer Family preserves the original client IP using Proxy Protocol v2 for SFTP servers behind a Network Load Balancer. Public SFTP servers support up to three custom ports with a per-port choice of server-talk-first or client-talk-first.

## Agent Registry

### Agent Registry custom metadata (2026-09-aws-aws-sdk-js-v3-release-notes)

Define a typed metadata schema on the registry and attach key-value metadata to records. Schemas are additive, enforcement is progressive, and records report compliance with the current schema. Discovery returns custom metadata and supports `eq`, `ne`, and `in` filters on `customMetadata` fields.

### Agent Registry general availability and descriptors (2026-08-3)

Agent Registry reached general availability for the control-plane and data-plane clients in 3.1122.0. The data-plane model adds HTTP and AGUI descriptors in 3.1123.0.

### Agent Registry preview clients (2026-08)

The JavaScript v3 SDK adds `@aws-sdk/client-agent-registry` and `@aws-sdk/client-agent-registry-control` for the Agent Registry public preview.

### Agent Registry skill packages (2026-11-aws-aws-sdk-js-v3-release-notes-1)

Upload a ZIP or sync `SKILL.md` or a full package from S3 or GitHub. GitHub sync uses OAuth 2.0 user authorization. `GetRegistryRecord` and `BatchGetDiscoverableRegistryRecord` return short-lived download URLs and SHA-256 checksums, and `SearchDiscoverableRegistryRecords` accepts `searchType` values of `KEYWORD`, `SEMANTIC`, and `HYBRID`.

## AgentCore Memory

### AgentCore long-term memory strategies

Adding a strategy to an existing store applies it to new events. For the strategy below, query extracted facts with `client.retrieve_memories(memory_id=memory["id"], namespace="/facts/user-123", query="device")`.

```python
from bedrock_agentcore.memory import MemoryClient

client = MemoryClient(region_name="us-east-1")
memory = client.create_memory_and_wait(
    name="Support",
    description="Support conversations",
    strategies=[{"semanticMemoryStrategy": {"name": "facts", "namespaces": ["/facts/{actorId}"]}}],
)
```

### AgentCore Memory connector access controls (2026-08)

Managed AgentCore Gateway HTTP connectors support fine-grained access control for AgentCore Memory.

### AgentCore Memory event payloads and namespaces (2026-08-2)

AgentCore Memory supports flexible namespaces. `CreateEvent` accepts non-conversational payloads.

### AgentCore Memory SDK

Use `MemoryClient.create_memory_and_wait` with `strategies=[]` for short-term storage. Write turns with `create_event(memory_id=memory_id, actor_id="user-123", session_id="session-456", messages=[("Hello", "USER")])` and load recent turns with `list_events`.

### Direct ingestion into AgentCore long-term memory (2026-08-3)

Call `IngestData` to write data directly to AgentCore long-term memory.

## Kinesis and EventBridge

### EventBridge enhanced custom buses (2026-09-aws-aws-sdk-js-v3-release-notes)

Version 3.1140.0 introduces `@aws-sdk/client-eventbridgev2` for enhanced custom buses. These buses support ordered delivery, deduplication, open event formats, and cross-account sharing.

### EventBridge managed bus ownership (2026-09-aws-aws-sdk-js-v3-release-notes)

The `DescribeEventBus` and `ListEventBuses` responses include `ManagedBy`, which identifies the service that created the bus on your behalf.

### EventBridge v2 webhooks and MSK delivery (2026-11-aws-aws-sdk-js-v3-release-notes-1)

Webhook event sources accept HTTPS events authenticated by static token, HTTP Basic, or HMAC. MSK subscribers deliver to topics on MSK and MSK Serverless. To publish from Scheduler to a v2 bus, set `Target.EventBridgePutEventsV2Parameters` or `Target.EventBridgePutRawEventsParameters`.

### Kinesis data-plane dry runs (2026-09)

Set `DryRun: true` on a supported data-plane request to check permissions and request parameters. Treat `DryRunOperationException` as successful validation.

### Kinesis delivery channels (2026-08-3)

Use `CreateChannel` to deliver Kinesis Data Streams data to an S3 Tables Iceberg table or a general-purpose S3 bucket. Manage channels with `UpdateChannel`, `DeleteChannel`, `DescribeChannel`, and `ListChannels`.

### Kinesis on-demand record distribution (2026-09-aws-aws-sdk-js-v3-release-notes)

For an on-demand stream, set the record distribution strategy to `AUTO` to have Kinesis spread records evenly across shards. Configure it through `CreateStream` or change it with `UpdateStreamRecordDistributionStrategy`.

### Kinesis on-demand stream queues (2026-11-aws-aws-sdk-js-v3-release-notes-1)

Use `CreateQueue` to add a queue to an on-demand stream. Consumers call `ReceiveQueueRecords`, `AcknowledgeQueueRecords`, and `UpdateQueueRecordsVisibility`. Starting in 3.1173.0, the SDK treats both `ReceiveQueueRecords` and `ReceiveDeadLetterQueueRecords` as long-poll operations.

## MWAA

### Clearing MWAA S3 paths (2026-09)

Pass an empty string for `PluginsS3Path`, `RequirementsS3Path`, or `StartupScriptS3Path` in `UpdateEnvironment` to clear the corresponding path.

```js
import { MWAAClient, UpdateEnvironmentCommand } from '@aws-sdk/client-mwaa'

const mwaa = new MWAAClient({})
await mwaa.send(new UpdateEnvironmentCommand({
  Name: 'example',
  PluginsS3Path: '',
}))
```

### MWAA Serverless on-behalf-of scheduling (2026-11-aws-aws-sdk-js-v3-release-notes-2)

The MWAA Serverless client supports on-behalf-of scheduling.

## CDK

### CDK Mixins

`aws-cdk-lib` supports composing reusable behavior on L1, L2, and custom constructs with `construct.with(mixin)`. Use `Mixins.of()` to select constructs within a scope by resource type or path pattern before applying a mixin.

## S3 Vectors

### S3 Vectors encryption and deployment

Indexes inherit bucket encryption by default and can specify a different KMS key at creation. Vector buckets and indexes support tagging, and S3 Vectors supports CloudFormation deployment and PrivateLink connectivity.

### S3 Vectors index setup

Create a dedicated vector bucket and index through `s3vectors`. Set the index dimension to the embedding model's output length and choose cosine or Euclidean distance.

```sh
aws s3vectors create-vector-bucket --vector-bucket-name "$BUCKET"
aws s3vectors create-index --vector-bucket-name "$BUCKET" --index-name "$INDEX" \
  --data-type float32 --dimension "$DIMENSION" --distance-metric cosine \
  --metadata-configuration 'nonFilterableMetadataKeys=AMAZON_BEDROCK_TEXT,AMAZON_BEDROCK_METADATA'
```

### S3 Vectors metadata prefiltering (2026-09-aws-aws-sdk-js-v3-release-notes)

S3 Vectors supports metadata prefiltering for filtered queries, which can improve recall.

### S3 Vectors query metadata

An index supports up to 2 billion vectors and `--top-k` accepts up to 100. A vector can carry up to 50 metadata keys, with up to 10 designated non-filterable at index creation for payloads such as Knowledge Bases text chunks. Pass the embedding as a JSON array in the `float32` member.

```sh
aws s3vectors query-vectors --index-arn "$INDEX_ARN" \
  --query-vector "{\"float32\": $EMBEDDING}" --top-k 10 --return-metadata --return-distance
```

## S3 Tables

### S3 Tables direct ingestion and metrics (2026-11-aws-aws-sdk-js-v3-release-notes-2)

Use `PutRows` to stream rows directly into S3 Tables. S3 Storage Lens also supports S3 Tables metrics.

### S3 Tables migration from Glue (2026-11-aws-aws-sdk-js-v3-release-notes-1)

Use `StartTableMigration` to migrate a Glue Data Catalog table into an S3 table bucket. Manage the transition with `SyncTableMigration`, `UpdateTableMigration`, and `CompleteTableMigration`, and inspect it with `GetTableMigration` or `ListTableMigrations`.

### S3 Tables replica promotion (2026-11-aws-aws-sdk-js-v3-release-notes-1)

Call `DisassociateTableReplication` to promote a read-only replica into a standalone S3 table.
