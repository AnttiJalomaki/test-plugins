# CLI and Release Automation

## Command compatibility and scripting

### Configuration CLI stability (1.80.0)

The `tailscale configure` command and its subcommands graduate from alpha, with `tailscale configure kubeconfig` as the sole alpha subcommand.

### Interactive CLI confirmation (1.88.1)

The CLI asks for `y/n` confirmation before significant actions. Account for the prompt when scripting commands that perform those actions.

### Duplicate flags and container DNS settings (1.84.0)

The CLI rejects command lines that repeat a flag starting in v1.84.0. Docker image v1.84.2 restores support for passing `--accept-dns` through `TS_EXTRA_ARGS`, which broke under the stricter parsing.

```yaml
environment:
  TS_EXTRA_ARGS: "--accept-dns"
```

### Disconnect reason flag (1.84.0)

Use `tailscale down --reason` to supply a reason for disconnecting.

```console
tailscale down --reason "Network maintenance"
```

### Device tag changes from the CLI (1.98.1)

Version 1.98.9 fixes unexpected logout when changing a device tag from the CLI.

## Inspecting and waiting for node resources

### Current node preferences (1.102.2)

Run `tailscale get` to read the current node's preferences in v1.102.1 and later.

### Current user and device (1.102.2)

Run `tailscale whoami` to inspect both the current user and device in v1.102.1 and later.

### Services visible to a node (1.102.2)

Run `tailscale service list` to show the Tailscale Services visible to the current node in v1.102.1 and later.

### Local device name in status output (1.102.2)

In v1.102.1, `tailscale status --peers=false` includes the current device name.

### JSON output for DNS commands (1.96.2)

Pass `--json` to `tailscale dns query` or `tailscale dns status` for machine-readable output.

```console
tailscale dns query --json example.com
tailscale dns status --json
```

### Waiting for bindable resources (1.96.2)

Use `tailscale wait` before starting an application that needs to bind to a Tailscale resource. The command waits for the resource to become available for binding.

### Asserting a node IP (1.96.2)

Use `tailscale ip --assert` to check that a specific address is among the node's Tailscale IPs.

```console
tailscale ip --assert=100.64.0.10
```

## GitHub Action runners and lifecycle

### GitHub Action runner support (1.82.0)

The GitHub Action is generally available on macOS and Windows runners.

### GitHub Action runner requirement (1.88.1)

GitHub Action v4.0.0 uses a JavaScript action runtime and requires runners that can install Node.js 24.

### GitHub Action binary caching and its default

(1.82.0) Set the GitHub Action's `use-cache` input to `'true'` to cache the Tailscale binaries.

(1.88.1) GitHub Action v4.0.0 enables Tailscale binary caching by default.

### GitHub Action tailnet connectivity check (1.88.1)

GitHub Action v4.0.0 accepts a `ping` input to check whether the runner can reach a tailnet device.

```yaml
with:
  ping: my-node.my-tailnet.ts.net
```

### GitHub Action DNS on macOS (1.88.1)

GitHub Action v4.0.0 configures DNS on macOS runners so they can resolve full tailnet device names such as `my-node.my-tailnet.ts.net`.

### GitHub Action ephemeral node cleanup (1.88.1)

GitHub Action v4.0.0 logs the ephemeral node out at the end of the CI run, removing it from the tailnet immediately.

### GitHub Action process cleanup (1.90.1)

GitHub Action v4.0.3 stops background client processes when the CI job finishes.

### GitHub Action OAuth tags (1.90.1)

GitHub Action v4.0.3 validates that tags are specified when using an OAuth client.

### GitHub Action status output (1.88.1)

From v4.0.1, the GitHub Action omits `tailscale status` output from the runner console.

## Release channels and public availability

### Release-candidate CLI track (1.96.2)

Use the `release-candidate` track to check for or install release-candidate builds from the CLI.

```console
tailscale version --track=release-candidate
tailscale update --track=release-candidate
```

### macOS release-candidate channel (1.94.1)

Select the release-candidate channel in **About > Release Channel** to install and automatically update to release-candidate builds.

### Stable releases and testing-only builds

(1.88.1) Version 1.88.0 was internal-only. Version 1.88.1 is the first public release in the 1.88 line.

(1.90.1) Version 1.90.0 was a release candidate for testing. Version 1.90.1 starts the stable 1.90 line.

(1.92.1) Version 1.92.1 starts the stable 1.92 line. Version 1.92.0 was a release candidate intended for testing.

(1.94.1) Version 1.94.1 starts the stable 1.94 line. Version 1.94.0 was a release candidate intended for testing.

(1.96.2) Version 1.96.2 starts the stable 1.96 line. Versions 1.96.0 and 1.96.1 were release candidates for testing.

### Client release availability (2026-10-tailscale-release-notes)

Version 1.104.3 was internal-only. Version 1.104.4 ships the Tailscale SSH Unix socket forwarding and session memory fixes (TS-2026-014, TS-2026-015), and the Serve TCP Unix socket forwarding and HTTP/2 capability fixes (TS-2026-016, TS-2026-017). [Client release notes](https://tailscale.com/changelog/#2026-10-28-client)
