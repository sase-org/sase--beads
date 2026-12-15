# Bead: sase-1fp — Overlay-dock the prompt bar so \<space\> reveals within the 60 ms key-to-paint target

[Bead Pages](../README.md) / sase-1fp

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1ex.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1ex.land.md) · **Size:** large
**Created:** 2026-10-03 12:17:03 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-1ex.11][1] | Hot spare already landed; overlay docking is the next lever for the missed space target |

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1ex/sase-1ex.11.md

<!-- sase:links:end -->

## Description

\## Feature proposal

Run the overlay-docked prompt bar experiment, so the plain `<space>` home prompt can reveal within the 60 ms key-to-paint p95 target set by epic sase-1ex (plan:202610/prompt_space_and_project_cycle_latency.md).

sase-1ex's acceptance bench (sase-1ex.12 note #1, 2026-10-03) shows the target was missed even with the hidden hot spare landed (sase-1ex.11):
- first_space: 321 -> 102 ms;
- steady_space p50/p95: 169/243 -> 114/143 ms;
- the plan's 110 ms fallback target was also missed.

The ctrl+n/p targets were met (burst p95 12 ms, handler about 1 ms). The remaining cost is the reflow and paint of revealing a bar docked inside the main layout. Docking the bar as an overlay layer would avoid re-laying out the Agents/Artifacts panes on reveal. Measure it first with tests/ace/tui/bench_prompt_bar_keys.py (first_space, steady_space) against the sase-1ex.12 numbers, then decide.


The sase-1ex plan lists overlay-docking the prompt bar as an explicit non-goal, because it changes UX: the bar would cover content instead of pushing the layout. The plan requires recording it as a follow-up when the space target is missed (space-hot-spare phase, Bench step). It needs its own design and UX decision, so it does not belong in the epic's landing.

## Lineage

```mermaid
flowchart TD
    n0["sase-1fp: Overlay-dock the prompt bar so &lt;space&gt; reveals within the 60 ms key-to-paint target [ready]"]
```
