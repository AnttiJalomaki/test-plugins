# Identity, Security, and AI

## AgentCore gateways and tools

### AgentCore browser automation stream permission

*Source batches: 2026-09-aws-aws-cdk-release-notes.*

In 2.272.0, the browser construct's `grantUse` also grants `bedrock-agentcore:ConnectBrowserAutomationStream`, which is required to connect to the automation stream. [#38657](https://github.com/aws/aws-cdk/issues/38657)

### AgentCore gateway role trust

*Source batches: 2026-11-aws-aws-cdk-release-notes.*

Starting in 2.276.0, the trust policy for an automatically created AgentCore gateway service role is scoped to its gateway. [#39543](https://github.com/aws/aws-cdk/issues/39543)

### Service and Region for AgentCore gateway target credentials

*Source batches: 2026-07.*

Starting in 2.262.0, you can specify the service and Region when configuring an IAM credential provider for an AgentCore gateway target. [#37697](https://github.com/aws/aws-cdk/issues/37697)

## AgentCore runtimes, memory, and observability

### AgentCore allowlisted headers

*Source batches: 2026-06.*

Starting in 2.258.0, AgentCore accepts `allowlistedHeaders` values that match the CloudFormation schema. [#37969](https://github.com/aws/aws-cdk/issues/37969)

### AgentCore delivery resource policies

*Source batches: 2026-08-2.*

Starting in 2.267.0, set `manageDeliveryResourcePolicy: false` on AgentCore runtime observability when you manage its delivery resource policy separately. [#38372](https://github.com/aws/aws-cdk/issues/38372)

### AgentCore memory

*Source batches: 2025-11.*

Version 2.222.0 adds an L2 construct for provisioning AgentCore memory. [#35757](https://github.com/aws/aws-cdk/issues/35757)

### AgentCore memory stream delivery

*Source batches: 2026-08-2.*

Starting in 2.265.0, the AgentCore `Memory` L2 supports configuring stream delivery resources for memory data. [#37527](https://github.com/aws/aws-cdk/issues/37527)

### AgentCore metric dimensions

*Source batches: 2026-08-2.*

In 2.264.0, update alarms and dashboards that use the old AgentCore dimensions. Per-gateway metrics now use `{ Operation, Protocol, Resource }`, per-runtime metrics use `{ Operation, Name, Resource }`, and aggregated runtime metrics use `{ AggregateOperation }`. [#38487](https://github.com/aws/aws-cdk/issues/38487) [#38486](https://github.com/aws/aws-cdk/issues/38486)

### AgentCore runtime application logs

*Source batches: 2026-06.*

Starting in 2.258.0, the AgentCore `Runtime` construct exposes the application log group for its default endpoint. [#37812](https://github.com/aws/aws-cdk/issues/37812)

### AgentCore runtime build hooks and memory

*Source batches: 2026-11-aws-aws-cdk-release-notes.*

Starting in 2.277.0, use build hooks to customize an AgentCore runtime build and configure a minimum memory allocation for the runtime. [#39695](https://github.com/aws/aws-cdk/issues/39695)

### AgentCore runtime container images in China Regions

*Source batches: 2026-10-aws-aws-cdk-release-notes.*

In 2.273.0, AgentCore `Runtime` accepts ECR image URIs in the `aws-cn` partition. [#38948](https://github.com/aws/aws-cdk/issues/38948)

### AgentCore runtime platform version

*Source batches: 2026-10-aws-aws-cdk-release-notes.*

Starting in 2.273.0, set `platformVersion` on an AgentCore `Runtime` to select its platform version. [#38924](https://github.com/aws/aws-cdk/issues/38924)

### Cognito authorizers for AgentCore runtimes

*Source batches: 2025-11.*

In 2.222.0, migrate `RuntimeAuthorizerConfiguration.usingCognito()` calls from string IDs to an `IUserPool` and `IUserPoolClient` constructs. The authorizer can now accept multiple clients. [#35860](https://github.com/aws/aws-cdk/issues/35860)

### Stable AgentCore constructs and Policy

*Source batches: 2025-10, 2026-05, 2026-09-aws-aws-cdk-release-notes.*

Version 2.221.0 adds L2 constructs for deploying an AgentCore runtime and configuring first-party AgentCore tools.

Starting in 2.255.0, import the stable AgentCore constructs from `aws-cdk-lib/aws-bedrockagentcore`. [#37876](https://github.com/aws/aws-cdk/issues/37876)

Starting in 2.269.0, the AgentCore Policy submodule is stable in `aws-cdk-lib/aws-bedrockagentcore`. [#38687](https://github.com/aws/aws-cdk/issues/38687)

## Bedrock and SageMaker

### Bedrock inference profiles

*Source batches: 2025-08.*

Version 2.209.0 adds CDK support for inference profiles, including cross-Region profiles. Use a cross-Region inference profile as the model reference when invocations should be routed across the profile's supported Regions.

### Bedrock prompt management for agents

*Source batches: 2025-07.*

Version 2.207.0 adds CDK support for managed prompts that invoke Bedrock agents. Configure the agent in the managed prompt when the prompt should run through that agent.

### Bedrock vector knowledge bases

*Source batches: 2026-10-aws-aws-cdk-release-notes.*

Version 2.274.0-alpha.0 introduces the `VectorKnowledgeBase` L2 in `@aws-cdk/aws-bedrock-alpha` for defining vector-backed knowledge bases. [#38883](https://github.com/aws/aws-cdk/issues/38883)

### Serverless SageMaker inference

*Source batches: 2025-11.*

In 2.224.0, configure a SageMaker inference endpoint for serverless capacity. [#35557](https://github.com/aws/aws-cdk/issues/35557)

## Certificates and signing

### Explicit signing profile names

*Source batches: 2025-08.*

In 2.212.0, `SigningProfile` passes its `signingProfileName` through to `CfnSigningProfile`. An explicit name now reaches the deployed resource.

### Exportable ACM public certificates

*Source batches: 2025-09.*

In 2.214.0, opt in to export when requesting an ACM public certificate through CDK if you need to deploy it outside services that use it directly from ACM.

## Cognito authentication

### Cognito choice-based authentication

*Source batches: 2025-02.*

In 2.179.0, configure allowed first factors in the user pool's `signInPolicy` for passwordless OTP or passkey sign-in. Enable `authFlows: { user: true }` on the app client to use `USER_AUTH`.

### Cognito pre-token generation for machine-to-machine clients

*Source batches: 2025-04.*

In 2.188.0, a user pool can use the v3.0 pre-token-generation event to customize client-credentials tokens. Select `cognito.LambdaVersion.V3_0` when registering the `PRE_TOKEN_GENERATION_CONFIG` trigger.

### Cognito refresh token rotation

*Source batches: 2025-09.*

In 2.214.0, configure refresh token rotation on a Cognito user pool client to issue a fresh refresh token when the client renews its session.

### Stable Cognito identity pool constructs

*Source batches: 2025-03.*

In 2.186.0, the Cognito identity pool L2 constructs graduate to `aws-cdk-lib/aws-cognito-identitypool`. Update imports from the alpha package to the stable module.

## IAM grants, keys, and secrets

### Existing IAM role lookup

*Source batches: 2025-04.*

In 2.192.0, use `iam.Role.fromLookup()` to resolve an existing IAM role at synthesis time.

### Grants for imported KMS aliases

*Source batches: 2025-06.*

In 2.202.0, enable `@aws-cdk/aws-kms:applyImportedAliasPermissionsToPrincipal` in CDK context to use grants such as `alias.grantEncryptDecrypt(role)` on an alias imported with `kms.Alias.fromAliasName()`. CDK grants the principal access conditioned on the key carrying that alias.

### IAM actions from generated grant classes

*Source batches: 2026-03.*

Starting in 2.244.0, generated grant classes expose `actions()` for obtaining the IAM actions associated with their grants. [#36987](https://github.com/aws/aws-cdk/issues/36987)

### Inline policy names for imported IAM identities

*Source batches: 2026-11-aws-aws-cdk-release-notes.*

Version 2.278.0 adds stack-safe default inline policy names for imported IAM users and groups. This avoids name collisions when multiple stacks grant permissions to the same imported user or group. [#38894](https://github.com/aws/aws-cdk/issues/38894)

### Literal secret dynamic references

*Source batches: 2025-11.*

In 2.224.0, `SecretValue` and Secrets Manager `Secret` can expose the literal dynamic-reference key. Use these APIs when the consumer needs the reference text itself, unresolved by CloudFormation. [#34397](https://github.com/aws/aws-cdk/issues/34397)

### Native IAM OIDC providers

*Source batches: 2025-06.*

Version 2.200.0 adds `iam.OidcProviderNative`, backed by CloudFormation's `AWS::IAM::OIDCProvider` resource.

### OIDC provider ARN and issuer getters

*Source batches: 2026-02.*

In 2.238.0, `IOidcProvider.openIdConnectProviderArn` and `IOidcProvider.openIdConnectProviderIssuer` are undeprecated. [#36859](https://github.com/aws/aws-cdk/issues/36859)

### Optional account-identity trust in KMS grants

*Source batches: 2026-02.*

Starting with 2.237.0, `trustAccountIdentities` can be omitted from `KeyGrants` configuration. [#36786](https://github.com/aws/aws-cdk/issues/36786)

### Separate grant classes

*Source batches: 2025-11.*

Version 2.227.0 exposes public grant factories and adds `TableGrants`, `StreamGrants`, `BucketGrants`, and `StateMachineGrants`. Version 2.229.0 adds `HostedZoneGrants`. [#36123](https://github.com/aws/aws-cdk/issues/36123) [#36109](https://github.com/aws/aws-cdk/issues/36109)

### Statement IDs in identity policies

*Source batches: 2026-05.*

Starting in 2.255.0, CDK validates that IAM identity policy statement IDs contain only letters and digits. [#36150](https://github.com/aws/aws-cdk/issues/36150)
