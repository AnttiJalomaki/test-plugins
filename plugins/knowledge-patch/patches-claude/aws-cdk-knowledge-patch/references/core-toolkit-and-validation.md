# Core Toolkit and Validation

## CLI, bootstrapping, and compatibility

### Bootstrap trust removal

*Source batches: 2025-01.*

In 2.177.0, `cdk bootstrap --untrust` removes the specified account from the trust configuration of an existing bootstrap stack.

```sh
cdk bootstrap aws://111111111111/us-east-1 --untrust 222222222222
```

### CDK CLI and library versions in new apps

*Source batches: 2025-02.*

The `cdk init` templates shipped with 2.179.0 handle CLI and construct library versions independently. The generated `aws-cdk` and `aws-cdk-lib` dependencies can have different versions.

### Credential plugin return values

*Source batches: 2025-01.*

Beginning in 2.174.0, credential plugins can start with empty credentials and can return `expiration: null`. Version 2.175.0 also handles the null expiration in the CLI's credential refresh logic.

### Importing named resources during deployment

*Source batches: 2025-01.*

In 2.174.0, the CLI supports CloudFormation's simplified import during deployment. Give each resource to be adopted its existing physical name in the stack so CloudFormation can match it.

```sh
cdk deploy MyStack --import-existing-resources
```

### Installation on supported Node.js versions

*Source batches: 2026-07.*

