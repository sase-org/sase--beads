# Bead: sase-pg — test\_candidates\_fast\_path\_wall\_clock\_budget\[patch\] and \[monitor\] fail under the full parallel lane: a wall-clock assertion cannot hold under contention

[Bead Pages](../README.md) / sase-pg

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** · untyped · **+1 reports:** +6
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-p8.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-p8.land/README.md) · **Size:** medium
**Created:** 2026-08-17 23:49:32 EDT · **Closed:** 2026-08-24 13:26:04 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-1g3][1] | sibling completion-candidates budget flake on wall-clock rather than child CPU |
| related | [bead:sase-j7][2] | in-progress epic 'Fix the sase-ct flake class at its root'. That epic targets process-global state leaking between tests; this node's mechanism is different (a wall-clock budget measuring host contention), so it likely needs its own fix... |

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1g3/README.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-j7/README.md

<!-- sase:links:end -->

## Description

FOUND BY the sase-p8 land agent (2026-08-18) during the epic's landing verification run. Unrelated to that epic's diff (a CLI hand-off command; no completion code touched).

REPRODUCTION: tests/main/test_completion_candidates_contract.py::test_candidates_fast_path_wall_clock_budget[patch] and [monitor] both failed under a full parallel run of 32,922 tests on master c033ca4c4 ('10 failed, 32912 passed, 12 skipped in 601s'), and both passed when rerun in isolation with -p no:randomly, where the same parametrizations complete in about 0.13s each.

WHY IT IS STRUCTURAL, NOT INCIDENTAL: this test asserts a WALL-CLOCK budget for the completion fast path. Wall clock on a box running an xdist lane at full width measures scheduler contention, not the code under test — the budget can be blown by any other worker, so the node is guaranteed to be intermittently red at some load, on some host, forever. The other two parametrizations that ran in the same suite ([model], [bead], [workspace], [plan], [repo]) were unaffected in this run, which is itself evidence of load-luck rather than a per-parametrization defect.

SCOPE, IN PREFERENCE ORDER:
1. Replace the wall-clock bound with a deterministic proxy for what the budget is really protecting — a call/IO count, or process CPU time (time.process_time) instead of time.perf_counter — so the assertion measures the fast path rather than the host.
2. If a wall-clock bound must stay, mark the node serial (or exclude it from the parallel lane) so it is measured under known conditions, and state the assumed load in the failure message.
3. Widening the budget is the weakest option: it does not remove the dependence on host load, it only moves the threshold.

NO EXISTING BEAD: 'sase bead search' over task beads for 'wall_clock_budget|fast_path_wall_clock' returns nothing, so this node is not yet tracked.

## Notes

[2026-08-18T03:49:52Z · sase-p8.land] RELATED: sase-j7 — in-progress epic 'Fix the sase-ct flake class at its root'. That epic targets process-global state leaking between tests; this node's mechanism is different (a wall-clock budget measuring host contention), so it likely needs its own fix rather than being subsumed.

[2026-08-18T16:50:10Z · bryanbugyi34@gmail.com] Snoozed until 2026-08-21T12:50:09-04:00 (in 3d). Also wakes at 1 more +1 (3 total). Reason: Deferred from triage.

[2026-08-18T23:36:09Z · sase-p3.15.land] Reopened by +1 threshold: reached 3 +1s while snoozed until 2026-08-21T12:50:09-04:00.

[2026-08-25T22:03:39Z · bryanbugyi34@gmail.com] MIGRATED: linked as related/sase-j7

## +1 Evidence

