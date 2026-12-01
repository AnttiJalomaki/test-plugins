# Testing, Runtime Support, and Security

For installation path validation, see [Playbooks, CLI, Inventory, and Galaxy](playbooks-cli-and-inventory.md). For URL and option masking, see [Plugins and Extensions](plugins-and-extensions.md). For connection permissions and output suppression, see [Connections and Privilege Escalation](connections-and-privilege.md). Password hashing fixes are in [Modules, Facts, Results, and Windows](modules-facts-and-windows.md).

## Runtime support and maintenance

### Runtime requirements

2.19 requires Jinja2 3.1 or later on the controller and enforces the PowerShell 5.1 minimum at runtime. 2.20 adds Python 3.14 support, raises the controller minimum to Python 3.12, and raises the target minimum to Python 3.9.

(Batch `2.19-2.20`.)

### Installation and maintenance

The 2.21 line supports Python 3.12–3.14 on controllers and Python 3.9–3.14 on targets, and raises the setuptools minimum to 77.0.3. Critical and security maintenance starts in November 2026, security-only maintenance starts in May 2027, and end of life is in November 2027.

(Batch `2.21.2`.)

## Managed test environments and target selection

### Managed test environments

`ansible-test` supports PowerShell on managed containers and remotes, and aliases such as `fedora/latest` work for managed remote selection through `--controller` and `--target`. Managed macOS remotes use the `mac` provider on `aarch64`.

(Batch `2.21.2`.)

### Updated `ansible-test` managed remotes

In 2.21.6, the FreeBSD remotes move from 14.4 to 14.5 and from 15.0 to 15.1. The RHEL remotes move from 9.7 to 9.8 and from 10.1 to 10.2.

(Batch `2026-11-ansible-core-release-notes`.)

### Explicit `ansible-test` target versions

`ansible-test` preserves explicitly requested target versions during filtering even when they are absent from its completion configuration.

(Batch `2.21.3`.)

### Integration test inclusion

In 2.21.7, `ansible-test integration` honors `--include` when positional target arguments are also supplied.

(Batch `2026-11-ansible-core-release-notes`.)

## Integration environment and timeout diagnostics

### Static environment variables in integration tests

In 2.19, set variables for an `ansible-test` integration target in its `aliases` file with entries such as `env/set/MY_KEY/MY_VALUE`. An absolute path needs the extra slash, as in `env/set/MY_PATH//opt/test`.

(Batch `2.19-2.20`.)

### `ansible-test` timeout diagnostics

In 2.21.2, a deadline configured with `ansible-test env --timeout` causes thread stacks to be dumped as the deadline approaches, so a stalled test can leave diagnostics before it is terminated.

(Batch `2.21.2`.)

## Subprocess sanity checks

### Subprocess sanity checks

The `pylint` sanity test's `unwanted` rule now covers subprocess functions from `os` and `subprocess` in modules and module utilities. The old `use-run-command-not-popen` and `use-run-command-not-os-call` checks have moved out of `validate-modules`.

(Batch `2.21.2`.)
