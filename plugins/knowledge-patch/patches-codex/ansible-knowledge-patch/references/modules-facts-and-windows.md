# Modules, Facts, Results, and Windows

## Package repositories and dependencies

### APT repository migration

`apt_key` and `apt_repository` are deprecated in favor of `deb822_repository`, which now accepts `include` and `exclude`. `deb822_repository` also distinguishes repository names that differ in case, underscores, or dots when generating source-list filenames.

(Batch `2.21.2`.)

### Package repository option removals

In 2.20, remove `install_repoquery` from `dnf` and `dnf5` tasks and `keepcache` from `yum_repository` tasks.

(Batch `2.19-2.20`.)

### Package module dependency controls

2.19 adds `auto_install_module_deps` to `apt` and `dnf5`. In 2.20, set `install_python_debian: true` on `deb822_repository` to install `python3-debian` when it is missing.

(Batch `2.19-2.20`.)

### DNF5 download directory

In 2.21.5, `ansible.builtin.dnf5` honors `download_dir` for tasks that set `download_only: true`.

```yaml
- ansible.builtin.dnf5:
    name: httpd
    download_only: true
    download_dir: /var/tmp
```

(Batch `2026-10-ansible-core-release-notes`.)

### RPM key backend

In 2.20.4, `rpm_key` switches from the `gpg` executable to librpm and can import version 6 PGP keys.

(Batch `2.19-2.20`.)

### Armored PGP keys in `rpm_key`

`ansible.builtin.rpm_key` adds a missing trailing newline to ASCII-armored PGP data so it can import keys on systems where librpm requires that newline.

(Batch `2.21.3`.)

## File content and filesystem metadata

### File editing encodings

In 2.20, `blockinfile` and `lineinfile` accept an explicit file encoding, for example `encoding: windows-1252`. `replace` now matches decoded Unicode text, so review patterns that depended on byte matching.

(Batch `2.19-2.20`.)

### Unencoded `slurp` output

Set `armor: false` on `ansible.builtin.slurp` to read a text file without Base64 encoding. Use the returned content directly in this mode.

```yaml
- ansible.builtin.slurp:
    src: /etc/hostname
    armor: false
  register: hostname_file
```

(Batch `2.21.2`.)

### File disk usage

`file` and `stat` report `disk_usage_bytes` for disk space used by the file.

(Batch `2.21.2`.)

### Temporary file and directory names

In 2.21.4, `ansible.builtin.tempfile` rejects `prefix` and `suffix` values that contain path components. Use filename fragments such as `prefix: build-`.

(Batch `2026-09-ansible-core-release-notes`.)

## Fact access, gathering, and host isolation

### Fact injection default

2.20 deprecates the true default for `INJECT_FACTS_AS_VARS` and schedules a switch to false by 2.24. Migrate references to injected variables such as `ansible_os_family` to dictionary lookups such as `ansible_facts['os_family']`.

(Batch `2.19-2.20`.)

### Logical volume facts by group

In 2.20, each `vgs` entry in the gathered LVM facts has its own `lvs` subkey. Read that subkey when multiple volume groups have a logical volume with the same name, since the top-level `lvs` data deduplicates by name.

(Batch `2.19-2.20`.)

### Package fact tooling

`package_facts` now uses the `rpm` command on RPM systems and `apk query` on Alpine. Account for those commands when preparing minimal managed images for fact gathering.

(Batch `2.21.2`.)

### Parallel fact-gathering deadlines

In 2.21.2, the async wrapper takes the configured timeout into account when deciding when to terminate a fact-gathering module, so short deadlines can take effect sooner. This release also fixes hangs caused by corrupt async job files.

(Batch `2.21.2`.)

### Host-specific updates to `run_once` facts

In 2.21.6, hosts start with independent `ansible_facts` objects for facts set by a `run_once` task. Subsequent updates can affect individual hosts independently.

(Batch `2026-11-ansible-core-release-notes`.)

## Module results and account passwords

### Module and loop result fields

Python and PowerShell modules omit `invocation` by default, including in registered loop items, and the variable-settable `INJECT_INVOCATION` option enables it. A module or action's `results` key is preserved regardless of value type, and registered loop results omit `skipped` when it is false.

(Batch `2.21.2`.)

### Password lock preservation on BusyBox

From 2.21.6, `ansible.builtin.user` preserves the existing password lock marker on BusyBox systems when `password_lock` is omitted.

(Batch `2026-11-ansible-core-release-notes`.)

### System password hashing

2.21 restores password hashing through the C library used to build Python, with additional algorithms available through `libxcrypt`. In 2.21.2, bcrypt salt formatting on musl also handles one-digit costs by padding them to two digits.

(Batch `2.21.2`.)

### System password hashing on glibc

2.21.7 fixes a memory-safety issue in password hashing through glibc's `crypt_r`.

(Batch `2026-11-ansible-core-release-notes`.)

## Windows and PowerShell execution

### Windows execution

2.19 adds Windows Server 2025 support and a tech preview for running signed modules and scripts on Windows App Control/WDAC hosts. A PowerShell module can request the execution wrapper with `#AnsibleRequires -Wrapper` even if it imports no module utilities.

(Batch `2.19-2.20`.)

### PowerShell 7 targets

Starting in 2.21, the latest PowerShell 7 LTS is supported alongside Windows PowerShell 5.1 on Windows targets. For 2.21 the supported LTS is 7.6, and PowerShell modules can also run via `pwsh` on POSIX using `Ansible.Basic.cs` for module input and output, subject to any Windows API dependencies in other module utilities.

(Batch `2.21.2`.)

### Multiple `pwsh` executables

The PowerShell execution wrapper uses the first match when discovery returns multiple `pwsh` executables.

(Batch `2.21.3`.)
