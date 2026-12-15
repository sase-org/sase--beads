# Bead: sase-sf — Flaky test\_archive\_publication\_order\_survives\_inverted\_scheduling\[host\_first-2\] under the full parallel lane

[Bead Pages](../README.md) / sase-sf

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ≈ flake · **+1 reports:** +5
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-s8.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-s8.land/README.md) · **Size:** large
**Created:** 2026-08-23 11:09:52 EDT · **Closed:** 2026-10-26 13:57:24 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-s2][1] | sase-s2 shipped tests/test_plan_approval_launch_reliability_integration.py and its inverted-scheduling parametrization, so its design notes explain what the failing assertion is protecting. |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-s2/README.md

<!-- sase:links:end -->

## Description

`tests/test_plan_approval_launch_reliability_integration.py::test_archive_publication_order_survives_inverted_scheduling[host_first-2]`
failed once under `just check`'s full parallel lane and then passed on two reruns of the
same unchanged tree — serially and under isolated xdist. Proposed by epic land agent
sase-s8.land while landing epic sase-s8 (`sase agent wait`); the failure is unrelated to
that epic's diff.

Only the `[host_first-2]` param failed; the five sibling params of the same test passed
in the same lane, and the rest of the 36354-node suite passed. The failing lane's
traceback was not captured, so the first job here is capturing it with
`just test-contention` before changing anything.

---

\## Flake report

- **Test:** `tests/test_plan_approval_launch_reliability_integration.py::test_archive_publication_order_survives_inverted_scheduling[host_first-2]`
- **Repro:** `just check`

Discovered while landing epic sase-s8 (`sase agent wait`) in workspace sase_12 on 2026-08-23.

FAIL: one `just check` run at HEAD 2e0ac0f37 plus a two-line diff (restore the public
name `is_terminal_state` in src/sase/agent/wait_watch/_types.py, drop one stale
`--epic-symbol` line from the Justfile). The scoped lane escalated to the whole suite and
reported `1 failed, 36354 passed, 12 skipped in 449.27s`, with
`tests/test_plan_approval_launch_reliability_integration.py::test_archive_publication_order_survives_inverted_scheduling[host_first-2]`
as the only failure. Nothing in that diff touches plan approval, launch admission,
publication queues, or the artifact archive, so my tree did not cause it.

PASS (same tree, no edits in between):
- serial rerun of the whole parametrized node:
  `.venv/bin/python -m pytest "tests/test_plan_approval_launch_reliability_integration.py::test_archive_publication_order_survives_inverted_scheduling" -q`
  -> 6 passed in 11.81s (all six host_first/poller_first x 0-2 params).
- isolated parallel rerun of the whole file:
  `.venv/bin/python -m pytest tests/test_plan_approval_launch_reliability_integration.py -n 12 -q -p no:randomly`
  -> 11 passed in 5.81s.

FAIL RATE: 1 of 1 observed full-parallel-lane runs; 0 of 2 reruns (one serial, one
isolated xdist). Does not reproduce serially and does not reproduce under xdist when the
file runs alone, so this looks like whole-suite contention rather than an in-file
ordering bug. The three sibling params of the same test passed in the same failing lane,
which points at a timing/scheduling assertion rather than a logic error.

CAVEAT: the failing lane's traceback was not captured (the run's tail was read after the
short summary), so the specific assertion is not yet known. Whoever works this should
first reproduce with `just test-contention` on this node to capture it.

TEST UNDER REPORT: `test_archive_publication_order_survives_inverted_scheduling` exercises
approved-plan archive publication ordering under inverted host/poller scheduling; the file
came from epic sase-s2 (`plan:202608/plan_approval_launch_reliability.md`, closed).

## Notes

[2026-10-26T17:57:24Z · 14m] Backlog triage 2026-10-26 (sase 60832648be, sase-core 4121de03): verified FIXED. 25565fca12 (08-29, after last +1 08-27) replaced the captured failing `assert started.wait(timeout=5)` in this test with wait_for_archive_start (30s, executor-future aware) and finally-release; 0 failures of any param in 1037 full-lane records since 09-26. tests/reproducible_flake_baseline.txt still lists [host_first-2]/[host_first-0]: add fixed-at when closing.

## +1 Evidence

> **+1** by `0bw--1` · 2026-08-23 14:35:17 EDT
> **Observed since:** 2026-08-23 14:31:30 EDT
>
> During stitch_type_filter verification, monitored just check-full p8z6s9ejrqtk (2026-08-23T18:14:26Z to 18:31:11Z) passed lint, SASE validation, committed-plan, and test-cost gates, then failed only selection-health --fail-on-new-flake. The flake gate named tests/test_plan_approval_launch_reliability_integration.py::test_archive_publication_order_survives_inverted_scheduling[host_first-2] above the committed baseline. This independently confirms the node blocks full verification; the stitch type filter diff does not touch plan approval, launch reliability, or artifact archive publication.

