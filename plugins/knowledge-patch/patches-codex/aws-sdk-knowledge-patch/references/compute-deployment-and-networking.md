# Compute, deployment, and networking

## Deployment and development workflows

### Amplify Git OAuth token length (2026-08)

`CreateApp` and `UpdateApp` accept longer `oauthToken` values from third-party Git providers.

### AppConfig experiment conflicts (2026-07)

AppConfig experiment-run operations can return `ConflictException`. Handle this error when an operation conflicts with the state of an experiment run.

### Cloud Extensions clients (2026-11-aws-aws-sdk-js-v3-release-notes-2)

Use `@aws-sdk/client-cloudextensions` for Cloud Extensions and `@aws-sdk/client-appconfigcloudextension` for the AppConfig integration. Cloud Extensions run managed logic directly in your compute environment.

### Cloud9 Amazon Linux 2 AMI removal (2026-07)

Cloud9 removes Amazon Linux 2 from the AMI options for `CreateEnvironmentEC2`. Select a supported AMI when provisioning new environments.

### CloudFormation deployment mode and validation (2026-06)

Set `DeploymentConfig` to opt into Express mode, which completes stack operations once resource configuration is applied. `CreateStack` and `UpdateStack` now run pre-deployment validation automatically unless you pass `DisableValidation: true`.

### CloudFormation forced rollback (2026-10-aws-aws-sdk-js-v3-release-notes)

Set `ForceRollback` in `ContinueUpdateRollback` to complete the rollback when individual resources cannot be reverted. CloudFormation records those resources as skipped.

```js
import { CloudFormationClient, ContinueUpdateRollbackCommand } from "@aws-sdk/client-cloudformation"

await new CloudFormationClient({}).send(new ContinueUpdateRollbackCommand({
  StackName: process.env.STACK_NAME,
  ForceRollback: true,
}))
```

### CloudFormation managed Hook filters (2026-11-aws-aws-sdk-js-v3-release-notes-2)

Set `HookCategory` to `"MANAGED"` for managed results or `"CUSTOM"` for other results in `ListHookResults`. For `ListTypes`, select the AWS MANAGED category with `Type: "HOOK"` and `Visibility: "PUBLIC"`.

```js
import { ListHookResultsCommand } from "@aws-sdk/client-cloudformation"

const results = await cloudFormation.send(
  new ListHookResultsCommand({ ...hookQuery, HookCategory: "MANAGED" }),
)
```

### CloudFormation service-managed StackSet execution roles (2026-11-aws-aws-sdk-js-v3-release-notes-1)

`CreateStackSet` and `UpdateStackSet` support custom execution roles for service-managed StackSets, enabling macros, transforms, and nested stacks. `DescribeStackSet` exposes the configured roles.

### CloudFormation stack aliases (2026-11-aws-aws-sdk-js-v3-release-notes-1)

Use `SetAlias` and `RemoveAlias` to manage an alias for an existing stack. Pass the alias in place of its stack name in operations such as `UpdateStack`.

### CodeCommit blob differences (2026-08)

`GetBlobDifferences` computes a line-level diff between two blob versions on the server. It returns paginated hunks with context, additions, and deletions.

### CodeConnections with GitHub data residency (2026-11-aws-aws-sdk-js-v3-release-notes-1)

Use provider type `GitHubEnterpriseCloudDataResidency` with `ProviderEndpoint` in `CreateConnection`. The update also tightens validation of connection ARNs.

### CodeDeploy restart deployments (2026-08-2)

Set `deploymentMode: "RESTART"` in `CreateDeployment` to restart an EC2 or on-premises fleet with its last successful revision. CodeDeploy honors the deployment configuration during the restart.

### DevOps Agent action approvals (2026-08-2)

Use `UpdateApprovalAction` to resolve an agent action approval in a DevOps Agent space.

### DevOps Agent release readiness triggers (2026-08-2)

Configure trigger filter groups to control which webhook events and target branches automatically start a Release Readiness Review.

