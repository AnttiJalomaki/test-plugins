# File Transfer

Each item is attributed to its source batch; release-note batch IDs are
shown alongside the OpenSSH version they describe.

## Multiplexed transfers

### Multiplexed file transfers (10.0-10.3)

In 10.0, `scp` and `sftp` pass `ControlMaster no` to `ssh`. To multiplex transfers, start the master with `ssh` first and point the transfer clients at its `ControlPath`.

## Remote-to-remote copying and transfer permissions

### Remote-to-remote scp deprecation (10.6; 2026-10-openssh-release-notes)

`scp -R` still performs the transfer from the source host in 10.6 and emits a deprecation warning on standard error. A future release will ignore `-R` and route the transfer through the machine running `scp`, which is already the default.

### Remote-to-remote scp destinations (10.4)

For remote-to-remote copies, 10.4 prevents a malicious server from writing files into the parent of the intended target directory.

### scp transfer permissions (10.0-10.3)

10.3 clears setuid and setgid bits on root downloads in legacy `scp -O` mode unless `-p` is set. For recursive uploads over SFTP, existing destination directory modes are preserved unless `-p` is set.

## SFTP download containment

### SFTP command-line download destinations (10.4)

10.4 fixes a destination containment issue in command-line downloads such as `sftp host:/path .`. Update clients that use this form against untrusted servers to keep downloads in the intended local location.

### Recursive SFTP download containment (10.6; 2026-10-openssh-release-notes)

Recursive SFTP copies now validate server-returned paths more strictly to keep downloads inside the selected destination directory.

## SFTP server options and server-side copying

### Long internal-sftp argument lists (10.4)

10.4 honors options after the ninth argument to `internal-sftp`. Review long invocations on upgrade because previously ignored restrictions can take effect.

### SFTP server-side copies on the same inode (10.4)

The SFTP `copy-data` extension now rejects copies that read and write the same inode, including between hard-linked paths.

## SFTP listings and directory creation

### Numeric SFTP listings (10.4)

Inside `sftp`, `ls -ln` now displays numeric user and group IDs. Scripts that parse these listings should expect numbers in the owner and group columns.

### SFTP parent directory creation (10.6; 2026-10-openssh-release-notes)

In `sftp`, `mkdir -p path/to/dir` creates missing remote parent directories and `lmkdir -p path/to/dir` does the same locally. Existing directories are accepted.
