# Delivery, assets, and pipelines

[Skill index](../SKILL.md)

## Asset bundling and container builds

### Additional Docker build contexts for image assets

Starting in 2.245.0, ECR Docker image assets support named Docker build contexts alongside the primary context. [#36930](https://github.com/aws/aws-cdk/issues/36930)

### Bun lockfiles for Lambda bundling

In 2.182.0, Bun dependency installation during `NodejsFunction` bundling no longer requires a frozen lockfile.

In 2.215.0, Lambda `NodejsFunction` bundling recognizes the text-format `bun.lock` file.

### Deferred Docker bundling image builds

Starting in 2.278.0, CDK builds a bundling image only when it actually bundles an asset that uses the image. [#39778](https://github.com/aws/aws-cdk/issues/39778)

### Docker asset bundling platform

In 2.197.0, Docker asset bundling honors the requested platform. Set `platform: 'linux/arm64'` in the bundling options to run the bundling container for ARM64.

### Docker build networking

In 2.214.0, `DockerBuildOptions` accepts `network` to select networking for Docker build steps. Use `network: 'none'` for build steps that need no network access.

### Ignored external symlinks

Symlinks that match an ignore rule can point outside the source directory without triggering validation errors. [#38679](https://github.com/aws/aws-cdk/issues/38679)

### Lambda bundling entry paths

Version 2.258.0 fixes false rejections of `NodejsFunction` bundling entry paths containing `..`. [#38022](https://github.com/aws/aws-cdk/issues/38022)

### Repeated esbuild arguments

Starting in 2.275.0, `NodejsFunction` bundling can pass the same esbuild option multiple times. [#39344](https://github.com/aws/aws-cdk/issues/39344)

### TypeScript 6 precompilation for NodejsFunction

Starting in 2.275.0, `NodejsFunction` bundling supports TypeScript 6 with `bundling: { preCompilation: true }`. [#39401](https://github.com/aws/aws-cdk/issues/39401)

## CDK Pipelines and CodePipeline

### Building and publishing container images in CodePipeline

Version 2.188.0 adds the `ECRBuildAndPublish` action, which builds a container image from pipeline input and publishes it to ECR.

### CDK Pipelines asset CLI version

In 2.203.0, set `cdkAssetsCliVersion` on `pipelines.CodePipeline` to pin the `cdk-assets` CLI used for asset publishing. The pipeline's `cliVersion` separately controls the CDK CLI version.

### CDK Pipelines stage role trust

In 2.184.0, enable `@aws-cdk/pipelines:reduceStageRoleTrustScope` in CDK context to limit generated stage role trust to the pipeline role.

### CodeBuild fleet and certificate in CDK Pipelines

In 2.233.0, CDK Pipelines passes `fleet` and `certificate` from the build environment to the generated CodeBuild projects. Pipeline builds can use the configured fleet and install the configured certificate. [#35673](https://github.com/aws/aws-cdk/issues/35673)

### CodeConnections trigger filters

In 2.186.0, a V2 pipeline's CodeConnections push trigger can filter by branch and changed paths. For example, set `gitConfiguration.pushFilter` to `[{ branchesIncludes: ['main'], filePathsIncludes: ['src/**'] }]`. Use `branchesExcludes` and `filePathsExcludes` to exclude matches.

In 2.195.0, one CodeConnections trigger can specify both `pullRequestFilter` and `pushFilter`, so it can start a pipeline on either kind of event.

### CodePipeline action roles

In 2.188.0, set `usePipelineRoleForActions: true` on an L2 `Pipeline` or L3 `CodePipeline` to let actions without an explicit role use the pipeline service role.

### CodePipeline stage conditions

In 2.186.0, configure stage rules and their results through `beforeEntry`, `onFailure`, and `onSuccess` on CodePipeline stages. These hooks let you gate entry to a stage or respond to the stage's outcome.

### Cross-account action role trust

In 2.189.0, a CodePipeline feature flag scopes cross-account action role trust to the pipeline role. The trust policy names that role as its principal.

### Inspector scans in CodePipeline

Version 2.188.0 adds `InspectorEcrImageScanAction` for container images in ECR and `InspectorSourceCodeScanAction` for source artifacts.

### Invoking another pipeline from CodePipeline

In 2.193.0, the pipeline invoke action lets one pipeline start another from a stage.

### Native EC2 deployments in CodePipeline

Version 2.201.0 adds `Ec2DeployAction` in `aws-codepipeline-actions` so a pipeline stage can deploy an artifact directly to EC2 instances.

### Pipeline manual approval links and notifications

In 2.202.0, `pipelines.ManualApprovalStep` accepts a `reviewUrl` for approvers to open and a `notificationTopic` for SNS approval notifications.

```ts
new pipelines.ManualApprovalStep('Approve', {
  reviewUrl: 'https://staging.example.com',
  notificationTopic: approvalTopic,
});
```

### Remote Docker in CodeBuild and CDK Pipelines

In 2.215.0, CodeBuild projects can use a remote Docker server for their build commands. In 2.218.0, CDK Pipelines can configure a Docker server for projects created by `CodeBuildFactory`.

### V2 CDK Pipelines and execution mode

In 2.189.0, set `pipelineType: codepipeline.PipelineType.V2` on the L3 `pipelines.CodePipeline` construct to provision a V2 pipeline.

Starting in 2.273.0, set `executionMode` directly on the L3 `pipelines.CodePipeline` construct. For a queued V2 pipeline, use `pipelineType: codepipeline.PipelineType.V2` and `executionMode: codepipeline.ExecutionMode.QUEUED`. [#35022](https://github.com/aws/aws-cdk/issues/35022)

## CodeBuild and Amplify

### Amplify build compute type

In 2.220.0, configure the build compute type for an Amplify app to choose the resources available during its build.

### CodeBuild fleet instance types and networking

In 2.219.0, CodeBuild fleets can select a custom instance type and use a VPC configuration. This lets you choose the fleet's build hardware and give its builds access to private resources.

### CodeBuild fleet overflow behavior

In 2.219.0, configure fleet overflow behavior to choose whether builds queue or use on-demand capacity when the fleet is full.

### CodeBuild host kernel selection

Starting in 2.271.0, set `environment.hostKernel` on a CodeBuild project to select the build environment's host kernel. [#38513](https://github.com/aws/aws-cdk/issues/38513)

### CodeBuild macOS 15 runners

In 2.233.0, CodeBuild projects for self-hosted runners can select a macOS 15 build image. [#35836](https://github.com/aws/aws-cdk/issues/35836)

### CodeBuild macOS 26 runners

Starting in 2.244.0, CodeBuild runner projects can select a macOS 26 build image. [#37240](https://github.com/aws/aws-cdk/issues/37240)

### CodeBuild managed build images

Version 2.274.0 adds the `STANDARD_8_0`, `AMAZON_LINUX_2023_6`, and `AMAZON_LINUX_2023_STANDARD_4_0` images. Select an image through the project's `environment.buildImage`, for example `buildImage: codebuild.LinuxBuildImage.STANDARD_8_0`. [#37588](https://github.com/aws/aws-cdk/issues/37588)

### CodeBuild Node.js 24 images for Lambda compute

CodeBuild adds predefined Node.js 24 build images for projects that use Lambda compute. [#38471](https://github.com/aws/aws-cdk/issues/38471)

### S3 log encryption in CodeBuild

Starting in 2.253.0, `encrypted: true` on CodeBuild S3 logging options synthesizes `EncryptionDisabled: false`. Check any settings that were chosen to compensate for the previous inversion. [#37761](https://github.com/aws/aws-cdk/issues/37761)

### Shared S3 caches for CodeBuild projects

Version 2.205.0 lets CodeBuild projects share an S3 cache. Use the same cache namespace, bucket and prefix, cache key, and cache paths on the projects that should reuse entries.

### Windows Server Core 2022 on-demand builds

In 2.209.0, CodeBuild projects can select a Windows Server Core 2022 build image with on-demand capacity.

## ECR repositories and signing

### ECR tag mutability exclusion filters

In 2.221.0, configure ECR tag exclusion filters alongside the repository's tag mutability policy. For example, a moving `latest` tag can remain mutable while version tags are immutable.

### Existing ECR repository lookup

In 2.187.0, use `ecr.Repository.fromLookup(stack, 'Repository', { repositoryName: 'releases' })` to look up an existing ECR repository in the stack's target environment at synthesis.

### Explicit signing profile names

In 2.212.0, `SigningProfile` passes its `signingProfileName` through to `CfnSigningProfile`. An explicit name now reaches the deployed resource.

## S3 deployments

### Empty files in S3 deployments

In 2.221.0, `s3deploy.Source.data('marker.txt', '')` can be used as a bucket deployment source to write a zero-byte object.

### Multiple security groups for bucket deployments

In 2.223.0, supply `securityGroups: [deploymentGroup, endpointAccessGroup]` alongside `vpc` in `BucketDeploymentProps` to attach multiple security groups to the deployment function.

### Opt-in escaping for deployed JSON

In 2.190.0, pass `{ escape: true }` as the third argument to `Source.jsonData('settings.json', settings, { escape: true })` to keep the previous automatic escaping of special characters.

### Resolved lists in deployed JSON

In 2.212.0, `Source.jsonData()` resolves list tokens when rendering the deployed JSON. For example, `s3deploy.Source.jsonData('settings.json', { subnetIds: subnetIdsParameter.valueAsList })` writes the resolved values of a `CommaDelimitedList` parameter as a JSON array.

### S3 bucket deployment object versions

In 2.269.0, `BucketDeployment` exposes the S3 version IDs of deployed objects so downstream resources can refer to a specific deployed revision. [#38766](https://github.com/aws/aws-cdk/issues/38766)

### S3 deployment handler memory and architecture

In 2.267.0, the `BucketDeployment` handler defaults to 1,024 MB of memory, up from 128 MB. Set `memoryLimit: 128` to keep the previous sizing. [#35501](https://github.com/aws/aws-cdk/issues/35501)

In 2.268.0, the `BucketDeployment` handler switches to ARM64 (Graviton). [#37174](https://github.com/aws/aws-cdk/issues/37174)

### S3 deployment source keys

Starting in 2.273.0, `s3deploy.Source.data(objectKey, data)` confines file writes to the deployment staging directory. Use an object key that resolves within that directory. [#38921](https://github.com/aws/aws-cdk/issues/38921)

## Batch attribution

Source batches: `2025-03`, `2025-04`, `2025-05`, `2025-06`, `2025-07`, `2025-08`, `2025-09`, `2025-10`, `2025-11`, `2025-12`, `2026-03`, `2026-05`, `2026-06`, `2026-08-2`, `2026-09`, `2026-09-aws-aws-cdk-release-notes`, `2026-10-aws-aws-cdk-release-notes`, `2026-11-aws-aws-cdk-release-notes`.
