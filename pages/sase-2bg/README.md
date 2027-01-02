# Bead: sase-2bg — sase-bob: the real privacy proof patches a launch function that SASE has moved

[Bead Pages](../README.md) / sase-2bg

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⚙ ci
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-2bc--code](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-2bc.md) · **Size:** small
**Created:** 2027-01-01 21:09:13 EST

## Description

`test_real_privacy_sentinels_cover_return_redo_grants_and_logs` in sase-bob stops in
`_capture_private_task_launch` (`tests/e2e/real_sase_privacy.py:619`):

    AttributeError: module 'sase.bead.cli_work_task' has no attribute 'launch_bead_work_agents'

Cause: SASE `451916d594` (refactor(bead): split cli_work_task into focused modules,
2026-12-31) moved the task launch to `sase.bead._cli_work_task_launch`, which now imports
`launch_bead_work_agents` itself. The proof reads, replaces and restores that name on
`cli_work_task` (lines 619, 637 and 654), so it has to patch the module that calls it now.

Only the test helper is affected. Found while checking sase-2bc, whose change touches
neither file. `sase-26e` is about the same test: it stopped at a later check before this
refactor, so that failure is likely to come back once this one is fixed.

To run it, follow `tests/e2e/README.md`.

---

\## CI failure

- **Node:** `tests/e2e/test_real_sase_privacy.py::test_real_privacy_sentinels_cover_return_redo_grants_and_logs`

The name no longer exists in sase.bead.cli_work_task since SASE 451916d594, so the AttributeError is certain on every run.

## Lineage

```mermaid
flowchart TD
    n0["sase-2bg: sase-bob: the real privacy proof patches a launch function that SASE has moved [open]"]
```
