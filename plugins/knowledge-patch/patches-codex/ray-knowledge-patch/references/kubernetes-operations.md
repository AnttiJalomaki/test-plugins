# KubeRay operations

## RayJob submission and submitters

### RayJob submission modes

`K8sJobMode` (the default) creates a submitter Kubernetes Job, `HTTPMode` submits from the operator, and alpha `InteractiveMode` waits for the user to submit to the cluster. `SidecarMode` injects the submitter into the head Pod and requires `restartPolicy: Never` on that Pod. It excludes `clusterSelector`, `submitterPodTemplate`, and `submitterConfig`.

```yaml
spec:
  submissionMode: SidecarMode
  rayClusterSpec:
    headGroupSpec:
      template:
        spec:
          restartPolicy: Never
```

### Custom RayJob submitters

`submitterPodTemplate` applies only in `K8sJobMode`. KubeRay injects `RAY_DASHBOARD_ADDRESS` as the head Service hostname and Dashboard port, and `RAY_JOB_SUBMISSION_ID` as the RayJob's `status.jobId`.

```sh
ray job submit --address="http://$RAY_DASHBOARD_ADDRESS" --submission-id="$RAY_JOB_SUBMISSION_ID" -- python /home/ray/samples/sample_code.py
```

## RayJob retries, deadlines, and suspension

### RayJob retry scopes

`spec.backoffLimit` defaults to `0` and creates a new RayCluster for each RayJob retry. `spec.submitterConfig.backoffLimit` defaults to `2` and retries the submitter Kubernetes Job.

### RayJob deployment deadlines

`spec.preRunningDeadlineSeconds` fails the deployment with `PreRunningDeadlineExceeded` if it fails to reach `Running` in time, and `0` disables the deadline. `spec.activeDeadlineSeconds` fails the deployment with `DeadlineExceeded` if it fails to reach `Complete` or `Failed` in time.

### RayJob suspension

Setting `spec.suspend: true` deletes the RayCluster and submitter created for the RayJob. Let Kueue manage this field when it schedules the RayJob.

## RayJob shutdown and cleanup

### RayJob shutdown and resource deletion

Enable `spec.shutdownAfterJobFinishes` to delete the RayCluster after the job finishes and `spec.ttlSecondsAfterFinished` elapses (default `0`). To also delete the RayJob and its owned resources, set `DELETE_RAYJOB_CR_AFTER_JOB_FINISHES=true` on the KubeRay operator and enable `shutdownAfterJobFinishes` on the RayJob.

### Status-based RayJob cleanup

With the `RayJobDeletionPolicy` feature gate enabled, KubeRay 1.6.0 supports beta `spec.deletionStrategy.deletionRules` for `SUCCEEDED` or `FAILED` jobs. Actions are `DeleteWorkers`, `DeleteCluster`, `DeleteSelf`, or `DeleteNone`. When using rules, omit `shutdownAfterJobFinishes` and `ttlSecondsAfterFinished` and set delays on the individual rules.

```yaml
spec:
  deletionStrategy:
    deletionRules:
      - policy: DeleteWorkers
        condition:
          jobStatus: SUCCEEDED
      - policy: DeleteCluster
        condition:
          jobStatus: SUCCEEDED
          ttlSeconds: 300
```

## RayService readiness and endpoints

### RayService readiness and endpoints

Inspect the RayService's `Ready` condition for `True` with reason `NonZeroServeEndpoints`. Use `<rayservice>-serve-svc` for application HTTP traffic (typically port 8000) and `<rayservice>-head-svc` for the active RayCluster's Dashboard (port 8265).

```sh
kubectl describe rayservices.ray.io rayservice-sample
kubectl port-forward svc/rayservice-sample-head-svc 8265:8265
```

## Kubernetes authentication and identity

### Kubernetes token authentication (2.54.0)

Kubernetes token authentication now uses separate configuration in place of `RAY_AUTH_MODE=k8s` and reads tokens from a dedicated service-account path. Update the Kubernetes authorization verb to `ray:write`.

### KubeRay service-account naming for RBAC (2.55.0)

Use the `RayCluster` name as the `ServiceAccount` name when configuring Kubernetes RBAC authentication for Ray.

## Worker resizing, autoscaling, and Pod events

### Kubernetes in-place worker scaling (2.56.0)

Autoscaler v2 supports in-place CPU and memory resizing of existing worker pods on Kubernetes 1.35 through the KubeRay in-place pod resizing provider.

### Autoscaler v2 worker groups (2.56.0)

Autoscaler v2 supports selecting worker groups by priority. On KubeRay, `noDriverTimeoutSeconds` controls cluster termination after a period without a driver.

### Kubernetes Pod events in the Dashboard (2.58.0)

The Ray Dashboard head captures Kubernetes Pod events for cluster troubleshooting.
