# References

Stable lookup data used by skills and agents. These files contain IDs, contacts, and configuration that rarely changes but is frequently needed.

## What Belongs Here

- Board IDs, column keys, workspace IDs
- Slack channel IDs, user group handles
- Team roster (single source of truth: `team.md`)
- Cross-team contacts and escalation paths

## What Does NOT Belong Here

- Feedback or action items (apply feedback directly to the relevant skill/system doc)
- Process documentation (belongs in skills or system docs)
- Ephemeral data (current sprint status, in-progress work)
- Anything that duplicates content from another file (use pointers instead)

## The Catalog

`index.md` lists every file in this folder with a one-line summary. Add your file to it in the
same PR that creates the file. CI fails the PR otherwise, because a file missing from the index
is a file the agent never opens.

## Single Source of Truth

**Team roster:** `team.md` is the authoritative source. Other files that need member lists should reference it rather than duplicating the table.
