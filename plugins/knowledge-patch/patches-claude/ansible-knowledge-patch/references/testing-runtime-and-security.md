# Testing, Runtime Support, and Security

## Runtime support and maintenance

### Runtime requirements

Source batch: `2.19-2.20`.

2.19 requires Jinja2 3.1 or later on the controller and enforces the PowerShell 5.1 minimum at runtime. 2.20 adds Python 3.14 support, raises the controller minimum to Python 3.12, and raises the target minimum to Python 3.9.

### Installation and maintenance

Source batch: `2.21.2`.

The 2.21 line supports Python 3.12–3.14 on controllers and Python 3.9–3.14 on targets, and raises the setuptools minimum to 77.0.3. Critical and security maintenance starts in November 2026, security-only maintenance starts in May 2027, and end of life is in November 2027.

## Integration and sanity tests

### Static environment variables in integration tests

Source batch: `2.19-2.20`.

In 2.19, set variables for an `ansible-test` integration target in its `aliases` file with entries such as `env/set/MY_KEY/MY_VALUE`. An absolute path needs the extra slash, as in `env/set/MY_PATH//opt/test`.

### Integration test inclusion

Source batch: `2026-11-ansible-core-release-notes`.

In 2.21.7, `ansible-test integration` honors `--include` when positional target arguments are also supplied.

### `ansible-test` timeout diagnostics

Source batch: `2.21.2`.

In 2.21.2, a deadline configured with `ansible-test env --timeout` causes thread stacks to be dumped as the deadline approaches, so a stalled test can leave diagnostics before it is terminated.

### Subprocess sanity checks

Source batch: `2.21.2`.

The `pylint` sanity test's `unwanted` rule now covers subprocess functions from `os` and `subprocess` in modules and module utilities. The old `use-run-command-not-popen` and `use-run-command-not-os-call` checks have moved out of `validate-modules`.

## Managed test environments

### Managed test environments

Source batch: `2.21.2`.

`ansible-test` supports PowerShell on managed containers and remotes, and aliases such as `fedora/latest` work for managed remote selection through `--controller` and `--target`. Managed macOS remotes use the `mac` provider on `aarch64`.

### Explicit `ansible-test` target versions

Source batch: `2.21.3`.

`ansible-test` preserves explicitly requested target versions during filtering even when they are absent from its completion configuration.

### Updated `ansible-test` managed remotes

Source batch: `2026-11-ansible-core-release-notes`.

In 2.21.6, the FreeBSD remotes move from 14.4 to 14.5 and from 15.0 to 15.1. The RHEL remotes move from 9.7 to 9.8 and from 10.1 to 10.2.

## URL credential masking

### URL credential masking in module utilities

Source batch: `2026-09-ansible-core-release-notes`.

2.21.4 adds the `mask_url` module utility to redact embedded authentication data before displaying or returning a URL. It also masks passwords in URLs with an empty username, such as `redis://:password@host`.

### URL credentials in output and errors

Source batch: `2026-09-ansible-core-release-notes`.

In 2.21.4, `apt_key`, `get_url`, `rpm_key`, `uri`, and the `url` lookup mask URL authentication data in displayed output and returned values. Errors from `ansible.module_utils.urls` also mask authentication data in embedded URLs.

### URL masking when parsing fails

Source batch: `2026-11-ansible-core-release-notes`.

In 2.21.6, `mask_url` prevents disclosure of the original URL when parsing raises an exception.

## System password hashing

### System password hashing

Source batch: `2.21.2`.

2.21 restores password hashing through the C library used to build Python, with additional algorithms available through `libxcrypt`. In 2.21.2, bcrypt salt formatting on musl also handles one-digit costs by padding them to two digits.

### System password hashing on glibc

Source batch: `2026-11-ansible-core-release-notes`.

2.21.7 fixes a memory-safety issue in password hashing through glibc's `crypt_r`.
