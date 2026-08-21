# Team Context

> A Git repo that teaches your AI coding agent about your team, so every session starts with a teammate instead of a stranger.

[**Quickstart**](#quickstart) · [**What you get**](#what-your-team-gets) · [**Any tool, not just Claude**](#any-tool-not-just-claude) · [**Staying current**](#staying-current) · [**FAQ**](#faq) · [**Adoption guide**](template/QUICKSTART.md)

## Why AI assistants fail at real work

AI models are already capable enough to run your sprint review, debug your alerts, prepare your QBR, or onboard a new hire. Most teams still use them for small, isolated tasks. Why?

> **Because the bottleneck was never intelligence. It's context.**

Every session starts as a blank slate. Ask your agent to do something real for your team and watch it stumble on the basics:

- What's the business objective of the project your team is working on?
- Which board tracks your roadmap?
- Who owns the analytics pipeline?
- Which Slack channel handles escalations?

These aren't hard questions. Any teammate could answer them in seconds. Your agent can't, so before you can ask it to do anything meaningful, **you have to teach it your entire world. Every. Single. Session.**

This repo takes a different approach: instead of documentation written *for humans* that AI happens to read, it's a knowledge base designed *for AI consumption* from the start. And it updates itself through use.

---

## The flywheel

The obvious way to give an agent context is documentation. We all know what happens to docs: they go stale in months, nobody maintains them, and they become a source of fiction.

Team Context solves this with one key insight: **the documentation updates itself through use.**

```
    🆕  New task (never done before)
    │
    ▼
    🧑‍💻  You guide the agent through it,
    │   explaining where things live, correcting mistakes
    │
    ▼
    ✅  Task completed successfully
    │
    ▼
    📝  The agent captures what it learned,
    │   updates the relevant doc or skill, opens a PR
    │
    ▼
    ⚡  Next time anyone does this task,
    │   the agent executes it in seconds
    │
    └────► 🔁
```

The repo doesn't need a maintenance hero because doing real work *is* the maintenance. Over time, effort drops and capability compounds.

> **The key habit:** after any novel workflow, run `/retro`. The agent commits the knowledge so the whole team benefits. Skip this step and the flywheel stops.

**The honest caveat:** this habit is the single point of failure in the whole design. People forget, especially at the end of a long task when they just want to be done. If adoption stalls, this is almost always why. See [making the flywheel stick](#making-the-flywheel-stick).

---

## What your team gets

| Skill | What it does |
|-------|-------------|
| 👋 `/team-intro` | Team and project overview built from the repo's own data. Good for onboarding. |
| ☀️ `/good-morning` | Daily standup: sprint tasks, Slack highlights, what needs attention. Just say "good morning." |
| 📋 `/pm-story` | A structured task with a real story: Why, What, Done When. |
| 🔄 `/retro` | Captures learnings and commits them back. This is the flywheel in action. Say "interview me" and it runs the other way, interviewing you to fill gaps it already knows about. |
| 🩺 `/health-check` | Finds stale docs, dead pointers, catalog drift, and context bloat before they cause wrong answers. |
| ✂️ `/unslop` | Strips AI tells from anything the team publishes. |
| ⬆️ `/upgrade-template` | Pulls improvements from this template into your repo without clobbering your content. |
| 📇 `/list-skills` | Reads the skills directory live and shows what's available. |

Plus a `/setup` wizard that fills in your team's details and then offers to delete itself.

These are a starting point. The skills your team writes for its own workflows are where the real value shows up, and the template is designed to make that the path of least resistance.

---

## Quickstart

```bash
cd your-repo
npx degit michaelimas1/team-context-template/template .
git add -A && git commit -m "init: team context from template"
claude
```

Then say **"set up my team context."** The wizard asks for your team name, Slack channel, board IDs, and a few other details, then fills in every placeholder. About five minutes.

When it's done, say **"good morning"** for your first daily brief.

> **Requirements:** [Claude Code](https://claude.ai/code) (or any agent that reads `AGENTS.md`), [Node.js](https://nodejs.org) for `npx`.

Name the repo `{team-slug}-context` (`growth-context`, `platform-infra-context`). Skills in other teams' repos assume that convention when they go looking for a neighbouring team's docs.

See [`QUICKSTART.md`](template/QUICKSTART.md) for the full adoption playbook: first 30 minutes, first week, first month, decision trees, and a migration guide for existing Confluence or Notion docs.

---

## What's in the repo

```
CLAUDE.md              always loaded: the routing rules, hard stops, and team identity
AGENTS.md              the same repo, for agents that aren't Claude Code
references/            stable lookup data (IDs, contacts, board configs)
systems/               architecture docs for systems you own or depend on
docs/                  point-in-time docs: designs, decisions, retros, weekly logs
.claude/skills/        workflows triggered by natural language
.github/workflows/     CI that keeps the above honest
```

Every content folder carries an `index.md`: one line per file, split into Core and Optional. The agent reads the index, then opens the single file it needs. `CLAUDE.md` holds no catalogs at all, which is what keeps it a fixed size as the repo grows.

Say "debug the analytics dashboard" and it reads that one system doc. Say "good morning" and it checks your board. Nothing else gets loaded.

---

## Where knowledge goes

The repo mirrors an agent's memory, and routing by type is what keeps it from turning into a junk drawer:

| Type | What it is | Where it goes | How it ages |
|------|-----------|---------------|-------------|
| **Semantic** | Durable facts: system behavior, API quirks, failure modes, people, board IDs | `systems/`, `references/` | Corrected when reality changes |
| **Procedural** | How you act: repeatable workflows | `.claude/skills/` | Revised when the workflow changes |
| **Episodic** | What happened once: designs, decisions, retros | `docs/` | Superseded, never rewritten |
| **In-flight** | Work happening right now | Your tracking board, not a file | Closed and forgotten |
| **Personal** | One person's style or preference | Agent memory | Irrelevant to everyone else |

The split that saves the most pain is semantic versus episodic. A system doc that says "as of March we plan to migrate" is worse than no doc at all: it reads as current and sends the next reader down a dead path. The plan belongs in `docs/designs/`. The system doc says only what is true now.

---

## Any tool, not just Claude

A team context is structured files in a Git repo, so it isn't a bet on one vendor. The template ships adapters rather than just claiming portability:

| File | Used by |
|------|---------|
| `CLAUDE.md` | Claude Code. The full description of how the repo behaves. |
| `AGENTS.md` | Codex, Cursor, Aider, OpenCode, and anything else following the `AGENTS.md` convention. |
| `.cursor/rules/team-context.mdc` | Cursor, always applied. |
| `opencode.json` | OpenCode, including MCP server config. |
| `.mcp.json`, `.cursor/mcp.json` | The same MCP servers, in each client's format. |

`CLAUDE.md` holds the substance. Every other entry point holds **only the delta** and points back to it. That rule matters more than it looks: the fastest way to end up with an agent that contradicts itself is two files that both try to be the source of truth.

Skills are Claude Code's format, but a `SKILL.md` is just Markdown with frontmatter. Other agents are told, in `AGENTS.md`, to open the file and follow it directly.

---

## Staying current

`degit` copies files and drops the git history, which means your repo has no link back to this one. Improvements here would never reach you.

`/upgrade-template` fixes that. It clones upstream, diffs against your repo, and sorts the result into three buckets: new files, changed files you never touched, and changed files you did. It applies the first two on your approval and never silently overwrites anything holding your team's knowledge. `/setup` pins the upstream commit in `.template-version` so later runs can tell what's actually new.

Run it every few months, or when you hear the template got something you want.

---

## CI keeps it honest

This is the part a wiki can't do. `.github/workflows/team-context-lint.yml` fails a PR that:

- adds a doc without listing it in its folder's `index.md` (a file the agent never opens may as well not exist)
- leaves a dead pointer in `CLAUDE.md`, `AGENTS.md`, or any `index.md`
- pushes `CLAUDE.md` past its line budget, since it loads on every session forever
- ships a skill whose frontmatter `name` doesn't match its directory, so it silently never routes
- ships two skills claiming the same trigger phrase, which makes routing a coin flip
- leaves an unfilled `{{PLACEHOLDER}}`

Plus a pre-commit hook that blocks secrets (gitleaks if installed, pattern matching if not). It needs one command per clone to activate, and `/setup` runs it for you:

```bash
git config core.hooksPath .githooks
```

Staleness that CI can't see is `/health-check`'s job: review dates, template drift, unfilled TODOs, oversized skills, contradictory directives, and skills nobody has touched in six months.

---

## Principles

The flywheel only works if the repo stays trustworthy. These are what stop it becoming another stale wiki:

| Principle | Why it matters |
|-----------|----------------|
| **Pointers, not copies** | Link to dashboards, repos, and board IDs. Never duplicate live data. The agent fetches the source of truth, so the repo can't contradict it. |
| **Let the AI interview you** | Don't write docs from scratch. Tell the agent what you want to teach it and let it ask. The result is structured for AI, not for a human skimming a wiki. |
| **Treat the AI as a UI** | Every time you click through a board, a CRM, or a dashboard, ask: can this be a skill? The skill is faster than the GUI and it's the same every time. |
| **One list, in one place** | A catalog duplicated in two files drifts within a month, and then the agent has two answers to the same question. |
| **Keep it clean** | A messy team context causes confident wrong answers, which is worse than no context. Run `/health-check`. Kill dead skills instead of letting them rot. |

---

## Anti-patterns

| Don't | Why | Do instead |
|-------|-----|------------|
| Write massive docs upfront | No immediate ROI, goes stale fast | Build incrementally through the flywheel |
| Copy code or data into the repo | Drifts from source, creates false confidence | Use pointers: repo paths, URLs, IDs |
| Save system knowledge to agent memory | Only one person benefits, can't be reviewed | Commit to the repo via PR |
| Put a growing list in `CLAUDE.md` | Costs every session forever, and grows without limit | Put the catalog in an `index.md`, leave a routing rule behind |
| Track in-flight work as a file | Status snapshots rot in two weeks and still read as current | Track on the board, link from the system doc |
| Let skills rot | Stale skills cause wrong actions with high confidence | Run `/health-check`, prune quarterly |
| Skip the retro | Breaks the flywheel, knowledge stays tribal | Capture after every novel workflow |

---

## Making the flywheel stick

The `/retro` habit is where adoption usually dies, so treat it as a process problem rather than a discipline problem:

- **Put it on someone.** Rotate a "context gardener" weekly. Their only job is noticing what the team learned and making sure it landed.
- **Attach it to something that already happens.** A standing five minutes at the end of sprint retro beats an intention to do it in the moment.
- **Let the agent nag.** `CLAUDE.md` already instructs it to suggest `/retro` after a novel workflow. Take it up on that.
- **Measure the leading indicator.** Count PRs into the context repo per week. If it's zero for a fortnight, the flywheel has stopped, whatever else the team says.

If you want to go further, hooks can watch a session and surface capture-worthy moments at the *start* of the next one, when attention is fresh and nobody is trying to finish something. That mechanism exists (Anthropic's [auto-dream](https://claudefa.st/blog/guide/mechanics/auto-dream) is the reference implementation) and it's the most promising fix for the forgetting problem, but it isn't in this template yet.

---

## Works for every team

This isn't limited to engineering. Any team with a tracking board and a Slack channel can use a team context.

| Team type | Example "systems" you'd document |
|-----------|--------------------------------|
| Engineering | API services, CI/CD pipeline, data infrastructure |
| Data / BI | dbt project, warehouse schemas, data pipelines |
| Sales | CRM pipeline, deal stages, quoting tool |
| Marketing | Campaign tooling, content CMS, audience segments |
| HR | HRIS, recruiting pipeline, onboarding workflow |
| Finance | ERP, forecasting models, expense system |

The setup wizard adapts its questions to your team type, and skips the GitHub and PagerDuty questions for teams that don't need them.

---

## When not to use this

- **You're one person.** Agent memory is simpler and you don't need PR review on your own notes.
- **Your team has no repeated workflows.** The flywheel needs something to spin on. If every task is genuinely novel, there's nothing to capture.
- **Nobody will own it for the first two weeks.** Without a champion this becomes an empty repo with a nice README, which is worse than not starting.

---

## Before you push

The repo holds Slack IDs, board IDs, emails, escalation paths, and system architecture. That's internal information, so **make the repo private unless you've deliberately decided otherwise.**

Even in a private repo: no tokens, no keys, no credentials, no customer data, and no copied production records. The pre-commit hook is a backstop for mistakes, not a license to try. Secrets in git history are effectively permanent.

---

## Tips

### A shell alias for instant access

```bash
# ~/.zshrc
alias yalla="cd ~/code/my-team-context && claude"
```

Pick a name that feels natural, point it at your repo, and you're one word from a fully contextual session. Run `source ~/.zshrc` or open a new terminal afterwards.

If you add `--dangerously-skip-permissions`, understand what you're turning off first: the agent will no longer ask before mutating boards, sending Slack messages, or pushing. That's a reasonable trade in a repo with no code and good hard stops, and a bad one if you keep other work in the same session.

---

## FAQ

### Why do I need this if agents have memory?

Memory is siloed to one person. It can't be reviewed in a PR, audited for accuracy, corrected by a teammate who knows better, or read by the new hire on day one.

Use memory for personal preferences ("I prefer ASCII diagrams"). Use the repo for everything the team should know. The template enforces this split rather than suggesting it: `CLAUDE.md` tells the agent that team knowledge in memory is a bug.

### What if my team uses Cursor, or switches tools next year?

See [Any tool, not just Claude](#any-tool-not-just-claude). The adapters ship with the template. System docs, reference data, and `docs/` are plain Markdown and survive any tool change. Skills are Markdown too, so porting them is a formatting job, not a rewrite.

### How does the agent avoid loading everything at once?

Progressive disclosure, in four tiers:

1. **`CLAUDE.md`** is always loaded. It routes; it holds no catalogs.
2. **`index.md`** is one small read that names the right file in a folder.
3. **The file itself** loads on demand: "check the analytics dashboard" opens one system doc.
4. **Skill `knowledge/` files** load only inside the skill that needs them.

CI enforces the line budget that makes tier 1 work, because this is exactly the discipline that erodes first.

### Won't this go stale like every other wiki?

Partly, yes, and that's why `/health-check` exists and why review dates are checked. The difference is where the maintenance comes from. A wiki needs someone to decide to update it. Here the update is a byproduct of doing the work, and CI catches the structural decay that humans never notice.

Being honest about the failure mode: if the team stops running `/retro`, this becomes a wiki with better linting. The [flywheel section](#making-the-flywheel-stick) is about preventing that.

### How big should this get?

Smaller than you think. Most candidates for inclusion should be rejected. Every line has to be a better answer than going back to the source, and if the board, the code, or a teammate is more current, the source wins. The repo's job is stable architecture and pointers, not live tracking.

---

## Learn more

- [`QUICKSTART.md`](template/QUICKSTART.md) - adoption playbook: decision trees, common pitfalls, migration guide
- [`PHILOSOPHY.md`](template/PHILOSOPHY.md) - why it's built this way and the principles that keep it healthy
- [`CONTRIBUTING.md`](template/CONTRIBUTING.md) - hook setup and what CI will reject

## License

MIT. See [LICENSE](LICENSE). The `unslop` skill is adapted from [cursor/plugins](https://github.com/cursor/plugins) (MIT).