> **+1** by `0by--1` · 2026-08-23 15:53:28 EDT
> **Observed since:** 2026-08-23 15:47:21 EDT
>
> During proc shell row polish verification, monitored just check-full q94ckm0f0ap0 (2026-08-23T19:27:53Z to 19:47:04Z) passed the full test-cost lane and failed only selection-health --fail-on-new-flake. The gate again named tests/test_plan_approval_launch_reliability_integration.py::test_archive_publication_order_survives_inverted_scheduling[host_first-2] above the committed baseline. This diff touches Agents/proc-shell row rendering and launch proc metadata, not plan approval launch reliability or archive publication ordering.

> **+1** by `0ch` · 2026-08-24 11:55:41 EDT
> **Observed since:** 2026-08-24 11:10:22 EDT
>
> Independent recurrence during pool-launch-reservation verification on 2026-08-24: just test-scoped escalated to the full 14-worker lane and failed tests/test_plan_approval_launch_reliability_integration.py::test_archive_publication_order_survives_inverted_scheduling[host_first-2] with started.wait(timeout=5) returning False. The exact node passed immediately in isolation: .venv/bin/python -m pytest 'tests/test_plan_approval_launch_reliability_integration.py::test_archive_publication_order_survives_inverted_scheduling[host_first-2]' -q -> 1 passed. Current diff touches LLM model-alias reservation/redemption and validator syntax, not plan approval launch reliability or archive publication ordering.

> **+1** by `0cm` · 2026-08-24 13:42:09 EDT
> **Observed since:** 2026-08-24 13:04:19 EDT
>
> Independent recurrence during commit_obligation_instructions verification on 2026-08-24 at HEAD 45806495fa3905e8d279f1bc504a24a9f02461e2. `just check` escalated to the full fast suite and failed `tests/test_plan_approval_launch_reliability_integration.py::test_archive_publication_order_survives_inverted_scheduling[host_first-1]`. Immediate rerun of the whole parametrized node passed all 6 params in the same tree. This is the same full-lane/pass-isolation archive-publication ordering flake class as the existing host_first-2 task; current diff touches finalizer/xprompt/docs/memory instruction text, not plan approval launch reliability.

> **+1** by `sase-ug.land--4` · 2026-08-27 10:26:56 EDT
> **Observed since:** 2026-08-27 10:19:09 EDT
>
> Independent recurrence during epic sase-ug (Link Rail) landing on 2026-08-27. Monitored just check-full (proc en1yznv3q9dh, 13:54:50Z-14:18:07Z) at HEAD 259f39901 plus the sase-ug landing tree: 1 failed, 37806 passed, 12 skipped in 1226.63s, with this node as the only failure. All 13 lint gates, SASE validation and committed-plans passed.
>
> TRACEBACK NOW CAPTURED (the bead's stated first job). At tests/test_plan_approval_launch_reliability_integration.py:448, host_first branch: host_future = pool.submit(approve) followed by assert started.wait(timeout=5) -> False. The patched _archive_plan_for_approval side-effect never entered within 5s, so the failure is purely that the 2-worker ThreadPoolExecutor did not schedule the approve() future in time. No assertion inside archive() was reached, confirming a timing/scheduling assertion rather than a logic error in publication ordering.
>
> NEW MECHANISM EVIDENCE: the same gate's slowest-20 table recorded THIS node at 11.60s. The same node on the same unchanged tree runs at 1.94s inline (whole file: 9 passed in 23.11s) -- a ~6x slowdown that alone exceeds the test's own 5s Event budget. Host load average was 47.20 across 64 cores. That quantifies the contention hypothesis: the 5s wait is not a safety margin over the node's real cost under a loaded full-parallel lane.
>
> CAUSAL INDEPENDENCE FROM sase-ug, verified mechanically rather than by inspection: tools/select_tests --explain over the sase-ug dirty set builds a 64-file static import-graph closure, and tests/test_plan_approval_launch_reliability_integration.py is NOT in it. The epic's diff touches only ACE TUI link rail/trail/follow modules, styles.tcss, and link-rail tests; it has no import path to plan approval, launch admission, or archive publication.

## Lineage

```mermaid
flowchart TD
    n0["sase-sf: Flaky test_archive_publication_order_survives_inverted_scheduling[host_first-2] under the full parallel lane [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1ou.1][1] | verify closed status before pruning baseline entry | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1ou.1/README.md

<!-- sase:referenced-by:end -->
