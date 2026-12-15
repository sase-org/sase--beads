# Bead: sase-w9 — test\_close\_snoozed\_task\_cancels\_its\_bead\_snooze\_gate hardcodes a past snooze wake time

[Bead Pages](../README.md) / sase-w9

**Status:** ✓ closed · **Resolution:** canceled · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.sase-w2.4` · **Size:** small
**Created:** 2026-09-03 17:23:02 EDT · **Closed:** 2026-09-18 14:52:08 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-xl][1] | Both exercise the real snooze gate path; this runtime keyword mismatch is distinct from the expired test fixture. |

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-xl/README.md

<!-- sase:links:end -->

## Description

Discovered as a pre-existing failure (verified via git stash on sase_11 at commit 9e2d95bb0) while running just check/just test-scoped for unrelated plan 202609/v2_adoption_unwedges_v1.md; not caused by that plan's diff.

---

\## Bug

- **Location:** `tests/test_bead/test_cli_close_gate_settle.py::test_close_snoozed_task_cancels_its_bead_snooze_gate`

.venv/bin/python -m pytest tests/test_bead/test_cli_close_gate_settle.py::test_close_snoozed_task_cancels_its_bead_snooze_gate -x -q

The test calls project.snooze(task.id, until="2026-09-01T00:00:00Z", ...) with a literal wake time that is now in the past (today is 2026-09-03), so sase_core's bead_snooze rejects it with ValueError: bead snooze wake time must be in the future. Same defect class as closed bead sase-t9 (a different file/literal, sase-t9's fix did not sweep this instance). Fix: compute the wake time relative to a frozen/injected clock or datetime.now(UTC) + timedelta(...) instead of a hardcoded literal.

## Lineage

```mermaid
flowchart TD
    n0["sase-w9: test_close_snoozed_task_cancels_its_bead_snooze_gate hardcodes a past snooze wake time [closed]"]
```
