# Containers and Kubernetes

## ECR repositories and images

### ECR tag mutability exclusion filters

*Source batches: 2025-10.*

In 2.221.0, configure ECR tag exclusion filters alongside the repository's tag mutability policy. For example, a moving `latest` tag can remain mutable while version tags are immutable.

### Existing ECR repository lookup

*Source batches: 2025-03.*

In 2.187.0, use `ecr.Repository.fromLookup(stack, 'Repository', { repositoryName: 'releases' })` to look up an existing ECR repository in the stack's target environment at synthesis.

## ECS cluster observability and Service Connect

### ECS Service Connect access logs

*Source batches: 2026-04.*

Starting in 2.251.0, configure access logging on an ECS service's Service Connect configuration. [#36067](https://github.com/aws/aws-cdk/issues/36067)

### ECS Service Connect TLS

*Source batches: 2025-02.*

In 2.178.0, a `ServiceConnectService` entry accepts `tls` configuration for the private CA and the IAM role ECS uses to manage certificates.

### Enhanced ECS Container Insights

*Source batches: 2025-01.*

In 2.176.0, set `containerInsightsV2: ecs.ContainerInsights.ENHANCED` on an ECS `Cluster` to enable enhanced observability.

## ECS services and deployment

### Daemon scheduling on external ECS instances

*Source batches: 2025-02.*

In 2.178.0, `ExternalService` supports daemon scheduling with `daemon: true`, running one task on each eligible external instance.

### ECS availability-zone rebalancing

*Source batches: 2025-02.*

In 2.178.0, set `availabilityZoneRebalancing: ecs.AvailabilityZoneRebalancing.ENABLED` on an ECS service to let ECS redistribute its tasks across Availability Zones.

### ECS L1 availability-zone rebalancing default

*Source batches: 2025-09.*

In 2.214.0, the CloudFormation schema default for an ECS service's `AvailabilityZoneRebalancing` changes from `ENABLED` to `DISABLED`. Set `availabilityZoneRebalancing: 'ENABLED'` on `ecs.CfnService` to request rebalancing explicitly.

### ECS native deployment strategies

*Source batches: 2025-07, 2025-08, 2026-01.*

In 2.206.0, `ecs.CfnService` supports native blue/green deployments with the `ECS` deployment controller. Set `deploymentConfiguration: { strategy: 'BLUE_GREEN', bakeTimeInMinutes: 5 }` to keep both service revisions running for a five-minute bake period after shifting production traffic.

Set `deploymentStrategy: ecs.DeploymentStrategy.BLUE_GREEN` on an ECS service L2 to use native blue/green deployments. L2 support shipped in 2.209.0, was reverted in 2.210.0, and returned in 2.211.0.

