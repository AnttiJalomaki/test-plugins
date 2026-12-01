# Container Policy

## Runtime process inspection

### deny_ptrace applies to container runtimes

The policy's `ptrace` allow rule for `container_runtime_domain` now applies
only when the `deny_ptrace` SELinux boolean is off.

## Storage and file contexts

### Labels for new overlay storage directories

New `overlay-containers` and `overlay2-containers` directories covered by
the policy's storage transitions receive `container_ro_file_t` at creation.
They could previously receive `data_home_t` even where file-context rules
specified `container_ro_file_t`.

### Incus file contexts

The container policy includes SELinux file-context rules for Incus.

## Policy deployment and confined users

### Udica templates for OpenShift nodes

The container-selinux `udica-templates/` directory provides the templates
needed to deploy Udica-generated policies on OpenShift nodes.
Administrators can deploy those policies without installing Udica on every node.

### SELinux user description on confined systems

The container policy installs the `container_u` SELinux user description on
systems with confined SELinux users.
