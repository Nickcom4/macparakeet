## Why

This repo has branches that never reached its default branch (main). Left alone they pile up and nobody knows which are still wanted. On 2026-12-09 each one was read against the written record (pull requests, the vault, the repo's own changes) and given a verdict.

## What changes

Nothing in the code. This change only records the verdicts in `tasks.md`, one row per branch that code could not settle by itself. 69 more branches were settled by code (already on main, or an upstream copy) and are listed only as a count.

Verdict counts on GitHub: 68 already landed, 5 dead.
Verdict counts on this Mac (local branches): none.

## Impact

- No file outside `openspec/changes/reconcile-branches/` is touched.
- Branches marked LAND need a decision before they are built; nothing is built here.
- Branches marked ALREADY LANDED, SUPERSEDED or DEAD can be deleted by the lead after reading the table. Nothing was deleted, merged or force-pushed by this change.
- Branches marked ASK need one answer from Nick.
