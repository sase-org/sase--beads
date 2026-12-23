# Bead: sase-23k.1.3 — Large forecast chart and period bars in the Drilldown

[Bead Pages](../README.md) / [sase-23k.1](sase-23k.1.md) / sase-23k.1.3

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.sase-23k.plan](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.research.sase-23k.plan.md) · **Assignee:** `sase-23k.1.3` · **Size:** medium
**Created:** 2026-12-22 20:35:08 EST · **Closed:** 2026-12-23 01:51:39 EST
**Plan:** [202612/usage\_trend\_forecast.md](https://github.com/sase-org/sase--plans/blob/main/202612/usage_trend_forecast.md)

## Description

drilldown: replace the hero chart with the large forecast chart, turn the reset ledger into period bars, and fix the Samples column.

## Notes

[2026-12-23T06:51:21Z · sase-23k.1.3] CONTRACT FOR THE REPORT AND BURN-STRIP PHASES. The Drilldown chart lives in src/sase/stats/render/usage_drilldown_chart.py: usage_drilldown_chart() builds the axis for the focused window alone, then joins [10 chart rows, axis rule, axis labels] behind a five-cell gutter. The burn strip belongs between the chart rows and the axis rule; add its scale in _gutter_marks. Append the gutter as a span (Text.assemble), never as a base style: a dim base style fades the whole chart, and only the golden showed it. Notes under the chart (N resets not drawn, safe pace) are the panel subtitle. Shared helpers now in usage_charts.py: UsageCell, usage_chart_cells, usage_cell_lines, usage_fill_style, usage_no_chart_note; clock_text is in usage_burn.py; usage_safe_pace is in usage_timeline.py. Periods are in usage_periods.py. CHOICES BEYOND THE PLAN: the axis rule sits directly under the chart with labels below it, so ticks point at their labels (the mock-up had them reversed); a period reports what it still had at its END, and the active one uses the live reading so it agrees with the header; an unused active period is left out like any other; Local Activity is always stacked under Periods, no longer beside it from 108 columns. DOCS TO UPDATE in the report phase: docs/reference/tui/machines-and-tools.md still says 8-row hero chart and Reset Cycles & Low Incidents ledger, and the safe-pace line needs a sentence.

[2026-12-23T06:51:27Z · sase-23k.1.3] PROPOSED FOLLOW-UP: Drilldown Windows table wraps long window names over 5 to 7 lines at 56 columns — the Window column gets only 5 cells there; it predates this phase and now sits between the chart and the periods. Shortening the name with an ellipsis would fix it.

[2026-12-23T06:51:39Z · sase-23k.1.3] Drilldown rebuilt in page order header, 10-row forecast chart, Windows, Periods, Local Activity. Chart has a 100/50/0% gutter, direct now/empty/reset labels that hide nothing, and a safe-pace line when the allowance runs out. The reset ledger is now period bars with unused share and how each ended (reset_kind), max eight, plus one lowest-reading line. Samples prints sample_count. usage_band_chart deleted. Verified: sase tool run check b8f10841139d4be6970e364f21ff9e74 succeeded, every lint gate and the scoped tests; 37 new Drilldown tests cover 56, 80, 102, 120 and 200 columns, 210 crowded-label charts, each period ending, unused 5-hour periods, past range, ASCII, no history; Drilldown golden refreshed, inspected, and clean under TZ=UTC; live Admin Center screenshot matches the mock-up except the burn strip.

## Dependencies

- **Depends on:** [sase-23k.1.2](sase-23k.1.2.md) ✓ · ⧖ 2026-12-22
- **Blocks:** [sase-23k.1.4](sase-23k.1.4.md) ✓ · ⧖ 2026-12-22

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-23k.1.3](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-23k.1.3/README.md) | [sase-23k.1.3](sase-23k.1.3.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`38f6883`](https://github.com/sase-org/sase/commit/38f68838c389274f9ca7e0730cba860990f28837) | feat(stats): lead the Usage Drilldown with a large forecast chart | [sase-23k.1.3](sase-23k.1.3.md) | 2026-12-23 01:53:25 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-23k.1.3][1] | Need the phase scope and design file | 1 |
| read-by | [agent:sase-23k.1.4][2] | Notes left by earlier phases | 1 |
| read-by | [agent:sase-23k.1.6][3] | Need Drilldown chart layout notes that burn strip builds on | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-23k.1.3/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-23k.1.4/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-23k.1.6/README.md

<!-- sase:referenced-by:end -->
