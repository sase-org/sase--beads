# Bead: sase-23k.1 — Usage Trend charts that show what is left and whether it lasts

[Bead Pages](../README.md) / [sase-23k](README.md) / sase-23k.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.sase-23k.plan](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.research.sase-23k.plan.md) · **Assignee:** `sase-23k.1.land`
**Created:** 2026-12-22 20:35:07 EST · **Closed:** 2026-12-23 05:51:45 EST
**Plan:** [202612/usage\_trend\_forecast.md](https://github.com/sase-org/sase--plans/blob/main/202612/usage_trend_forecast.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/usage_trend_forecast.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 4 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--plans/blob/main/202612/usage_trend_forecast.md

<!-- sase:links:end -->

## Description

`sase stats usage` and Admin Center → Statistics → Usage draw each allowance as a wide chart of what is left over time, continued as a forecast to its next reset, and no chart is ever cropped at any supported width.

## Notes

[2026-12-23T10:51:45Z · sase-23k.1.land] VERIFIED at sase 45b09b890e and sase-core d471085c.

Scope: read all six phases, their notes, the plan, and the code of sase commits 297536e1b4, 38f68838c3, 74037ddc79, 779580b906 and sase-core commits 9688bd21, 2471ec66. All five DECISIONS are honored (chart_level=left, cards_below=yes, burn_strip=yes, rename_trend=no, threshold_colors=no). No phase used NO COMMIT. No epic symbols.

Tests: 347 stats, 207 Statistics pane, and 69 sase-core history tests pass; the three Usage goldens are clean in check mode; just symvision passes with sase-bob open.

Live data: 54 Overview pages (1h, 24h, 7d, all, 30d, 90d x weekly, session, all x 80, 102, 150 columns) all fit their width. Markdown lists the same windows as the terminal for every group at 24h, 7d and all. Buckets add up to Burned in every window I checked (agy, claude and codex at 24h, 7d, all and 2026-12-21). Admin Center captures of the Overview and the claude Drilldown match the mock-ups. Real history is only 4.8 days long, so 30 and 90 days were also checked on a scratch copy of the store repeated back to 89 days. agy: 7-day burn 61.1% with no false reset; sase-23c is closed with 9688bd21.

Integration: commits since the epic began are bead, finalizer, pipe and refactor work; none touches or duplicates the Usage code. 45b09b890e moved the core pin to d471085c, which still contains both core commits. No integration edit was needed.

CI: Master Gate is red, but not from this epic. The startup import budget broke at 485c1d4aa4 (sase-23l), 74037ddc79 left the measured size unchanged, and sase-23j.1.3 owns the repair. The other failures are the known flakes sase-1zf and sase-20e, already corroborated with these runs.

FOLLOW-UPS: filed sase-23s (j/k selects a provider below the fold; the plan asked for it), sase-23t (Windows table wraps long names, from sase-23k.1.3 #2), sase-23u (taller Drilldown golden, from sase-23k.1.6 #1). Not filed because they were already tracked, so +1 instead: sase-20b (symvision without sase-bob, sase-23k.1.4 #2), sase-uz (sase-23k.1.4 #3), sase-1vv (sase-23k.1.5 #1). None is caused by this epic.

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-23k.1.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-23k.1.land/README.md) | [sase-23k.1](sase-23k.1.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase--plans | [`sase--plans@c51c287`](https://github.com/sase-org/sase--plans/commit/c51c2874df31c40f86fda3b46bd067f63b6a48cd) | chore(plans): mark the usage trend forecast epic done | [sase-23k.1](sase-23k.1.md) | 2026-12-23 05:53:49 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-23k.1.2][1] | Need parent epic context and decisions | 1 |
| read-by | [agent:sase-23k.1.3][2] | Parent epic notes and phase state | 1 |
| read-by | [agent:sase-23k.1.4][3] | Epic notes for phase 4 | 1 |
| read-by | [agent:sase-23k.1.5][4] | Check epic notes and sibling phases | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-23k.1.2/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-23k.1.3/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-23k.1.4/README.md
[4]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-23k.1.5/README.md

<!-- sase:referenced-by:end -->
