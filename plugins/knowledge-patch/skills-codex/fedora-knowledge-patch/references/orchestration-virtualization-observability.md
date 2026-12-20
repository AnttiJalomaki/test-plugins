# Orchestration, Virtualization, CI, and Observability

## Kubernetes and Helm

### Versioned Kubernetes and CRI packages
Version boundary: Changed in Fedora 41

Fedora repositories offer several supported Kubernetes minor versions concurrently, with matching CRI-O and CRI-Tools RPMs. When upgrading from Fedora 39 or 40, select a versioned package explicitly, using names such as `kubernetes1.29-client` for the client.

```sh
sudo dnf install kubernetes1.31
```

Source: <https://docs.fedoraproject.org/en-US/fedora/f41/release-notes/sysadmin/#access-all-kube-versions>, <https://docs.fedoraproject.org/en-US/fedora/f41/release-notes/sysadmin/#mutliple-kubernetes-packages>

### Parallel Helm 4 and Helm 3 packages
Version boundary: Changed in Fedora 44

The `helm` package and command now use Helm 4. Automation that depends on Helm 3 must install the parallel-installable `helm3` package and invoke `helm3`.

Source: <https://fedoraproject.org/wiki/Changes/Helm4>

## Ansible compatibility

### Ansible controller and managed-node Python support
Version boundary: Changed in Fedora 42

Ansible 11 ships with ansible-core 2.18. It drops controller support for Python 3.10 and managed-node support for Python 2.7, 3.6, and 3.7, and adds Python 3.13 support on both sides.

Source: <https://docs.fedoraproject.org/en-US/fedora/f42/release-notes/sysadmin/#ansible-11>, <https://fedoraproject.org/wiki/Releases/42/ChangeSet#Ansible_11>

### Ansible templating and managed-node compatibility
Version boundary: Changed in Fedora 44

`ansible` 13 ships with `ansible-core` 2.20 and picks up the templating changes from Core 2.19, which can turn previously ignored playbook mistakes into errors. Core 2.20 deprecates `INJECT_FACTS_AS_VARS` and drops support for managed nodes running Python 3.8.

Source: <https://fedoraproject.org/wiki/Changes/Ansible13>

## Virtualization and emulation

### Libvirt virtual-network firewall backend
Version boundary: Changed in Fedora 41

Libvirt prefers nftables for virtual networks when its userspace tools are installed, and firewalls other than firewalld can require explicit rules for guest-to-host DHCP, DNS, and SSH. If Docker's forwarding policy blocks guests, set the following in `/etc/libvirt/network.conf` and restart `virtnetworkd`.

```ini
firewall_backend = "iptables"
```

Source: <https://fedoraproject.org/wiki/Changes/LibvirtVirtualNetworkNFTables>

### FEX on AArch64
Version boundary: Added in Fedora 42

Fedora integrates FEX and its root filesystem to run x86 and x86-64 binaries on AArch64, with `muvm` integration for hosts with 16 KiB pages. The AArch64 KDE variant includes FEX as a non-blocking component.

Source: <https://fedoraproject.org/wiki/Releases/42/ChangeSet#Integrate_FEX_in_Fedora_Linux>

### AMD SEV-SNP virtualization hosts
Version boundary: Added in Fedora 42

Fedora virtualization hosts can launch confidential guests using AMD SEV-SNP, including support for a secure virtual TPM.

Source: <https://docs.fedoraproject.org/en-US/fedora/f42/release-notes/sysadmin/#amd-sev-snp-confidential-virtualization>

### Intel TDX virtualization hosts
Version boundary: Added in Fedora 43

Fedora virtualization hosts can run confidential guests on suitable Intel TDX hardware.

Source: <https://fedoraproject.org/wiki/Releases/43/ChangeSet#Confidential_Virtualization_Host_for_Intel_TDX>

### QEMU on 32-bit hosts
Version boundary: Removed in Fedora 44

Fedora drops QEMU builds for 32-bit hosts.

Source: <https://fedoraproject.org/wiki/Releases/44/ChangeSet#Drop_QEMU_32-bit_Host_Builds>

## Package CI and image builds

### Standard Test Interface jobs
Version boundary: Removed in Fedora 43

Fedora CI and Zuul CI drop support for Standard Test Interface (STI) tests targeting Fedora 43 and later.

Source: <https://fedoraproject.org/wiki/Releases/43/ChangeSet#Disablement_of_STI_tests>

### Koji Image Builder service
Version boundary: Removed in Fedora 44

Koji drops the external Image Builder service integration. Image Builder jobs can run locally on Koji workers.

Source: <https://fedoraproject.org/wiki/Releases/44/ChangeSet#Koji_drops_RedHat_Image_Builder_Service>

### Packit for dist-git pull requests
Version boundary: Changed in Fedora 44

Packit replaces Fedora CI and Zuul as the mechanism that starts Testing Farm builds and tests for dist-git pull requests.

Source: <https://fedoraproject.org/wiki/Releases/44/ChangeSet#Packit_as_a_dist-git_CI>

## Tracing, debugging, and runtime verification

### Separate package for dtrace
Version boundary: Changed in Fedora 41

Fedora moves `/usr/bin/dtrace` out of `systemtap-sdt-devel` into a separate package.

Source: <https://fedoraproject.org/wiki/Releases/41/ChangeSet#Separate_package_for_dtrace_from_systemtap-sdt-devel>

### Copilot runtime verification
Version boundary: Added in Fedora 42

The `ghc-copilot` package provides a stream-based runtime verification framework. Copilot programs can be interpreted for testing or translated into C99 for hard real-time use.

Source: <https://docs.fedoraproject.org/en-US/fedora/f42/release-notes/developers/#copilot-runtime>

### Debuginfod verifies downloaded files by default
Version boundary: Changed in Fedora 43

Fedora enables client-side IMA verification by default for automatically downloaded Debuginfod debugging information and source code.

Source: <https://fedoraproject.org/wiki/Releases/43/ChangeSet#Debuginfod_IMA_Verification_By_Default>
