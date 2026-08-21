---
name: team-intro
description: Use this skill when the user asks what you know about them, the team, their projects, or their systems, especially in an onboarding framing like "tell me about the team", "onboard me", "what do you know about us", "who's on the team", "what systems do we own", "what can you do for me", or any variant of "what do you know about me and the team". Also trigger when a new person is being onboarded or when the user asks for a team or project overview.
---

# Team Intro

Build a team overview from the repo, not from memory.

## Sources

Read these in parallel:

1. `CLAUDE.md` - team identity, hard stops, conventions, where the work happens
2. `systems/owned/index.md` and `systems/reference/index.md` - the systems landscape
3. `references/team.md` - full roster with Slack IDs, GitHub logins, emails
4. `references/slack.md` - channel directory
5. `PHILOSOPHY.md` - how the team context works and why

Read the two `index.md` catalogs, not every system doc behind them. The catalogs carry a
one-line summary per system, which is the right altitude for an overview. Open an individual
system doc only if the user asks about that system specifically.

Skill descriptions are already in your context, so describe what the team can do from those
rather than reading each `SKILL.md`.

## What to cover

- Who the team is and what they own
- The systems landscape, owned versus depended-on
- The conventions and hard stops that would trip up a newcomer
- What you can do for them, grouped by category rather than listed one by one
- How to get started: `PHILOSOPHY.md` first, then system docs as the work demands them

## Rules

- **Do not recall memories.** Build the overview entirely from the repo files above. Memory is
  one person's view; this repo is the team's.
- **Say what's missing.** If the roster has gaps, the systems catalog is empty, or a doc is
  clearly a stub, name it. A confident overview built on three files and a placeholder is how a
  new hire learns something false on day one. Then suggest `/health-check`.
