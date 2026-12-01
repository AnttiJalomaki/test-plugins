# Identity, security, and AI services

[Skill index](../SKILL.md)

## AgentCore

### AgentCore allowlisted headers

Starting in 2.258.0, AgentCore accepts `allowlistedHeaders` values that match the CloudFormation schema. [#37969](https://github.com/aws/aws-cdk/issues/37969)

### AgentCore browser automation stream permission

In 2.272.0, the browser construct's `grantUse` also grants `bedrock-agentcore:ConnectBrowserAutomationStream`, which is required to connect to the automation stream. [#38657](https://github.com/aws/aws-cdk/issues/38657)

### AgentCore constructs and stable modules

Version 2.221.0 adds L2 constructs for deploying an AgentCore runtime and configuring first-party AgentCore tools.

Starting in 2.255.0, import the stable AgentCore constructs from `aws-cdk-lib/aws-bedrockagentcore`. [#37876](https://github.com/aws/aws-cdk/issues/37876)

Starting in 2.269.0, the AgentCore Policy submodule is stable in `aws-cdk-lib/aws-bedrockagentcore`. [#38687](https://github.com/aws/aws-cdk/issues/38687)

### AgentCore delivery resource policies

Starting in 2.267.0, set `manageDeliveryResourcePolicy: false` on AgentCore runtime observability when you manage its delivery resource policy separately. [#38372](https://github.com/aws/aws-cdk/issues/38372)

### AgentCore gateway role trust

Starting in 2.276.0, the trust policy for an automatically created AgentCore gateway service role is scoped to its gateway. [#39543](https://github.com/aws/aws-cdk/issues/39543)

### AgentCore interface endpoints

Version 2.220.0 adds `BEDROCK_AGENTCORE` and `BEDROCK_AGENTCORE_GATEWAY` to `InterfaceVpcEndpointAwsService` for private access to those services from a VPC.

```ts
vpc.addInterfaceEndpoint('AgentCoreGateway', {
  service: ec2.InterfaceVpcEndpointAwsService.BEDROCK_AGENTCORE_GATEWAY,
});
```

### AgentCore memory and stream delivery

Version 2.222.0 adds an L2 construct for provisioning AgentCore memory. [#35757](https://github.com/aws/aws-cdk/issues/35757)

Starting in 2.265.0, the AgentCore `Memory` L2 supports configuring stream delivery resources for memory data. [#37527](https://github.com/aws/aws-cdk/issues/37527)

### AgentCore metric dimensions

In 2.264.0, update alarms and dashboards that use the old AgentCore dimensions. Per-gateway metrics now use `{ Operation, Protocol, Resource }`, per-runtime metrics use `{ Operation, Name, Resource }`, and aggregated runtime metrics use `{ AggregateOperation }`. [#38487](https://github.com/aws/aws-cdk/issues/38487) [#38486](https://github.com/aws/aws-cdk/issues/38486)

### AgentCore runtime application logs

Starting in 2.258.0, the AgentCore `Runtime` construct exposes the application log group for its default endpoint. [#37812](https://github.com/aws/aws-cdk/issues/37812)

### AgentCore runtime build hooks and memory

Starting in 2.277.0, use build hooks to customize an AgentCore runtime build and configure a minimum memory allocation for the runtime. [#39695](https://github.com/aws/aws-cdk/issues/39695)

### AgentCore runtime container images in China Regions

In 2.273.0, AgentCore `Runtime` accepts ECR image URIs in the `aws-cn` partition. [#38948](https://github.com/aws/aws-cdk/issues/38948)

### AgentCore runtime platform version

Starting in 2.273.0, set `platformVersion` on an AgentCore `Runtime` to select its platform version. [#38924](https://github.com/aws/aws-cdk/issues/38924)

### Cognito authorizers for AgentCore runtimes

In 2.222.0, migrate `RuntimeAuthorizerConfiguration.usingCognito()` calls from string IDs to an `IUserPool` and `IUserPoolClient` constructs. The authorizer can now accept multiple clients. [#35860](https://github.com/aws/aws-cdk/issues/35860)

### Required AgentCore reference getters

In 2.238.0, custom implementations of the AgentCore interfaces must expose the corresponding resource reference getter. [#36803](https://github.com/aws/aws-cdk/issues/36803)

- `IGateway` → `gatewayRef`
- `IGatewayTarget` → `gatewayTargetRef`
- `IMemory` → `memoryRef`
- `IBedrockAgentRuntime` → `runtimeRef`
- `IRuntimeEndpoint` → `runtimeEndpointRef`
- `IBrowserCustom` → `browserCustomRef`
- `ICodeInterpreterCustom` → `codeInterpreterCustomRef`

### Service and Region for AgentCore gateway target credentials

Starting in 2.262.0, you can specify the service and Region when configuring an IAM credential provider for an AgentCore gateway target. [#37697](https://github.com/aws/aws-cdk/issues/37697)

## Bedrock and SageMaker

### Bedrock inference profiles

Version 2.209.0 adds CDK support for inference profiles, including cross-Region profiles. Use a cross-Region inference profile as the model reference when invocations should be routed across the profile's supported Regions.

### Bedrock prompt management for agents

Version 2.207.0 adds CDK support for managed prompts that invoke Bedrock agents. Configure the agent in the managed prompt when the prompt should run through that agent.

### Bedrock vector knowledge bases

Version 2.274.0-alpha.0 introduces the `VectorKnowledgeBase` L2 in `@aws-cdk/aws-bedrock-alpha` for defining vector-backed knowledge bases. [#38883](https://github.com/aws/aws-cdk/issues/38883)

### Serverless SageMaker inference

In 2.224.0, configure a SageMaker inference endpoint for serverless capacity. [#35557](https://github.com/aws/aws-cdk/issues/35557)

## Certificates

### Exportable ACM public certificates

In 2.214.0, opt in to export when requesting an ACM public certificate through CDK if you need to deploy it outside services that use it directly from ACM.

## Cognito

### Cognito choice-based authentication

In 2.179.0, configure allowed first factors in the user pool's `signInPolicy` for passwordless OTP or passkey sign-in. Enable `authFlows: { user: true }` on the app client to use `USER_AUTH`.

### Cognito pre-token generation for machine-to-machine clients

In 2.188.0, a user pool can use the v3.0 pre-token-generation event to customize client-credentials tokens. Select `cognito.LambdaVersion.V3_0` when registering the `PRE_TOKEN_GENERATION_CONFIG` trigger.

### Cognito refresh token rotation

In 2.214.0, configure refresh token rotation on a Cognito user pool client to issue a fresh refresh token when the client renews its session.

### Stable Cognito identity pool constructs

In 2.186.0, the Cognito identity pool L2 constructs graduate to `aws-cdk-lib/aws-cognito-identitypool`. Update imports from the alpha package to the stable module.

## IAM, KMS, and secrets

### Existing IAM role lookup

In 2.192.0, use `iam.Role.fromLookup()` to resolve an existing IAM role at synthesis time.

### Grants for imported KMS aliases

In 2.202.0, enable `@aws-cdk/aws-kms:applyImportedAliasPermissionsToPrincipal` in CDK context to use grants such as `alias.grantEncryptDecrypt(role)` on an alias imported with `kms.Alias.fromAliasName()`. CDK grants the principal access conditioned on the key carrying that alias.

### Inline policy names for imported IAM identities

Version 2.278.0 adds stack-safe default inline policy names for imported IAM users and groups. This avoids name collisions when multiple stacks grant permissions to the same imported user or group. [#38894](https://github.com/aws/aws-cdk/issues/38894)

### KMS key policies for S3 notifications to SNS

In 2.195.0, a feature flag makes CDK add a KMS key policy statement trusting the S3 service principal when an S3 event notification targets a KMS-encrypted SNS topic.

### Literal secret dynamic references

In 2.224.0, `SecretValue` and Secrets Manager `Secret` can expose the literal dynamic-reference key. Use these APIs when the consumer needs the reference text itself, unresolved by CloudFormation. [#34397](https://github.com/aws/aws-cdk/issues/34397)

### Native IAM OIDC providers

Version 2.200.0 adds `iam.OidcProviderNative`, backed by CloudFormation's `AWS::IAM::OIDCProvider` resource.

### OIDC provider ARN and issuer getters

In 2.238.0, `IOidcProvider.openIdConnectProviderArn` and `IOidcProvider.openIdConnectProviderIssuer` are undeprecated. [#36859](https://github.com/aws/aws-cdk/issues/36859)

### Optional account-identity trust in KMS grants

Starting with 2.237.0, `trustAccountIdentities` can be omitted from `KeyGrants` configuration. [#36786](https://github.com/aws/aws-cdk/issues/36786)

### Statement IDs in identity policies

Starting in 2.255.0, CDK validates that IAM identity policy statement IDs contain only letters and digits. [#36150](https://github.com/aws/aws-cdk/issues/36150)

## Batch attribution

Source batches: `2025-02`, `2025-03`, `2025-04`, `2025-05`, `2025-06`, `2025-07`, `2025-08`, `2025-09`, `2025-10`, `2025-11`, `2026-02`, `2026-05`, `2026-06`, `2026-07`, `2026-08-2`, `2026-09-aws-aws-cdk-release-notes`, `2026-10-aws-aws-cdk-release-notes`, `2026-11-aws-aws-cdk-release-notes`.
