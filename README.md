# pi-codex-mimic

A Pi package that mimics Codex CLI's `/goal`, `/side` / `/btw`, and `/skill:poteto-help`.

## Commands

- `/goal` — show the current goal, or set one with `/goal <objective>`. Manage it with `/goal edit`, `/goal pause`, `/goal resume`, and `/goal clear`. While a goal is active, Pi keeps working across turns and exposes `get_goal`, `create_goal`, and `update_goal` tools to the model.
- `/side [prompt]` — open a side conversation in the terminal UI, even while the main chat is live or background subagents are running. The inherited history is reference only and the side conversation has read-only tools; the main transcript and running work are left untouched. Type in the side conversation, or send `/side`/`/btw` there to return; Esc also returns. Outside the terminal UI, an idle session still forks into a side session.
- `/btw [prompt]` — alias for `/side`.
- `/skill:poteto-help` — loads the pstack help skill from the installed t3-pstack plugin.

## Install

```sh
pi install /home/xavier/Projects/pi-codex-mimic
```

Then run `/reload` in Pi or start a new session.
