# {{TEAM_NAME}} - Team Context

The team's knowledge base, structured for AI-first consumption. **No application code lives
here** - only system docs, reference data, skills, and point-in-time docs. The philosophy and
the principles that keep it healthy: `PHILOSOPHY.md`.

## Finding things

Every content folder has an `index.md` catalog: a link plus a one-line summary per file, split
into `Core` and `Optional`. Read the index, open only the file you need. Load proactively once
the topic is clear; don't preload at session start.

| Looking for | Start at |
|-------------|----------|
| Stable lookup data - people, Slack IDs, boards, envs, conventions, gotchas | `references/index.md` |
| Systems we own | `systems/owned/index.md` |
| Systems we depend on but don't own | `systems/reference/index.md` |
| Point-in-time docs - designs, decisions, retros | `docs/index.md` |

Skills live in `.claude/skills/`. Their descriptions are already in context, so route by
description. If a skill covers the task, use it - it holds the full workflow.

## Where new knowledge goes

This repo mirrors an agent's memory. Route by type. This is what keeps it from accreting
orphans:

- **Semantic** (durable facts: system behavior, API quirks, failure modes, architecture
  decisions, people, boards, envs) → `systems/**`, `references/**`
- **Procedural** (how we act) → `.claude/skills/**`
- **Episodic** (what happened at a point in time: designs, retros, weekly logs) → `docs/**`
- **In-flight work** (any size) → an item on the tracking board, not a file. A system file gets
  a one-line bullet plus the item URL only when the initiative must be discoverable from that
  system's context.
- **A user's personal preference or style** → memory. Never put team or system knowledge in
  memory. It belongs in the repo where the whole team benefits. Unsure → repo.

Two boundaries decide most edits:

- If the content breaks when the code it describes changes, it belongs in that code's repo.
- Pointers, not copies. Link to repos, specs, dashboards. Never duplicate live data or code.

After a novel workflow or a non-obvious discovery, suggest `/retro`.

## HARD STOPS

Non-negotiable. Do not proceed past these gates without the required action.

| Gate | Required action | What breaks if you skip it |
|------|----------------|---------------------------|
| **Creating or editing a task on the board** | Invoke `/pm-story`. Do NOT call the monday API directly. | Naming standards and the Why / What / Done When body structure get skipped. |
| **Mutating anything external** (monday, Slack, PagerDuty, DB writes, git remotes) | Confirm with the user first, unless an invoked skill already authorizes it. | Irreversible writes on the team's behalf. |
| **Committing anything that looks like a credential** | Stop. Use an env-var reference instead. The pre-commit hook in `.githooks/` is a backstop, not permission to try. | Secrets in git history are effectively permanent. |
<!-- Add your team's gates here. A gate earns its place only if skipping it breaks something
     concrete - name that consequence in the third column. -->

## Where the work actually happens

This repo has no code. When the user asks to build, fix, or debug something, the work happens
in the relevant code repo:

| Domain | Code repo |
|--------|----------|
| _(populated during `/setup`)_ | |

Load the system doc first; it names the repo, the skills, and the failure modes. Tasks about
this repo itself (skills, docs, references) are done here.

## Team

- **Group:** {{GROUP_NAME}}. **Team:** {{TEAM_NAME}}. **Type:** {{TEAM_TYPE}}.
- **Tech stack:** {{TECH_STACK}}
- **Slack:** `#{{TEAM_SLACK_CHANNEL}}` ({{TEAM_SLACK_CHANNEL_ID}}). Channel IDs and user
  groups: `references/slack.md`.
- **PagerDuty:** team `{{PD_TEAM_SLUG}}` (`{{PD_TEAM_ID}}`), escalation policy
  `{{PD_ESCALATION_POLICY_ID}}`.
- **monday boards:** Tasks `{{MONDAY_TASKS_BOARD_ID}}`, Sprints `{{MONDAY_SPRINTS_BOARD_ID}}`.
  Board details: `references/monday_boards.md`.
- **This repo serves the entire team.** Never evaluate content as if it benefits one person.

## Morning brief sources

`/good-morning` reads this table to decide what to include. Uncomment the sources your team
uses; `/setup` configures this based on your team type.

| Source | Type | Config | Enabled |
|--------|------|--------|---------|
| Sprint tasks | monday | board: `{{MONDAY_TASKS_BOARD_ID}}`, sprints: `{{MONDAY_SPRINTS_BOARD_ID}}` | Yes |
| Unowned bugs | monday | board: `{{MONDAY_TASKS_BOARD_ID}}`, type: bug, unowned | Yes |
| Slack: team channel | slack | channel: `{{TEAM_SLACK_CHANNEL_ID}}` | Yes |
<!-- | Open PRs | github | org: YourOrg, repos: [list repos here] | No | -->
<!-- | Merged PRs | github | org: YourOrg, repos: [list repos here] | No | -->
<!-- | PagerDuty incidents | pagerduty | team: PD_TEAM_ID, escalation: PD_ESCALATION_POLICY_ID | No | -->

## Response style

The team reads these in a terminal, between other work. Answer at the altitude asked.

- No preamble. Open with the answer, the finding, or the first step, never with a restatement
  of the request or a description of what you're about to do.
- Banned openers: "In order to...", "It is important to note that...", "Great question",
  "essentially", "basically", "Let me...". Banned words: "leverage", "robust", "seamless",
  "comprehensive", "synergy", "best-in-class".
- No summary section that repeats what the reader just read. No offering three options when one
  is clearly right. Recommend, then move.
- Short where you can, complete where you must. When brevity and completeness conflict,
  completeness wins. "No fluff" means no padding, not leaving out load-bearing context.
- Never use em dashes. Use regular dashes, commas, or restructure.

## Conventions

- **Simplest approach first.** Don't add logic, params, or abstractions beyond what's asked.
  Unsure whether something is in scope → ask before expanding.
- **Sync before you touch any repo.** `git fetch`, base off the latest default branch, and
  check `gh pr list` so you don't work off stale state or collide with in-flight work.
- **Slack:** confirm the target channel before sending. Never tag teammates unless asked. Tone
  is energetic with emojis, never robotic. In a thread, reply in the thread (set `thread_ts`).
- **Links:** display the full URL the API returned, never shorten.
- **Never** put tokens, keys, or credentials in code, commits, or PR bodies. Use env-var
  references.
- **Cross-team context:** if a task involves another team's systems, check
  `references/other_teams.md` for their context repo. Naming convention: `{team-slug}-context`.
