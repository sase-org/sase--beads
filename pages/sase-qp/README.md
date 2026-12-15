# Bead: sase-qp — test\_fresh\_heartbeat\_is\_not\_reclaimed fails under the full parallel lane: a 0.2s stale window cannot survive holder starvation

[Bead Pages](../README.md) / sase-qp

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ≈ flake · **+1 reports:** +5
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-qd.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-qd.land/README.md) · **Size:** medium
**Created:** 2026-08-18 21:11:38 EDT · **Closed:** 2026-08-24 13:29:30 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-q2][1] | the closed task whose fix (f7e6acbf6) introduced heartbeat-based reclamation and this test; the reclaim rule itself is what this node guards, so fix the test's timing dependence rather than loosening the rule. |
| related | [bead:sase-q7][2] | the toobig task that forced tests/_suite_gate.py's split into eight modules (bbd3bf212) after f7e6acbf6 grew it past 1000 lines; a fix here touches the same freshly split files. |
| related | [bead:sase-tu][3] | Prior single-node instance of the same short-wait-ceiling class this audit generalizes. |
| related | [bead:sase-w7][4] | closed flake about suite-gate reclaim timing; this node is the opposite stale-live-holder reclaim path |

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-q2/README.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-q7/README.md
[3]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-tu/README.md
[4]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-w7/README.md

<!-- sase:links:end -->

## Description

`tests/test_suite_gate.py::test_fresh_heartbeat_is_not_reclaimed` failed once under
`just check`'s escalated parallel lane and passed five consecutive serial reruns on the
identical tree.

OBSERVED on 2026-08-18 while landing epic sase-qd (Projects-tab current project) in
workspace sase_15. The diff under test touched only
`src/sase/ace/tui/modals/projects_pane.py` and two ACE test modules -- nothing in
`tests/_suite_gate*.py` or the pytest gate machinery. `just check` escalated to a full
parallel run: `1 failed, 33845 passed, 13 skipped, 72 warnings in 452.92s`.

FAILURE: `tests/test_suite_gate.py:745` -- `AssertionError` (the run reports it
truncated as `Asse...`); the test wraps its acquire in
`pytest.raises(pytest.UsageError, match="heartbeat")`, so the failure is that the
competing acquire did NOT raise, i.e. the holder was reclaimed when the test asserts it
must not be.

NOT REPRODUCED SERIALLY: `.venv/bin/python -m pytest -p no:randomly -p no:xdist -q
tests/test_suite_gate.py::test_fresh_heartbeat_is_not_reclaimed` passed 5/5 on the same
tree (4.06s, then 2.57s / 2.43s / 2.48s / 2.46s).

LIKELY ROOT CAUSE (read from the test, not measured): the test spawns a subprocess that
holds a `WorkerTokenLease` and calls `record_lease_progress('session')` in a `time.sleep(0.02)`
loop, then asserts a competing
`_lease(tmp_path, budget=1, timeout=0.35, stale_timeout=0.2).acquire(...)` raises rather
than reclaiming. The negative assertion only holds while the holder's heartbeat stays
fresher than a 200 ms stale window. Under a ~33.8k-test `pytest -n <N> --dist=worksteal`
run the holder subprocess can be descheduled past 200 ms, its grant looks stale, the
waiter reclaims it, `acquire` succeeds, and no `UsageError` is raised. The 20 ms
heartbeat cadence leaves only a 10x margin against CPU starvation, which a saturated
host erases.

INTRODUCED BY: f7e6acbf6 "fix(tests): reclaim wedged suite-gate worker-token grants"
(closes sase-q2), the commit that added heartbeat-based reclamation and this test.

SUGGESTED FIX: make the negative assertion independent of wall-clock scheduling --
drive the staleness decision from an injected clock or an explicitly written heartbeat
timestamp rather than a real 0.2s window, or widen `stale_timeout` far enough that a
descheduled holder cannot cross it. Prefer that over baselining: this node guards a real
safety property (a live holder must never be reclaimed), so a baselined entry would hide
regressions in the reclaim rule itself.

VERIFY WITH: `just test-contention -- tests/test_suite_gate.py`, repeated, expecting
green; then a full `just check-full`.

---

\## Flake report

- **Test:** `tests/test_suite_gate.py::test_fresh_heartbeat_is_not_reclaimed`
- **Repro:** `just check`

Failed 1x under `just check`'s escalated parallel lane on 2026-08-18 in workspace
sase_15 (`1 failed, 33845 passed, 13 skipped in 452.92s`), on a diff that touched only
`src/sase/ace/tui/modals/projects_pane.py` and two ACE test modules -- nothing in the
pytest gate machinery. Passed 5/5 serial reruns on the identical tree
(`pytest -p no:randomly -p no:xdist`, 4.06s then 2.57s / 2.43s / 2.48s / 2.46s), so it
is parallel-lane only. Observed fail rate: 1 of 1 full parallel runs, 0 of 5 serial
runs.

