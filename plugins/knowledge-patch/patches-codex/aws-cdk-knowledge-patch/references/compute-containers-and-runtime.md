# Compute, containers, and runtimes

[Skill index](../SKILL.md)

## AWS Batch

### Amazon Linux 2023 for Batch

Version 2.249.0 adds AL2023 image types for Batch compute environments. Enabling the AL2023 feature flag also makes AL2023 the default image when you leave the image type unspecified. [#37539](https://github.com/aws/aws-cdk/issues/37539)

### AWS Batch consumable resources

Version 2.273.0 adds the Batch `ConsumableResource` L2 construct for resources that constrain how many jobs can run at once. [#36971](https://github.com/aws/aws-cdk/issues/36971)

### Batch instance classes and deprecation reversal

In 2.220.0, managed EC2 compute environments support default instance classes for instance selection. Use the supported instance-class configuration when migrating from the deprecated `useOptimalInstanceClasses` option.

In 2.236.0, the deprecation of `useOptimalInstanceClasses` on Batch managed EC2 compute environments is reversed. [#36353](https://github.com/aws/aws-cdk/issues/36353)

### ECS Exec for Batch jobs

In 2.215.0, enable ECS Exec on an ECS-backed Batch job definition to run commands in a running job container.

### Keeping Batch job definition revisions on update

Starting in 2.247.0, you can configure a Batch job definition to keep the previous revision registered when the definition is updated. [#36011](https://github.com/aws/aws-cdk/issues/36011)

## EC2 and Auto Scaling

### Auto Scaling availability-zone distribution

In 2.174.0, the `AutoScalingGroup.availabilityZoneDistribution` property lets you require balanced launches across Availability Zones or allow launches in other zones if one zone has insufficient capacity.

### Auto Scaling group deletion protection

Starting in 2.241.0, configure `deletionProtection` on an `AutoScalingGroup` to protect the group from deletion. [#36924](https://github.com/aws/aws-cdk/issues/36924)

### Auto Scaling instance lifecycle policy

Starting in 2.245.0, configure the instance lifecycle policy directly on an `AutoScalingGroup` with `instanceLifecyclePolicy`. [#36434](https://github.com/aws/aws-cdk/issues/36434)

### Auto Scaling instance refresh update policy

In 2.263.0, CDK supports the CloudFormation `AutoScalingInstanceRefresh` update policy for Auto Scaling groups. Use it to roll out group updates through an instance refresh. [#38277](https://github.com/aws/aws-cdk/issues/38277)

### EC2 C8A instance types

Starting in 2.255.0, select `ec2.InstanceClass.C8A` when building a C8A instance type with `ec2.InstanceType.of()`. [#36736](https://github.com/aws/aws-cdk/issues/36736)

### EC2 instance metadata options

In 2.231.0, the EC2 instance construct exposes instance metadata options. Configure settings such as the IMDS response hop limit on the instance definition. [#35369](https://github.com/aws/aws-cdk/issues/35369)

### EC2 launch template CPU options

Configure EC2 CPU options directly on the `LaunchTemplate` L2 starting in 2.268.0. [#38193](https://github.com/aws/aws-cdk/issues/38193)

### Larger gp3 and io2 EBS volumes

Starting in 2.264.0, CDK accepts sizes of up to 64 TiB for gp3 and io2 EBS volumes. [#37049](https://github.com/aws/aws-cdk/issues/37049)

### Launch template EBS initialization rate

Starting in 2.265.0, set the volume initialization rate in a launch template's EBS block device properties when restoring a volume from a snapshot. [#36451](https://github.com/aws/aws-cdk/issues/36451)

### Launch template migration validation

In 2.207.0, Auto Scaling groups migrating from launch configurations to launch templates can opt into validation for the migration.

### Multiple Auto Scaling health checks

In 2.182.0, `AutoScalingGroup.healthChecks` can add EBS, ELB, or VPC Lattice checks alongside EC2 health checks. For EBS, set `healthChecks: autoscaling.HealthChecks.withAdditionalChecks({ additionalTypes: [autoscaling.AdditionalHealthCheckType.EBS] })`.

## ECS services, clusters, and capacity

### Daemon scheduling on external ECS instances

In 2.178.0, `ExternalService` supports daemon scheduling with `daemon: true`, running one task on each eligible external instance.

### ECS availability-zone rebalancing and the L1 default

In 2.178.0, set `availabilityZoneRebalancing: ecs.AvailabilityZoneRebalancing.ENABLED` on an ECS service to let ECS redistribute its tasks across Availability Zones.

In 2.214.0, the CloudFormation schema default for an ECS service's `AvailabilityZoneRebalancing` changes from `ENABLED` to `DISABLED`. Set `availabilityZoneRebalancing: 'ENABLED'` on `ecs.CfnService` to request rebalancing explicitly.

### ECS container image consistency

In 2.178.0, The container definition's version-consistency setting controls whether ECS resolves a tagged image to a single digest for the service deployment.

### ECS deployment strategies

In 2.206.0, `ecs.CfnService` supports native blue/green deployments with the `ECS` deployment controller. Set `deploymentConfiguration: { strategy: 'BLUE_GREEN', bakeTimeInMinutes: 5 }` to keep both service revisions running for a five-minute bake period after shifting production traffic.

Set `deploymentStrategy: ecs.DeploymentStrategy.BLUE_GREEN` on an ECS service L2 to use native blue/green deployments. L2 support shipped in 2.209.0, was reverted in 2.210.0, and returned in 2.211.0.

In 2.236.0, ECS services support built-in linear and canary deployment strategies. Linear shifts traffic in increments, while canary shifts an initial percentage and moves the remaining traffic after a bake interval. [#35981](https://github.com/aws/aws-cdk/issues/35981)

### ECS image digest parameters

Starting in 2.271.0, use the `imageDigest` option on `TagParameterContainerImage` when supplying an image digest to pin the deployed ECS container image. [#37868](https://github.com/aws/aws-cdk/issues/37868)

### ECS Managed Instances configuration

Version 2.219.0 adds the `ManagedInstancesCapacityProvider` L2 for running ECS workloads on ECS-managed EC2 capacity. In 2.221.0, the provider implements `IConnectable`, so you can use its `connections` to configure security group rules.

Starting in 2.234.0, omit `ec2InstanceProfile` on `ManagedInstancesCapacityProvider` to let CDK create the EC2 instance profile. [#35796](https://github.com/aws/aws-cdk/issues/35796)

Starting in 2.235.0, pass at least one group in `ManagedInstancesCapacityProviderProps.securityGroups`. The L1 `AWS::ECS::CapacityProvider` also requires `ManagedInstancesNetworkConfiguration.SecurityGroups`. [#36685](https://github.com/aws/aws-cdk/issues/36685) [2.235.0 release notes](https://github.com/aws/aws-cdk/compare/v2.234.1...v2.235.0)

In 2.236.0, choose Spot capacity through `capacityOptionType` on `ManagedInstancesCapacityProvider`. [#36497](https://github.com/aws/aws-cdk/issues/36497)

### ECS managed storage encryption

In 2.182.0, set `managedStorageConfiguration` on an ECS `Cluster`. Use `kmsKey` for managed storage and `fargateEphemeralStorageKmsKey` for Fargate ephemeral storage.

### ECS pattern listener ingress with custom security groups

In 2.214.0, load-balanced ECS patterns default `openListener` to `false` when you supply a custom security group. Add the listener ingress your clients need to that security group.

### ECS Service Connect access logs

Starting in 2.251.0, configure access logging on an ECS service's Service Connect configuration. [#36067](https://github.com/aws/aws-cdk/issues/36067)

### ECS Service Connect TLS

In 2.178.0, a `ServiceConnectService` entry accepts `tls` configuration for the private CA and the IAM role ECS uses to manage certificates.

### ECS volume initialization rate

In 2.214.0, CDK supports specifying the volume initialization rate for ECS-managed EBS volumes restored from snapshots.

### ECS-optimized Neuron AMI

Starting in 2.262.0, you can select the ECS-optimized Amazon Linux 2023 Neuron AMI for ECS container instances that need Neuron support. [#34689](https://github.com/aws/aws-cdk/issues/34689)

### Empty ECS placement strategies

In 2.224.0, `EC2Service` accepts `placementStrategies: []` when you configure a service with no placement strategies. [#35580](https://github.com/aws/aws-cdk/issues/35580)

### Enhanced ECS Container Insights

In 2.176.0, set `containerInsightsV2: ecs.ContainerInsights.ENHANCED` on an ECS `Cluster` to enable enhanced observability.

### Existing Cloud Map namespaces for ECS

Starting in 2.263.0, an ECS `Cluster` can use an existing Cloud Map namespace for service discovery. [#36812](https://github.com/aws/aws-cdk/issues/36812)

### Fluentd asynchronous logging

In 2.190.0, set `async: true` on `FluentdLogDriver` to enable asynchronous connections. This replaces the deprecated `asyncConnect` option.

### Forced ECS service deployments

Starting in 2.244.0, the ECS service supports `forceNewDeployment` to roll out fresh tasks without changing the task definition. [#35726](https://github.com/aws/aws-cdk/issues/35726)

### Load balancer updates in ECS patterns

In 2.221.0, an opt-in feature flag resolves a target group conflict when changing `internetFacing` or `loadBalancerName` on an application-load-balanced ECS pattern. [CDK #35508](https://github.com/aws/aws-cdk/issues/35508)

### Queue-processing Fargate health check grace period

In 2.196.0, set `healthCheckGracePeriod` on `QueueProcessingFargateService` to give new tasks time to start before ECS acts on failed health checks.

### Removing the final ECS target group

In 2.269.0, removing the last target group from an ECS service in CDK detaches it on deployment. [#38776](https://github.com/aws/aws-cdk/issues/38776)

### Windows Fargate ephemeral storage

Starting in 2.269.0, Windows Fargate tasks on platform version 1.0.0 can use `ephemeralStorageGiB` in their task definition. [#37589](https://github.com/aws/aws-cdk/issues/37589)

## EKS clusters, access, and kubectl

### Additional EKS access-entry types

Version 2.238.0 adds `EC2`, `HYBRID_LINUX`, and `HYPERPOD_LINUX` as EKS access-entry types. Choose the type that matches the node principal. [#36350](https://github.com/aws/aws-cdk/issues/36350)

### Amazon Linux 2023 for EKS

In 2.259.0, enabling the EKS AMI feature flag switches the default AMI type from AL2 to the recommended AL2023 type. [#37850](https://github.com/aws/aws-cdk/issues/37850)

### EKS access policies on EC2 entries

Starting in 2.273.0, you can associate access policies with an EKS access entry of type `AccessEntryType.EC2`. [#38782](https://github.com/aws/aws-cdk/issues/38782)

### EKS AMIs for Graviton nodes

Starting in 2.276.0, EKS self-managed nodes on newer Graviton instance types default to an Arm AMI. [#39428](https://github.com/aws/aws-cdk/issues/39428)

### EKS cluster deletion protection

Starting in 2.258.0, set `deletionProtection: true` on an EKS `Cluster` to protect it from deletion. [#36474](https://github.com/aws/aws-cdk/issues/36474)

### EKS control plane scaling configuration

In 2.266.0, EKS `Cluster` adds the `controlPlaneScalingConfig` property. [#36863](https://github.com/aws/aws-cdk/issues/36863)

### EKS kubectl subnet validation and warnings

Starting in 2.245.0, CDK rejects isolated subnets for the EKS kubectl handler. Select non-isolated subnets when placing the handler in a VPC. [#37217](https://github.com/aws/aws-cdk/issues/37217)

Starting in 2.248.0, selecting isolated subnets for the kubectl handler in `aws_eks` produces a warning and synthesis can continue. [#37500](https://github.com/aws/aws-cdk/issues/37500)

### EKS Kubernetes 1.33

Version 2.202.0 adds `eks.KubernetesVersion.V1_33`. Use a matching v33 kubectl layer when the cluster uses the CDK kubectl provider.

### EKS Kubernetes 1.36

Version 2.263.0 adds Kubernetes 1.36 as a selectable EKS cluster version. [#38441](https://github.com/aws/aws-cdk/issues/38441)

### EKS Kubernetes 1.37

Version 2.276.0 adds Kubernetes 1.37 as a selectable EKS cluster version. [2.276.0 release notes](https://github.com/aws/aws-cdk/releases/tag/v2.276.0)

### EKS load balancer controller chart values

In 2.193.0, pass additional Helm values to the EKS-managed load balancer controller chart to configure controller options at installation.

### EKS load balancer controller versions

Version 2.258.0 extends `AlbControllerVersion` support to versions from v2.8.3 through v3.2.2. [#37752](https://github.com/aws/aws-cdk/issues/37752)

### EKS managed add-on configuration

In 2.199.0, set `configurationValues` on an EKS `Addon` to pass add-on-specific settings to the managed add-on.

### EKS managed node repair

In 2.187.0, set `nodeRepairConfig: { enabled: true }` on an EKS managed `Nodegroup` to enable automatic node repair.

### EKS provisioned control planes

Starting in 2.263.0, set `controlPlaneScalingTier` on an EKS cluster to select a provisioned control plane tier. [#36651](https://github.com/aws/aws-cdk/issues/36651)

### EKS resource removal policies

In 2.220.0, the EKS `Cluster` construct supports a removal policy. Choose `RemovalPolicy.RETAIN` to preserve the cluster when CloudFormation removes it from the stack.

In 2.238.0, removal-policy support extends across EKS constructs. Use `RemovalPolicy.RETAIN` for an EKS resource that must remain when CloudFormation removes it from the stack. [#35835](https://github.com/aws/aws-cdk/issues/35835)

### EKS self-managed add-on bootstrapping

In 2.201.0, set `bootstrapSelfManagedAddons: false` when creating an EKS cluster to skip bootstrapping the default networking add-ons and install your chosen add-ons separately.

### EKS service-account overwrite control

Starting with 2.237.0, set `overwriteServiceAccount: true` on a `ServiceAccount` to overwrite an existing Kubernetes service account of the same name in its namespace. [#36751](https://github.com/aws/aws-cdk/issues/36751)

```ts
new eks.ServiceAccount(stack, 'Workload', {
  cluster,
  name: 'workload',
  overwriteServiceAccount: true,
});
```

### EKS v2 L1 exports

Starting in 2.268.0, import generated EKS L1 constructs directly from `aws-cdk-lib/aws-eks-v2` alongside the EKS v2 L2 constructs. [#37640](https://github.com/aws/aws-cdk/issues/37640)

### IAM dependencies for S3-hosted Helm charts

Starting in 2.253.0, an EKS `HelmChart` that uses an S3 `chartAsset` waits for the asset's IAM policy before installation. [#37731](https://github.com/aws/aws-cdk/issues/37731)

### Native EKS OIDC providers

Version 2.237.0 adds the CloudFormation-backed `OidcProviderNative` for EKS and deprecates the `OpenIdConnectProvider` custom resource. [#36589](https://github.com/aws/aws-cdk/issues/36589)

### OCI charts with Helm v4

Version 2.244.0 supports Helm v4's handling of locally pulled OCI charts by clearing the repository and version arguments before installing the downloaded chart. [#37142](https://github.com/aws/aws-cdk/issues/37142)

### Required EKS kubectl layer

In 2.179.0, `Cluster` and `FargateCluster` require an explicit `kubectlLayer`. Choose a layer that matches the cluster's Kubernetes version, such as `KubectlV32Layer` for Kubernetes 1.32, also supported in this release.

### Security groups for the EKS v2 kubectl provider

Starting in 2.250.0, CDK applies the security groups supplied through `KubectlProviderOptions` to the EKS v2 kubectl provider. [#37247](https://github.com/aws/aws-cdk/issues/37247)

### Stable EKS v2 constructs

Starting with 2.240.0, import EKS v2 constructs from `aws-cdk-lib/aws-eks-v2`. Update imports from `@aws-cdk/aws-eks-v2-alpha` when moving to the stable module. [#36950](https://github.com/aws/aws-cdk/issues/36950)

## Lambda event sources

### Kafka event-source observability

Version 2.237.0 adds observability support on Lambda Kafka event source mappings, so monitoring can be configured at the mapping. [#36808](https://github.com/aws/aws-cdk/issues/36808)

### Kafka schema registries for Lambda

In 2.202.0, configure a schema registry on a Lambda Kafka event source mapping to validate record keys or values before Lambda delivers the records to the function.

### Lambda failure destinations for Kafka

In 2.228.0, configure an on-failure destination on a Lambda Kafka event source mapping to route failed records for follow-up. [Change](https://github.com/aws/aws-cdk/commit/65f9c357e9a463ead608fa1d0118312b3c2cd09c)

### Provisioned pollers for SQS event sources

Starting in 2.254.0, set `provisionedPollerConfig` on an SQS event source to configure provisioned Lambda pollers. CDK validates the poller settings. [#37550](https://github.com/aws/aws-cdk/issues/37550)

```ts
fn.addEventSource(new SqsEventSource(queue, {
  provisionedPollerConfig: { minimumPollers: 2, maximumPollers: 10 },
}));
```

### Queue consumption for self-managed Kafka event sources

Starting in 2.278.0, Lambda event source mappings for self-managed Kafka support queue consumption mode. [#39712](https://github.com/aws/aws-cdk/issues/39712)

### S3 failure destinations for Lambda stream consumers

In 2.184.0, set `onFailure: new eventSources.S3OnFailureDestination(bucket)` on a Kinesis or DynamoDB event source to store discarded invocation records in S3.

### Timestamp starts for Kafka event sources

In 2.187.0, start a Lambda Kafka event source at a specific time by setting `startingPosition: lambda.StartingPosition.AT_TIMESTAMP` and `startingPositionTimestamp` to the Unix timestamp in seconds.

### Tokens in Lambda provisioned poller settings

Starting in 2.251.0, provisioned poller configuration validation skips checks that need a concrete value when the setting is an unresolved token. [#37197](https://github.com/aws/aws-cdk/issues/37197)

### Unlimited event-source retries

In 2.188.0, `lambda.EventSourceMapping` accepts `retryAttempts: -1` for unlimited retries.

## Lambda functions, runtimes, and capacity

### CDK-managed Lambda log groups

Version 2.200.0 adds support for propagating function tags to a CDK-managed log group. Starting in 2.200.1, the `@aws-cdk/aws-lambda:useCdkManagedLogGroup` context flag defaults to off when omitted, so set it to `true` to opt in.

### Customer-managed Lambda runtimes

Version 2.278.0 adds the Lambda `FunctionRuntimeConfig` mixin for configuring customer-managed runtimes. [#39834](https://github.com/aws/aws-cdk/issues/39834)

### Lambda capacity providers, logs, and tags

In 2.231.0, CDK supports Lambda capacity providers for running functions on Lambda-managed EC2 capacity in your account. [#36255](https://github.com/aws/aws-cdk/issues/36255)

Starting in 2.263.0, set `logGroup` on a Lambda `CapacityProvider` to choose where system logs go and `systemLogLevel` to control their verbosity. [#38183](https://github.com/aws/aws-cdk/issues/38183)

Version 2.263.0 adds the `PropagateTags` setting to Lambda capacity providers so tags can carry through to the underlying capacity. [#38180](https://github.com/aws/aws-cdk/issues/38180)

### Lambda durable functions

In 2.232.0, CDK can configure Lambda durable functions for workflows that checkpoint progress and resume execution. [#36282](https://github.com/aws/aws-cdk/issues/36282)

### Lambda invoke grants on IAM policies

In 2.222.0, `grantInvoke()` can grant invocation permissions to an IAM `ManagedPolicy` or `Policy`. [#32984](https://github.com/aws/aws-cdk/issues/32984)

### Lambda Java runtimes on AL2023

Version 2.263.0 adds AL2023 variants of the Java 8, 11, and 17 runtimes. Select the AL2023 variant when configuring a Lambda function to use that operating system with one of those Java versions. [#38419](https://github.com/aws/aws-cdk/issues/38419)

### Lambda log group removal policy

In 2.203.0, set `logRemovalPolicy` on a Lambda `Function` to control its log group's removal behavior. For example, `logRemovalPolicy: RemovalPolicy.DESTROY` requests deletion when the group is removed from the stack.

### Lambda Managed Instances accelerators

Starting in 2.278.0, use `AcceleratorConfig` to configure hardware acceleration for Lambda Managed Instances. [#39806](https://github.com/aws/aws-cdk/issues/39806)

### Lambda Node.js runtime defaults

In 2.221.0, the fallback for the latest Lambda Node.js runtime changes to Node.js 22.x.

In 2.259.0, `lambda.Runtime.NODEJS_LATEST` resolves to `nodejs24.x` in every Region, existing functions that use it update in place on the next deployment, and generated custom-resource handlers default to Node.js 24. If your handler uses `(event, context, callback)`, convert it to an async handler or pin `runtime: lambda.Runtime.NODEJS_22_X`. [2.259.0](https://github.com/aws/aws-cdk/compare/v2.258.1...v2.259.0) [#38031](https://github.com/aws/aws-cdk/issues/38031)

### Lambda policy feature flag deprecation

Version 2.188.0 deprecates the `@aws-cdk/aws-lambda:createNewPoliciesWithAddToRolePolicy` context flag.

### Lambda Python and Node.js runtimes

Select Python 3.15 with `runtime: lambda.Runtime.PYTHON_3_15` starting in 2.276.0. Select Node.js 26 with `runtime: lambda.Runtime.NODEJS_26_X` starting in 2.277.0. [#39652](https://github.com/aws/aws-cdk/issues/39652) [#39683](https://github.com/aws/aws-cdk/issues/39683)

### Lambda S3 Files integration and direct reads

Starting in 2.250.0, use the L1 integration to connect a Lambda function to an S3 Files file system. [#37547](https://github.com/aws/aws-cdk/issues/37547)

Starting in 2.270.0, Lambda S3 Files filesystem mounts can use `DirectS3Read`. [#38752](https://github.com/aws/aws-cdk/issues/38752)

### Lambda S3 object storage mode

Version 2.271.0 adds S3 object storage mode for Lambda functions. [#38745](https://github.com/aws/aws-cdk/issues/38745)

### Lambda tenant isolation

In 2.226.0, use `TenancyConfig` to configure tenant isolation on a Lambda function. [Change](https://github.com/aws/aws-cdk/commit/5f384dbf9ee5e81c644ade62837d80be98492794)

### Lambda web functions and network connectors

Version 2.276.0 adds the Lambda `WebFunction` and `NetworkConnector` L2 constructs. Set `authType` on a `WebFunction` endpoint to select its authentication mode. [#39210](https://github.com/aws/aws-cdk/issues/39210) [#39620](https://github.com/aws/aws-cdk/issues/39620)

### Ruby 4.0 for Lambda

Starting in 2.251.0, you can select Ruby 4.0 as a Lambda function runtime. [#37650](https://github.com/aws/aws-cdk/issues/37650)

### SnapStart configuration for Lambda container images

Starting in 2.267.0, CDK accepts the SnapStart setting for Lambda functions configured to use container images. [#38680](https://github.com/aws/aws-cdk/issues/38680)

### Tokenized Lambda settings

Starting in 2.262.0, Lambda provisioned concurrency and asynchronous invocation configuration accept unresolved tokens. [#38246](https://github.com/aws/aws-cdk/issues/38246)

## MediaConnect, MediaLive, and MediaPackage

### MediaConnect deletion defaults

In 2.263.0-alpha.0, remove `removalPolicy` from `FlowProps`, `GatewayProps`, and `BridgeProps`. These resources now use CloudFormation's `Delete` default. Apply an explicit retention policy to any resource that must survive stack deletion. [#38437](https://github.com/aws/aws-cdk/issues/38437)

### MediaConnect L2 construct

Version 2.262.0 introduces an L2 construct for defining MediaConnect resources in CDK. [#37945](https://github.com/aws/aws-cdk/issues/37945)

### MediaLive captions for MediaPackage v2

Starting in 2.276.0-alpha.0, the MediaLive construct supports out-of-band captions on MediaPackage v2 outputs. [#39619](https://github.com/aws/aws-cdk/issues/39619)

### MediaLive L2 construct

Version 2.268.0 adds a MediaLive L2 construct with integration for the MediaConnect alpha L2. [#38563](https://github.com/aws/aws-cdk/issues/38563)

### MediaPackage v2 endpoint policy ordering

In 2.276.0-alpha.0, the MediaPackage v2 origin endpoint is created before its origin endpoint policy. [#38946](https://github.com/aws/aws-cdk/issues/38946)

### MediaPackage v2 region and name validation

Version 2.250.0 adds a region attribute to MediaPackage v2 resources and expands validation of their names. [#37526](https://github.com/aws/aws-cdk/issues/37526)

### Underscores in MediaConnect names

MediaConnect alpha 2.265.0-alpha.0 accepts underscores in name validation. [#38539](https://github.com/aws/aws-cdk/issues/38539)

## Batch attribution

Source batches: `2025-01`, `2025-02`, `2025-03`, `2025-04`, `2025-05`, `2025-06`, `2025-07`, `2025-08`, `2025-09`, `2025-10`, `2025-11`, `2025-12`, `2026-01`, `2026-02`, `2026-03`, `2026-04`, `2026-05`, `2026-06`, `2026-07`, `2026-07-2`, `2026-08-2`, `2026-09`, `2026-09-aws-aws-cdk-release-notes`, `2026-10-aws-aws-cdk-release-notes`, `2026-11-aws-aws-cdk-release-notes`, `github-releases`.
