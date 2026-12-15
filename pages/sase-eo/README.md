# Bead: sase-eo — Stabilize pending-question marker cleanup test under full-suite load

[Bead Pages](../README.md) / sase-eo

**Status:** ✓ closed · **Resolution:** superseded · **Type:** ◆ task · **Task type:** · untyped
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sp](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sp.md) · **Size:** small
**Created:** 2026-08-03 09:01:01 EDT · **Closed:** 2026-08-05 14:59:54 EDT

## Description

During unrelated coder-alias verification on 2026-08-03, full just check failed tests/test_axe_run_agent_helpers_questions.py::test_pending_question_marker_deleted_on_kill, but the same node passed in the immediate focused rerun alongside other failing nodes. This looks like full-suite/xdist timing or state leakage around pending question marker cleanup, not a deterministic regression in the alias changes. Reproduce under suite load, identify the cleanup race or shared state dependency, and make the test deterministic without weakening the marker-deletion guarantee.

## Lineage

```mermaid
flowchart TD
    n0["sase-eo: Stabilize pending-question marker cleanup test under full-suite load [closed]"]
```
