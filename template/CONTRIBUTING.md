# Contributing to this team context

## One-time setup: activate the git hooks

This repo ships a pre-commit hook that blocks commits containing detected secrets (API keys,
tokens, hardcoded passwords). **It does nothing until you point git at it:**

```bash
git config core.hooksPath .githooks
```

Run this once per clone, per person. `/setup` reminds you, but a teammate who clones the repo
later will not see that prompt, so it belongs in onboarding too.

### What the hook does

1. If `gitleaks` is installed, it runs `gitleaks protect --staged` on your staged files.
2. Otherwise it falls back to grep-based pattern matching for common secret formats.
3. Environment variable references (`${MY_TOKEN}`, `$MY_TOKEN`) are ignored.

### Bypass (use sparingly)

```bash
git commit --no-verify
```

If you hit a genuine false positive more than once, add it to `.gitleaksignore` instead so the
next person doesn't have to think about it.

## Before you open a PR

CI (`.github/workflows/team-context-lint.yml`) enforces the invariants that keep this repo
useful. Save yourself a round trip:

- **New doc in `systems/**`, `references/**`, or `docs/**`?** Add it to that folder's
  `index.md` with a one-line summary.
- **New skill?** The `name:` in the frontmatter must match the directory name, and its trigger
  phrases must not collide with an existing skill's.
- **Touched a system doc?** Update its `<!-- last-reviewed: YYYY-MM-DD -->` line.
- **`CLAUDE.md` growing?** It loads on every session and has a hard line budget. If you're
  adding a row to a list that grows with the repo, it belongs in an `index.md` instead.

Run `/health-check` locally to catch all of the above before pushing.

## What does not belong in a PR here

- Application code. This repo has none. See the routing table in `CLAUDE.md`.
- Copies of data, code, or API responses. Use pointers.
- Status updates on in-flight work. Those go on the tracking board.
- Secrets, in any file, ever. Use env-var references.
