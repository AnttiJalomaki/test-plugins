# Connections and Privilege Escalation

## SSH transport and authentication

### SSH transport selection

Source batch: `2.19-2.20`.

2.19 deprecates the Paramiko plugin for removal in 2.21. In 2.20, use an explicit transport such as `ssh` in place of `DEFAULT_TRANSPORT=smart` and remove the retired `PARAMIKO_HOST_KEY_AUTO_ADD` and `PARAMIKO_LOOK_FOR_KEYS` keys.

### SSH password and key handling

Source batch: `2.19-2.20`.

2.19 defaults to `SSH_ASKPASS` for passwords and still allows selecting `sshpass` explicitly. The controller can start or reuse an agent and load key contents from `ansible_ssh_private_key` with `ansible_ssh_private_key_passphrase` for encrypted keys, and `SSH_AGENT_EXECUTABLE` overrides the executable used to start the agent.

## Windows connections

### PSRP Kerberos service names

Source batch: `2.21.2`.

`psrp` now defaults to `host` as the Kerberos SPN service component. Set `ansible_psrp_negotiate_service: WSMAN` in host variables when the target requires the previous SPN.

### PSRP credentials, profiles, and read timeouts

Source batch: `2.21.2`.

With `pypsrp` 0.9.0 or newer, set `ansible_psrp_certificate_key_password` for an encrypted `certificate_key_pem` or `ansible_psrp_no_profile: true` to skip loading the remote user profile. A PSRP read timeout now marks the host unreachable, so `ignore_unreachable` applies.

### Windows connection output with no_log

Source batch: `2.19-2.20`.

From 2.19.10 and 2.20.6, `psrp` and `winrm` suppress raw standard output and error from tasks marked `no_log: true` even at verbosity 5.

## Privilege escalation and persistent connections

### Local privilege escalation controls

Source batch: `2.19-2.20`.

In 2.19, the local connection applies a 10-second `become_success_timeout`, and setting `become_strip_preamble` to false retains escalation diagnostics in task results. Use the sudo plugin's `sudo_chdir` to change directory before invoking sudo when the original directory would cause permission problems after dropping privileges.

### `sudo-rs` in non-English locales

Source batch: `2026-11-ansible-core-release-notes`.

2.21.6 fixes compatibility between the `sudo` become plugin and `sudo-rs` when the locale is non-English.

### Persistent connection directory permissions

Source batch: `2026-10-ansible-core-release-notes`.

In 2.21.5, `ansible-connection` ensures the persistent connection directory has private permissions even when its parent directories are missing or have broader permissions.

## Terminal access and diagnostics

### SSH and traceback verbosity

Source batch: `2.19-2.20`.

2.19 controls SSH client logging separately through a positive integer in `ANSIBLE_SSH_VERBOSITY` or `ansible_ssh_verbosity`. Enable `error` in `DISPLAY_TRACEBACK` for Python tracebacks, including module tracebacks passed to `fail_json(exception=...)`.

### Shared terminals for controller and workers

Source batch: `2.21.2`.

Set `WORKER_SESSION_ISOLATION` to false when the controller and forked workers need to share a TTY. The setting is available through variables, configuration, or the environment.