### DevOps Agent Slack communication (2026-08-3)

DevOps Agent spaces support configuration for bidirectional Slack communication.

### Image Builder build instance reuse (2026-10-aws-aws-sdk-js-v3-release-notes)

Set `parentInstance` on an infrastructure configuration to build on an already-running instance from an EC2 Auto Scaling group. Set `terminateInstanceOnCompletion` to `false` to keep build and test instances running after image creation.

### Image Builder dry runs (2026-09-aws-aws-sdk-js-v3-release-notes)

Image Builder create operations accept `dryRun`, with `CreateImage` as the exception. Failed images also expose structured component and distribution failure details and step retry attempts.

### Launch Wizard workload metadata (2026-08-2)

`GetWorkload`, `ListWorkloads`, `GetWorkloadDeploymentPattern`, and `ListWorkloadDeploymentPatterns` expose `accountConstraints` and `patternType`.

## Containers and scheduled compute

### Batch bulk job cancellation and termination (2026-09-aws-aws-sdk-js-v3-release-notes)

Use `CancelJobs`, `TerminateJobs`, or `TerminateServiceJobs` to act on multiple jobs in one request. `ListJobs` and `ListServiceJobs` now return `isCancelled` and `isTerminated`.

### Batch Container Insights (2026-08-2)

Configure CloudWatch Container Insights for a Batch compute environment using `CreateComputeEnvironment` or `UpdateComputeEnvironment`.

### Batch EKS access entries (2026-09-aws-aws-sdk-js-v3-release-notes)

Set `accessEntry` in `CreateComputeEnvironment` or `UpdateComputeEnvironment` to use EKS access entries on Batch EKS compute environments.

### Batch managed EC2 compute (2026-08-2)

Batch adds a fully managed EC2 compute environment type that supports GPU and bare-metal instances and selection of specific instance types.

### ECR replication rule limit (2026-08)

`PutReplicationConfiguration` accepts up to 25 replication rules, up from 10.

### ECS deployment circuit breaker controls (2026-06)

ECS service deployments support a configurable circuit breaker failure threshold and failure-counting behavior.

### ECS Express Mode CPU architecture (2026-07)

ECS Express Mode now detects the CPU architecture for a service automatically.

### ECS gateway connector deregistration delay (2026-11-aws-aws-sdk-js-v3-release-notes-1)

Gateway connectors accept a deregistration delay from 0 to 3,600 seconds. The default is 300 seconds.

### ECS managed daemon criticality (2026-09)

Mark a managed daemon as critical to make a task failure drain the container instance. Noncritical daemon task failures allow instance registration and normal operation to continue.

### ECS Managed Instances log driver (2026-11-aws-aws-sdk-js-v3-release-notes-1)

Task definitions support the `json-file` log driver. Set `logDriverVolumeConfiguration` on daemon task definition volumes to let managed daemons read the logs.

### ECS Managed Instances task isolation (2026-11-aws-aws-sdk-js-v3-release-notes-1)

Use `trustedExecutionConfiguration` in a task definition and `nitroEnclavesEnabled` in the capacity provider to run isolated or confidential tasks in Nitro Sandboxes.

### ECS rolling deployment early success (2026-08-3)

Configure the percentage of tasks that must be healthy for a rolling deployment to succeed. Choose `BLOCKING` to wait for cleanup of previous service revisions or `DEFERRED` to run cleanup asynchronously.

### EKS encryption resource selection (2026-09)

The `resources` field in `EncryptionConfig` is deprecated. EKS clusters running Kubernetes 1.28 or later apply envelope encryption to all Kubernetes API data by default.

### EKS Kubernetes version rollback (2026-06)

EKS supports Kubernetes version rollback with a timeout in `RollbackConfig.timeoutMinutes`. Use `CancelUpdate` to cancel an in-progress `VersionRollback` update and inspect the `Update.cancellation` field for cancellation information.

### EKS Pod Identity request context (2026-07-2)

