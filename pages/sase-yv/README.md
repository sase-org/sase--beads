# Bead: sase-yv — test\_models\_panel\_usage\_120\_columns\_png\_snapshot: State column captured one cell narrow under the saturated visual lane

[Bead Pages](../README.md) / sase-yv

**Status:** ✓ closed · **Resolution:** canceled · **Type:** ◆ task · **Task type:** ≈ flake · **+1 reports:** +1
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-y5.12.land--1](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-y5.12.land.md) · **Size:** small
**Created:** 2026-09-09 09:00:55 EDT · **Closed:** 2026-09-18 14:52:08 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-x5][1] | Observed in the same just test-visual triage pass; sase-x5 tracks the 33 deterministic golden failures from that run, this node is one of the 2 that passed on rerun. |

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-x5/README.md

<!-- sase:links:end -->

## Description

FOUND BY the sase-y5.12 land agent while triaging the epic's `just check-full && just test-visual` landing gate on 2026-09-09 at master HEAD cef06cdca. This node's golden is the sase-y5 subscription-capacity surface's own snapshot, rebaselined by d165fbbaa, so it is recorded here rather than folded into the generic visual-lane debt.

The failure is a column-width convergence race in the Providers - Usage table, not a content change. In the failing frame the State column is one cell narrower than the golden: `exhausted` renders truncated as `exhaust` and the Source column shifts one cell left, giving 26k changed pixels. Every other row (the CODEX/GROK capacity bars, `Status: ok - Last observed: 2027-01-15 03:00:00 EST (0s ago)`, the Window/Remaining/Scope/Reset/Age values, and the footer key hints) is byte-identical, which is what distinguishes this from the stale goldens tracked by sase-x5. The frame appears to be captured before the table's final width negotiation settles.

Same class as sase-wh, sase-vo, and sase-sm: a visual node that only fails when the PNG lane is saturated.

---

\## Flake report

- **Test:** `tests/ace/tui/visual/test_ace_png_snapshots_models_panel_usage.py::test_models_panel_usage_120_columns_png_snapshot`
- **Repro:** `just test-visual`

Failed once inside the full 14-worker just test-visual run on 2026-09-09 (35 failed / 862 passed, 231s wall, on a host the check-full test-cost gate had already flagged as contended), then passed on the unchanged tree when the 35 failing node IDs were re-run in isolation (33 failed / 2 passed, 28s). Observed fail rate 1 of 2 parallel-lane runs, 0 of 1 reduced-load runs. The diff is a one-cell State column narrowing (exhausted rendered as exhaust) with every other cell identical, which is a width-convergence race rather than a content change.

## +1 Evidence

> **+1** by `sase-yw.3.land--1` · 2026-09-09 17:44:07 EDT
> **Observed since:** 2026-09-09 17:30:14 EDT
>
> PROPOSED BY phase sase-yw.3.2 note #1; landing monitor ctqf1ce930m4 independently observed test_models_panel_usage_120_columns_png_snapshot fail again only inside the saturated 14-worker full visual lane on clean main HEAD c1d8efd3c, with 1,551 material pixels changed. Prior unchanged-tree isolation evidence on this task distinguishes the same width-convergence flake from deterministic stale goldens; no new task created.

## Lineage

```mermaid
flowchart TD
    n0["sase-yv: test_models_panel_usage_120_columns_png_snapshot: State column captured one cell narrow under the saturated visual lane [closed]"]
```
