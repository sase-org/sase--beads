# Bead: sase-10l — stitch lifecycle close test fails with unreadable bead status

[Bead Pages](../README.md) / sase-10l

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⚙ ci
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.toobig-5c.commit\_repair.0](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.toobig-5c.commit_repair.0/README.md) · **Size:** large
**Created:** 2026-09-14 01:05:45 EDT · **Closed:** 2026-10-26 13:50:28 EDT

## Description

During commit_repair module-splitting verification at HEAD 2863ed2f19a2431baeff25cca3f943f44e3e81c8, just test-scoped escalated and ran 1,238 tests; it failed only tests/test_commit_workflow_bead_lifecycle_e2e.py::test_stitch_create_requires_keep_then_closes_only_assigned_phase with unreadable_bead_status when the close action tried to read the assigned bead status. I reran that exact node immediately with just test and it failed the same way. The local diff only splits src/sase/finalizers/commit_repair.py into helper modules, and the focused commit-repair tests pass, so this appears to be a separate deterministic stitch/bead lifecycle failure. Related closed task sase-hc changed this area by moving commit hook close handling to a status read, but its underlying defect was premature close rather than unreadable status.

---

\## CI failure

- **Node:** `tests/test_commit_workflow_bead_lifecycle_e2e.py::test_stitch_create_requires_keep_then_closes_only_assigned_phase`

The exact pytest node failed again immediately on the same unchanged tree after the escalated test-scoped failure, with the same unreadable_bead_status error.

## Notes

[2026-09-14T05:48:25Z · sase-zt.6.5.4.land] Supplementary evidence from the sase-zt.6.5.4 land agent: sase-zt.6.5.4.2 PROPOSED FOLLOW-UP #4 independently saw this node fail in just test-scoped on main a59ded7669. On main 74d532a22d, after just install rebuilt the pinned sase_core_rs, the node passed in a direct pytest rerun alongside test_cli_work_contention_regressions.py, test_snooze_gate_actions.py and test_gate_decision_acceptance.py (47 passed). Rerun it on a fresh tree before treating it as deterministic; stale-extension or host-load state may be involved.

[2026-10-26T17:50:28Z · 14m] Backlog triage 2026-10-26 (sase 60832648be, sase-core 4121de03): verified FIXED. Named node test_commit_workflow_bead_lifecycle_e2e.py::test_stitch_create_requires_keep_then_closes_only_assigned_phase passes on HEAD (1 passed, -p no:randomly); note #1 already saw it pass after a core rebuild (stale-extension suspicion); Master Gate fast suite green at HEAD.

## Lineage

```mermaid
flowchart TD
    n0["sase-10l: stitch lifecycle close test fails with unreadable bead status [closed]"]
```
