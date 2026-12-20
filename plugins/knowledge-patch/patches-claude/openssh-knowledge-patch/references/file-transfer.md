# File Transfer

## Transfer multiplexing

### Multiplexing in `scp` and `sftp`
Version boundary: Changed in 10.0

`scp` and `sftp` pass `ControlMaster no` to `ssh`, so `ControlMaster yes` or `auto` in `ssh_config` no longer causes a transfer to create a master. Transfers can still reuse an existing master.

Source: <https://www.openssh.org/txt/release-10.0>

## Remote-to-remote copies

### Remote-to-remote scp destinations
Version boundary: Changed in 10.4

When `scp` copies between two remote hosts, it prevents writes to the parent of the intended target directory.

Source: <https://www.openssh.com/txt/release-10.4>

### Remote-to-remote scp with -R
Version boundary: Deprecated in 10.6

`scp -R` still runs the copy from a remote host and now emits a deprecation warning on standard error. A future release will ignore the flag and use the default behavior of relaying the copy through the host running `scp`.

Source: <https://www.openssh.com/releasenotes.html>

## Transfer paths and permissions

### Permissions on `scp` transfers
Version boundary: Changed in 10.3

Root downloads using legacy `scp -O` clear setuid and setgid bits unless `-p` is set. SFTP-mode directory uploads apply source modes to directories they create, and to existing directories only when `-p` is set.

Source: <https://www.openssh.org/txt/release-10.3>

### Command-line SFTP download destinations
Version boundary: Changed in 10.4

`sftp` keeps downloads requested on the command line within the intended local destination, as in `sftp host:/path .`.

Source: <https://www.openssh.com/txt/release-10.4>

### Recursive SFTP download paths
Version boundary: Changed in 10.6

`sftp` applies stricter checks to server-returned paths during recursive copies to help keep writes inside the intended local destination.

Source: <https://www.openssh.com/releasenotes.html>

## SFTP commands and server behavior

### Long internal-sftp command lines
Version boundary: Changed in 10.4

When `sshd` is configured to use `internal-sftp`, it now honors options that previously were silently discarded after the ninth argument.

Source: <https://www.openssh.com/txt/release-10.4>

### SFTP server-side copy restriction
Version boundary: Changed in 10.4

`sftp-server` rejects `copy-data` requests that read and write the same inode, including when the source and destination use different names for that inode.

Source: <https://www.openssh.com/txt/release-10.4>

### Parent directory creation in SFTP
Version boundary: Added in 10.6

The interactive SFTP commands `mkdir -p releases/2026/10` and `lmkdir -p downloads/2026/10` create missing parent directories on the remote or local side, respectively. Existing directories are accepted.

Source: <https://www.openssh.com/releasenotes.html>