`AssumeRoleForPodIdentity` accepts optional `eksNodeName`, `instanceId`, and `zone` parameters.

### EKS terminated pod garbage collection (2026-08-2)

Tune `TerminatedPodGcThreshold` to configure the terminated-pod garbage collection threshold on an EKS cluster.

### PCS in-place Slurm upgrades (2026-06)

Pass the target Slurm version as `scheduler.version` in `UpdateCluster` to upgrade an existing PCS cluster in place.

## Networking, routing, and edge delivery

### API Gateway post-quantum security policies (2026-09-aws-aws-sdk-js-v3-release-notes)

REST APIs and custom domain names accept `SecurityPolicy-TLS13-1-2-Ext2-PQ-2025-09` or its FIPS variant `SecurityPolicy-TLS13-1-2-Ext2-FIPS-PQ-2025-09`. Both retain legacy algorithms for backward compatibility.

### API Gateway REST JWT authorizers (2026-11-aws-aws-sdk-js-v3-release-notes-1)

API Gateway REST APIs now support JWT authorizers.

### Cloud WAN flow logs (2026-11-aws-aws-sdk-js-v3-release-notes-1)

`CreateFlowLogs` accepts `CoreNetwork`, `CoreNetworkEdge`, and `CoreNetworkAttachment` as resource types.

### CloudFront HTTP/2 origin connections (2026-11-aws-aws-sdk-js-v3-release-notes-1)

CloudFront can connect to custom and VPC origins over HTTP/2. For WebSockets over an HTTP/2 origin connection, the origin must support extended CONNECT.

### CloudFront signing for Lambda Web origins (2026-10-aws-aws-sdk-js-v3-release-notes)

Set `SigningBehavior` to `"always-amz-auth"` on the origin access control so CloudFront authenticates requests to a Lambda Web origin.

### CloudFront signing for S3 Multi-Region Access Points (2026-08-2)

CloudFront Origin Access Control supports SigV4a signing for requests to S3 Multi-Region Access Point origins.

### CloudFront VPC origin address families (2026-10-aws-aws-sdk-js-v3-release-notes)

Set `VPCOriginEndpointConfig.IpAddressType` to choose IPv4-only or dual-stack connections to a CloudFront VPC origin.

### Direct Connect route prefix allocations (2026-08-2)

Set IPv4 and IPv6 route prefix counts on private and transit virtual interfaces. Connections and LAGs expose the pool size and unallocated counts, and Direct Connect gateway attachments expose allocation totals.

### Direct Connect route visibility (2026-07-2)

Call `ListVirtualInterfaceRoutes` to inspect BGP routes advertised across a virtual interface, including the AS path and BGP communities.

### Gateway Load Balancer TCP resets (2026-09)

Configure Gateway Load Balancer to send TCP resets when a flow's idle timeout expires or its target becomes unhealthy or is deregistered.

### IPAM BGP route protection (2026-08)

VPC IP Address Manager supports discovering BGP routes and reporting RPKI route-protection findings. For BYOIP prefixes, delegated RPKI covers Internet Registry Associations, routing policy registrations, and route origin authorization management.

### Managed NAT on network attachments (2026-10-aws-aws-sdk-js-v3-release-notes)

For one-to-one NAT through a Regional Private NAT Gateway, use `ModifyTransitGatewayAttachmentNatConfiguration` and `GetTransitGatewayAttachmentNatConfiguration` on Transit Gateway attachments. For Cloud WAN core network attachments, use `UpdateAttachmentNatConfiguration` and `ListAttachmentNatConfigurations`.

### Network Load Balancer mutual TLS (2026-11-aws-aws-sdk-js-v3-release-notes-1)

Configure a CA trust store on a Network Load Balancer to verify inbound client certificates.

### Network Load Balancer source IP family matching (2026-07-2)

Set `IpAddressType` in a listener rule's `SourceIpConfig` to match IPv4 or IPv6 source traffic.

### Route 53 Global Resolver shared views (2026-07)

