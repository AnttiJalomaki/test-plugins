# Platform and compute integrations

## Remote compute and Pipes streams

### Remote step launchers

In 1.9, `DataBricksPysparkStepLauncher`, `EmrPySparkStepLauncher`, and custom `StepLauncher` subclasses were deprecated for removal in 2.0. Use Dagster Pipes to launch and observe external compute.

*Source: `1.10.0-guide`.*

### Concurrent Pipes message streams

From 1.13.1, the preview `PipesCompositeMessageReader` can read multiple concurrent message streams in one Pipes session. Databricks `run_multi_task` calls through either `PipesDatabricksClient` or `PipesDatabricksServerlessClient` give each task its own message destination by default.

*Source: `1.13.0`.*

### Pipes cloud integrations

Pass `key_prefix="pipes/contexts"` to `PipesS3ContextInjector` to choose the S3 key prefix for context files. `PipesAzureMLClient` supports Azure ML execution, and Pipes adds Azure Blob Storage support.

*Source: `1.12.0`.*

## Kubernetes Pipes and job execution

### Kubernetes Pipes log streaming and retries

`PipesK8sClient` reconnects to the pod log stream every 3600 seconds and retries log streaming errors up to five times. Set `DAGSTER_PIPES_K8S_CONSUME_POD_LOGS_REQUEST_TIMEOUT` or `DAGSTER_PIPES_K8S_CONSUME_POD_LOGS_RETRIES` to override those defaults. From 1.10.19, Pipes execution errors can trigger the configured retry policy.

*Source: `1.10.0`.*

### Retaining Kubernetes Pipes pods

From 1.13.5, pass `delete_pod_on_completion=False` to `PipesK8sClient.run` to keep the pod after the run for inspection.

*Source: `1.13.0`.*

### Failed Kubernetes Pipes init containers

From `dagster-k8s` 0.29.24, a Pipes run whose pod has a failing init container fails with the container's error as soon as the failure is detected.

*Source: `2026-09-dagster-io-dagster-release-notes`.*

### Kubernetes step-job ownership

From 1.11.3, set `enable_owner_references: true` in the Kubernetes executor config to have Kubernetes garbage-collect step jobs and pods when the run pod is deleted.

*Source: `1.11.0`.*

### Kubernetes configuration merge defaults

From 1.7, raw Kubernetes configuration supplied at multiple scopes is merged deeply by default. Lists are appended and dictionaries are merged, so a job-level list can retain entries from the instance configuration.

*Source: `1.10.0-guide`.*

### Kubernetes job helper configuration

From 1.2, `k8s_job_op` and `execute_k8s_job` no longer inherit the enclosing Dagster job’s `dagster-k8s/config` tag. Specify Kubernetes settings directly through `container_config`, `pod_template_spec_metadata`, `pod_spec_config`, or `job_metadata` in op config or function arguments.

*Source: `1.10.0-guide`.*

### Kubernetes client 37 support

`dagster-k8s` 0.29.28 supports version 37 of the `kubernetes` client.

*Source: `2026-10-dagster-io-dagster-release-notes`.*

## Databricks tasks, jobs, and credentials

### Databricks Pipes tasks

Use `PipesDatabricksServerlessClient` for serverless jobs from 1.11.5, including Spark Python and Python Wheel tasks from 1.11.13. From 1.11.15, `PipesDatabricksClient` supports `notebook_task`.

*Source: `1.11.0`.*

### Databricks Asset Bundles

From 1.11.8, the preview `DatabricksAssetBundleComponent` can represent Databricks tasks as assets and submit them through Dagster.

*Source: `1.11.0`.*

### Databricks job components

From 1.12.9, `DatabricksWorkspaceComponent` discovers jobs as assets, and from 1.12.19 it cancels the job when its Dagster run terminates. In 1.12.19, `DatabricksAssetBundleComponent` gains job-level subsetting and uses the Databricks CLI to resolve variable references to job and task names.

*Source: `1.12.0`.*

### Databricks credential strategies

From 1.13.2, pass a Databricks SDK `CredentialsStrategy` implementation through `DatabricksClientResource(credentials_strategy=...)` for custom or federated authentication.

*Source: `1.13.0`.*

### One-off Databricks task submission

The 1.2 Databricks integration upgrade deprecates `create_databricks_job_op`. Use `create_databricks_submit_run_op` for one-off task runs.

*Source: `1.13.0-guide`.*

### Pipes for existing Databricks jobs

From `dagster-databricks` 0.29.28, the preview `run_job()` method on `PipesDatabricksClient` and `PipesDatabricksServerlessClient` triggers an existing Databricks job by ID using Pipes.

*Source: `2026-10-dagster-io-dagster-release-notes`.*

### Databricks Jobs API options

`dagster-databricks` 0.29.28 raises the `databricks-sdk` upper bound to `<0.156.0`, allowing newer Jobs API options such as `performance_target` through `submit_args`.

*Source: `2026-10-dagster-io-dagster-release-notes`.*

## Prefect deployments and message transport

### Prefect deployments and tasks

The preview `dagster-prefect` integration in 0.29.22 uses Dagster Pipes to launch Prefect deployments and background tasks from an asset, with partition mapping and cancellation forwarding.

*Source: `2026-09-dagster-io-dagster-release-notes`.*

