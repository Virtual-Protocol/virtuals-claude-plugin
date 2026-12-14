# virtuals-claude-plugin

A skill that teaches an AI coding agent how to build internal apps for the Virtuals
internal app platform (Google Cloud Run). It carries the platform rules, the app
templates and a checker. It contains no workflows and no secrets, so anyone can use it.

It works with any agent that can read a skill folder: Claude Code, Cursor, or another
agent. Use it by copying the skill folder into your agent, or by pasting its files into
your agent's chat.

## Get the skill

The skill is the folder [`plugin/skills/internal-app/`](plugin/skills/internal-app). It
contains `SKILL.md` (the guide), `templates/` (the files an app needs) and `scripts/check.mjs`
(the checker).

**Claude Code:** the plugin installs it and keeps it up to date:

```bash
claude plugin marketplace add Virtual-Protocol/virtuals-claude-plugin
claude plugin install virtuals-platform@virtuals
```

**Cursor or any other agent:** download the folder and put it where your agent looks for
skills, for example `~/.cursor/skills/internal-app/` or the project's `.cursor/skills/`
folder. Or ask the agent to read this repo:

> Read the skill in https://github.com/Virtual-Protocol/virtuals-claude-plugin/tree/main/plugin/skills/internal-app and follow it to build my app.

Start from `SKILL.md`. Wherever it mentions `templates/` or `scripts/check.mjs`, use the
files in the same folder.

Hosting and deploying apps uses the platform team's tools, which are not in this repo.
