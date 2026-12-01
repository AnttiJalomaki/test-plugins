# Connections and Privilege Escalation

## SSH transport, credentials, and logging

### SSH transport selection

2.19 deprecates the Paramiko plugin for removal in 2.21. In 2.20, use an explicit transport such as `ssh` in place of `DEFAULT_TRANSPORT=smart` and remove the retired `PARAMIKO_HOST_KEY_AUTO_ADD` and `PARAMIKO_LOOK_FOR_KEYS` keys.

(Batch `2.19-2.20`.)

### SSH password and key handling

2.19 defaults to `SSH_ASKPASS` for passwords and still allows selecting `sshpass` explicitly. The controller can start or reuse an agent and load key contents from `ansible_ssh_private_key` with `ansible_ssh_private_key_passphrase` for encrypted keys, and `SSH_AGENT_EXECUTABLE` overrides the executable used to start the agent.

(Batch `2.19-2.20`.)

### SSH and traceback verbosity

2.19 controls SSH client logging separately through a positive integer in `ANSIBLE_SSH_VERBOSITY` or `ansible_ssh_verbosity`. Enable `error` in `DISPLAY_TRACEBACK` for Python tracebacks, including module tracebacks passed to `fail_json(exception=...)`.

(Batch `2.19-2.20`.)

## Windows connections

### PSRP Kerberos service names

`psrp` now defaults to `host` as the Kerberos SPN service component. Set `ansible_psrp_negotiate_service: WSMAN` in host variables when the target requires the previous SPN.

(Batch `2.21.2`.)

### PSRP credentials, profiles, and read timeouts

With `pypsrp` 0.9.0 or newer, set `ansible_psrp_certificate_key_password` for an encrypted `certificate_key_pem` or `ansible_psrp_no_profile: true` to skip loading the remote user profile. A PSRP read timeout now marks the host unreachable, so `ignore_unreachable` applies.

(Batch `2.21.2`.)

### Windows connection output with no_log

From 2.19.10 and 2.20.6, `psrp` and `winrm` suppress raw standard output and error from tasks marked `no_log: true` even at verbosity 5.

(Batch `2.19-2.20`.)

## Privilege escalation

### Local privilege escalation controls

In 2.19, the local connection applies a 10-second `become_success_timeout`, and setting `become_strip_preamble` to false retains escalation diagnostics in task results. Use the sudo plugin's `sudo_chdir` to change directory before invoking sudo when the original directory would cause permission problems after dropping privileges.

(Batch `2.19-2.20`.)

### `sudo-rs` in non-English locales

2.21.6 fixes compatibility between the `sudo` become plugin and `sudo-rs` when the locale is non-English.

(Batch `2026-11-ansible-core-release-notes`.)

## Worker sessions and persistent connections

### Shared terminals for controller and workers

Set `WORKER_SESSION_ISOLATION` to false when the controller and forked workers need to share a TTY. The setting is available through variables, configuration, or the environment.

(Batch `2.21.2`.)

### Persistent connection directory permissions

In 2.21.5, `ansible-connection` ensures the persistent connection directory has private permissions even when its parent directories are missing or have broader permissions.

(Batch `2026-10-ansible-core-release-notes`.)
