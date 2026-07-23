# Skills

This repository is the canonical, version-controlled collection of personal agent skills.

This repository is exposed to both runtimes through symlinks:

- OpenCode/Codex: `~/.agents/skills` → [`skills/`](skills/)
- Claude Code: `~/.claude/skills` → [`skills/`](skills/)

Skills added here are therefore available to both runtimes automatically.

## Adding a skill

Add a skill directory under `skills/` with its `SKILL.md`, then commit the change.
