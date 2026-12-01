# Orchestration, Virtualization, CI, and Observability

## Kubernetes, CRI, and Helm package selection

### Versioned Kubernetes and CRI packages (Fedora 41)

Fedora 41 repositories offer several supported Kubernetes minor versions, with matching CRI-O and CRI-Tools choices. On upgrade from Fedora 39 or 40, explicitly choose the minor series needed by the cluster, for example `kubernetes1.30-client` for the Kubernetes 1.30 client.

### Helm 4 and the parallel Helm 3 package (Fedora 44)

`helm` now installs Helm 4. For charts or automation that still require Helm 3 behavior, install the parallel `helm3` package and call `helm3` explicitly. [Helm packaging](https://fedoraproject.org/wiki/Changes/Helm4)

```sh
sudo dnf install helm3
helm3 version
```

## Ansible Python support and templating

### Ansible managed-node and controller Python (Fedora 42)

Fedora 42 ships Ansible 11 with `ansible-core` 2.18. Use Python 3.11 or newer on controllers and Python 3.8 or newer on managed nodes, including EL 7 and EL 8 hosts that previously relied on an older system Python.

### Ansible 13 templating and managed-node Python (Fedora 44)

Ansible 13 ships ansible-core 2.20 and picks up the stricter Jinja templating behavior introduced in 2.19, which can expose errors previously ignored in playbooks. Core 2.20 deprecates `INJECT_FACTS_AS_VARS` and drops support for Python 3.8 on managed nodes. [Ansible 12 porting guide](https://docs.ansible.com/projects/ansible/devel/porting_guides/porting_guide_12.html) · [Ansible 13 porting guide](https://docs.ansible.com/projects/ansible/devel/porting_guides/porting_guide_13.html)

## Virtualization hosts and network firewalls

### QEMU requires a 64-bit host (Fedora 44)

Fedora stops building QEMU for 32-bit hosts. Move workloads that use Fedora's QEMU packages to a supported 64-bit host. [QEMU host support](https://fedoraproject.org/wiki/Changes/DropQEMU32bitHostBuilds)

### SEV-SNP confidential virtualization hosts (Fedora 42)

Fedora 42 can host SEV-SNP confidential guests on supported hardware, with secure virtual TPM support. [Change set](https://fedoraproject.org/wiki/Releases/42/ChangeSet#Confidential_Virtualization_Host_with_AMD_SEV-SNP)

### Libvirt virtual network firewall (Fedora 41)

Libvirt prefers nftables for virtual networks when its userspace tools are installed, and puts its rules in the `libvirt_network` table. If Docker's iptables forwarding policy blocks guest traffic, set `firewall_backend = "iptables"` in `/etc/libvirt/network.conf` and run `sudo systemctl restart virtnetworkd`.

## Fedora CI and image build jobs

### Standard Test Interface retirement (Fedora 43)

Fedora CI and Zuul CI stop running Standard Test Interface jobs for Fedora 43 and later. Migrate existing STI definitions to a supported test format to retain those checks. [CI change](https://fedoraproject.org/wiki/Changes/DisableSTI)

### Packit runs dist-git pull-request CI (Fedora 44)

Packit replaces the Fedora CI and Zuul integrations for builds and Testing Farm tests triggered by dist-git pull requests. [Dist-git CI](https://fedoraproject.org/wiki/Changes/PackitDistgitCI)

### Koji Image Builder jobs (Fedora 44)

Koji drops the external Image Builder service integration. Use the local Image Builder job path that runs on Koji workers. [Koji change](https://fedoraproject.org/wiki/Changes/KojiServiceImageBuilderRemoval)

## Debugging, eBPF, and runtime verification

### Debuginfod verifies downloads (Fedora 43)

Fedora enables client-side IMA verification by default for debugging information and sources fetched through Debuginfod. This applies to automatic downloads by tools that use the client. [Debuginfod verification](https://fedoraproject.org/wiki/Changes/Debuginfod_IMA_Verification)

### `bpfman` for eBPF program management (Fedora 42)

Fedora 42 packages `bpfman` for managing eBPF programs on individual hosts or through its Kubernetes operator and CRDs.

### Copilot runtime verification package (Fedora 42)

Install `ghc-copilot` to write and test stream-based runtime monitors and generate C99 code for embedding them in real-time applications.
