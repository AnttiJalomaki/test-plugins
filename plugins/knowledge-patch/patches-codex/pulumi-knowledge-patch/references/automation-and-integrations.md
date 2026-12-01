# Automation and Integrations

## Workspace setup and deployment options

### Installing the CLI from Automation API (cli-changelog-part-002)

Node.js Automation API can install the CLI from 3.103.0, followed by Go and Python in 3.104.0. From 3.104.0, Node.js can also disable version validation for a custom `PulumiCommand` instance.

### Installing project dependencies from Automation API (cli-changelog-part-002)

Go Automation API adds workspace installation in 3.128.0 and install options in 3.130.0. Node.js and Python gain `LocalWorkspace.install` in 3.131.0.

### Automation API project runtimes (2026-09-pulumi-pulumi-release-notes)

From 3.262.0, Automation API project settings accept any language runtime name, including runtimes outside the SDK's predefined set.

### Alternate config files in Go Automation API (cli-changelog-part-002)

From 3.140.0, Go Automation API preview, update, refresh, and destroy accept an alternate config file. From 3.144.0, `GetConfig` and `SetConfig` also accept `ConfigFile`, and `GetAllConfigWithOptions` supports options for reading the whole file.

### Automation API deployment options (3.160.0-3.181.0)

From 3.169.0, Node.js and Python Automation API operations can choose a config file when previewing, updating, refreshing, or destroying a stack. Target exclusion and dependent exclusion are available in Node.js from 3.165.0 and in Go and Python from 3.166.0, and Go adds `PolicyPacks` options for preview and update in 3.174.0.

### Remote executor images (3.160.0-3.181.0)

Remote Automation API runs can specify their executor image in Node.js from 3.165.0 and in Python from 3.167.0.

### Batch imports through Automation API (cli-changelog-part-002)

From 3.127.0, use `Stack.ImportResources` in Go, `stack.import` in Node.js, or `stack.import_resources` in Python to import resources in batches.

### Inline Java Automation API programs (java-1.0)

The Java SDK can deploy an inline `Consumer<Context>` through `LocalWorkspace.createOrSelectStack`. If the program uses a provider, its plugin can be installed before the update with `stack.workspace().installPlugin(name, version)`.

```java
import com.pulumi.Context;
import com.pulumi.automation.ConfigValue;
import com.pulumi.automation.LocalWorkspace;
import com.pulumi.automation.UpOptions;
import java.util.function.Consumer;

public class Deploy {
    public static void main(String[] args) throws Exception {
        Consumer<Context> program = ctx ->
                ctx.export("message", ctx.config().require("message"));

        try (var stack = LocalWorkspace.createOrSelectStack("example", "dev", program)) {
            stack.setConfig("example:message", new ConfigValue("hello"));
            var result = stack.up(UpOptions.builder()
                    .onStandardOutput(System.out::println)
                    .build());
            System.out.println(result.summary().resourceChanges());
            System.out.println(result.outputs().get("message").value());
        }
    }
}
```

## Preview, refresh, destroy, and import

### Refresh and destroy previews and pending creates (3.145.0; 3.145.0-3.159.0; 3.181.0)

Go Automation API refresh and preview refresh support the CLI's `--clear-pending-creates` option (3.145.0).

The Automation API supports preview-only refresh in Node.js from 3.151.0 and in Python from 3.153.0. Both SDKs gain preview-only destroy in 3.159.0 and support `--clear-pending-creates` for refresh from 3.151.0. For a refresh dry run, call `await stack.previewRefresh()` in Node.js or `stack.preview_refresh()` in Python. Python also exposes `stack.preview_destroy()` for a destroy dry run.

### JSON previews (3.182.0-3.198.0)

From 3.189.0, Python Automation API callers can use `stack.preview(json=True)` to request the CLI’s JSON preview. The CLI documents the streaming form in 3.191.0 as `PULUMI_ENABLE_STREAMING_JSON_PREVIEW=true pulumi preview --json`.

### Automation API operations (3.229.0-3.248.0)

From 3.231.0, Automation API destroy can request `--diff` in Go, Node.js, and Python, and Node.js and Python support `--run-program` for inline programs in dedicated refresh and destroy previews. Python exposes the generated CLI interface as `workspace.cli_api` from 3.233.0.

