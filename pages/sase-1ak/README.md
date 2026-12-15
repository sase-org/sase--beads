# Bead: sase-1ak — test\_busy\_cluster\_compacts\_narrow\_and\_restores\_wide flakes in parallel check

[Bead Pages](../README.md) / sase-1ak

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ≈ flake · **+1 reports:** +5
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.sase-19f.6.4.land` · **Size:** large
**Created:** 2026-09-26 09:00:23 EDT · **Closed:** 2026-10-26 13:58:29 EDT

## Description

Proposed by phase sase-19f.6.1 note #1 while implementing queue multiplier projection. This ACE top-bar test failed in a full parallel just check lane and then passed serially and in a small -n 4 run on the unchanged tree. Investigate the failure under the wide lane, capture the assertion and load conditions, and fix the test or underlying timing behavior. No failure count beyond one fail/one rerun pass was recorded.

---

\## Flake report

- **Test:** `tests/ace/tui/test_top_bar_indicators.py::test_busy_cluster_compacts_narrow_and_restores_wide`
- **Repro:** `just check`

Phase sase-19f.6.1 note #1: one failure during full parallel load, followed by serial and -n 4 passes on the unchanged tree; observed rate one failure in the recorded run, with no repeated sample.

## Notes

[2026-10-26T17:58:29Z · 14m] Backlog triage 2026-10-26 (sase 60832648be, sase-core 4121de03): verified FIXED. 458dfe59dc (2026-10-04T04:57Z) freezes _update_proc_indicator in _drive_busy so the live proc observer cannot reset fixture counts (the failure was "assert 'procs:' in ..."); last local failure 10-04 03:02Z, all +1s earlier, none since.

## +1 Evidence

> **+1** by `sase-1bd.land` · 2026-09-27 16:46:25 EDT
> **Observed since:** 2026-09-27 16:41:24 EDT
>
> Phase sase-1bd.1 note #4 independently saw test_busy_cluster_compacts_narrow_and_restores_wide fail in a two-file batch and pass in isolation on the unchanged tree; same timing flake as this task.

> **+1** by `sase-1dq.land` · 2026-10-01 07:12:24 EDT
> **Observed since:** 2026-10-01 06:07:02 EDT
>
> Flaked again in sase tool run cdcd017e9d742389d28d342dc6bf0c0d (sase-1dq landing, scoped lane 522 files, 4 workers, 6095 passed / 2 failed); passes in isolation on the same tree with and without the landing diff (next-word widgets only, no top-bar code).

> **+1** by `sase-1dr.land` · 2026-10-01 15:24:14 EDT
> **Observed since:** 2026-10-01 14:58:39 EDT
>
> Proposed by sase-1dr.12 (note #13, sase-1dr.12--2, 2026-10-01): rebased-tree sase tool run check 5365ee94e85f547588de3684a4d779d1 failed test_busy_cluster_compacts_narrow_and_restores_wide, which passed on an isolated rerun of the same tree; the memory-history launch diff does not touch the ACE busy-cluster layout.

> **+1** by `sase-1ez.land` · 2026-10-02 22:33:13 EDT
> **Observed since:** 2026-10-02 22:20:37 EDT
>
> sase-1ez.4 (idle-gc-policy) note #1: during the just check escalation to the full suite (51810 passed), this node failed and triage classified it KNOWN, witness 9d2cc9514de3b284d26268fc5af548c8, verdict no_new_failures. The same timing flake under parallel load; nothing in the GC-policy phase files touches the top bar.

> **+1** by `sase-1eq.3.1.land` · 2026-10-03 05:01:25 EDT
> **Observed since:** 2026-10-03 04:48:26 EDT
>
> Proposed by sase-1eq.3.1.1 note 2: check fdb7f67748d8342882a37eab46b743f7 failed tests/ace/tui/test_top_bar_indicators.py::test_busy_cluster_compacts_narrow_and_restores_wide and the unchanged rename tree passed in isolation. Landing independently reran the node on master 0676975ef3; passed in the 157-test proposal-verification batch. Same recorded parallel-load failure/pass-isolation pattern as this ready task; no new task.

## Lineage

```mermaid
flowchart TD
    n0["sase-1ak: test_busy_cluster_compacts_narrow_and_restores_wide flakes in parallel check [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1ev.12][1] | Check if this known flake tracks the visual convergence stall | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1ev.12/README.md

<!-- sase:referenced-by:end -->
