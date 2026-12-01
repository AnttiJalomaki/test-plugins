# Compute Delivery and Workflows

## Asset and Lambda bundling

### Additional Docker build contexts for image assets

*Source batches: 2026-03.*

Starting in 2.245.0, ECR Docker image assets support named Docker build contexts alongside the primary context. [#36930](https://github.com/aws/aws-cdk/issues/36930)

### Bun lockfiles for Lambda bundling

*Source batches: 2025-03.*

In 2.182.0, Bun dependency installation during `NodejsFunction` bundling no longer requires a frozen lockfile.

### Bun text lockfile support

*Source batches: 2025-09.*

In 2.215.0, Lambda `NodejsFunction` bundling recognizes the text-format `bun.lock` file.

### Deferred Docker bundling image builds

*Source batches: 2026-11-aws-aws-cdk-release-notes.*

Starting in 2.278.0, CDK builds a bundling image only when it actually bundles an asset that uses the image. [#39778](https://github.com/aws/aws-cdk/issues/39778)

### Docker asset bundling platform

*Source batches: 2025-05.*

In 2.197.0, Docker asset bundling honors the requested platform. Set `platform: 'linux/arm64'` in the bundling options to run the bundling container for ARM64.

### Docker build networking

*Source batches: 2025-09.*

In 2.214.0, `DockerBuildOptions` accepts `network` to select networking for Docker build steps. Use `network: 'none'` for build steps that need no network access.

### Ignored external symlinks

*Source batches: 2026-09.*

Symlinks that match an ignore rule can point outside the source directory without triggering validation errors. [#38679](https://github.com/aws/aws-cdk/issues/38679)

### Lambda bundling entry paths

*Source batches: 2026-06.*

Version 2.258.0 fixes false rejections of `NodejsFunction` bundling entry paths containing `..`. [#38022](https://github.com/aws/aws-cdk/issues/38022)

### Repeated esbuild arguments

*Source batches: 2026-10-aws-aws-cdk-release-notes.*

Starting in 2.275.0, `NodejsFunction` bundling can pass the same esbuild option multiple times. [#39344](https://github.com/aws/aws-cdk/issues/39344)

### TypeScript 6 precompilation for NodejsFunction

*Source batches: 2026-10-aws-aws-cdk-release-notes.*

Starting in 2.275.0, `NodejsFunction` bundling supports TypeScript 6 with `bundling: { preCompilation: true }`. [#39401](https://github.com/aws/aws-cdk/issues/39401)

## Batch jobs and capacity

### Amazon Linux 2023 for Batch

*Source batches: 2026-04.*

Version 2.249.0 adds AL2023 image types for Batch compute environments. Enabling the AL2023 feature flag also makes AL2023 the default image when you leave the image type unspecified. [#37539](https://github.com/aws/aws-cdk/issues/37539)

### AWS Batch consumable resources

*Source batches: 2026-10-aws-aws-cdk-release-notes.*

Version 2.273.0 adds the Batch `ConsumableResource` L2 construct for resources that constrain how many jobs can run at once. [#36971](https://github.com/aws/aws-cdk/issues/36971)

### Batch managed EC2 instance selection

*Source batches: 2025-10, 2026-01.*

In 2.220.0, managed EC2 compute environments support default instance classes for instance selection. Use the supported instance-class configuration when migrating from the deprecated `useOptimalInstanceClasses` option.

In 2.236.0, the deprecation of `useOptimalInstanceClasses` on Batch managed EC2 compute environments is reversed. [#36353](https://github.com/aws/aws-cdk/issues/36353)

### ECS Exec for Batch jobs

*Source batches: 2025-09.*

In 2.215.0, enable ECS Exec on an ECS-backed Batch job definition to run commands in a running job container.

### Keeping Batch job definition revisions on update

*Source batches: 2026-04.*

Starting in 2.247.0, you can configure a Batch job definition to keep the previous revision registered when the definition is updated. [#36011](https://github.com/aws/aws-cdk/issues/36011)

## CodeBuild environments and caching

### Amplify build compute type

*Source batches: 2025-10.*

In 2.220.0, configure the build compute type for an Amplify app to choose the resources available during its build.

### CodeBuild fleet and certificate in CDK Pipelines

*Source batches: 2025-12.*

In 2.233.0, CDK Pipelines passes `fleet` and `certificate` from the build environment to the generated CodeBuild projects. Pipeline builds can use the configured fleet and install the configured certificate. [#35673](https://github.com/aws/aws-cdk/issues/35673)

### CodeBuild fleet instance types and networking

*Source batches: 2025-10.*

In 2.219.0, CodeBuild fleets can select a custom instance type and use a VPC configuration. This lets you choose the fleet's build hardware and give its builds access to private resources.

### CodeBuild fleet overflow behavior

*Source batches: 2025-10.*

In 2.219.0, configure fleet overflow behavior to choose whether builds queue or use on-demand capacity when the fleet is full.

### CodeBuild host kernel selection

*Source batches: 2026-09-aws-aws-cdk-release-notes.*

Starting in 2.271.0, set `environment.hostKernel` on a CodeBuild project to select the build environment's host kernel. [#38513](https://github.com/aws/aws-cdk/issues/38513)

### CodeBuild macOS 15 runners

*Source batches: 2025-12.*

In 2.233.0, CodeBuild projects for self-hosted runners can select a macOS 15 build image. [#35836](https://github.com/aws/aws-cdk/issues/35836)

### CodeBuild macOS 26 runners

*Source batches: 2026-03.*

Starting in 2.244.0, CodeBuild runner projects can select a macOS 26 build image. [#37240](https://github.com/aws/aws-cdk/issues/37240)

### CodeBuild managed build images

*Source batches: 2026-10-aws-aws-cdk-release-notes.*

Version 2.274.0 adds the `STANDARD_8_0`, `AMAZON_LINUX_2023_6`, and `AMAZON_LINUX_2023_STANDARD_4_0` images. Select an image through the project's `environment.buildImage`, for example `buildImage: codebuild.LinuxBuildImage.STANDARD_8_0`. [#37588](https://github.com/aws/aws-cdk/issues/37588)

### CodeBuild Node.js 24 images for Lambda compute

*Source batches: 2026-09.*

CodeBuild adds predefined Node.js 24 build images for projects that use Lambda compute. [#38471](https://github.com/aws/aws-cdk/issues/38471)

### Remote Docker in CodeBuild and CDK Pipelines

*Source batches: 2025-09.*

In 2.215.0, CodeBuild projects can use a remote Docker server for their build commands. In 2.218.0, CDK Pipelines can configure a Docker server for projects created by `CodeBuildFactory`.

### S3 log encryption in CodeBuild

*Source batches: 2026-05.*

Starting in 2.253.0, `encrypted: true` on CodeBuild S3 logging options synthesizes `EncryptionDisabled: false`. Check any settings that were chosen to compensate for the previous inversion. [#37761](https://github.com/aws/aws-cdk/issues/37761)

### Shared S3 caches for CodeBuild projects

*Source batches: 2025-07.*

Version 2.205.0 lets CodeBuild projects share an S3 cache. Use the same cache namespace, bucket and prefix, cache key, and cache paths on the projects that should reuse entries.

### Windows Server Core 2022 on-demand builds

*Source batches: 2025-08.*

In 2.209.0, CodeBuild projects can select a Windows Server Core 2022 build image with on-demand capacity.

## CodePipeline and CDK Pipelines

### Building and publishing container images in CodePipeline

*Source batches: 2025-04.*

Version 2.188.0 adds the `ECRBuildAndPublish` action, which builds a container image from pipeline input and publishes it to ECR.

### CDK Pipelines asset CLI version

*Source batches: 2025-07.*

In 2.203.0, set `cdkAssetsCliVersion` on `pipelines.CodePipeline` to pin the `cdk-assets` CLI used for asset publishing. The pipeline's `cliVersion` separately controls the CDK CLI version.

### CDK Pipelines execution mode

*Source batches: 2026-10-aws-aws-cdk-release-notes.*

Starting in 2.273.0, set `executionMode` directly on the L3 `pipelines.CodePipeline` construct. For a queued V2 pipeline, use `pipelineType: codepipeline.PipelineType.V2` and `executionMode: codepipeline.ExecutionMode.QUEUED`. [#35022](https://github.com/aws/aws-cdk/issues/35022)

### CDK Pipelines stage role trust

*Source batches: 2025-03.*

In 2.184.0, enable `@aws-cdk/pipelines:reduceStageRoleTrustScope` in CDK context to limit generated stage role trust to the pipeline role.

### CodePipeline action roles

*Source batches: 2025-04.*

In 2.188.0, set `usePipelineRoleForActions: true` on an L2 `Pipeline` or L3 `CodePipeline` to let actions without an explicit role use the pipeline service role.

### CodePipeline branch and file push filters

*Source batches: 2025-03.*

In 2.186.0, a V2 pipeline's CodeConnections push trigger can filter by branch and changed paths. For example, set `gitConfiguration.pushFilter` to `[{ branchesIncludes: ['main'], filePathsIncludes: ['src/**'] }]`. Use `branchesExcludes` and `filePathsExcludes` to exclude matches.

### CodePipeline stage conditions

*Source batches: 2025-03.*

In 2.186.0, configure stage rules and their results through `beforeEntry`, `onFailure`, and `onSuccess` on CodePipeline stages. These hooks let you gate entry to a stage or respond to the stage's outcome.

### Combined CodePipeline trigger filters

*Source batches: 2025-05.*

In 2.195.0, one CodeConnections trigger can specify both `pullRequestFilter` and `pushFilter`, so it can start a pipeline on either kind of event.

### Cross-account action role trust

*Source batches: 2025-04.*

In 2.189.0, a CodePipeline feature flag scopes cross-account action role trust to the pipeline role. The trust policy names that role as its principal.

### Inspector scans in CodePipeline

*Source batches: 2025-04.*

Version 2.188.0 adds `InspectorEcrImageScanAction` for container images in ECR and `InspectorSourceCodeScanAction` for source artifacts.

### Invoking another pipeline from CodePipeline

*Source batches: 2025-04.*

In 2.193.0, the pipeline invoke action lets one pipeline start another from a stage.

### Native EC2 deployments in CodePipeline

*Source batches: 2025-06.*

Version 2.201.0 adds `Ec2DeployAction` in `aws-codepipeline-actions` so a pipeline stage can deploy an artifact directly to EC2 instances.

### Pipeline manual approval links and notifications

*Source batches: 2025-06.*

In 2.202.0, `pipelines.ManualApprovalStep` accepts a `reviewUrl` for approvers to open and a `notificationTopic` for SNS approval notifications.

```ts
new pipelines.ManualApprovalStep('Approve', {
  reviewUrl: 'https://staging.example.com',
  notificationTopic: approvalTopic,
});
```

### V2 pipelines in CDK Pipelines

*Source batches: 2025-04.*

In 2.189.0, set `pipelineType: codepipeline.PipelineType.V2` on the L3 `pipelines.CodePipeline` construct to provision a V2 pipeline.

## Custom resources

### Async custom-resource provider logging

*Source batches: 2025-07.*

Starting in 2.206.0, framework logging for asynchronous custom-resource providers is disabled by default. Set `disableWaiterStateMachineLogging: false` on the provider to enable logging for its waiter state machine.

### CloudFormation custom-resource timeout

*Source batches: 2025-01.*

In 2.174.0, set `serviceTimeout: Duration.seconds(90)` on a `CustomResource` to configure how long CloudFormation waits for its response. The Lambda handler timeout is configured separately.

### Custom resource handler log redaction

*Source batches: 2026-11-aws-aws-cdk-release-notes.*

Starting in 2.276.0, custom resource handlers redact sensitive properties from their logs. [#39541](https://github.com/aws/aws-cdk/issues/39541)

### External IDs in SDK custom resources

*Source batches: 2025-11.*

In 2.225.0, configure an external ID on an `AwsCustomResource` SDK call when the assumed role's trust policy requires `sts:ExternalId`. [#35252](https://github.com/aws/aws-cdk/issues/35252)

### Node.js 22 for generated custom resources

*Source batches: 2025-05.*

In 2.197.0, generated custom-resource handlers default to Node.js 22 in commercial, China, and GovCloud regions.

### Python 3.13 custom-resource handlers

*Source batches: 2025-09.*

In 2.215.0, CDK-provided custom-resource handlers that use Python move to Python 3.13.

### Regional custom-resource runtime default

*Source batches: 2025-02.*

In 2.178.0, generated custom-resource handlers in the China and GovCloud regions default to Node.js 20.

## EC2 instances and Auto Scaling

### Auto Scaling availability-zone distribution

*Source batches: 2025-01.*

In 2.174.0, the `AutoScalingGroup.availabilityZoneDistribution` property lets you require balanced launches across Availability Zones or allow launches in other zones if one zone has insufficient capacity.

### Auto Scaling group deletion protection

*Source batches: 2026-03.*

Starting in 2.241.0, configure `deletionProtection` on an `AutoScalingGroup` to protect the group from deletion. [#36924](https://github.com/aws/aws-cdk/issues/36924)

### Auto Scaling instance lifecycle policy

*Source batches: 2026-03.*

Starting in 2.245.0, configure the instance lifecycle policy directly on an `AutoScalingGroup` with `instanceLifecyclePolicy`. [#36434](https://github.com/aws/aws-cdk/issues/36434)

### Auto Scaling instance refresh update policy

*Source batches: 2026-07-2.*

In 2.263.0, CDK supports the CloudFormation `AutoScalingInstanceRefresh` update policy for Auto Scaling groups. Use it to roll out group updates through an instance refresh. [#38277](https://github.com/aws/aws-cdk/issues/38277)

### EC2 C8A instance types

*Source batches: 2026-05.*

Starting in 2.255.0, select `ec2.InstanceClass.C8A` when building a C8A instance type with `ec2.InstanceType.of()`. [#36736](https://github.com/aws/aws-cdk/issues/36736)

### EC2 instance metadata options

*Source batches: 2025-12.*

In 2.231.0, the EC2 instance construct exposes instance metadata options. Configure settings such as the IMDS response hop limit on the instance definition. [#35369](https://github.com/aws/aws-cdk/issues/35369)

### EC2 launch template CPU options

*Source batches: 2026-09.*

Configure EC2 CPU options directly on the `LaunchTemplate` L2 starting in 2.268.0. [#38193](https://github.com/aws/aws-cdk/issues/38193)

### Larger gp3 and io2 EBS volumes

*Source batches: 2026-08-2.*

Starting in 2.264.0, CDK accepts sizes of up to 64 TiB for gp3 and io2 EBS volumes. [#37049](https://github.com/aws/aws-cdk/issues/37049)

### Launch template EBS initialization rate

*Source batches: 2026-08-2.*

Starting in 2.265.0, set the volume initialization rate in a launch template's EBS block device properties when restoring a volume from a snapshot. [#36451](https://github.com/aws/aws-cdk/issues/36451)

### Launch template migration validation

*Source batches: 2025-07.*

In 2.207.0, Auto Scaling groups migrating from launch configurations to launch templates can opt into validation for the migration.

### Multiple Auto Scaling health checks

*Source batches: 2025-03.*

In 2.182.0, `AutoScalingGroup.healthChecks` can add EBS, ELB, or VPC Lattice checks alongside EC2 health checks. For EBS, set `healthChecks: autoscaling.HealthChecks.withAdditionalChecks({ additionalTypes: [autoscaling.AdditionalHealthCheckType.EBS] })`.

### Target tracking with cross-environment metrics

*Source batches: 2026-10-aws-aws-cdk-release-notes.*

Starting in 2.273.0, Application Auto Scaling target tracking preserves the custom CloudWatch metric's account and Region. [#36503](https://github.com/aws/aws-cdk/issues/36503)

## Lambda event sources

### Kafka event-source observability

*Source batches: 2026-02.*

Version 2.237.0 adds observability support on Lambda Kafka event source mappings, so monitoring can be configured at the mapping. [#36808](https://github.com/aws/aws-cdk/issues/36808)

### Kafka schema registries for Lambda

*Source batches: 2025-06.*

In 2.202.0, configure a schema registry on a Lambda Kafka event source mapping to validate record keys or values before Lambda delivers the records to the function.

### Lambda failure destinations for Kafka

*Source batches: 2025-11.*

In 2.228.0, configure an on-failure destination on a Lambda Kafka event source mapping to route failed records for follow-up. [Change](https://github.com/aws/aws-cdk/commit/65f9c357e9a463ead608fa1d0118312b3c2cd09c)

### Provisioned pollers for SQS event sources

*Source batches: 2026-05.*

Starting in 2.254.0, set `provisionedPollerConfig` on an SQS event source to configure provisioned Lambda pollers. CDK validates the poller settings. [#37550](https://github.com/aws/aws-cdk/issues/37550)

```ts
fn.addEventSource(new SqsEventSource(queue, {
  provisionedPollerConfig: { minimumPollers: 2, maximumPollers: 10 },
}));
```

### Queue consumption for self-managed Kafka event sources

*Source batches: 2026-11-aws-aws-cdk-release-notes.*

Starting in 2.278.0, Lambda event source mappings for self-managed Kafka support queue consumption mode. [#39712](https://github.com/aws/aws-cdk/issues/39712)

### S3 failure destinations for Lambda stream consumers

*Source batches: 2025-03.*

In 2.184.0, set `onFailure: new eventSources.S3OnFailureDestination(bucket)` on a Kinesis or DynamoDB event source to store discarded invocation records in S3.

### Timestamp starts for Kafka event sources

*Source batches: 2025-03.*

In 2.187.0, start a Lambda Kafka event source at a specific time by setting `startingPosition: lambda.StartingPosition.AT_TIMESTAMP` and `startingPositionTimestamp` to the Unix timestamp in seconds.

### Tokens in Lambda provisioned poller settings

*Source batches: 2026-04.*

Starting in 2.251.0, provisioned poller configuration validation skips checks that need a concrete value when the setting is an unresolved token. [#37197](https://github.com/aws/aws-cdk/issues/37197)

### Unlimited event-source retries

*Source batches: 2025-04.*

In 2.188.0, `lambda.EventSourceMapping` accepts `retryAttempts: -1` for unlimited retries.

## Lambda logs and permissions

### CDK-managed Lambda log groups

*Source batches: 2025-06.*

Version 2.200.0 adds support for propagating function tags to a CDK-managed log group. Starting in 2.200.1, the `@aws-cdk/aws-lambda:useCdkManagedLogGroup` context flag defaults to off when omitted, so set it to `true` to opt in.

### Lambda invoke grants on IAM policies

*Source batches: 2025-11.*

In 2.222.0, `grantInvoke()` can grant invocation permissions to an IAM `ManagedPolicy` or `Policy`. [#32984](https://github.com/aws/aws-cdk/issues/32984)

### Lambda log group removal policy

*Source batches: 2025-07.*

In 2.203.0, set `logRemovalPolicy` on a Lambda `Function` to control its log group's removal behavior. For example, `logRemovalPolicy: RemovalPolicy.DESTROY` requests deletion when the group is removed from the stack.

### Lambda policy feature flag deprecation

*Source batches: 2025-04.*

Version 2.188.0 deprecates the `@aws-cdk/aws-lambda:createNewPoliciesWithAddToRolePolicy` context flag.

## Lambda runtimes and execution

### Customer-managed Lambda runtimes

*Source batches: 2026-11-aws-aws-cdk-release-notes.*

Version 2.278.0 adds the Lambda `FunctionRuntimeConfig` mixin for configuring customer-managed runtimes. [#39834](https://github.com/aws/aws-cdk/issues/39834)

### Lambda capacity provider logging

*Source batches: 2026-07-2.*

Starting in 2.263.0, set `logGroup` on a Lambda `CapacityProvider` to choose where system logs go and `systemLogLevel` to control their verbosity. [#38183](https://github.com/aws/aws-cdk/issues/38183)

### Lambda capacity provider tag propagation

*Source batches: 2026-07-2.*

Version 2.263.0 adds the `PropagateTags` setting to Lambda capacity providers so tags can carry through to the underlying capacity. [#38180](https://github.com/aws/aws-cdk/issues/38180)

### Lambda capacity providers

*Source batches: 2025-12.*

In 2.231.0, CDK supports Lambda capacity providers for running functions on Lambda-managed EC2 capacity in your account. [#36255](https://github.com/aws/aws-cdk/issues/36255)

### Lambda durable functions

*Source batches: 2025-12.*

In 2.232.0, CDK can configure Lambda durable functions for workflows that checkpoint progress and resume execution. [#36282](https://github.com/aws/aws-cdk/issues/36282)

### Lambda Java runtimes on AL2023

*Source batches: 2026-07-2.*

Version 2.263.0 adds AL2023 variants of the Java 8, 11, and 17 runtimes. Select the AL2023 variant when configuring a Lambda function to use that operating system with one of those Java versions. [#38419](https://github.com/aws/aws-cdk/issues/38419)

### Lambda Managed Instances accelerators

*Source batches: 2026-11-aws-aws-cdk-release-notes.*

Starting in 2.278.0, use `AcceleratorConfig` to configure hardware acceleration for Lambda Managed Instances. [#39806](https://github.com/aws/aws-cdk/issues/39806)

### Lambda Python and Node.js runtimes

*Source batches: 2026-11-aws-aws-cdk-release-notes.*

Select Python 3.15 with `runtime: lambda.Runtime.PYTHON_3_15` starting in 2.276.0. Select Node.js 26 with `runtime: lambda.Runtime.NODEJS_26_X` starting in 2.277.0. [#39652](https://github.com/aws/aws-cdk/issues/39652) [#39683](https://github.com/aws/aws-cdk/issues/39683)

### Lambda tenant isolation

*Source batches: 2025-11.*

In 2.226.0, use `TenancyConfig` to configure tenant isolation on a Lambda function. [Change](https://github.com/aws/aws-cdk/commit/5f384dbf9ee5e81c644ade62837d80be98492794)

### Lambda web functions and network connectors

*Source batches: 2026-11-aws-aws-cdk-release-notes.*

Version 2.276.0 adds the Lambda `WebFunction` and `NetworkConnector` L2 constructs. Set `authType` on a `WebFunction` endpoint to select its authentication mode. [#39210](https://github.com/aws/aws-cdk/issues/39210) [#39620](https://github.com/aws/aws-cdk/issues/39620)

### Latest Lambda Node.js runtime fallback

*Source batches: 2025-10.*

In 2.221.0, the fallback for the latest Lambda Node.js runtime changes to Node.js 22.x.

### Node.js 24 for Lambda

*Source batches: 2026-06.*

In 2.259.0, `lambda.Runtime.NODEJS_LATEST` resolves to `nodejs24.x` in every Region, existing functions that use it update in place on the next deployment, and generated custom-resource handlers default to Node.js 24. If your handler uses `(event, context, callback)`, convert it to an async handler or pin `runtime: lambda.Runtime.NODEJS_22_X`. [2.259.0](https://github.com/aws/aws-cdk/compare/v2.258.1...v2.259.0) [#38031](https://github.com/aws/aws-cdk/issues/38031)

### Ruby 4.0 for Lambda

*Source batches: 2026-04.*

Starting in 2.251.0, you can select Ruby 4.0 as a Lambda function runtime. [#37650](https://github.com/aws/aws-cdk/issues/37650)

### SnapStart configuration for Lambda container images

*Source batches: 2026-08-2.*

Starting in 2.267.0, CDK accepts the SnapStart setting for Lambda functions configured to use container images. [#38680](https://github.com/aws/aws-cdk/issues/38680)

### Tokenized Lambda settings

*Source batches: 2026-07.*

Starting in 2.262.0, Lambda provisioned concurrency and asynchronous invocation configuration accept unresolved tokens. [#38246](https://github.com/aws/aws-cdk/issues/38246)

## Lambda storage

### Direct reads on Lambda S3 Files mounts

*Source batches: 2026-09-aws-aws-cdk-release-notes.*

Starting in 2.270.0, Lambda S3 Files filesystem mounts can use `DirectS3Read`. [#38752](https://github.com/aws/aws-cdk/issues/38752)

### Lambda S3 object storage mode

*Source batches: 2026-09-aws-aws-cdk-release-notes.*

Version 2.271.0 adds S3 object storage mode for Lambda functions. [#38745](https://github.com/aws/aws-cdk/issues/38745)

### S3 Files integration for Lambda

*Source batches: 2026-04.*

Starting in 2.250.0, use the L1 integration to connect a Lambda function to an S3 Files file system. [#37547](https://github.com/aws/aws-cdk/issues/37547)

## Step Functions state data and maps

### Custom CSV delimiters for Distributed Map

*Source batches: 2025-02.*

In 2.181.0, pass a delimiter such as `csvDelimiter: sfn.CsvDelimiter.TAB` to `S3CsvItemReader` to read a delimited file from S3.

### Distributed Map execution and redrive permissions

*Source batches: 2025-09.*

In 2.215.0, CDK corrects the generated state machine permissions for running and redriving a `DistributedMap`, including when the map is defined only inside a nested state graph.

### Distributed Map result export

*Source batches: 2025-04.*

In 2.190.0, a Distributed Map's `ResultWriter` accepts a `WriterConfig` to control how execution results are written.

### Dynamic Distributed Map result buckets

*Source batches: 2025-05.*

In 2.196.0, a Distributed Map result writer can resolve its destination bucket at execution time from a JSONPath or JSONata expression.

### JSONata Map concurrency

*Source batches: 2026-01.*

In 2.235.0, `Map.jsonata()` can compute `maxConcurrency` at execution time. For a state that receives an array, the expression can use its length. [#36462](https://github.com/aws/aws-cdk/issues/36462)

```ts
sfn.Map.jsonata(stack, 'MapItems', {
  maxConcurrency: '{% $count($states.input) > 10 ? 5 : 1 %}',
}).itemProcessor(sfn.Pass.jsonata(stack, 'ProcessItem'));
```

### JSONata Map item selectors

*Source batches: 2025-06.*

In 2.201.0, a JSONata Map can compute the input to each iteration with `jsonataItemSelector`. For an input array, this selector wraps each element in an object.

```ts
sfn.Map.jsonata(stack, 'MapItems', {
  jsonataItemSelector: '{% {"value": $states.context.Map.Item.Value} %}',
}).itemProcessor(sfn.Pass.jsonata(stack, 'ProcessItem'));
```

### JSONPath parameters for Parallel states

*Source batches: 2025-05.*

In 2.196.0, a JSONPath `Parallel` state accepts `parameters` to shape the input passed to its branches. For example, `parameters: { 'orderId.$': '$.orderId' }` passes each branch an object containing `orderId` from the state input.

### Multiline JSONata expressions

*Source batches: 2025-11.*

In 2.229.0, Step Functions constructs accept multiline JSONata expressions inside the `{% %}` delimiters. [#35985](https://github.com/aws/aws-cdk/issues/35985)

### Step Functions JSONata and variables

*Source batches: 2025-02.*

In 2.178.0, use a state's `.jsonata()` factory to set `assign` and `outputs` with JSONata expressions inside `{% %}`. Later states can read assigned variables by name, such as `$orderId`.

```ts
const rememberOrder = sfn.Pass.jsonata(stack, 'RememberOrder', {
  assign: { orderId: '{% $states.input.orderId %}' },
  outputs: '{% $states.input %}',
});
```

## Step Functions tasks

### Bedrock model customization jobs in Step Functions

*Source batches: 2025-05.*

Version 2.199.0 adds a Step Functions task integration for `createModelCustomizationJob`, so a workflow can start a Bedrock model customization job.

### Capacity provider strategies for Step Functions ECS tasks

*Source batches: 2026-01.*

In 2.234.0, `EcsRunTask` supports a capacity provider strategy for Fargate and EC2 launches. On Fargate, for example, use the strategy to weight `FARGATE` and `FARGATE_SPOT` capacity. [#35465](https://github.com/aws/aws-cdk/issues/35465)

### Cross-Region Step Functions endpoints from state input

*Source batches: 2026-04.*

Starting in 2.251.0, CDK warns at synthesis if `CallAwsServiceCrossRegion` obtains its endpoint from state input. [#37646](https://github.com/aws/aws-cdk/issues/37646)

### Dedicated Lambda functions for EvaluateExpression tasks

*Source batches: 2026-10-aws-aws-cdk-release-notes.*

In 2.275.0, CDK synthesizes a dedicated Lambda function for each Step Functions `EvaluateExpression` task. Review the synthesized Lambda resource changes when upgrading a stack with multiple expression tasks. [#39436](https://github.com/aws/aws-cdk/issues/39436)

### Default Step Functions role trust

*Source batches: 2026-10-aws-aws-cdk-release-notes.*

In 2.274.0, CDK adds confused-deputy protection to the trust policy for automatically created `StateMachine` execution roles. [#37688](https://github.com/aws/aws-cdk/issues/37688)

### Dynamic Batch job queue ARNs

*Source batches: 2025-03.*

In 2.185.0, `BatchSubmitJob.jobQueueArn` accepts runtime expressions. Use `sfn.JsonPath.stringAt('$.queueArn')` with `BatchSubmitJob.jsonPath()` or `'{% $states.input.queueArn %}'` with `BatchSubmitJob.jsonata()`.

### EMR instance fleet allocation priorities

*Source batches: 2026-05.*

Starting in 2.253.0, the Step Functions EMR cluster creation task supports instance fleet allocation that takes instance type priorities into account. [#35731](https://github.com/aws/aws-cdk/issues/35731)

### EMR root volumes and managed scaling in Step Functions

*Source batches: 2025-09.*

In 2.216.0, `EmrCreateClusterOptions` accepts `ebsRootVolumeIops` and `ebsRootVolumeThroughput` for the root EBS volume, along with `managedScalingPolicy` to configure scaling when the task creates the cluster.

### EvaluateExpression runtime architecture

*Source batches: 2025-11.*

In 2.224.0, `EvaluateExpression` can select the architecture of its backing Lambda function, for example `architecture: lambda.Architecture.ARM_64`. [#35468](https://github.com/aws/aws-cdk/issues/35468)

### Intrinsic Step Functions API endpoints

*Source batches: 2025-10.*

In 2.221.0, opt in to the feature flag for intrinsic functions in a Step Functions task's `apiEndpoint` to supply a computed endpoint. [CDK #32139](https://github.com/aws/aws-cdk/issues/32139)

### JSONata for API Gateway REST task paths

*Source batches: 2026-08-2.*

Starting in 2.264.0, `CallApiGatewayRestApiEndpoint` accepts a JSONata expression in `apiPath`, allowing an execution to compute the REST path from state input. [#37738](https://github.com/aws/aws-cdk/issues/37738)

### Node.js 22 for expression evaluation

*Source batches: 2025-09.*

In 2.215.0, Step Functions `EvaluateExpression` can use the Node.js 22 Lambda runtime.