## Notes

[2026-08-19T01:12:00Z · sase-qd.land] RELATED: sase-q2 — the closed task whose fix (f7e6acbf6) introduced heartbeat-based reclamation and this test; the reclaim rule itself is what this node guards, so fix the test's timing dependence rather than loosening the rule.

[2026-08-19T01:12:16Z · sase-qd.land] RELATED: sase-q7 — the toobig task that forced tests/_suite_gate.py's split into eight modules (bbd3bf212) after f7e6acbf6 grew it past 1000 lines; a fix here touches the same freshly split files.

[2026-08-25T22:04:36Z · bryanbugyi34@gmail.com] MIGRATED: linked as related/sase-q2

[2026-08-25T22:04:37Z · bryanbugyi34@gmail.com] MIGRATED: linked as related/sase-q7

## +1 Evidence

> **+1** by `sase-r8.land` · 2026-08-20 09:40:11 EDT
> **Observed since:** 2026-08-20 09:20:05 EDT
>
> Independent recurrence during epic sase-r8 landing at HEAD 4687d3795 after a fresh just install: just check escalated to the full 14-worker lane and tests/test_suite_gate_reclaim.py::test_fresh_heartbeat_is_not_reclaimed was the sole failure (35038 passed, 13 skipped). Immediate isolated rerun on the same tree passed. The artifact-link epic does not touch suite-gate reclaim/heartbeat code.

> **+1** by `sase-r8.9.land` · 2026-08-20 11:33:04 EDT
> **Observed since:** 2026-08-20 11:16:43 EDT
>
> Independent recurrence while landing child epic sase-r8.9 at HEAD 43b79bf12 on 2026-08-20: just check's serial diff-scoped lane selected 531 tests under concurrent repository load and failed only tests/test_suite_gate_reclaim.py::test_fresh_heartbeat_is_not_reclaimed (530 passed). The expected UsageError regex 'heartbeat' instead received a timeout saying 'holder metadata unavailable', consistent with the task's holder-starvation mechanism. Immediate isolated rerun on the unchanged tree passed (1 passed in 6.67s; 0.45s call). Artifact-link release/floor work does not touch suite-gate code.

> **+1** by `sase-rm.6--3` · 2026-08-20 16:22:32 EDT
> **Observed since:** 2026-08-20 16:18:07 EDT
>
> Independent recurrence during phase sase-rm.6 (guardrail_cleanup) at HEAD 0ec8609ce after just check-full: tests/test_suite_gate_reclaim.py::test_fresh_heartbeat_is_not_reclaimed was the sole pytest failure (35337 passed, 13 skipped in 1841.65s; DID NOT RAISE UsageError). This phase's diff is docs, Justfile stale-core guards, proc_queue import migration, and doctor plugin isolation — no tests/_suite_gate*.py or heartbeat reclaim code. Serial reruns on the same tree passed 3/3 (.venv/bin/python -m pytest -p no:randomly -p no:xdist tests/test_suite_gate_reclaim.py::test_fresh_heartbeat_is_not_reclaimed). Matches the 0.2s stale-window holder-starvation mechanism. sase-qp is already assigned to later phase sase-rm.11; not a sase-rm.6 regression.

> **+1** by `sase-rm.1` · 2026-08-20 16:42:28 EDT
> **Observed since:** 2026-08-20 14:59:19 EDT
>
> Independent recurrence during core_storage_repairs implementation verification on 2026-08-20 in workspace sase_15: just check escalated to the full lane because the Justfile changed and failed only tests/test_suite_gate_reclaim.py::test_fresh_heartbeat_is_not_reclaimed (35330 passed, 13 skipped in 926.58s). Immediate serial rerun on the unchanged tree passed with .venv/bin/python -m pytest tests/test_suite_gate_reclaim.py::test_fresh_heartbeat_is_not_reclaimed -vv (1 passed in 5.41s). The implementation touches core storage/wire bindings, bead relocation publication, workspace-claim suffix preservation, and index GC reporting, not tests/_suite_gate*.py or heartbeat reclaim logic.

> **+1** by `sase-ri.land` · 2026-08-21 06:01:55 EDT
> **Observed since:** 2026-08-21 05:57:42 EDT
>
> Forwarded PROPOSED FOLLOW-UP from sase-ri.4: test_fresh_heartbeat_is_not_reclaimed failed under an escalated full-suite lane and passed on the exact rerun; same holder-starvation/stale-window node tracked here.

## Lineage

```mermaid
flowchart TD
    n0["sase-qp: test_fresh_heartbeat_is_not_reclaimed fails under the full parallel lane: a 0.2s stale window cannot survive holder starvation [closed]"]
```