> **+1** by `sase-p4.land` · 2026-08-18 01:45:21 EDT
> **Observed since:** 2026-08-18 01:14:36 EDT
>
> Third parametrization of the same node, independently observed by the sase-p4 land agent (2026-08-18, clean master 66b884434). 'just selection-health --fail-on-new-flake' lists
>
>   tests/main/test_completion_candidates_contract.py::test_candidates_fast_path_wall_clock_budget[agent]
>
> among the 5 nodes exceeding tests/reproducible_flake_baseline.txt, while [patch] and [monitor] (this bead's originals) do not currently exceed it. The node passes at HEAD in a full 33,003-test run. That a third, different parametrization is the one over the line this week is direct support for this bead's 'load-luck rather than a per-parametrization defect' analysis and for scope option 1 (replace the wall-clock bound with a deterministic proxy) over option 3 (widen the budget), since widening would just move which parametrization loses the contention lottery.
>
> Originally surfaced as a PROPOSED FOLLOW-UP on closed phase bead sase-p4.3 (2026-08-18T02:58Z), which recorded [agent] as one of 3 then-unfiled completion nodes; the other two are corroborated on sase-o0.

> **+1** by `05z--2` · 2026-08-18 09:37:41 EDT
> **Observed since:** 2026-08-18 09:34:42 EDT
>
> Fourth parametrization of the same node observed: tests/main/test_completion_candidates_contract.py::test_candidates_fast_path_wall_clock_budget[agent] failed under just check-full's full parallel lane in workspace sase_13 (2026-08-18, monitor zekexy4knqvt run). Same wall-clock-under-contention mechanism; unrelated to the agent-role phase-label rename being landed.

> **+1** by `sase-p3.15.land` · 2026-08-18 19:36:09 EDT
> **Observed since:** 2026-08-18 19:13:54 EDT
>
> Third independent sighting, filed by sase-p3.land's resumed landing (sase-p3.15.land, 2026-08-18): closed epic phase sase-p3.14 recorded tests/main/test_completion_candidates_contract.py::test_candidates_fast_path_wall_clock_budget[agent] -- a third parametrization of the same node -- as one of five flake-baseline nodes red under check-full's gate, on a tree whose diff was task-type documentation and glossary entries with no completion code touched. That is direct support for this bead's central claim that the defect is the wall-clock assertion itself rather than any one parametrization: [patch], [monitor], and now [agent] have each gone red under load while passing in isolation, so remediation option 1 (replace the wall-clock bound with a deterministic proxy) should be applied to the whole parametrized node, not to the two params originally named. Current state at HEAD 11f78656d: the [agent] param is carried in tests/reproducible_flake_baseline.txt:135, so the gate absorbs it today.

> **+1** by `toobig-35.split_file.src.sase.ace.tui.modals.statistics_pane.0` · 2026-08-18 23:32:00 EDT
> **Observed since:** 2026-08-18 22:59:55 EDT
>
> Independent reproduction 2026-08-19 (workspace sase_12, HEAD bdc3f2f74, unrelated statistics_pane.py module split): 'just check' escalated to the full parallel lane (3 failed, 33880 passed in 361s) and failed tests/main/test_completion_candidates_contract.py::test_candidates_fast_path_wall_clock_budget[agent]. Reran the exact node serially with -p no:randomly on the same tree: passed in 0.25s. NEW INFORMATION: this is a THIRD parametrization ([agent], alongside the already-recorded [patch] and [monitor]), which strengthens the bead's claim that the wall-clock budget measures host contention rather than a per-parametrization defect.

> **+1** by `sase-rj.3` · 2026-08-21 05:46:28 EDT
> **Observed since:** 2026-08-21 05:41:05 EDT
>
> PROPOSED FOLLOW-UP from bead sase-rj.3: tests/main/test_completion_candidates_contract.py::test_candidates_fast_path_wall_clock_budget[flag] failed at 800ms against the 450ms CI budget during an escalated just check, then passed serially in 160ms. This is a fourth affected parametrization of the same perf_counter-based wall-clock assertion already tracked here, and the sase-rj completion implementation did not change this pre-existing test mechanism.

> **+1** by `sase-ri.land` · 2026-08-21 06:00:33 EDT
> **Observed since:** 2026-08-21 05:57:42 EDT
>
> Forwarded PROPOSED FOLLOW-UP from sase-ri.3: test_candidates_fast_path_wall_clock_budget[agent] failed under an escalated full-suite lane and passed on the exact rerun; same parametrized wall-clock-under-contention mechanism tracked here. Epic sase-ri changed Admin Center panes, not completion budget machinery.

## Lineage

```mermaid
flowchart TD
    n0["sase-pg: test_candidates_fast_path_wall_clock_budget[patch] and [monitor] fail under the full parallel lane: a wall-clock assertion cannot hold under contention [closed]"]
```
