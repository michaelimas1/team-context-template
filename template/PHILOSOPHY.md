# Team Context Philosophy

Guidelines for contributing to and maintaining this repo. For the full pitch and background, see the [project README](https://github.com/michaelimas1/team-context-template).

## Principles

### 1. Pointers, Not Copies

Never copy system code, live data, or API responses into this repo. Only provide pointers - repo paths, dashboard URLs, API endpoints, Slack channel IDs. This way:
- The AI always fetches the real-time source of truth
- The repo doesn't go stale when code changes
- There's no drift between "what the docs say" and "what the code does"

### 2. Let the AI Interview You

Don't sit down and try to write a skill document from scratch. That's the old way. Instead:
- Tell Claude you want to teach it a new process
- Let it ask you questions to extract the information
- Review what it produces and correct it
- The result is better than what you'd write manually because it's structured for AI consumption

### 3. Force the AI to Update Itself

Make it a team habit: at the end of every successful novel workflow, tell Claude to capture what it learned. It opens a PR. This is non-negotiable - if the learning stays in one person's head (or worse, in memory), the team doesn't benefit.

### 4. Treat the AI as a UI

Every time you find yourself clicking through a web interface - monday.com boards, Salesforce, dashboards, admin panels, Slack - ask: "Can I turn this into a skill?" If the answer is yes, do it. The skill becomes a faster, more consistent interface than the GUI.

### 5. Keep It Clean

A messy team context is worse than none - it causes hallucinations and wrong answers with high confidence. Maintenance rules:

- **RALPH lifecycle:** Review, Audit, Learn, Prune, Handoff (see `QUICKSTART.md` for details)
- **Schema compliance:** System docs follow templates (see `systems/README.md`). Don't let stubs accumulate.
- **Run `/health-check` periodically** to find stale docs, unfilled TODOs, and template drift
- **Kill dead skills** rather than leaving them to pollute routing

### 6. Route by Memory Type

The repo mirrors an agent's memory, and the split is what keeps it from accreting orphans:

| Type | What it is | Where it lives | How it ages |
|------|-----------|----------------|-------------|
| **Semantic** | Durable facts: system behavior, API quirks, failure modes, people, board IDs | `systems/**`, `references/**` | Gets *corrected* when reality changes |
| **Procedural** | How we act: repeatable workflows | `.claude/skills/**` | Gets *revised* when the workflow changes |
| **Episodic** | What happened at a point in time: designs, decisions, retros, weekly logs | `docs/**` | Gets *superseded*, never rewritten |
| **In-flight** | Work currently being done | The tracking board, not a file | Closed and forgotten |
| **Personal** | One user's style or preference | Memory | Irrelevant to everyone else |

The distinction that saves the most pain is semantic versus episodic. A system doc that says
"as of March we plan to migrate" is worse than no doc: it reads as current and sends the next
reader down a dead path. The plan belongs in `docs/designs/`; the system doc says only what is
true now. When the migration ships, the design doc gets marked as-built and the system doc gets
corrected. Neither pretends to be the other.

## Anti-Patterns

| Don't | Why | Do Instead |
|-------|-----|------------|
| Write massive docs upfront | No immediate ROI, goes stale fast | Build incrementally through the flywheel |
| Copy code or data into the repo | Drifts from source, creates false confidence | Use pointers - repo paths, URLs, IDs |
| Save system knowledge to memory | Only one person benefits, can't be reviewed | Commit to the repo via PR |
| Let skills rot | Stale skills cause wrong actions with high confidence | Run `/health-check`, prune quarterly |
| Skip the retro | Breaks the flywheel, knowledge stays tribal | Always capture learnings after novel workflows |
| Overload CLAUDE.md | Wastes context window on every task | Put details in subsystem files |
| Put a catalog in CLAUDE.md (a table that grows as the repo grows: systems, skills, plugins) | Every new member means editing CLAUDE.md, and it costs every session forever | Put the catalog in the folder's `index.md`; leave one routing rule in CLAUDE.md keyed on the task or symptom, not one row per member |
| Two skills claiming the same trigger phrase | Routing becomes a coin flip, and the loser looks broken | Merge them, or narrow one description until the phrases are disjoint |
| Track in-flight work as a file | Status snapshots rot in two weeks and read as current | Track on the board; the repo holds stable architecture and pointers |

**The test for the catalog anti-pattern:** would adding the next system, skill, or plugin mean
editing `CLAUDE.md`? Then it is a catalog, not a routing rule. Routing rules are fixed-size;
catalogs are not. CI enforces the resulting line budget.

## How Agents Navigate This Repo Efficiently

With a repo full of system docs, references, and skills, how does the AI avoid loading everything at once and overwhelming its context window?

The answer is **progressive disclosure** - give the AI a map, not a library.

```
1. CLAUDE.md (always loaded)
   - Tells Claude what this repo is and how it's structured
   - Routes to the right index.md; holds no catalogs of its own

2. index.md (one small read, on demand)
   - The catalog for one folder: a link plus a one-line summary per file
   - Lets the agent pick the one file it needs without reading the folder

3. Targeted files (loaded on demand)
   - "Check the analytics dashboard" -> Claude reads systems/owned/analytics.md
   - "Create a task" -> skill triggers, loads its SKILL.md

4. Deep knowledge (loaded within skills)
   - SKILL.md says "for this system, read knowledge/system-specific.md"
   - Only loaded when the specific context is needed
```

The result: Claude gets exactly the context it needs for each task, nothing more.

## What Belongs Where

| Content type | Location | Example |
|-------------|----------|---------|
| How the repo works, team identity | `CLAUDE.md` | Team name, Slack channel, board IDs |
| Non-Claude client deltas only | `AGENTS.md`, `.cursor/rules/` | "Skills are plain Markdown here" |
| System architecture, entry points | `systems/owned/*.md` | Service architecture, dashboard structure |
| Systems we depend on | `systems/reference/*.md` | Shared platforms, upstream dependencies |
| Stable lookup data | `references/*.md` | Slack channel IDs, monday.com column keys |
| The catalog of any content folder | That folder's `index.md` | One line per file, split Core / Optional |
| Repeatable workflows | `.claude/skills/*/SKILL.md` | Sprint review, board processing |
| Heavy reference within a skill | `.claude/skills/*/knowledge/*.md` | System-specific queries or configs |
| Designs, decisions, retros, weekly logs | `docs/**` | "Why we chose X over Y, March 2026" |
| Code-level conventions | That code's repo `CLAUDE.md` | TypeScript patterns, SQL conventions |
| User preferences | Memory | "I prefer ASCII diagrams" |
