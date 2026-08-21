---
name: health-check
description: Check team-context health - stale docs, missing fields, catalog drift, dead pointers, and context bloat. Trigger on "health check", "check repo health", "stale docs", "team context health", "are our docs up to date", "what needs updating", "doc hygiene", "review system docs". Good to run during sprint retros or after major infrastructure changes.
---

# Team Context Health Check

Scans the team context for staleness, template drift, missing content, and context bloat.
Reports what needs attention so the team can keep the knowledge base accurate.

This skill is the **single scanner**. `/retro` in mine-me mode consumes its output as a gap
list. If gap detection needs improving, improve it here rather than adding a second scanner.

## What to check

### 1. System doc staleness

Read all files in `systems/owned/` and `systems/reference/`. For each:

1. Look for `<!-- last-reviewed: YYYY-MM-DD -->` on the first line.
2. If missing: flag as **missing review date**.
3. If present: calculate days since. Flag as **stale** if older than 90 days.

Use `date +%F` for today rather than assuming it.

```
System Doc Health:

| System | Last Reviewed | Status |
|--------|--------------|--------|
| pipeline.md | 2026-08-01 | OK (20 days ago) |
| billing.md  | 2025-12-15 | STALE (249 days ago) |
| legacy.md   | (missing)  | NO DATE |
```

### 2. TODO / placeholder scan

Search `systems/`, `references/`, and `docs/` for `<!-- TODO`, `TBD`, `FIXME`, unfilled
`{{PLACEHOLDER}}` values, and empty sections (a header followed immediately by another header
or by end of file). Flag each with file path and line number.

### 3. Template compliance

For each system doc, check which template it should follow (see `systems/README.md`):

- Pointers section says "Investment: Maintain Only" → light template
- Otherwise → full template

**Full template:** Overview, How Claude Works With This, Repos / Data Sources, Architecture,
Key Entry Points, Known Issues / Failure Modes, Related Systems, Pointers
**Light template:** Overview, How Claude Works With This, What the Team Owns, What the Team
Does NOT Own, When It Breaks, Related Systems, Pointers

Flag missing sections.

### 4. Reference data freshness and roster integrity

- `references/monday_boards.md`: flag if its "last verified" date is over 90 days old.
- `references/team.md`: every member has a non-empty Slack ID and GitHub login.
- `references/slack.md` still points to `team.md` for the roster rather than duplicating it.

### 5. Catalog and pointer integrity

Every content folder is catalogued by an `index.md`. Drift here is silent and expensive: a
file that isn't listed is a file the agent never opens, so it may as well not exist.

```bash
# Catalog parity: every doc is listed in its folder's index.md
for dir in systems/owned systems/reference references docs; do
  idx="$dir/index.md"
  [ -f "$idx" ] || { echo "MISSING CATALOG: $idx"; continue; }
  for f in "$dir"/*.md; do
    [ -f "$f" ] || continue
    b=$(basename "$f")
    case "$b" in index.md|README.md|_example-*) continue;; esac
    grep -qF "($b)" "$idx" || echo "NOT LISTED: $f"
  done
done

# Dead pointers: catalog links and CLAUDE.md/AGENTS.md paths resolve
for idx in systems/owned/index.md systems/reference/index.md references/index.md docs/index.md; do
  [ -f "$idx" ] || continue
  d=$(dirname "$idx")
  grep -oE '\]\([a-zA-Z0-9/_.-]+\)' "$idx" | sed -E 's/^\]\(//; s/\)$//' \
    | while read -r rel; do [ -e "$d/$rel" ] || echo "DEAD LINK ($idx): $rel"; done
done
for f in CLAUDE.md AGENTS.md; do
  [ -f "$f" ] || continue
  grep -oE '(systems|references|docs)/[a-zA-Z0-9/_.-]+\.md' "$f" | sort -u \
    | while read -r p; do [ -f "$p" ] || echo "DEAD POINTER ($f): $p"; done
done
```

CI runs the same checks (`.github/workflows/team-context-lint.yml`), so anything found here
would have failed a PR anyway. Running it locally just finds it sooner.

### 6. Context bloat

Context is reused across every session, so its cost compounds. A 300-line `CLAUDE.md` is not a
one-time cost, it is a tax on every task the team ever runs.

- **`CLAUDE.md` over ~130 lines.** Anything visible from the filesystem, restated from an
  `index.md`, or restated from a skill `description` is dead weight. Skill descriptions are
  already in context, so a task-routing table that duplicates them earns nothing. Spend the
  tokens on gotchas instead.
- **A list in `CLAUDE.md` that grows as the repo grows.** The test: would adding the next
  system, plugin, or skill mean editing `CLAUDE.md`? Then it is a catalog, not a routing rule.
  Move it to an `index.md` and leave one row behind that routes on the *symptom* rather than
  enumerating the members. Routing rules are fixed-size; catalogs are not.
- **A second copy of `CLAUDE.md`.** `AGENTS.md`, `.cursor/rules/`, and any other client entry
  point must hold only the delta. Full restatements drift into contradictions.
- **Monolithic skills.** A `SKILL.md` over ~250 lines usually hides a reference section that
  loads on every trigger but is needed on few. Split it into `references/<topic>.md` and link.
  Query cookbooks, field references, and template galleries are the usual offenders.
- **Conflicting directives.** Grep for rules that contradict across `CLAUDE.md`, `AGENTS.md`,
  `.cursor/rules/`, and skills. Two rules pulling opposite ways cost more than either buys.
- **Overlapping trigger phrases.** Two skills claiming the same phrase makes routing a coin
  flip. Extract the quoted trigger phrases from every skill `description` and flag duplicates.

```bash
wc -l CLAUDE.md AGENTS.md
find .claude/skills -name 'SKILL.md' | xargs wc -l | sort -rn | awk '$1 > 250'
```

### 7. Dead skills

A skill nobody has triggered in a quarter is either undiscoverable or unwanted, and either way
it costs context on every session. List skills whose files haven't changed in 180 days:

```bash
for f in .claude/skills/*/SKILL.md; do
  echo "$(git log -1 --format=%as -- "$f") $f"
done | sort
```

Present these as candidates for pruning, not as failures. The team decides.

## Output format

Group findings by severity:

```
## Team Context Health Report

### Needs immediate attention
- [critical: dead pointers, catalog drift, missing dates on Critical systems, conflicting directives]

### Should fix soon
- [stale docs, minor template drift, context bloat]

### Looking good
- [count of healthy docs, compliant templates]

### Summary
X system docs checked, Y healthy, Z need attention.
CLAUDE.md: N lines (budget ~130). Largest skill: <name> at M lines.
```

## After the check

Suggest specific next steps, then stop:

- Stale docs: "Want me to open each one so you can review and update the `last-reviewed` date?"
- TODOs: "Want me to try filling these in, or should we create tasks for them?"
- Gaps in knowledge: "Want to run `/retro` in mine-me mode and fill these by interview?"

**Don't auto-fix anything.** Present findings and let the user decide. A health check that
silently rewrites docs is a health check nobody trusts to run.
