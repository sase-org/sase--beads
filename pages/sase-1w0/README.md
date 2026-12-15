# Bead: sase-1w0 — test\_bench\_axe\_jk Services (Axe) cached j/k exceeds its 16 ms p95 budget on athena, now that sample isolation lets latency evaluation run

[Bead Pages](../README.md) / sase-1w0

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ⚙ ci
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1vy.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1vy.land/README.md) · **Size:** large
**Created:** 2026-11-28 08:14:53 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-199][1] | Fixed by a4bbd29cba; that sample-window isolation is what unmasked this p95 miss |
| related | [bead:sase-1ge][2] | Same 16 ms j/k p95 budget and bench family on athena; Fleet fault nodes, different paint path, shared calibration question |
| related | [bead:sase-lx][3] | Same bench_tui_jk file and host-load window; separate selected-tribe 40 ms budget miss |

_Plus 3 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-199/README.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1ge/README.md
[3]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-lx/README.md

<!-- sase:links:end -->

## Description

Proposed by phase sase-1vy.3 (PROPOSED FOLLOW-UP note #1) of epic sase-1vy; filed by
the sase-1vy land agent.

Before a4bbd29cba (sase-1vy.3, the sase-199 fix), `test_bench_axe_jk` failed its
exact tab-set assertion before it reached latency evaluation, so its 16 ms p95 budget
was never actually enforced. With the Services sample window isolated (bench starts on
`SERVICES_TAB`, selects rows by app_instance_id + services tab + next/prev +
perf_counter window, and proves the durable window is complete), the latency assertion
now runs and fails:

- fixed tree, run 1: next p95 34.31 ms / prev p95 13.53 ms (20 + 20 samples,
  tab == services, window-complete passes)
- fixed tree, run 2: next p95 38.63 ms / prev p95 34.13 ms
- clean base (pre-fix HEAD): next p95 35.60 ms / prev p95 31.60 ms, plus the old
  tab-set contamination failure at bench_tui_jk_panes.py:91

So the over-budget latency reproduces identically on and off the feature tree; the
sample-window fix uncovered it but did not cause it.

Repro: `.venv/bin/python -m pytest -s -m slow tests/ace/tui/bench_tui_jk_panes.py::test_bench_axe_jk`
(or the full `tests/ace/tui/bench_tui_jk.py` re-export) on athena under ordinary
shared-host load.

Do not weaken `_AXE_P95_BUDGET_MS` (tests/ace/tui/_bench_tui_jk_helpers.py) to get
green. Root cause is unknown: either the cached Services/Axe j/k paint path regressed
past budget, or the 16 ms budget was never calibrated for a loaded athena (the same open
question as sase-1ge for the Fleet fault scenarios). Profile the Services j/k
key-to-paint path first, using the per-sample perf rows the bench now isolates.

---

\## CI failure

- **Node:** `tests/ace/tui/bench_tui_jk_panes.py::test_bench_axe_jk`

Three slow runs over two trees all exceed 16 ms p95 on next (34.3, 38.6, 35.6 ms), with complete, correctly scoped 20+20 sample windows; the clean base shows the same latency, so this is a persistent budget miss rather than an intermittent failure.

## Lineage

```mermaid
flowchart TD
    n0["sase-1w0: test_bench_axe_jk Services (Axe) cached j/k exceeds its 16 ms p95 budget on athena, now that sample isolation lets latency evaluation run [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:research.6s.cdx][1] | Check preexisting notification-related issues and their current resolution | 1 |
| read-by | [agent:research.6s.cld][2] | Assess pending triage gate surfaced in athena notification inbox for research report | 1 |
| read-by | [agent:sase-1vy.land][3] | Verify links and status after creating the follow-up task | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.6s.cdx/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.6s.cld/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1vy.land/README.md

<!-- sase:referenced-by:end -->
