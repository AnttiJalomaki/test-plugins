# Playbooks, CLI, Inventory, and Galaxy

## Task arguments and play validation

### Task argument syntax

2.19 deprecates an empty task `args:`, combining `key=value` arguments with `args` on the same task, and mapping-valued `action`. For example, use `ansible.builtin.command: {cmd: /usr/bin/true}` for a task with explicit command arguments.

(Batch `2.19-2.20`.)

### Play argument specification validation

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

(Batch `2.19-2.20`.)

### Runtime customization of ansible_managed

2.19 lets a regular `ansible_managed` variable control the text used by both the template action and lookup. Set it in inventory or play variables to migrate off the deprecated `DEFAULT_MANAGED_STR`.

(Batch `2.19-2.20`.)

## Registering and inspecting task results

### Register projections

In 2.21, `register` can map variable names to Jinja expressions. Projections can reference other projections in the same task regardless of declaration order.

```yaml
- ansible.builtin.command: /usr/bin/uptime
  register:
    uptime_line: _task.result.stdout
```

(Batch `2.21.2`.)

### Current task results in expressions

Use `_task.result` in `register` or a task conditional such as `failed_when` to access the current result. In loops it refers to the latest completed item, `_task.loop_result` exposes accumulated results, and `_task.polymorphic_result` switches from the latest item to the final aggregate once the loop completes.

(Batch `2.21.2`.)

## Conditional, loop, and role failures

### Task conditional failures

Errors evaluating task conditions such as `when`, `until`, or `failed_when` produce a descriptive task failure, preserve the task result, and can be handled with `ignore_errors`. A failure in `break_when` also preserves the loop structure and completed item results.

(Batch `2.21.2`.)

### Conditional result fields

A task using `break_when` or `changed_when` always gets the corresponding `break_when_result` or `changed_when_result` key. If evaluation fails and masks an existing exception, the result records it in `break_when_suppressed_exception` or `changed_when_suppressed_exception`.

(Batch `2.21.2`.)

### Error handling across loop items

A templated `ignore_errors` or `ignore_unreachable` that evaluates to true for any loop item applies to the whole task. Invalid `ignore_errors` values are treated as false.

(Batch `2.21.2`.)

### Recoverable role-loading failures

`include_role` has a `rescuable` option to choose between task failure and a syntax error for role-loading failures. Missing `tasks_from` now reports a task failure that can be handled in the play, and a missing `*_from` file is an error even if the corresponding role subdirectory is absent.

(Batch `2.21.2`.)

## Inventory source loading

### Inventory source loading

2.19 scans `.ini` files in inventory directories by default, so add `ini` to `INVENTORY_IGNORE_EXTS` if inventory scripts keep private configuration in those files. TOML inventory uses Python's built-in parser on 3.11 and later, `tomli` on 3.10, and `tomli-w` for TOML output.

(Batch `2.19-2.20`.)

## Galaxy servers, selection, and downloads

### Galaxy server API

2.20 removes the v2 Galaxy server API, so servers hosting collections must support v3.

(Batch `2.19-2.20`.)

### Collection compatibility during installation

`ansible-galaxy install` and `ansible-galaxy collection install` or `download` exclude collection versions whose `requires_ansible` is incompatible with the running core by default. Set `COLLECTIONS_ON_ANSIBLE_VERSION_MISMATCH` to `ignore` to allow those versions.

(Batch `2.21.2`.)

### Collection names and filesystem paths

Galaxy uses the collection's reference name for listing and installation. `ansible-galaxy collection list` warns when a collection's declared namespace or name disagrees with its path, and `ansible-galaxy collection verify` fails on that mismatch.

(Batch `2.21.2`.)

### Retrying truncated Galaxy downloads

`ansible-galaxy` retries a collection download when the server response is shorter than expected, so a truncated first response can recover within the same invocation.

(Batch `2.21.3`.)

## Galaxy installation path validation

### Galaxy collection install path validation

In 2.21.6, `ansible-galaxy collection install` checks that `FILES.json` entries stay inside the collection directory before creating them (CVE-2026-89091). In 2.21.7, it also validates the collection name before using it to construct the installation path (CVE-2026-130644).

(Batch `2026-11-ansible-core-release-notes`.)

### Galaxy role install path validation

In 2.21.6, `ansible-galaxy role install` checks that the destination derived from the role name stays within the configured role path (CVE-2026-105929).

(Batch `2026-11-ansible-core-release-notes`.)