Call `ListSharedDNSViews` to find views shared with the caller through Resource Access Manager. Omit the resource ARN in `ListHostedZoneAssociations` to list associations across the account.

### Route 53 premium domains (2026-10-aws-aws-sdk-js-v3-release-notes)

Premium-domain operations accept consent objects, and `GetDomainPrices` retrieves domain prices. The `DnssecKey` response deprecates `Flags` and `PublicKey`.

### Route 53 Profiles precedence (2026-11-aws-aws-sdk-js-v3-release-notes-1)

A VPC can use multiple Route 53 Profiles. Profile priorities resolve conflicts on the data plane.

### Transform network migration to existing VPCs (2026-09)

Upload a source network file with firewall rules and tag the destination VPCs. Transform matches source subnets to the tagged VPCs by CIDR and generates security groups.

### Transit Gateway policy-based routing (2026-07-2)

Use policy table entries to match source and destination IP addresses and ports plus the protocol, then direct matching traffic to a target route table.

### VPC Lattice association private DNS (2026-08-2)

Modify private DNS options on an existing service network VPC association.

### VPC Lattice service idle timeout (2026-06)

VPC Lattice allows you to change the idle timeout on an existing service.

### VPC SSE Connect and Virtual Edge Network (2026-11-aws-aws-sdk-js-v3-release-notes-2)

Use the Network Manager SSE Connect operations to connect a Transit Gateway or Cloud WAN network to a Security Service Edge (SSE) provider and manage the connections and attachments. EC2 adds APIs for Virtual Edge Network and Transit Gateway SSE Connect attachment integration.

## EC2 capacity, images, and Auto Scaling

### Auto Scaling distribution segments (2026-08-2)

Use distribution segments in a mixed instances policy to prioritize On-Demand Capacity Reservations, Capacity Blocks, interruptible Capacity Reservations, and On-Demand capacity in order.

### Auto Scaling duplicate launch tokens (2026-08)

`LaunchInstances` can return `IdempotentCallInProgressFault` for a duplicate client token.

### Auto Scaling managed-resource filtering (2026-11-aws-aws-sdk-js-v3-release-notes-1)

Describe requests include managed resources by default. Set `IncludeManagedResources` to `false` to exclude them.

```js
import { AutoScalingClient, DescribeAutoScalingGroupsCommand } from "@aws-sdk/client-auto-scaling"

const client = new AutoScalingClient({})
const { AutoScalingGroups } = await client.send(
  new DescribeAutoScalingGroupsCommand({ IncludeManagedResources: false }),
)
console.log(AutoScalingGroups)
```

### Auto Scaling multi-instance termination (2026-08)

Pass `InstanceIds` to `TerminateInstanceInAutoScalingGroup` to terminate several instances in one call. Read the resulting scaling activities in `Activities`.

### Auto Scaling reservation-first placement (2026-06)

The reservations-then-balanced capacity distribution strategy attempts to launch into Capacity Reservations first and balances the remaining capacity across healthy Availability Zones.

### EBS volume sharing (2026-09-aws-aws-sdk-js-v3-release-notes)

Share EBS volumes across accounts through Resource Access Manager. A consuming account can inspect shared volume metadata and copy the volume within the same Availability Zone, optionally re-encrypting the copy with its own KMS key.

### EC2 AMI boot mode override (2026-09-aws-aws-sdk-js-v3-release-notes)

Set `BootModeOverride` on `CreateImage` to explicitly select UEFI for the new AMI. By default the AMI inherits the source instance's boot mode.

### EC2 AMI instance type restrictions (2026-08-2)

AMI owners can define compatible instance types. `RunInstances` rejects a launch if the requested instance type is outside the permitted set.

### EC2 application status checks (2026-07-2)

Configure an HTTP or HTTPS path and port for an application status check so EC2 can detect application-level impairments.

### EC2 fleet overrides and placement metadata (2026-07)

