# Bead: sase-23k.1.6 — Burn strip in the Drilldown

[Bead Pages](../README.md) / [sase-23k.1](sase-23k.1.md) / sase-23k.1.6

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.sase-23k.plan](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.research.sase-23k.plan.md) · **Assignee:** `sase-23k.1.6` · **Size:** small
**Created:** 2026-12-22 20:35:09 EST · **Closed:** 2026-12-23 04:45:36 EST
**Plan:** [202612/usage\_trend\_forecast.md](https://github.com/sase-org/sase--plans/blob/main/202612/usage_trend_forecast.md)

## Description

burn-strip: move sase's core pin past the new field and draw burn per column under the Drilldown chart.

## Notes

[2026-12-23T09:45:21Z · sase-23k.1.6] PROPOSED FOLLOW-UP: the Drilldown golden stops above the burn strip — config_center_statistics_usage_drilldown_120x40 shows only the first 40 rows, so the strip, axis, Windows and Periods are below the fold and only the scrollbar changed here. A taller or scrolled golden would cover them; until then unit tests and a live capture do.

[2026-12-23T09:45:36Z · sase-23k.1.6] Drilldown draws a three-row burn strip under the chart on the same past columns: provider color, own scale in the gutter, blank row above, caption "burned per column". usage_column_burn (usage_timeline.py) spreads each bucket by time, so the columns add up to Burned; no strip when the field is missing or nothing burned. PIN: sase-core-revision.txt needed no change. 485c1d4aa4 already moved it to c0cf2675, which contains burn-bins 2471ec66, and just ratchet-core-revision --check exits 0. CHOICE BEYOND THE PLAN: the scale ends just above the tallest bar, with one decimal below 10 (3.2%), instead of a rounded number. Verified: sase tool run check 78efaf12bd89fe9febad026af089bfdc succeeded, every gate and the scoped tests; new tests cover the sum at 2 to 250 columns over 1, 7 and 30 days and all-time, bucket splits, missing field, zero burn, scale labels, color and ASCII; Drilldown golden refreshed, inspected (only its scrollbar moved) and clean under TZ=UTC; live Admin Center capture at 120x56 matches the mock-up, and a 1h Codex range with no burn draws no strip.

## Dependencies

- **Depends on:** [sase-23k.1.4](sase-23k.1.4.md) ✓ · ⧖ 2026-12-22
- **Depends on:** [sase-23k.1.5](sase-23k.1.5.md) ✓ · ⧖ 2026-12-22

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-23k.1.6](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-23k.1.6/README.md) | [sase-23k.1.6](sase-23k.1.6.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`779580b`](https://github.com/sase-org/sase/commit/779580b90678438f7a1684c24080eb6d09896eaa) | feat(stats): show when the allowance burned in the Usage Drilldown | [sase-23k.1.6](sase-23k.1.6.md) | 2026-12-23 04:48:02 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-23k.1.5][1] | Check how the dependent phase consumes burn | 1 |
| read-by | [agent:sase-23k.1.6][2] | Check for new notes before closing | 2 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-23k.1.5/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-23k.1.6/README.md

<!-- sase:referenced-by:end -->
