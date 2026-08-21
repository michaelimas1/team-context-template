---
name: upgrade-template
description: Pull improvements from the upstream team-context template into this repo without clobbering the team's own content. Trigger on "upgrade template", "update the template", "pull template changes", "is the template out of date", "sync with upstream template", "what's new in the template".
---

# Upgrade from the upstream template

This repo was created from a template with `degit`, which copies files and drops the git
history. That means there is no automatic upgrade path: improvements to the template's skills,
CI, and scaffolding do not reach this repo on their own, and most teams never find out they
exist.

This skill closes that gap by diffing against upstream and porting only what the team wants.

**The core rule: upstream owns the scaffolding, the team owns the content.** Never overwrite a
file that holds team knowledge.

| Upstream owns (safe to take) | The team owns (never overwrite) |
|---|---|
| `.claude/skills/*/SKILL.md` for skills the team hasn't edited | Any skill the team wrote or modified |
| `.github/workflows/`, `.githooks/`, `.gitleaksignore` | `CLAUDE.md`, `AGENTS.md` (filled with real team data) |
| `systems/README.md` (the doc templates) | `systems/owned/**`, `systems/reference/**`, `docs/**` |
| `PHILOSOPHY.md`, `QUICKSTART.md` | `references/**` (roster, board IDs, channels) |
| `.cursor/rules/`, `opencode.json`, `.mcp.json` structure | The MCP servers the team actually added |

## Step 1: Fetch upstream

```bash
UPSTREAM_DIR=$(mktemp -d)
git clone --quiet --depth 1 https://github.com/michaelimas1/team-context-template.git "$UPSTREAM_DIR"
echo "$UPSTREAM_DIR"
```

Record the upstream commit so the team can see what they're on:

```bash
git -C "$UPSTREAM_DIR" log -1 --format='%h %ad %s' --date=short
```

If `.template-version` exists at this repo's root, read it. That is the upstream commit this
repo last synced to, and it tells you which upstream changes are actually new.

## Step 2: Diff

Compare this repo against `$UPSTREAM_DIR/template/`. Ignore files the team owns.

```bash
diff -rq --exclude='.git' \
  "$UPSTREAM_DIR/template" . 2>/dev/null \
  | grep -vE 'systems/(owned|reference)/|references/|docs/|CLAUDE.md|AGENTS.md|\.mcp\.json|settings\.local\.json'
```

Sort what comes back into three buckets:

1. **New upstream files** (only in upstream): new skills, new CI checks, new scaffolding.
2. **Changed shared files** (in both, differing): upstream improved something the team also
   may have touched. Read both versions before deciding.
3. **Files only here**: the team's own work. Leave them alone, and say nothing about them.

For bucket 2, check whether the team actually modified the file, or whether it is untouched
template scaffolding:

```bash
git log --oneline -- <file> | head -5
```

A file with no commits after the initial import is untouched. Taking upstream's version is
safe. A file the team edited needs a real merge decision, so present it in Step 3.

## Step 3: Present, don't apply

Show the user a table before changing anything:

```
Upstream template is N commits ahead (last synced: <commit or "unknown">).

New:
  + .claude/skills/<name>/SKILL.md   <one line on what it does>
  + .github/workflows/<check>.yml    <what it enforces>

Changed (you haven't touched these - safe to take):
  ~ PHILOSOPHY.md                    <what changed, in one line>

Changed (you modified these - needs your call):
  ! .claude/skills/health-check/SKILL.md
      upstream added: <summary>
      you added:      <summary>
```

Use `AskUserQuestion` to let the user pick which buckets to apply. Default to taking bucket 1
and the safe half of bucket 2, and to skipping anything the team modified.

**Never apply a change to a file the team edited without showing both versions first.**

## Step 4: Apply

For each accepted change:

1. Copy the upstream file into place, or hand-merge the accepted hunks for modified files.
2. If a new skill arrives, check whether it duplicates one the team already wrote. Two skills
   answering the same trigger phrase is worse than either alone, because routing becomes a coin
   flip. If they overlap, merge them and keep one.
3. Re-run `/health-check` to catch anything the upgrade broke (dead pointers, catalog drift).

Record the new sync point:

```bash
git -C "$UPSTREAM_DIR" rev-parse HEAD > .template-version
```

Commit the upgrade on its own branch, separate from any content work, so the diff stays
reviewable:

```bash
git checkout -b chore/template-upgrade
git add -A && git commit -m "chore: upgrade from upstream team-context template"
```

## Step 5: Clean up

```bash
rm -rf "$UPSTREAM_DIR"
```

Tell the user what landed, what was skipped, and why. If anything in bucket 3 suggests the team
built something upstream should have, say so: that is a candidate to contribute back.

## When this fails

- **No network or the clone fails.** Say so and stop. Do not guess at what upstream contains.
- **The diff is enormous.** The repo has drifted far from the template, which is normal after a
  year. Don't try to reconcile everything. Offer the two or three highest-value items (usually
  CI checks and new generic skills) and leave the rest.
- **The team never wants upstream changes.** That's a legitimate choice. Write it in
  `CLAUDE.md` so the next person doesn't rerun this.
