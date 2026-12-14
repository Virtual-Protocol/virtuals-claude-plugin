# virtuals-claude-plugin

A Claude Code plugin that teaches Claude how to build internal apps for the
Virtuals internal app platform (Google Cloud Run). It carries the platform rules,
the app templates and a checker. It contains no workflows and no secrets.

## Install

```bash
claude plugin marketplace add Virtual-Protocol/virtuals-claude-plugin
claude plugin install virtuals-platform@virtuals
```

For a whole organization, add this to Claude Code managed settings:

```json
{
  "extraKnownMarketplaces": {
    "virtuals": {
      "source": { "source": "github", "repo": "Virtual-Protocol/virtuals-claude-plugin" },
      "autoUpdate": true
    }
  },
  "enabledPlugins": { "virtuals-platform@virtuals": true }
}
```

The guide is in [`plugin/skills/internal-app/SKILL.md`](plugin/skills/internal-app/SKILL.md).
Hosting and deploying apps is done with the platform team's tools, which are not in this repo.