`CreateFleet` adds per-override options for `LaunchTemplateSpecificationUserData`, `KeyName`, `IamInstanceProfile`, and `MetadataOptions`. The response also reports `SubnetId`, `AvailabilityZone`, and `AvailabilityZoneId` for launched instances.

### EC2 Fleet reservation resource groups (2026-08-2)

EC2 Fleet supports Capacity Reservation Resource Groups containing Capacity Blocks and interruptible Capacity Reservations.

### EC2 images from Outposts instances (2026-08)

`CreateImage` supports instances with local snapshots on an Outpost.

### EC2 managed-resource visibility (2026-07)

Managed-resource visibility settings govern whether service-provisioned resources in an account appear in API list operations and console views.

### EC2 precision time placement (2026-06)

Use the precision time placement group strategy or give a cluster placement group a precision time parent to place instances on precision time capable hardware. `CreatePlacementGroup` and `DescribePlacementGroups` accept a parent group ID.

### EC2 public AMI parameter metadata (2026-07)

Public AMI metadata now includes the associated public Systems Manager parameter, letting you discover the parameter from an image.

### EC2 root-volume replacement from a prepared volume (2026-07)

`CreateReplaceRootVolumeTask` accepts `VolumeId` to use an existing, prepared EBS volume as the replacement root volume.

```js
import { EC2Client, CreateReplaceRootVolumeTaskCommand } from '@aws-sdk/client-ec2'

const ec2 = new EC2Client({})
await ec2.send(new CreateReplaceRootVolumeTaskCommand({
  InstanceId: 'i-0123456789abcdef0',
  VolumeId: 'vol-0123456789abcdef0',
}))
```

### EC2 security group quota validation (2026-09)

Only specifically authorized services can call `ValidateSecurityGroupQuotasForInterface` to validate security group rule quotas before creating a network interface.

### EC2 sensitive user data and upload policies (2026-09)

In 3.1124.0, the EC2 client models `UserData` and `UploadPolicy` as sensitive `SecureBlob` shapes.

### EC2 SEV-SNP on Dedicated Hosts (2026-07)

EC2 supports AMD SEV-SNP on Dedicated Hosts.

### EC2 UEFI metadata sensitivity (2026-08-2)

The EC2 SDK model marks instance UEFI metadata as sensitive starting in 3.1115.0.

### EC2 VPC deletion state (2026-08-2)

Handle `deleting` as a possible VPC state when polling or validating EC2 responses.

### EC2 VPC Encryption Controls policies (2026-07)

Use declarative policies to enable VPC Encryption Controls for an organization or selected accounts.

### EC2 VPC endpoint payer responsibility (2026-06)

VPC endpoint service owners can call `ModifyVpcEndpointPayerResponsibility` to change the account billed for usage of an individual endpoint.

### Interruptible EC2 Capacity Reservation state (2026-09)

Configure an interruptible Capacity Reservation to stay active after EC2 reclaims all of its capacity.

### Service-managed Auto Scaling resources (2026-08)

Auto Scaling exposes operator metadata for resources managed by another AWS service.

### Spot placement scores in Local Zones (2026-08)

Pass `IncludeLocalZones: true` to include relevant Local Zones with Spot capacity in the Spot Placement Score calculation. The default is `false`.

## Recovery, failover, and resilience

### ARC Region Switch concurrent updates (2026-11-aws-aws-sdk-js-v3-release-notes-1)

`UpdatePlan` can return `RetryableConflictException` when a concurrent change conflicts with the update. The SDK automatically retries this exception.

### ARC Region Switch idempotent execution (2026-07-2)

Supply a client token to `StartPlanExecution` and reuse that token when retrying the same execution request.

### ARC Region Switch Oracle switchover (2026-08-2)

Region Switch plans can include an RDS read replica switchover for Oracle databases.

### ARC Region Switch readiness (2026-09-aws-aws-sdk-js-v3-release-notes)

