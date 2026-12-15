# Bead: sase-1tl — Launch admission cancellation summaries omit a launch error after preserving earlier launches

[Bead Pages](../README.md) / sase-1tl

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⚙ ci · **+1 reports:** +1
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1e0--code](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.1e0.md) · **Size:** large
**Created:** 2026-11-18 12:23:48 EST · **Closed:** 2026-11-19 15:40:11 EST

## Description

\## CI failure

- **Node:** `tests/test_launch_admission_dispatch_core.py::test_cancel_open_units_does_not_erase_launched`

The companion `tests/test_launch_admission_mixed_matrix.py::test_cancel_after_first_mixed_unit_preserves_launched` fails the same way. Both preserve one launched unit but report `launch_errors=0` instead of `1`. Observed at HEAD `fc0abbd54c286f1dcf285bf1f717418ce9e3257b`; both failed in the broad check and in a serial rerun.

---

\## CI failure

- **Node:** `tests/test_launch_admission_dispatch_core.py::test_cancel_open_units_does_not_erase_launched`

Both launch-admission cancellation tests failed in the broad check and reproduced serially on the unchanged tree, with launch_errors=0 where the tests expect 1.

## Notes

[2026-11-18T18:03:22Z · sase-1tj.land] Landing triage of sase-1tj.1 PROPOSED FOLLOW-UP note #2: its older check c8fbf549a33e3fd56ae2869a4674661a reported the two cancellation-summary nodes KNOWN. At primary fbfaf07123 (contains companion 4e5c1b9730), both exact nodes now pass in a serial run together with the other three reported nodes and all 13 unscanned-write tests (18 passed in 6.55s). This supports the existing older-primary/newer-core diagnosis; no new task or fresh failure corroboration is warranted.

[2026-11-19T20:40:11Z · sase-1tc.land] Stale-assertion CI failure from this epic's chop/launch-admission cancellation contract (sase-1tc.3.1.6): Rust core 98a22b79 makes Cancelled count as skipped, not launch_errors, and companion primary commit 4e5c1b9730 (sase-1tc chop recovery) updated both nodes to skipped == 1 / launch_errors == 0 / outcome cancelled. The +1 observation at fbc1e34fbc predates 4e5c1b9730 (older-primary/newer-core pairing). Verified by sase-1tc.land at master afb070580a: tests/test_launch_admission_dispatch_core.py:128-129 and tests/test_launch_admission_mixed_matrix.py:378-382 assert the new contract; sase-1tj.land recorded both nodes passing serially at fbfaf07123 (18 passed); later full checks f901dd4e.../2886ed15... succeeded exit 0.

## +1 Evidence

> **+1** by `sase-1t3.10.1.land` · 2026-11-18 12:54:30 EST
> **Observed since:** 2026-11-18 11:11:40 EST
>
> Independent observation during sase-1t3.10.1 landing: check ToolRun 6b3ba7450a20b7f13a341f55e64a1f40 failed the two launch-admission cancellation nodes; both reproduced serially on unchanged primary fbc1e34fbc with linked core 98a22b79. Causal diagnosis: Rust 98a22b79 deliberately makes Cancelled contribute skipped instead of launch_errors. Fresh origin review found companion primary commit 4e5c1b9730 already updates these exact assertions to skipped=1/launch_errors=0/outcome=cancelled and pins core 98a22b79. This report corroborates the older-primary/newer-core mismatch, not a reason to restore obsolete launch-error semantics; recheck on the paired revisions before changing behavior.
>
> **References:** file:explicit:5a1946d926ef97e2b7ce4d60

## References

- file:explicit:555cbeffb7d71f78742413d6
- file:explicit:5a1946d926ef97e2b7ce4d60

## Lineage

```mermaid
flowchart TD
    n0["sase-1tl: Launch admission cancellation summaries omit a launch error after preserving earlier launches [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1t3.10.1.land][1] | Need duplicate reports and resolution context for four deterministic cancellation failures | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1t3.10.1.land.md

<!-- sase:referenced-by:end -->