### Automation API import and refresh options (3.249.0-3.254.0)

From 3.252.0, the generated CLI interfaces in the Go, Node.js, and Python Automation APIs expose the `import` command. Go Automation API refresh and preview refresh can request `--import-pending-creates` from 3.253.0.

### Inline Python programs for Automation API previews (3.255.0-3.258.0)

From 3.258.0, `stack.preview_refresh(program=my_program)` and `stack.preview_destroy(program=my_program)` accept an inline Python program.

### Rich refresh diffs in Automation API (cli-changelog-part-001)

Go Automation API refresh can request `--diff` from 3.154.0. From 3.260.0, the Python Automation API can request rich diffs through `refresh`, `preview_refresh`, and `preview_destroy`.

## Cancellation, output streams, errors, and generated commands

### Automation API preview result migration (cli-changelog-part-003)

In 2.23.0, Go's `PreviewResult` drops `Steps`, adds `StdOut` and `StdErr`, and changes `ChangeSummary` keys to `apitype.OpType`. Python, Node.js, and .NET drop the preview result's `summary` property in 2.22.0.

### Context cancellation in Go Automation API (3.145.0)

Canceling the operation context now gracefully interrupts the program run by the Go Automation API.

### Graceful cancellation (cli-changelog-part-002)

Node.js Automation API operations can take an abort signal from 3.134.0. From 3.136.0, the CLI handles `SIGTERM` as a request to cancel a running operation.

### Node.js Automation API cancellation (3.214.1-3.228.0)

In 3.228.0, the generated low-level Node.js Automation API interface exposes the `cancel` command.

### Go Automation API stderr streaming (cli-changelog-part-003)

From 3.37.0, use the `ErrorProgressStreams` operation option to consume stderr incrementally in Go Automation API.

### Incremental stderr in Node.js and Python (3.160.0-3.181.0; 3.182.0-3.198.0)

In Node.js, pass `onError` to receive stderr incrementally from 3.167.0. Python added `on_error` in 3.171.0, reverted it in 3.172.0, and accepts it again for incremental stderr callbacks from 3.187.0.

### Node.js Automation API output size (cli-changelog-part-001)

From 3.259.0, the Node.js Automation API no longer imposes an output buffer limit on CLI commands.

### Wrapped errors in Go Automation API (2026-09-pulumi-pulumi-release-notes)

From 3.262.0, the Go Automation API's error predicates match wrapped errors, and its error types expose their underlying causes for unwrapping.

### Generated Automation API commands (2026-11-pulumi-pulumi-release-notes)

The generated Node.js, Python, and Go Automation APIs gain `schema`, `org usage`, `api`, and `org audit-log` in 3.274.0, followed by `org member` and `org role` in 3.274.1. Version 3.275.0 adds `login`, `do`, `template`, `project`, and `deployment`, 3.276.0 adds `destroy` and `insights`, and 3.277.0 adds `preview`.

### Awaiting resources in Automation API events (2026-11-pulumi-pulumi-release-notes)

From 3.278.0, use `ResOpFailedEvent.awaited` in Node.js and Python to distinguish an awaiting resource from a failure. The CLI stops printing a warning for each awaiting resource.

## Hosted deployments and CI integrations

### Parallel GitLab jobs and CI/CD variable authentication (release-notes-117; release-notes-117-update-2)

The GitLab integration supports multiple parallel jobs in a single pipeline on both GitLab SaaS and self-managed GitLab. Authentication can use GitLab CI/CD variables without a GitLab personal access token.

### ESC in GitHub Actions (release-notes-117)

The ESC action injects environment values into a workflow and can run ESC commands. Pair it with `pulumi/auth-actions` to authenticate to Pulumi Cloud through OIDC.

### Deployment settings and schedules (3.229.0-3.248.0)

From 3.241.0, `pulumi deployment settings edit` preserves fields omitted from the patch, and `pulumi stack schedule new` can create raw, drift, or TTL schedules. Version 3.242.0 adds a dedicated flag for each deployment setting.

### Local deployment settings removed (3.249.0-3.254.0)

