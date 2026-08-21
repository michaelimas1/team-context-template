# Docs - Index

> Point-in-time documents: things that were true when written and are not maintained after.
> This is the **episodic** tier. `systems/` and `references/` hold durable facts and get
> corrected; `docs/` holds a record of a moment and gets superseded instead.

| Folder | Holds | Editing rule |
|--------|-------|--------------|
| `designs/` | Design docs and RFCs, one per initiative. | Update while the design is live. Once shipped, mark it as-built or superseded rather than rewriting history. |
| `retros/` | Output of `/retro` runs that were too large to fold into a single doc. | Append-only. |
| `progress-log/` | Narrative team history: weekly or monthly digests. | Write-only. Never hand-edit a past entry. |

## Why this tier exists

Without it, every design doc and retro gets forced into `systems/`, where it rots. A system
doc that says "as of March we plan to migrate" is worse than no doc: it reads as current and
sends the next reader down a dead path. Keep the plan in `docs/designs/`, and let the system
doc say only what is true now.

**Durable fact learned during a design?** It belongs in the system doc, not only here. The
design doc records the decision; the system doc records the resulting behavior.

## Core

_(populated as you write designs and logs)_

<!-- - [designs/some-initiative.md](designs/some-initiative.md): one line on the decision it records and its status. -->