### Prefect Pipes message transport

From `dagster-prefect` 0.29.25, the clients read Pipes messages from the Prefect logs API by default, removing the need for shared message storage. In flows or tasks that open their own Pipes session, pass `message_writer=PipesPrefectLogsMessageWriter()` to the session opener.

*Source: `2026-10-dagster-io-dagster-release-notes`.*

## ECS launchers, discovery, and recovery

### ECS launch and deployment settings

From 1.12.9, attach the `ecs/container_overrides` tag to a job or run to pass container-level overrides such as GPU requirements to `EcsRunLauncher`. From 1.12.11, the ECS agent's default timeout for code-location deployments is ten minutes.

*Source: `1.12.0`.*

### ECS registry credentials

From 1.13.3, configure `repository_credentials` on `EcsUserCodeLauncher` at the agent or deployment level to supply registry credentials to code locations.

*Source: `1.13.0`.*

### Transient ECS capacity failures

From 1.13.4, ECS stop reasons `InsufficientFreeAddressesInSubnet` and `Task provisioning failed` are treated as transient and retried.

*Source: `1.13.0`.*

### ECS agent service discovery permission

The 1.4 upgrade guide adds `tag:GetResources` to the ECS agent’s IAM policy to enable service discovery through the AWS Resource Groups Tagging API. An agent missing this permission logs a deprecation warning and lists ECS services and their tags individually.

*Source: `1.13.0-guide`.*

### Cross-account ECS service discovery

From 1.13.24, the Dagster+ ECS agent registers code-server tasks directly with Cloud Map when the namespace is in another AWS account. The agent reconciles registrations every 300 seconds by default. Set `service_discovery_reconcile_interval` to change the interval in seconds.

```yaml
service_discovery_reconcile_interval: 60
```

*Source: `2026-09-dagster-io-dagster-release-notes`.*

### ECS run worker resumption

From `dagster-aws` 0.29.25, the ECS run launcher can resume run workers. Enable run monitoring and set a positive `max_resume_run_attempts` in `dagster.yaml`.

```yaml
run_monitoring:
  enabled: true
  max_resume_run_attempts: 2
```

*Source: `2026-10-dagster-io-dagster-release-notes`.*

## Cloud resources, storage, and endpoints

### Declarative cloud resources

The AWS integration adds YAML components for its resources in 1.12.12. From 1.12.19, use `AzureBlobStorageResourceComponent`, `ADLS2ResourceComponent`, `BigQueryResourceComponent`, `GCSResourceComponent`, `GCSFileManagerResourceComponent`, or `DataprocResourceComponent` for their respective resources.

*Source: `1.12.0`.*

### S3 I/O manager key prefix

From 1.13.1, `PickledObjectS3IOManager` uses an empty S3 key prefix when the caller omits it. Provide a prefix explicitly to group objects under a particular path.

*Source: `1.13.0`.*

### Azure sovereign cloud endpoints

From 1.13.4, set `endpoint_suffix` on ADLS2 or Blob Storage utilities, resources, components, and the Azure Blob compute log manager to use a sovereign cloud endpoint. The Helm setting for `AzureBlobComputeLogManager` is `endpointSuffix`.

*Source: `1.13.0`.*

### Legacy GCS resource returns the client

From 0.8.3, `gcs_resource` returns the storage client directly. With the resource bound as `gcs`, replace `context.resources.gcs.client` with `context.resources.gcs`.

*Source: `upgrade-guide`.*

### Azure Container Apps Hybrid launcher

From 1.13.26, the published `dagster-cloud-agent` image includes the launcher for Dagster+ Hybrid on Azure Container Apps.

*Source: `2026-10-dagster-io-dagster-release-notes`.*

### EMR Serverless Spark UI refresh

From 1.13.12, use `PipesEMRServerlessClient.dashboard_refresh_interval` to control how often the Spark dashboard URLs are refreshed. The default interval was increased to keep URLs from expiring prematurely during long runs.

*Source: `1.13.0`.*

## Notebooks, Airlift, shells, and distributed workers

### Dagstermill notebook requirements

From 1.13.5, `dagstermill` requires `papermill>=2.0.0` and gives notebook kernels 120 seconds to start by default.

*Source: `1.13.0`.*

### Airlift Python support

From 1.13.7, `dagster-airlift` supports Python 3.12, 3.13, and 3.14.

*Source: `1.13.0`.*

### Shell helper environment

From 1.2, `dagster-shell` functions `execute` and `execute_shell_command` inherit the calling op’s environment by default. Pass `env={}` to either function to run with an empty environment.

*Source: `1.11.0-guide`.*

### Celery worker application modules

From 0.8.6, pass `-A` when starting a worker with `dagster-celery` or `celery`. Use `dagster_celery_k8s.app` for `celery_k8s_job_executor` or `dagster_celery_docker.app` for `celery_docker_executor`.

```bash
dagster-celery worker start -A dagster_celery_k8s.app
```

*Source: `1.12.0-guide`.*

### Legacy Dask executor local configuration

In 0.8, move the previous `dagster_dask.dask_executor` configuration under its `local` key.

*Source: `upgrade-guide`.*

## Power Automate notifications

### Power Automate messages

`dagster-msteams` can send Adaptive Card messages to Power Automate flows.

*Source: `1.10.0`.*
