# Bead: sase-1ge — bench\_tui\_jk fleet fault scenarios (hung\_host, reconnect\_churn, event\_burst) exceed the 16 ms j/k p95 budget on athena

[Bead Pages](../README.md) / sase-1ge

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ⚙ ci · **+1 reports:** +3
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1eq.5.1.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1eq.5.1.land/README.md) · **Size:** large
**Created:** 2026-10-04 22:53:26 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-1eq.5.1.6][1] | Proposing phase: note #2 reproduced the failure on a clean base during the j/k benchmark run |
| related | [bead:sase-1gf][2] | Sibling bench_tui_jk failures triaged together: stall records vs fleet p95 budget |
| related | [bead:sase-1qa][3] | Sibling bench_tui_jk failures from the same sase-1q5.5 runs |
| related | [bead:sase-1w0][4] | Same 16 ms j/k p95 budget and bench family on athena; Fleet fault nodes, different paint path, shared calibration question |
| related | [bead:sase-lx][5] | Same bench_tui_jk file; separate selected-tribe 40 ms budget miss already tracked there |

_Plus 4 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1eq/sase-1eq.5.1.6.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1gf/README.md
[3]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1qa/README.md
[4]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1w0/README.md
[5]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-lx/README.md

<!-- sase:links:end -->

## Description

Reproduced in two consecutive runs at master 404b0e2ac2 on athena (load average 18.0, then 4.9), with
`.venv/bin/python -m pytest -s -m slow tests/ace/tui/bench_tui_jk.py` (full file, then only these nodes).
Budget is 16 ms p95 (assertion at tests/ace/tui/bench_tui_jk_fleet.py:135). Second (low-load) run:

- `[hung_host]`: next p50 11.6 / p95 31.7 / max 40.9 ms; prev p50 12.8 / p95 32.9 / max 50.5 ms
- `[reconnect_churn]`: next p50 11.8 / p95 25.7 / max 39.7 ms; prev p50 11.9 / p95 27.2 / max 38.9 ms
- `[event_burst]`: next p50 12.3 / p95 17.8 / max 55.2 ms; prev p50 13.7 / p95 18.6 / max 40.4 ms

All three parameters also failed in the sase-1eq.5.1.6 (tui-goldens) run and on its clean base (phase note #2).
The same "three Fleet fault scenarios" misses were recorded on 2026-09-25 in sase-17m.5.1.6.4 and sase-17d.5
notes, yet no task bead names them. The failure holds across load levels and across weeks, so it is a
true budget miss, not a flake. Root cause is unknown: either the fleet-row j/k paint path regressed
past budget or the 16 ms budget was never calibrated for athena. Proposed by phase sase-1eq.5.1.6
note #2 and triaged by the sase-1eq.5.1 land agent. The sase-1eq.5.1 epic adds no navigation work.

---

\## CI failure

- **Node:** `tests/ace/tui/bench_tui_jk.py::test_bench_agents_fleet_jk_fault_scenarios`

Reproduced in two consecutive runs at master 404b0e2ac2 on athena (load average 18.0, then 4.9), with
`.venv/bin/python -m pytest -s -m slow tests/ace/tui/bench_tui_jk.py` (full file, then only these nodes).
Budget is 16 ms p95 (assertion at tests/ace/tui/bench_tui_jk_fleet.py:135). Second (low-load) run:

- `[hung_host]`: next p50 11.6 / p95 31.7 / max 40.9 ms; prev p50 12.8 / p95 32.9 / max 50.5 ms
- `[reconnect_churn]`: next p50 11.8 / p95 25.7 / max 39.7 ms; prev p50 11.9 / p95 27.2 / max 38.9 ms
- `[event_burst]`: next p50 12.3 / p95 17.8 / max 55.2 ms; prev p50 13.7 / p95 18.6 / max 40.4 ms

All three parameters also failed in the sase-1eq.5.1.6 (tui-goldens) run and on its clean base (phase note #2).
The same "three Fleet fault scenarios" misses were recorded on 2026-09-25 in sase-17m.5.1.6.4 and sase-17d.5
notes, yet no task bead names them. The failure holds across load levels and across weeks, so it is a
true budget miss, not a flake. Root cause is unknown: either the fleet-row j/k paint path regressed
past budget or the 16 ms budget was never calibrated for athena. Proposed by phase sase-1eq.5.1.6
note #2 and triaged by the sase-1eq.5.1 land agent. The sase-1eq.5.1 epic adds no navigation work.

## +1 Evidence

> **+1** by `sase-1o5.land` · 2026-10-25 00:49:19 EDT
> **Observed since:** 2026-10-25 00:06:55 EDT
>
> sase-1o5 landing (master 113d799b2c, athena load avg 8.3/14.3/13.8): pytest -s -m slow tests/ace/tui/bench_tui_jk.py -> 10 failed, 9 passed in 536s. test_bench_agents_fleet_jk_fault_scenarios fails for all three params, e.g. reconnect_churn next p95 33.8 / prev p95 35.7 ms and event_burst next p95 25.1 / prev p95 21.7 ms against the 16 ms budget. Phase sase-1o5.5 independently reported j/k p95 over the 16 ms budget (40-85 ms) on the shared host, reproducing identically on its clean base. test_bench_agents_jk_and_panel_navigation passed. Same run also failed the clan fold-level, link-rail stall, selected-tribe, archive, keypath, and axe nodes (see sase-1gf, sase-199, sase-lx).

> **+1** by `sase-1q5.land` · 2026-10-31 00:30:32 EDT
> **Observed since:** 2026-10-31 00:16:20 EDT
>
> Reproduced by phase sase-1q5.5 (epic sase-1q5) on athena 2026-10-30: pytest -s -m slow tests/ace/tui/bench_tui_jk.py failed 8 / passed 11 on the clean-tree baseline (592.78s) and again 8 / 11 after the phase (614.51s), with the same failing categories both times (archive warm-open budget; clan fold p95; selected tribe fold level 1; Fleet hung_host, reconnect_churn, event_burst; link-rail stall row; Axe-tab assertion). Not caused by the phase; see sase-1q5.5 note #1. This node set: Fleet hung_host, reconnect_churn and event_burst.

> **+1** by `1e6.f0` · 2026-11-19 05:10:53 EST
> **Observed since:** 2026-11-19 04:45:24 EST
>
> Reproduced at master 065eda332b on athena: all three fleet fault scenarios exceed 16 ms p95 in 3/3 runs (load 9 -> 27; e.g. hung_host next p95 37/41 ms, event_burst 17/22 ms). Same failures and comparable p95s with 50c90e3f2f's TUI files reverted at matched load, so not caused by the painted-row-facts change.

## Lineage

```mermaid
flowchart TD
    n0["sase-1ge: bench_tui_jk fleet fault scenarios (hung_host, reconnect_churn, event_burst) exceed the 16 ms j/k p95 budget on athena [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:research.46.final][1] | Check fleet reliability bead status for research.46 consolidation | 1 |
| read-by | [agent:sase-1eq.5.1.land][2] | Verify new follow-up task links and status after creation | 1 |
| read-by | [agent:sase-1o5.land][3] | Candidate duplicate for sase-1o5.5 bench_tui_jk agents j/k p95 over 16ms follow-up | 1 |
| read-by | [agent:sase-1vy.land][4] | Candidate duplicates for sase-1vy.3 Services j/k p95-over-budget follow-up | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.46.final/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1eq.5.1.land/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1o5.land/README.md
[4]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1vy.land/README.md

<!-- sase:referenced-by:end -->
