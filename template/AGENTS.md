# {{TEAM_NAME}} Team Context - Agent Entry Point

**Read `CLAUDE.md` first and treat it as the source of truth** for this repo: what it is, where
knowledge lives, the hard stops, response style, and conventions. It is client-agnostic apart
from naming Claude Code features.

This file holds only what differs for agents that are not Claude Code (Codex, Cursor, OpenCode,
Aider, and anything else that reads `AGENTS.md`). Do not restate `CLAUDE.md` here. A second
copy drifts, and the two files end up contradicting each other.

## What differs outside Claude Code

- **Skills are plain Markdown playbooks.** `CLAUDE.md` routes work through slash commands
  (`/pm-story`, `/retro`, `/health-check`, …). Without the slash-command runtime, open
  `.claude/skills/<name>/SKILL.md` and follow it directly. The hard stops still apply: the gate
  is following the skill, not typing the command.
- **Missing tools: say so, then fall back.** When a skill calls for a Claude-only plugin or an
  MCP server this client doesn't have, state the gap in one line and use the closest CLI,
  connector, or manual path. Never silently skip the step.
- **MCP config lives per client.** `.mcp.json` (Claude Code), `.cursor/mcp.json` (Cursor),
  `opencode.json` (OpenCode). They describe the same servers. If you add a server, add it to
  all three or none, and note which clients have it.
- **Searching:** use `rg` if it's available, otherwise `grep -r`.

## Why this file exists at all

`AGENTS.md` is the cross-tool convention; `CLAUDE.md` is Claude Code's. Keeping the substance
in one file and a thin delta in the other means the knowledge base is not a bet on a single
vendor. If the team switches tools, the content survives and only this file changes.