Upgrade from 2.262.0 to 2.262.1 to fix installation failures on supported Node.js versions outside the 22.x series. [#38382](https://github.com/aws/aws-cdk/issues/38382)

### Public CLI plugin contract

*Source batches: 2025-01.*

Version 2.174.0 adds `@aws-cdk/cli-plugin-contract` for types shared by the CLI and its plugins. Update plugins that import private CLI modules because 2.177.0 blocks those imports.

### Resource exclusions during refactoring

*Source batches: 2025-06.*

Starting in 2.202.0, `cdk refactor` excludes Lambda `Version` and API Gateway `Deployment` resources.

### Toolkit version environment contract

*Source batches: 2025-03.*

In 2.187.0, `cx-api` declares `CDK_TOOLKIT_VERSION` as the environment variable for communicating the Toolkit version to a CDK app.

## Mixins and property customization

### Aspect and mixin conversion

*Source batches: 2026-03.*

Version 2.244.0 adds helpers to convert an Aspect into a mixin and a mixin into an Aspect. Use them to reuse existing construct-tree customization with the other API. [#37235](https://github.com/aws/aws-cdk/issues/37235)

### CDK Mixins

*Source batches: 2026-03.*

Version 2.241.0 introduces mixins for applying reusable behavior to constructs. Use `withMixin` to apply mixins to a stack. [#37055](https://github.com/aws/aws-cdk/issues/37055) [#37269](https://github.com/aws/aws-cdk/issues/37269)

### CloudFormation property merge strategies

*Source batches: 2026-03, 2026-05.*

Version 2.242.0 adds `PropertyMergeStrategy` for merging arbitrary CloudFormation property objects when applying property changes to a resource. [#37206](https://github.com/aws/aws-cdk/issues/37206)

`PropertyMergeStrategy` supports array merge strategies starting in 2.254.0. Built-in strategies support deferred `Box` values in 2.255.0 and token-wrapped boxes in 2.256.0. [#37841](https://github.com/aws/aws-cdk/issues/37841) [#37844](https://github.com/aws/aws-cdk/issues/37844) [#37902](https://github.com/aws/aws-cdk/issues/37902)

### Deferred values with Box

*Source batches: 2026-04.*

Version 2.252.0 adds the `Box` API for deferring values while retaining accurate stack traces. [#37604](https://github.com/aws/aws-cdk/issues/37604)

### Property injection for L2 constructs

*Source batches: 2025-05.*

In 2.196.0, property injectors can supply or modify constructor properties across L2 constructs. The wider rollout was reverted in 2.195.0.

### S3 and ECS service mixins

*Source batches: 2026-03.*

Starting in 2.242.0, use the S3 and ECS service mixins from `aws-cdk-lib`. This includes the graduated S3 `BucketAutoDeleteObjects` mixin. [#37151](https://github.com/aws/aws-cdk/issues/37151) [#37161](https://github.com/aws/aws-cdk/issues/37161)

### Stable CloudFormation property mixins

*Source batches: 2026-03.*

Starting in 2.243.0, install `@aws-cdk/cfn-property-mixins` and import the generated CloudFormation property mixins from that stable package. [#37215](https://github.com/aws/aws-cdk/issues/37215)

## Stack references, tags, and removal policies

### Cross-Region SSM parameter cleanup

*Source batches: 2026-06.*

Starting in 2.258.0, CDK cleans up old cross-Region SSM parameters when a stack update replaces the resource that wrote them. [#38059](https://github.com/aws/aws-cdk/issues/38059)

### Cross-stack weak references

*Source batches: 2026-05, 2026-06.*

Version 2.253.0 adds `Fn::GetStackOutput` for cross-Region references. Version 2.254.0 adds weak references for stacks in the same environment and across accounts or Regions, so consumers can read outputs without locking the producer to a CloudFormation export. [#37724](https://github.com/aws/aws-cdk/issues/37724) [#37824](https://github.com/aws/aws-cdk/issues/37824) [#37800](https://github.com/aws/aws-cdk/issues/37800)

Starting in 2.255.0, consumers of cross-account `Fn::GetStackOutput` references share a single IAM role. [#37871](https://github.com/aws/aws-cdk/issues/37871)

Version 2.258.0 adds finer-grained control over cross-stack reference strength. Starting in 2.259.0, CDK recommends using weak references when no strength has been selected. [#37840](https://github.com/aws/aws-cdk/issues/37840) [#38070](https://github.com/aws/aws-cdk/issues/38070)

Starting in 2.260.0, weak cross-stack references also work for list-valued attributes. [#37948](https://github.com/aws/aws-cdk/issues/37948)

### Removal policies for a construct scope

*Source batches: 2025-03.*

In 2.183.0, use `RemovalPolicies.of(scope)` to apply a removal policy across a construct subtree. For example, `RemovalPolicies.of(stack).retain()` applies retention across the stack.

### Resource exclusions for stack-scoped tags

*Source batches: 2025-07.*

In 2.205.0, enable `@aws-cdk/core:explicitStackTags` so tags applied at stack scope honor `excludeResourceTypes`. With the flag enabled, apply tags intended for the CloudFormation stack directly to the stack.

### Unresolved CloudFormation Tags

*Source batches: 2026-10-aws-aws-cdk-release-notes.*

Starting in 2.274.0, CDK preserves an unresolved token supplied as a resource's `Tags` property during synthesis. [#37759](https://github.com/aws/aws-cdk/issues/37759)

## Synthesis, context, and source tracing

### Additional context cache keys

*Source batches: 2025-06.*

In 2.201.0, pass `additionalCacheKey` in the options to `ContextProvider.getValue()` to cache lookup results separately even when the provider and lookup properties match.

### Bundling the CDK library in npm packages

*Source batches: 2026-04.*

Starting in 2.252.0, npm packages can list `aws-cdk-lib` in `bundledDependencies`. [#37726](https://github.com/aws/aws-cdk/issues/37726)

### CDK Size conversion and rounding

*Source batches: github-releases, 2026-11-aws-aws-cdk-release-notes.*

Starting in 2.267.0, `String(size)` gives a readable representation of a CDK `Size`, so you can interpolate sizes in diagnostic messages. [#38662](https://github.com/aws/aws-cdk/issues/38662)

In 2.276.0, a CDK `Size` conversion honors its rounding option even when the source and target units are the same. [#39601](https://github.com/aws/aws-cdk/issues/39601)

### Compact nested-stack templates

*Source batches: 2026-02.*

Starting with 2.238.0, set `suppressTemplateIndentation` on a `NestedStack` to synthesize its template without indentation. [#35122](https://github.com/aws/aws-cdk/issues/35122)

```ts
new NestedStack(stack, 'Child', { suppressTemplateIndentation: true });
```

### Custom bootstrap qualifiers in staging roles

*Source batches: 2025-08.*

Starting in 2.209.0, the app staging synthesizer uses the configured bootstrap qualifier in the deployment role name. Projects bootstrapped with a custom qualifier now target the corresponding deployment role.

### Design context in synthesized templates

*Source batches: 2026-11-aws-aws-cdk-release-notes.*

Version 2.278.0 adds `MetadataContext` for attaching structured design context to synthesized CloudFormation templates. [#38381](https://github.com/aws/aws-cdk/issues/38381)

### Feature flags in cloud assemblies

*Source batches: 2025-07.*

Version 2.203.0 begins writing feature flag configuration into the cloud assembly. If CLI 2.1017.0 or 2.1018.0 reports `Invalid Assembly Manifest`, resynthesize with library 2.203.1 or 2.204.0, which include the compatibility fix.

### Git source metadata in CloudFormation templates

*Source batches: 2026-07.*

Starting in 2.261.0, CDK can add Git source metadata to synthesized CloudFormation templates so you can trace a template back to its source. [#37368](https://github.com/aws/aws-cdk/issues/37368)

### Go app staging synthesizer

*Source batches: 2025-05.*

In 2.195.0, the `app-staging-synthesizer-alpha` package becomes available for Go CDK apps.

### L1 property and construct-to-template tracing

*Source batches: 2026-04, 2026-06, 2026-09-aws-aws-cdk-release-notes, 2026-10-aws-aws-cdk-release-notes.*

Starting in 2.249.0, CDK traces where L1 construct properties are modified, which helps locate the code that changed a synthesized property. [#37543](https://github.com/aws/aws-cdk/issues/37543)

Starting in 2.258.0, property assignment tracing covers calls to `CfnResource.addPropertyOverride()`. [#38072](https://github.com/aws/aws-cdk/issues/38072)

Starting in 2.271.0, run `cdk --debug synth` to see property traces and locate the code that changed a synthesized property. [#38844](https://github.com/aws/aws-cdk/issues/38844)

Starting in 2.274.0, construct-to-template tracing includes resources in nested stacks. [#39141](https://github.com/aws/aws-cdk/issues/39141)

### String-valued boolean context

*Source batches: 2026-06.*

Starting in 2.258.0, CDK validation interprets the context string `"false"` as boolean false for boolean context values. [#37989](https://github.com/aws/aws-cdk/issues/37989)

## Validation, reports, and diagnostics

### Acknowledging CDK diagnostics

*Source batches: 2026-09-aws-aws-cdk-release-notes.*

Starting in 2.270.0, annotations can be acknowledged without a feature flag. In 2.271.0, `acknowledgeWarning` also works when called before the warning is emitted on the same construct, and `validations.acknowledge()` respects the requested scope. [#38772](https://github.com/aws/aws-cdk/issues/38772) [#38821](https://github.com/aws/aws-cdk/issues/38821) [#38789](https://github.com/aws/aws-cdk/issues/38789)

### App validation plugins and diagnostics

*Source batches: 2026-04.*

Starting in 2.251.0, use `Validations` to add app validation plugins and the stable `policyValidation` interfaces in place of `policyValidationBeta1`. Version 2.252.0 adds `addWarning`, `addError`, and `acknowledge` to `Validations`. [#37611](https://github.com/aws/aws-cdk/issues/37611) [#37613](https://github.com/aws/aws-cdk/issues/37613) [#37668](https://github.com/aws/aws-cdk/issues/37668)

### Built-in template validation and controls

*Source batches: 2026-07, 2026-09, 2026-09-aws-aws-cdk-release-notes, 2026-10-aws-aws-cdk-release-notes.*

Starting in 2.262.0, CDK validates synthesized CloudFormation templates against a default rule set. Use 2.262.1 or later for the `CDK_VALIDATION=false` environment setting to disable the built-in checks. [#38135](https://github.com/aws/aws-cdk/issues/38135) [#38379](https://github.com/aws/aws-cdk/issues/38379)

Built-in CloudFormation template validation now checks for circular resource dependencies. [#38712](https://github.com/aws/aws-cdk/issues/38712)

In 2.270.0, CDK ships default CloudFormation validation rules in Rego and merges them into explicitly registered Rego plugins. The rules check cross-field constraints and include GameLift launch-path checks `CDK-GameLift-006` and `CDK-GameLift-007`. [#38448](https://github.com/aws/aws-cdk/issues/38448) [Plugin merge](https://github.com/aws/aws-cdk/commit/160c8a673b7a293ff623a069e4f128d3b383d678) [GameLift rules](https://github.com/aws/aws-cdk/commit/ba98771e41e726ba60c73f7d4f0da4b2a9c1eb06)

Starting in 2.275.0, you can disable built-in CloudFormation validation for an individual CDK app through an `App` constructor property. [#39452](https://github.com/aws/aws-cdk/issues/39452)

### Cloud assembly schema 40

*Source batches: 2025-03.*

Version 2.182.0 upgrades `@aws-cdk/cloud-assembly-schema` to v40. Use a CLI that can read schema v40 when deploying an assembly synthesized with this library release.

### Error codes for CDK diagnostics

*Source batches: 2026-03.*

Starting in 2.244.0, CDK errors and error annotations carry error codes that can be used to identify diagnostics. [#36934](https://github.com/aws/aws-cdk/issues/36934) [#37270](https://github.com/aws/aws-cdk/issues/37270)

### Files written by validation plugins

*Source batches: 2026-06.*

Starting in 2.258.0, validation plugins can create additional files in the cloud assembly. [#38007](https://github.com/aws/aws-cdk/issues/38007)

### Policy validation plugin scope

*Source batches: 2026-06.*

Starting in 2.258.0, policy validation plugins can use `IPolicyValidationContext.scope` to access the construct scope. [#38006](https://github.com/aws/aws-cdk/issues/38006)

### Suppressible informational annotations

*Source batches: 2025-07.*

In 2.207.0, `Annotations.of(scope).addInfoV2('Example:Notice', 'Review the configuration')` attaches an ID to an informational annotation. Suppress it by acknowledging the same ID with `Annotations.of(scope).acknowledgeInfo('Example:Notice')`.

### Synthesis validation controls

*Source batches: 2026-05.*

Version 2.254.0 adds suppression of individual validation plugin violations. In 2.257.0, set the `failSynthOnValidationErrors` context key to `false` to suppress validation error output on the console and the resulting failure exit code. [#37808](https://github.com/aws/aws-cdk/issues/37808) [#37909](https://github.com/aws/aws-cdk/issues/37909)

### Typed validation and cloud assembly errors

*Source batches: 2025-01, 2025-02, 2025-03, 2025-04, 2025-05, 2025-06.*

In 2.177.0, validation failures in API Gateway v2 and its authorizers, ELBv2, Lambda, RDS, Route 53, S3, SNS, SQS, SSM, and Synthetics migrate to `ValidationError`. Code handling these failures can distinguish them by error type.

The `cx-api` module begins throwing `CloudAssemblyError` in 2.179.0. Generated L1 constructs begin throwing `ValidationError` for validation failures in 2.178.0.

Validation failures begin using `ValidationError` in CodeBuild in 2.183.0, ECR in 2.184.0, and CloudWatch Logs in 2.185.0. The migration extends to CodeCommit, CodeDeploy, CodePipeline, Config, DocumentDB, DynamoDB, ECR assets, and EFS in 2.186.0, and to Firehose in 2.187.0.

Validation failures in the Cognito identity pool, FSx, and SES modules start throwing `ValidationError` in 2.190.0. Kinesis follows in 2.193.0.

EventBridge begins using `ValidationError` for construct validation in 2.194.0. Version 2.196.0 extends this to ECS, EKS, Elasticsearch, EventBridge targets, Global Accelerator, KMS, OpenSearch Service, Scheduler, Service Discovery, SNS subscriptions, and Step Functions.

In 2.200.0, custom resources, IAM, Region Info, Secrets Manager, and Service Catalog begin throwing `ValidationError` for validation failures. In 2.201.0, CDK core also moves some failures to typed errors.

### Validation command hangs

*Source batches: 2026-08.*

Upgrade `aws-cdk-lib` to 2.265.0 if `cdk validate` hangs indefinitely. This release fixes that validation hang. [#38510](https://github.com/aws/aws-cdk/issues/38510)

### Validation for nested stages

*Source batches: 2026-11-aws-aws-cdk-release-notes.*

In 2.276.0, CDK runs validation for `Stage` constructs below the top level. [#39494](https://github.com/aws/aws-cdk/issues/39494)

### Validation reports and their schema

*Source batches: 2026-05, 2026-06, 2026-07.*

Starting in 2.253.0, the validation report includes construct annotations. Starting in 2.256.0, CDK always writes the report to the cloud assembly. [#37712](https://github.com/aws/aws-cdk/issues/37712) [#37867](https://github.com/aws/aws-cdk/issues/37867)

Version 2.258.0 changes the schema of `validation-report.json` and includes suppressed violations in the report. Review parsers that consume this file during synthesis. [#37970](https://github.com/aws/aws-cdk/issues/37970) [#38009](https://github.com/aws/aws-cdk/issues/38009)

Starting in 2.262.0, validation reports in the cloud assembly are self-contained. [#38333](https://github.com/aws/aws-cdk/issues/38333)
