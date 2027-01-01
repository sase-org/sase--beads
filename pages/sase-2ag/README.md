# Bead: sase-2ag — Two commit finalizer tests fail inside an agent that has SASE\_PLAN set

[Bead Pages](../README.md) / sase-2ag

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-29z--code](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-29z.md) · **Size:** small
**Created:** 2026-12-31 19:42:57 EST

## Description

Both tests run a real commit finalizer and inherit the calling agent's environment. SASE_PLAN points at that agent's approved plan, so the finalizer writes the plan into the test repo and then reports it as an uncommitted path. Clearing the SASE_*PLAN* variables makes both pass. A fixture that removes them should be enough.

---

\## Bug

- **Location:** `tests/test_finalizers_proposal.py::test_two_proposals_same_second_and_sidecar, tests/test_bead/test_land_task_results.py::test_diffs_end_in_one_commit_of_the_chosen_attempt`

In an agent with SASE_PLAN set, run pytest on the two files. Both fail at 234b2ad03e with: sase stitch create left uncommitted attributable paths: sdd/plans/202612/<plan>.md. With the SASE_*PLAN* variables unset, both pass.

just check fails for coder agents on any change that selects these files.

## Lineage

```mermaid
flowchart TD
    n0["sase-2ag: Two commit finalizer tests fail inside an agent that has SASE_PLAN set [open]"]
```