The quota checker can verify quota parity between primary and standby Regions and submit quota increase requests automatically. The EC2 Auto Scaling and ECS settings can wait for scaled-up instances or tasks to become healthy in their target groups.

### Elastic Disaster Recovery plans (2026-08)

Configure Recovery Plans with ordered launch steps and wait times to recover multiple servers in one action. Plans support nondisruptive recovery drills.

### Elastic Disaster Recovery source architecture (2026-09)

Read the source-server architecture from `SourceProperties` to distinguish x86 and ARM64 systems.

### Resilience Hub v2 assessment and topology (2026-07)

Filter and sort failure-mode assessments, and filter `ListResources` by resource type. Assessment data now includes cross-region and cross-account topology edges, data recovery achievability status, and more granular dependency discovery progress.

## Specialized compute and desktops

### Agentic WorkSpaces configuration (2026-11-aws-aws-sdk-js-v3-release-notes-2)

WorkSpaces supports desktops with a built-in agent. Configure its models, MCP connectors, contexts, and enforced policies through the WorkSpaces client.

### Device Farm mobile WebDriver version (2026-08-2)

When creating a remote access session, you can select the server version for the mobile WebDriver endpoint.

### EVS bare-metal instance type (2026-08-2)

EVS supports the `i7i.metal-48xl` instance type.

### EVS regional settings (2026-09)

EVS can set, update, and retrieve regional settings such as the VCF license portability core count. Each setting applies across the account's EVS environments in that Region.

### GameLift container fleet CPU bursting (2026-10-aws-aws-sdk-js-v3-release-notes)

`TotalVcpuLimit` is optional on game server container group definitions. Omit it to remove the group CPU cap and let containers use spare CPU on the instance.

### GameLift managed fleet instance families (2026-08)

Managed EC2 fleets and container fleets support the C8a, C8i, C9g, M8a, M8i, and M9g families.

### GameLift Streams admin shell (2026-07)

Call `CreateStreamSessionAdminShell` to open a secure terminal to a live stream session runtime for troubleshooting.

### GameLift Streams browser access URLs (2026-07-2)

`CreateStreamUrl` grants temporary, unauthenticated browser access to a stream session. Use `GetStreamUrl`, `ListStreamUrls`, and `RevokeStreamUrl` to inspect and revoke access.

### GameLift Streams session settings (2026-07-2)

Assign an IAM role to a stream session so the streamed application can access account resources. Sessions also support landscape, portrait, and square aspect ratios.

### Lightsail account profiles

In 3.1124.0, call `GetProfile` in the Lightsail client to retrieve the profile for a specified account.

### Lightsail private bucket origins (2026-09-aws-aws-sdk-js-v3-release-notes)

Set `enablePrivateOriginAccess` on `CreateDistribution` or `UpdateDistribution` to serve content from a private Lightsail bucket. Distributions also support `defaultRootObject` and `customErrorResponses`.

### Managed GameLift fleet expiration (2026-07-2)

Managed fleets expire one year after creation, switch to `EXPIRED`, emit `FLEET EXPIRED`, and scale to zero instances. Expiration prevents new game sessions and capacity increases.

### Outposts private connectivity (2026-08)

`CreatePrivateConnectivityConfig` accepts VPC endpoint configuration and supports creating a provisioning role for scoped private connectivity.

### Outposts site phone-number validation (2026-07)

Outposts applies a stricter pattern to site `ContactPhoneNumber` values, so numbers in existing site payloads may need reformatting.

### WorkSpaces client experience policy (2026-07-2)

`ModifyClientProperties` and `DescribeClientProperties` expose `ClientExperiencePolicy` within `ClientProperties`.

### WorkSpaces Core managed instance virtualization (2026-08-3)

For supported WorkSpaces Core managed instance types, enable nested virtualization at launch with `CpuOptions.NestedVirtualization` in `CreateWorkspaceInstance`.

### WorkSpaces nested virtualization (2026-08)

Enable or disable nested virtualization when creating a WorkSpace or modifying an existing WorkSpace's properties.
