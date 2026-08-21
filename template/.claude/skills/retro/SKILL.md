---
name: retro
description: Capture learnings into a skill or system doc, either from a workflow you just completed or from a time-boxed interview when you have spare capacity. Trigger on "let's retro", "capture what we learned", "save this for next time", "update the skill", "what did we learn", "document this for next time", "don't forget this", "interview me", "brain dump", "extract knowledge", "what's missing in the docs", "I have spare time"; also suggest proactively after a novel workflow.
---

# Retro - Capture and Commit Learnings

This skill closes the flywheel loop: after completing a novel workflow, it captures what was
learned and commits it to the repo so the whole team benefits. Without this step, knowledge
stays in one person's head, or worse, in memory where only one user sees it.

## Pick the mode

**Workflow mode** is the default: something just happened, capture it (2 min). Go to Step 1.

**Mine-me mode** is for when the user has spare time and no particular workflow in mind
("interview me", "brain dump", "what's missing in the docs"). It runs 15 to 30 minutes. Go to
Step 0, then rejoin at Step 2.

## Step 0: Mine-me mode

Only for mine-me mode. Skip it otherwise.

### 0a. Set the clock

Ask with `AskUserQuestion`:

```
I'd love to pick your brain and fill some gaps. How much time do you have?

- Quick (5 min)   - the 2-3 highest-priority gaps only
- Normal (15 min) - the biggest gaps plus some tribal-knowledge probes
- Deep dive       - until you kick me out
```

### 0b. Get the gap list

Run `/health-check` and use its output as the gap list. Do not re-scan the repo here. That
skill already owns staleness, template drift, missing sections, and broken cross-references,
and two scanners would drift apart.

Rank what it returns by what an incident would need first:

1. A Critical system with an empty "Known Issues" or "When It Breaks" section. Incident
   response depends on it.
2. A Critical system whose `last-reviewed` date is over 90 days old. Active systems drift
   fastest.
3. A skill that references a concept documented nowhere. The skill will invent it.
4. Everything else, in the order `/health-check` reports it.

### 0c. Interview against the list

Work down the ranking, inside the time budget. Ask **one question at a time** and wait.

Be a curious new teammate, not a survey. Follow the thread. Ask why, not just what. When an
answer is surprising, say so and ask the next question down that branch. Never read the gap
list out loud as a checklist.

Stop when the budget runs out or the user calls it. Then go to Step 2 and route every answer
you collected.

## Step 1: Interview

Ask the user (batch these, don't drip):

1. **What did we just do?** (one sentence: which system, what workflow)
2. **What was surprising or non-obvious?** (the stuff a teammate doing this next time would
   trip on)
3. **What would you want Claude to know next time?** (the shortcut, the gotcha, the "don't do X")
4. **Did any existing skill or doc give wrong or stale information?** (if yes, which one)

If the conversation history makes any of these obvious, skip that question and state your
assumption for confirmation.

## Step 2: Route the learning

Route by memory type, the same split `CLAUDE.md` uses:

| What was learned | Type | Where it goes |
|-----------------|------|---------------|
| System behavior, API quirk, failure mode | Semantic | `systems/owned/<system>.md`, under "Known Issues / Failure Modes" |
| A person, board ID, channel, env, or convention | Semantic | `references/<topic>.md` |
| A missing step, wrong assumption, or improvement to a workflow | Procedural | `.claude/skills/<name>/SKILL.md` or its `knowledge/` |
| A whole new repeatable workflow | Procedural | A new skill. Use `/skill-creator` if available. |
| A decision and the trade-off behind it | Episodic | `docs/designs/<initiative>.md`, plus the resulting *behavior* in the system doc |
| Stale info (wrong board ID, dead URL, renamed service) | n/a | Fix it in place, in whichever file holds it |
| The user's personal preference (style, tone, approach) | n/a | Memory. This is the ONLY case for memory. |

**Before you write, check whether it's already there.** Grep for the concept first. If it
exists, update that copy rather than adding a second one. Two answers to the same question is
how a context layer starts lying.

**If you're tempted to save something to memory,** ask: "would this help other team members
too?" If yes, it belongs in the repo.

## Step 3: Make the changes

1. Read the target file(s) to understand the current content and structure.
2. Make the edit, following the file's existing structure.
3. If you added a file to `systems/**`, `references/**`, or `docs/**`, **add it to that
   folder's `index.md`.** CI fails the PR otherwise.
4. If you touched a system doc, update its `<!-- last-reviewed: YYYY-MM-DD -->` date. Use
   `date +%F` rather than guessing today's date.
5. Substantial change (new section, new file, new skill) → open a PR. Small fix (typo, stale
   URL, one-line addition) → commit directly.

## Step 4: Confirm

Show the user what was captured and where:

```
Captured learnings:

1. Added failure mode "X causes Y" to systems/owned/pipeline.md
2. Updated step 3 in .claude/skills/deploy/SKILL.md to include Z
3. Fixed stale board ID in references/monday_boards.md

These changes are [committed / ready for PR].
```

## When to suggest this skill proactively

After completing any workflow where:

- You had to be guided through steps that weren't in a skill
- You discovered a system behavior that isn't documented
- An existing skill gave wrong or incomplete instructions
- The user corrected you on something other people would also need to know

Say: "We learned some things here. Want to run `/retro` to capture them before they're lost?"

## Key principles

- **Repo over memory.** System knowledge in memory is a bug, not a feature.
- **One scanner, not two.** Mine-me mode reads `/health-check`'s output. If gap detection needs
  improving, improve it there.
- **Small and frequent beats a documentation sprint.** Capture while the context is fresh.
- **Write less than you want to.** A retro that adds three precise lines to the right file
  beats one that adds a page to the wrong one. If a learning is only true this week, it belongs
  on the board, not in the repo.
