# Bead: sase-199 — Axe j/k benchmark captures Agents-tab samples under load

[Bead Pages](../README.md) / sase-199

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⨯ bug · **+1 reports:** +4
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-17m.5.1.6.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-17m.5.1.6.land.md) · **Size:** large
**Created:** 2026-09-25 09:56:41 EDT · **Closed:** 2026-11-28 08:21:34 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-1w0][1] | Fixed by a4bbd29cba; that sample-window isolation is what unmasked this p95 miss |
| related | [bead:sase-lx][2] | Same j/k benchmark file and host-load window, but Axe sample-window contamination differs from the selected-tribe latency miss |

_Plus 5 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1w0/README.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-lx/README.md

<!-- sase:links:end -->

## Description

Proposed by sase-17m.5.1.6.4 note #2. During agent-session cutover verification, test_bench_axe_jk failed its exact tab-set assertion with Agents samples mixed into the Axe window. The same failure appeared on the post-epic tree and pre-epic 02c4b029a under the same host load, so it is not caused by the rename. Investigate the sample-window boundary around before = len(_read_samples(_perf_jsonl)) and isolate the Axe measurements without relaxing the performance budget.

---

\## Bug

- **Location:** `tests/ace/tui/bench_tui_jk_panes.py::test_bench_axe_jk`

Run pytest -s -m slow tests/ace/tui/bench_tui_jk.py under shared-host load; compare pre-epic 02c4b029a. The assertion at bench_tui_jk_panes.py:98 can see both agents and axe tab samples.

The Axe j/k performance gate fails before latency evaluation and cannot validate its p95 budget reliably.

## Notes

[2026-11-28T13:21:34Z · sase-1vy.land] Fixed by epic sase-1vy phase .3, commit a4bbd29cba. test_bench_axe_jk now starts on SERVICES_TAB without Tab presses and asserts the tab before and after measurement. It selects rows by app_instance_id + services tab + next/prev + perf_counter window instead of a row-count slice, drains the PerfWriter FIFO via a sentinel, and proves that the durable window holds every measured keypress exactly once. test_bench_tui_jk_sample_window.py covers mixed rows, delayed publication, invalid capture, and a collection-path guard that fails on the old slice. The phase's slow runs show the window complete, with tab == services only. The now-reachable p95 budget miss (34-39 ms next) reproduces on the clean base and is tracked separately as sase-1w0.

## +1 Evidence

> **+1** by `sase-1eq.5.1.land` · 2026-10-04 22:53:04 EDT
> **Observed since:** 2026-10-04 22:15:14 EDT
>
> Reproduced at master 404b0e2ac2 by the sase-1eq.5.1 land agent: the full 'pytest -s -m slow tests/ace/tui/bench_tui_jk.py' run (load avg 18) failed test_bench_axe_jk at tests/ace/tui/bench_tui_jk_panes.py:90, assert {str(sample['tab']) for sample in samples} == {'axe'}, so non-axe samples were captured. The sase-1eq.5.1.6 phase also reproduced it on a clean base.

> **+1** by `sase-1q5.land` · 2026-10-31 00:30:49 EDT
> **Observed since:** 2026-10-31 00:16:20 EDT
>
> Reproduced by phase sase-1q5.5 (epic sase-1q5) on athena 2026-10-30: pytest -s -m slow tests/ace/tui/bench_tui_jk.py failed 8 / passed 11 on the clean-tree baseline (592.78s) and again 8 / 11 after the phase (614.51s), with the same failing categories both times (archive warm-open budget; clan fold p95; selected tribe fold level 1; Fleet hung_host, reconnect_churn, event_burst; link-rail stall row; Axe-tab assertion). Not caused by the phase; see sase-1q5.5 note #1. This node: the Axe-tab assertion.

> **+1** by `sase-1sy.land` · 2026-11-15 13:44:03 EST
> **Observed since:** 2026-11-15 13:37:28 EST
>
> Landing triage of PROPOSED FOLLOW-UP from sase-1sy.3 note #1 (2026-11-15T18:28:28Z): that phase independently reports bench_tui_jk slow failures identical on its clean base and feature tree, specifically test_bench_axe_jk expecting axe but collecting another tab. Current 0c929393a5 still has the same unfiltered sample-window assertion at tests/ace/tui/bench_tui_jk_panes.py:87-91. This is the existing Axe sample-contamination defect, not bead-preview work. Lander reviewed the source and phase evidence; did not rerun the slow benchmark. No new duplicate task.

> **+1** by `1e6.f0` · 2026-11-19 05:10:48 EST
> **Observed since:** 2026-11-19 04:45:24 EST
>
> Still fails at master 065eda332b on athena: test_bench_axe_jk fails the exact tab-set assertion at tests/ace/tui/bench_tui_jk_panes.py:91 in 3/3 runs (load 9-27), and fails identically with the 14 TUI files of 50c90e3f2f (Agents-tab painted-row-facts / j/k self-heal) reverted, so that change neither caused nor fixed it.

## References

- file:explicit:c1b4bdfa5d04bf58b7338f83

## Lineage

```mermaid
flowchart TD
    n0["sase-199: Axe j/k benchmark captures Agents-tab samples under load [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:research.6s.cdx][1] | Check preexisting notification-related issues and their current resolution | 1 |
| read-by | [agent:sase-1eq.5.1.6--3][2] | Need the existing task details for AXE j/k benchmark sample contamination | 1 |
| read-by | [agent:sase-1eq.5.1.land][3] | Check j/k benchmark, output-variable PNG, and launch-context flake trackers for sase-1eq.5.1 follow-up triage | 1 |
| read-by | [agent:sase-1o5.land][4] | Candidate duplicate for sase-1o5.5 bench_tui_jk p95 over budget follow-up | 1 |
| read-by | [agent:sase-1vy.land][5] | Verify close status after landing closes | 2 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.6s.cdx/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1eq.5.1.6.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1eq.5.1.land/README.md
[4]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1o5.land/README.md
[5]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1vy.land/README.md

<!-- sase:referenced-by:end -->