In 2.236.0, ECS services support built-in linear and canary deployment strategies. Linear shifts traffic in increments, while canary shifts an initial percentage and moves the remaining traffic after a bake interval. [#35981](https://github.com/aws/aws-cdk/issues/35981)

### ECS pattern listener ingress with custom security groups

*Source batches: 2025-09.*

In 2.214.0, load-balanced ECS patterns default `openListener` to `false` when you supply a custom security group. Add the listener ingress your clients need to that security group.

### Empty ECS placement strategies

*Source batches: 2025-11.*

In 2.224.0, `EC2Service` accepts `placementStrategies: []` when you configure a service with no placement strategies. [#35580](https://github.com/aws/aws-cdk/issues/35580)

### Existing Cloud Map namespaces for ECS

*Source batches: 2026-07-2.*

Starting in 2.263.0, an ECS `Cluster` can use an existing Cloud Map namespace for service discovery. [#36812](https://github.com/aws/aws-cdk/issues/36812)

### Forced ECS service deployments

*Source batches: 2026-03.*

Starting in 2.244.0, the ECS service supports `forceNewDeployment` to roll out fresh tasks without changing the task definition. [#35726](https://github.com/aws/aws-cdk/issues/35726)

### Load balancer updates in ECS patterns

*Source batches: 2025-10.*

In 2.221.0, an opt-in feature flag resolves a target group conflict when changing `internetFacing` or `loadBalancerName` on an application-load-balanced ECS pattern. [CDK #35508](https://github.com/aws/aws-cdk/issues/35508)

### Queue-processing Fargate health check grace period

*Source batches: 2025-05.*

In 2.196.0, set `healthCheckGracePeriod` on `QueueProcessingFargateService` to give new tasks time to start before ECS acts on failed health checks.

### Removing the final ECS target group

*Source batches: 2026-09-aws-aws-cdk-release-notes.*

In 2.269.0, removing the last target group from an ECS service in CDK detaches it on deployment. [#38776](https://github.com/aws/aws-cdk/issues/38776)

## ECS tasks, storage, and capacity

### ECS container image consistency

*Source batches: 2025-02.*

In 2.178.0, The container definition's version-consistency setting controls whether ECS resolves a tagged image to a single digest for the service deployment.

### ECS image digest parameters

*Source batches: 2026-09-aws-aws-cdk-release-notes.*

Starting in 2.271.0, use the `imageDigest` option on `TagParameterContainerImage` when supplying an image digest to pin the deployed ECS container image. [#37868](https://github.com/aws/aws-cdk/issues/37868)

### ECS Managed Instances capacity providers

*Source batches: 2025-10.*

Version 2.219.0 adds the `ManagedInstancesCapacityProvider` L2 for running ECS workloads on ECS-managed EC2 capacity. In 2.221.0, the provider implements `IConnectable`, so you can use its `connections` to configure security group rules.

### ECS Managed Instances instance profiles

*Source batches: 2026-01.*

Starting in 2.234.0, omit `ec2InstanceProfile` on `ManagedInstancesCapacityProvider` to let CDK create the EC2 instance profile. [#35796](https://github.com/aws/aws-cdk/issues/35796)

### ECS Managed Instances Spot capacity

*Source batches: 2026-01.*

In 2.236.0, choose Spot capacity through `capacityOptionType` on `ManagedInstancesCapacityProvider`. [#36497](https://github.com/aws/aws-cdk/issues/36497)

### ECS managed storage encryption

*Source batches: 2025-03.*

In 2.182.0, set `managedStorageConfiguration` on an ECS `Cluster`. Use `kmsKey` for managed storage and `fargateEphemeralStorageKmsKey` for Fargate ephemeral storage.

### ECS volume initialization rate

*Source batches: 2025-09.*

In 2.214.0, CDK supports specifying the volume initialization rate for ECS-managed EBS volumes restored from snapshots.

### ECS-optimized Neuron AMI

*Source batches: 2026-07.*

Starting in 2.262.0, you can select the ECS-optimized Amazon Linux 2023 Neuron AMI for ECS container instances that need Neuron support. [#34689](https://github.com/aws/aws-cdk/issues/34689)

### Fluentd asynchronous logging

*Source batches: 2025-04.*

In 2.190.0, set `async: true` on `FluentdLogDriver` to enable asynchronous connections. This replaces the deprecated `asyncConnect` option.

### Required security groups for ECS Managed Instances

*Source batches: 2026-01.*

Starting in 2.235.0, pass at least one group in `ManagedInstancesCapacityProviderProps.securityGroups`. The L1 `AWS::ECS::CapacityProvider` also requires `ManagedInstancesNetworkConfiguration.SecurityGroups`. [#36685](https://github.com/aws/aws-cdk/issues/36685) [2.235.0 release notes](https://github.com/aws/aws-cdk/compare/v2.234.1...v2.235.0)

### Windows Fargate ephemeral storage

*Source batches: 2026-09-aws-aws-cdk-release-notes.*

Starting in 2.269.0, Windows Fargate tasks on platform version 1.0.0 can use `ephemeralStorageGiB` in their task definition. [#37589](https://github.com/aws/aws-cdk/issues/37589)

## EKS access and service accounts

### EKS access entries and policies

*Source batches: 2026-02, 2026-10-aws-aws-cdk-release-notes.*

Version 2.238.0 adds `EC2`, `HYBRID_LINUX`, and `HYPERPOD_LINUX` as EKS access-entry types. Choose the type that matches the node principal. [#36350](https://github.com/aws/aws-cdk/issues/36350)

Starting in 2.273.0, you can associate access policies with an EKS access entry of type `AccessEntryType.EC2`. [#38782](https://github.com/aws/aws-cdk/issues/38782)

### EKS service-account overwrite control

*Source batches: 2026-02.*

Starting with 2.237.0, set `overwriteServiceAccount: true` on a `ServiceAccount` to overwrite an existing Kubernetes service account of the same name in its namespace. [#36751](https://github.com/aws/aws-cdk/issues/36751)

```ts
new eks.ServiceAccount(stack, 'Workload', {
  cluster,
  name: 'workload',
  overwriteServiceAccount: true,
});
```

### Native EKS OIDC providers

*Source batches: 2026-02.*

Version 2.237.0 adds the CloudFormation-backed `OidcProviderNative` for EKS and deprecates the `OpenIdConnectProvider` custom resource. [#36589](https://github.com/aws/aws-cdk/issues/36589)

## EKS kubectl, Helm, and add-ons

### EKS kubectl subnet validation

*Source batches: 2026-03, 2026-04.*

Starting in 2.245.0, CDK rejects isolated subnets for the EKS kubectl handler. Select non-isolated subnets when placing the handler in a VPC. [#37217](https://github.com/aws/aws-cdk/issues/37217)

Starting in 2.248.0, selecting isolated subnets for the kubectl handler in `aws_eks` produces a warning and synthesis can continue. [#37500](https://github.com/aws/aws-cdk/issues/37500)

### EKS Kubernetes versions and kubectl layers

*Source batches: 2025-02, 2025-06, 2026-07-2, 2026-11-aws-aws-cdk-release-notes.*

In 2.179.0, `Cluster` and `FargateCluster` require an explicit `kubectlLayer`. Choose a layer that matches the cluster's Kubernetes version, such as `KubectlV32Layer` for Kubernetes 1.32, also supported in this release.

Version 2.202.0 adds `eks.KubernetesVersion.V1_33`. Use a matching v33 kubectl layer when the cluster uses the CDK kubectl provider.

Version 2.263.0 adds Kubernetes 1.36 as a selectable EKS cluster version. [#38441](https://github.com/aws/aws-cdk/issues/38441)

Version 2.276.0 adds Kubernetes 1.37 as a selectable EKS cluster version. [2.276.0 release notes](https://github.com/aws/aws-cdk/releases/tag/v2.276.0)

### EKS load balancer controller configuration

*Source batches: 2025-04, 2026-06.*

In 2.193.0, pass additional Helm values to the EKS-managed load balancer controller chart to configure controller options at installation.

Version 2.258.0 extends `AlbControllerVersion` support to versions from v2.8.3 through v3.2.2. [#37752](https://github.com/aws/aws-cdk/issues/37752)

### EKS managed add-on configuration

*Source batches: 2025-05.*

In 2.199.0, set `configurationValues` on an EKS `Addon` to pass add-on-specific settings to the managed add-on.

### EKS self-managed add-on bootstrapping

*Source batches: 2025-06.*

In 2.201.0, set `bootstrapSelfManagedAddons: false` when creating an EKS cluster to skip bootstrapping the default networking add-ons and install your chosen add-ons separately.

### IAM dependencies for S3-hosted Helm charts

*Source batches: 2026-05.*

Starting in 2.253.0, an EKS `HelmChart` that uses an S3 `chartAsset` waits for the asset's IAM policy before installation. [#37731](https://github.com/aws/aws-cdk/issues/37731)

### OCI charts with Helm v4

*Source batches: 2026-03.*

Version 2.244.0 supports Helm v4's handling of locally pulled OCI charts by clearing the repository and version arguments before installing the downloaded chart. [#37142](https://github.com/aws/aws-cdk/issues/37142)

### Security groups for the EKS v2 kubectl provider

*Source batches: 2026-04.*

Starting in 2.250.0, CDK applies the security groups supplied through `KubectlProviderOptions` to the EKS v2 kubectl provider. [#37247](https://github.com/aws/aws-cdk/issues/37247)

## EKS nodes, versions, and lifecycle

### Amazon Linux 2023 for EKS

*Source batches: 2026-06.*

In 2.259.0, enabling the EKS AMI feature flag switches the default AMI type from AL2 to the recommended AL2023 type. [#37850](https://github.com/aws/aws-cdk/issues/37850)

### EKS AMIs for Graviton nodes

*Source batches: 2026-11-aws-aws-cdk-release-notes.*

Starting in 2.276.0, EKS self-managed nodes on newer Graviton instance types default to an Arm AMI. [#39428](https://github.com/aws/aws-cdk/issues/39428)

### EKS cluster deletion protection

*Source batches: 2026-06.*

Starting in 2.258.0, set `deletionProtection: true` on an EKS `Cluster` to protect it from deletion. [#36474](https://github.com/aws/aws-cdk/issues/36474)

### EKS managed node repair

*Source batches: 2025-03.*

In 2.187.0, set `nodeRepairConfig: { enabled: true }` on an EKS managed `Nodegroup` to enable automatic node repair.

### EKS provisioned control plane scaling

*Source batches: 2026-07-2, 2026-08-2.*

Starting in 2.263.0, set `controlPlaneScalingTier` on an EKS cluster to select a provisioned control plane tier. [#36651](https://github.com/aws/aws-cdk/issues/36651)

In 2.266.0, EKS `Cluster` adds the `controlPlaneScalingConfig` property. [#36863](https://github.com/aws/aws-cdk/issues/36863)

### EKS resource removal policies

*Source batches: 2025-10, 2026-02.*

In 2.220.0, the EKS `Cluster` construct supports a removal policy. Choose `RemovalPolicy.RETAIN` to preserve the cluster when CloudFormation removes it from the stack.

In 2.238.0, removal-policy support extends across EKS constructs. Use `RemovalPolicy.RETAIN` for an EKS resource that must remain when CloudFormation removes it from the stack. [#35835](https://github.com/aws/aws-cdk/issues/35835)

### EKS stable module and L1 exports

*Source batches: 2026-02, 2026-09.*

Starting with 2.240.0, import EKS v2 constructs from `aws-cdk-lib/aws-eks-v2`. Update imports from `@aws-cdk/aws-eks-v2-alpha` when moving to the stable module. [#36950](https://github.com/aws/aws-cdk/issues/36950)

Starting in 2.268.0, import generated EKS L1 constructs directly from `aws-cdk-lib/aws-eks-v2` alongside the EKS v2 L2 constructs. [#37640](https://github.com/aws/aws-cdk/issues/37640)