Version 3.251.0 removes `Pulumi.<stack>.deploy.yaml`, its SDK helpers, and the deployment-settings `--config-file` flag. Replace workflows using `init`, `pull`, `configure`, `env`, or `push` (also called `update` and `up`) with direct management through `pulumi deployment settings get`, `edit`, and `destroy`.

### Deployment settings JSON shape (cli-changelog-part-001)

From 3.260.0, `pulumi deployment settings get` renders every source kind and shows environment variable values. The `environmentVariables` field in `--output=json` changes from an array of names to an array of objects.

### Deployment source and path filters (2026-09-pulumi-pulumi-release-notes)

From 3.262.0, `pulumi deployment settings edit` uses `--branch` and `--commit` to replace one another and rejects `=false` on `--oidc-*-clear` flags. From 3.263.0, pass `--path-filter` once per filter, as in `pulumi deployment settings edit --path-filter 'infra/**' --path-filter 'app/**'`.

### Deployment settings and version control integration (2026-09-pulumi-pulumi-release-notes)

From 3.264.0, `pulumi deployment settings edit` can switch a stack from a repository URL to a version control integration. It can also configure Git authentication, dependency caching, template sources, drift remediation, tag triggers, and review stack labels.

### Remote deployment scripts (3.255.0-3.258.0)

From 3.256.0, `pulumi up --remote` can run without a local `Pulumi.yaml`. Both it and `pulumi deployment run` exit nonzero when the remote deployment fails.

### Upload root for managed deployments (cli-changelog-part-004)

From 0.9.13, `context` in `Pulumi.yaml` sets the upload root relative to the project file. For example, `context: ..` uploads from the parent directory so the deployment can use sibling code.

### Container build configuration (cli-changelog-part-004)

Version 0.9.13 accepts a directory string or an object for the container's `build` setting. For example, `build: { context: '.', dockerfile: 'Dockerfile.prod' }` selects a custom Dockerfile. The object also accepts `args` for build arguments.

### Delivery pipeline registration (2026-11-pulumi-pulumi-release-notes)

From 3.277.0, the preview command `pulumi delivery register` registers the Delivery pipeline declared by the program.

## Kubernetes Operator workspaces

### Kubernetes Operator 2.0 stack operations (release-notes-117)

Version 2.0 automatically retries temporary failures. It also supports idempotent stack updates and finer control over when stacks refresh.

### Per-Stack Workspace pods (kubernetes-operator-2.0)

Each `Stack` runs in a dedicated pod whose lifecycle is managed by a `Workspace` custom resource. The operator coordinates stack operations through `Update` custom resources and retains `pulumi.com/v1` `Stack` as the primary API.

### Workspace service account, image, and credentials (kubernetes-operator-2.0)

Set `serviceAccountName` to select the Workspace pod's service account and `workspaceTemplate.spec.image` to select its CLI image. This Git-backed Stack assumes that the `random-yaml` service account has a ClusterRoleBinding to `system:auth-delegator` and that the `random-yaml` Secret in the Stack's namespace contains an `accessToken` key.

```yaml
apiVersion: pulumi.com/v1
kind: Stack
metadata:
  name: random-yaml
spec:
  serviceAccountName: random-yaml
  projectRepo: https://github.com/pulumi/examples
  repoDir: random-yaml/
  branch: master
  shallow: true
  stack: pulumi-ts
  envRefs:
    PULUMI_ACCESS_TOKEN:
      type: Secret
      secret:
        name: random-yaml
        key: accessToken
  workspaceTemplate:
    spec:
      image: pulumi/pulumi:3.147.0-nonroot
```

### Workspace reclaim policy (kubernetes-operator-2.0)

The default `Retain` keeps the Workspace and its resources after deployment. Set `spec.workspaceReclaimPolicy` to `Delete` on a Stack to remove its Workspace once the stack is fully deployed.

```yaml
spec:
  workspaceReclaimPolicy: Delete
```

### CLI log verbosity (kubernetes-operator-2.0)

The operator supports setting CLI log verbosity for an individual Stack or Workspace.

### Controller event reasons (kubernetes-operator-2.0)

During an initial deployment, watch the Stack for `StackUpdateDetected` and the Workspace for `Initialized`, which signals Workspace pod initialization. A successful operation emits `UpdateSucceeded` on the Update and `StackCreated` on the Stack.
