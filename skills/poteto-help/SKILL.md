---
name: poteto-help
description: Guides users through pstack setup, /poteto-mode, and picking the skill, playbook, or principle for a task. Type /skill:poteto-help with a question.
disable-model-invocation: true
---

# Poteto help (Pi bridge)

The full pstack `poteto-help` skill is installed with the t3-pstack plugin. Before answering, locate the newest installed copy of its `SKILL.md`, read it in full, and follow it exactly.

Search these locations, newest version first:

- `~/.codex/plugins/cache/t3-pstack/t3-pstack/*/skills/poteto-help/SKILL.md`
- `~/.claude/plugins/cache/t3-pstack/t3-pstack/*/skills/poteto-help/SKILL.md`
- `~/.local/share/t3-pstack/plugin/skills/poteto-help/SKILL.md`

Resolve the skill's relative links (for example `../poteto-mode/SKILL.md`) against the directory containing the copy you read, so sibling pstack skills are found.

In Pi, skills are invoked as `/skill:<name>` commands, for example `/skill:poteto-mode` and `/skill:poteto-help`. When the pstack skill mentions `/poteto-mode`, `/poteto-help`, or another bare `/<skill>` command, use the `/skill:` spelling in prompts you give the user, and say that the skill is loaded by name when they type it.

If no installed copy exists, tell the user t3-pstack is not installed and give them the public README: https://github.com/chhoumann/t3-pstack/blob/main/README.md
