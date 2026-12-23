# Bead: sase-23k.1.2 — Forecast charts in the Overview

[Bead Pages](../README.md) / [sase-23k.1](sase-23k.1.md) / sase-23k.1.2

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.sase-23k.plan](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.research.sase-23k.plan.md) · **Assignee:** `sase-23k.1.2` · **Size:** medium
**Created:** 2026-12-22 20:35:07 EST · **Closed:** 2026-12-23 00:07:37 EST
**Plan:** [202612/usage\_trend\_forecast.md](https://github.com/sase-org/sase--plans/blob/main/202612/usage_trend_forecast.md)

## Description

overview: build the shared time axis and allowance chart, and rebuild the Overview table around them for the CLI and the Admin Center.

## Notes

[2026-12-23T05:07:26Z · sase-23k.1.2] CONTRACT FOR THE DRILLDOWN AND REPORT PHASES. Model: src/sase/stats/render/usage_timeline.py has usage_axis(windows, range_start_ts, range_end_ts, now_ts, all_time, width, timezone) -> UsageTimeAxis | None (None = no samples), usage_timeline(window, axis) -> columns + now_column + hidden_resets, and axis.column_of(ts) for placing labels. Drawing: usage_charts.usage_forecast_chart(timeline, ctx, rows=10, fill_style, forecast_style) is always exactly rows x axis.width; usage_axis_lines(axis, ctx) returns the label and rule lines. Colors: usage_burn.burn_forecast_style and provider_palette.provider_idle_bar_style. Realistic 84-120 bucket fixtures: tests/stats/_usage_history_fixtures.py (history_window, history_view); the Usage goldens use them too. TWO RULES BEYOND THE PLAN: (1) a bucket split by a real reset contributes its last reading to columns after the reset, otherwise wide pages hatch 'empty' after a reset; (2) an idle window's hypothetical projected_exhaustion_ts does not stretch the axis, because nothing draws it. FOR THE REPORT PHASE: usage_overview._numeric accepts NaN and _column_widths assumes cycles is a list; the typed core wire cannot send either, but a finite check is worth adding when that file is next edited.

[2026-12-23T05:07:37Z · sase-23k.1.2] Overview rebuilt around one shared time axis with four-row % left charts, forecasts to the next reset, and stacked layout below 76 columns. Verified: page sweep at every width 56-262 (a one-cell crop is caught), about 21,000 fuzzed pages with no crash or overflow, chart click opens its provider, three Usage goldens refreshed, inspected, and clean under TZ=UTC (help golden unchanged), live sase stats usage and live Admin Center match the 7-day mock-up. sase tool run check 98dafdac725e: every lint gate passed; its scoped lane escalated to the full suite with 69259 passed, 3 failed. (1) test_statistics_legends_states expected the old '% used' footer: mine, fixed, then all 655 Statistics, stats, and related tests passed; the full check was not rerun after that one-string test edit. (2) test_app_import_budget is red on the base commit too (11,904,411 over the 11,896,376 cap; this phase adds 205 bytes) and is already repaired on master by 859f17bd07. (3) test_admitted_run_executes_its_child_once is the load flake tracked by sase-1xh and passes alone.

## Dependencies

- **Blocks:** [sase-23k.1.3](sase-23k.1.3.md) ✓ · ⧖ 2026-12-22

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-23k.1.2](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-23k.1.2/README.md) | [sase-23k.1.2](sase-23k.1.2.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`297536e`](https://github.com/sase-org/sase/commit/297536e1b4c75f1f3a6518f16a4ee339e0f2643f) | feat(stats): chart what is left with a forecast in the Usage Overview | [sase-23k.1.2](sase-23k.1.2.md) | 2026-12-23 00:10:19 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-23k.1.2][1] | Need the phase scope and design file | 1 |
| read-by | [agent:sase-23k.1.3][2] | What the prior phase landed | 1 |
| read-by | [agent:sase-23k.1.4][3] | Notes left by earlier phases | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-23k.1.2/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-23k.1.3/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-23k.1.4/README.md

<!-- sase:referenced-by:end -->
