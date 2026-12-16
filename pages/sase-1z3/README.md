# Bead: sase-1z3 — Supersede a stale NO COMMIT bead note when a later turn of the same assignment settles met

[Bead Pages](../README.md) / sase-1z3

**Status:** ○ open · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1yu.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yu.land/README.md) · **Size:** small
**Created:** 2026-12-15 20:16:40 EST

## Description

\## Feature proposal

When a later turn of the same assignment re-settles `met`, supersede the stale
`NO COMMIT (...)` bead note (and say so for the loud notification). Commit-expectation
publication (`src/sase/finalizers/commit_expectation_publish.py`) is at most once per
assignment, claimed in the per-assignment ledger's `published` block. So a stopped
monitor that settles `NO COMMIT (unexplained): ended at --mon stopped` and is later
resumed into a commit leaves the earlier note standing on the assigned bead. Epic
landers audit those notes, so a stale one costs them a false lead. Options: append one
superseding note ("commit landed after the earlier NO COMMIT note") when a ledger whose
`published` block holds a note later settles `met`, or hold the note until no further
turn can resume the chain. Either way, replays must stay at most once.

Proposed by phase bead sase-1yu.5 (note #3), epic sase-1yu.


Epic sase-1yu's plan fixed publication at "at most one bead note per assignment", and its
`bead_note` decision covers only appending the note. Revising a published note needs a
new product decision about re-settlement, so it does not belong to the epic as approved.

## Lineage

```mermaid
flowchart TD
    n0["sase-1z3: Supersede a stale NO COMMIT bead note when a later turn of the same assignment settles met [open]"]
```
