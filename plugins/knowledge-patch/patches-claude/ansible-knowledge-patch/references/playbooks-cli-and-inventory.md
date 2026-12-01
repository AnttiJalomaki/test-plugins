# Playbooks, CLI, Inventory, and Galaxy

## Task syntax and play validation

### Task argument syntax

Source batch: `2.19-2.20`.

2.19 deprecates an empty task `args:`, combining `key=value` arguments with `args` on the same task, and mapping-valued `action`. For example, use `ansible.builtin.command: {cmd: /usr/bin/true}` for a task with explicit command arguments.

### Play argument specification validation

Source batch: `2.19-2.20`.

2.20 adds the tech-preview play keyword `validate_argspec`, which accepts a spec name or `true` to use the play's name. Starting in 2.20.5, the validation task receives the `always` tag only when the play has no tags.

`deploy.yml`

```yaml
- name: deploy
  hosts: all
  validate_argspec: true
  tasks: []
```

`deploy.meta.yml`

```yaml
argument_specs:
  deploy:
    options: {}
```

## Registration and current results

### Register projections

Source batch: `2.21.2`.

In 2.21, `register` can map variable names to Jinja expressions. Projections can reference other projections in the same task regardless of declaration order.

```yaml
- ansible.builtin.command: /usr/bin/uptime
  register:
    uptime_line: _task.result.stdout
```

### Current task results in expressions

Source batch: `2.21.2`.

Use `_task.result` in `register` or a task conditional such as `failed_when` to access the current result. In loops it refers to the latest completed item, `_task.loop_result` exposes accumulated results, and `_task.polymorphic_result` switches from the latest item to the final aggregate once the loop completes.

## Role-loading failures

### Recoverable role-loading failures

Source batch: `2.21.2`.

`include_role` has a `rescuable` option to choose between task failure and a syntax error for role-loading failures. Missing `tasks_from` now reports a task failure that can be handled in the play, and a missing `*_from` file is an error even if the corresponding role subdirectory is absent.

## Inventory loading

### Inventory source loading

Source batch: `2.19-2.20`.

2.19 scans `.ini` files in inventory directories by default, so add `ini` to `INVENTORY_IGNORE_EXTS` if inventory scripts keep private configuration in those files. TOML inventory uses Python's built-in parser on 3.11 and later, `tomli` on 3.10, and `tomli-w` for TOML output.

## Galaxy compatibility and downloads

### Galaxy server API

Source batch: `2.19-2.20`.

2.20 removes the v2 Galaxy server API, so servers hosting collections must support v3.

### Collection compatibility during installation

Source batch: `2.21.2`.

`ansible-galaxy install` and `ansible-galaxy collection install` or `download` exclude collection versions whose `requires_ansible` is incompatible with the running core by default. Set `COLLECTIONS_ON_ANSIBLE_VERSION_MISMATCH` to `ignore` to allow those versions.

### Collection names and filesystem paths

Source batch: `2.21.2`.

Galaxy uses the collection's reference name for listing and installation. `ansible-galaxy collection list` warns when a collection's declared namespace or name disagrees with its path, and `ansible-galaxy collection verify` fails on that mismatch.

### Retrying truncated Galaxy downloads

Source batch: `2.21.3`.

`ansible-galaxy` retries a collection download when the server response is shorter than expected, so a truncated first response can recover within the same invocation.

## Galaxy installation path validation

### Galaxy collection install path validation

Source batch: `2026-11-ansible-core-release-notes`.

In 2.21.6, `ansible-galaxy collection install` checks that `FILES.json` entries stay inside the collection directory before creating them (CVE-2026-89091). In 2.21.7, it also validates the collection name before using it to construct the installation path (CVE-2026-130644).

### Galaxy role install path validation

Source batch: `2026-11-ansible-core-release-notes`.

In 2.21.6, `ansible-galaxy role install` checks that the destination derived from the role name stays within the configured role path (CVE-2026-105929).
