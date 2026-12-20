# test-plugins

Knowledge Patch provides offline technology compatibility guidance for Claude
Code and Codex.

## Install

In Claude Code, run:

```text
/plugin marketplace add anttijalomaki/test-plugins
/plugin install knowledge-patch@anttijalomaki
```

For Codex, run `codex plugin marketplace add anttijalomaki/test-plugins` and install
Knowledge Patch from `/plugins`.

Then ask about a bundled technology. In Codex you can also select a skill
directly, such as `$typescript-knowledge-patch`. See the
[plugin guide](plugins/knowledge-patch/README.md) for how patches load.
