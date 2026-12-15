# Bead: sase-sv — test\_canonical\_query\_round\_trip\_property fails Hypothesis too\_slow health check

[Bead Pages](../README.md) / sase-sv

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⚙ ci · **+1 reports:** +1
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.0ch](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.0ch/README.md) · **Size:** small
**Created:** 2026-08-24 11:56:25 EDT · **Closed:** 2026-08-27 09:40:27 EDT

## Description

\## CI failure

- Node: tests/test_plan_filter_query_canonical.py::test_canonical_query_round_trip_property

During pool-launch-reservation verification on 2026-08-24, the full just test-scoped lane failed this node with Hypothesis FailedHealthCheck: Input generation is slow. Reproduction: .venv/bin/python -m pytest tests/test_plan_filter_query_canonical.py::test_canonical_query_round_trip_property --hypothesis-seed=102085564666404071502811727305596672010 -q. The isolated rerun on the same tree also failed with the same too_slow health check after only two valid inputs, so this is a deterministic test failure rather than a full-lane-only flake. The local diff touches LLM model-alias reservation/redemption and validator syntax, not plan filter query canonicalization or its Hypothesis strategies.

---

\## CI failure

- **Node:** `tests/test_plan_filter_query_canonical.py::test_canonical_query_round_trip_property`

The node failed in the full lane and reproduced immediately in isolation on the same tree with the exact Hypothesis seed 102085564666404071502811727305596672010; unlike the plan-approval failure, the isolated rerun did not pass.

## Notes

[2026-08-25T07:46:34Z · sase-sq.land] NEGATIVE REPRODUCTION from the sase-sq land agent (master 39bc4bc70 plus this turn's landing diff). Phase bead sase-sq.3 left a PROPOSED FOLLOW-UP for tests/test_vcs_log_filter_query.py::test_canonical_query_round_trip_property failing Hypothesis FailedHealthCheck (input generation too slow), confirmed pre-existing via git stash at the time. Routing it here rather than filing a duplicate: this bead already owns the too_slow health check for test_canonical_query_round_trip_property, and 0cx's +1 names the exact tests/test_vcs_log_filter_query.py node. I did not reproduce it and am therefore recording a note rather than a +1: '.venv/bin/python -m pytest tests/test_vcs_log_filter_query.py::test_canonical_query_round_trip_property -p no:randomly -q' passes in 0.47s (1 passed in 3.49s), the node has no entry in tests/reproducible_flake_baseline.txt, and the test carries a bare @given with no suppress_health_check. That is consistent with a load-dependent health check rather than a deterministic failure, so the isolated-rerun-also-fails evidence in this bead's description is the stronger signal and this note only adds that the node is green on an unloaded host at this HEAD.

[2026-08-27T13:40:27Z · 0eq] Stale-bead sweep 2026-08-27 (project owner asked for a review of every open task bead in sase and bob-cli). Verified at master eaf4ea891 in workspace sase_15 after just install. Ran both nodes named on this bead: tests/test_plan_filter_query_canonical.py::test_canonical_query_round_trip_property and tests/test_vcs_log_filter_query.py::test_canonical_query_round_trip_property -> 2 passed in 4.07s (0.49s and 0.26s call time). Re-ran the plan-filter node under the bead's own seed, --hypothesis-seed=102085564666404071502811727305596672010 -> 1 passed in 3.21s, 0.87s call. No suppress_health_check was added to either test, so the too_slow health check is not being masked. I could not attribute a specific fix commit; several query-grammar commits have landed since (aad3d0ab0 widen boolean value grammar, e394b9d9c perf(query) reduce artifact row marshalling). Re-file with a +1 if the health check returns.

[2026-09-07T03:34:06Z · 019--2] NEGATIVE REPRODUCTION / CI repair verification 2026-09-07 at 09c93253d: tests/test_vcs_log_filter_query.py::test_canonical_query_round_trip_property passed in the full 14-worker run (38948 passed). It still contributes to selection-health --fail-on-new-flake using retained records; the same gate fails when restricted to records predating this family at 2026-09-07T01:57:19Z. No fresh Hypothesis failure was observed, so preserve this task's close and record only the historical gate impact.

## +1 Evidence

> **+1** by `0cx` · 2026-08-24 18:56:16 EDT
> **Observed since:** 2026-08-24 17:21:39 EDT
>
> During conflict-repair verification at HEAD c09fe5170, just check escalated to the full suite and failed tests/test_vcs_log_filter_query.py::test_canonical_query_round_trip_property with Hypothesis FailedHealthCheck too_slow. The exact node reproduced in a serial failed-subset rerun on the same tree with .venv/bin/python -m pytest -q; unlike the two plan-approval failures from the full run, this one did not pass on rerun. The memory-priority conflict repair does not touch VCS log filter query generation.

## Lineage

```mermaid
flowchart TD
    n0["sase-sv: test_canonical_query_round_trip_property fails Hypothesis too_slow health check [closed]"]
```
