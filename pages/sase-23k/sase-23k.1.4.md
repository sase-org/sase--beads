# Bead: sase-23k.1.4 — Markdown report, shared window selection, and docs

[Bead Pages](../README.md) / [sase-23k.1](sase-23k.1.md) / sase-23k.1.4

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.sase-23k.plan](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.research.sase-23k.plan.md) · **Assignee:** `sase-23k.1.4` · **Size:** small
**Created:** 2026-12-22 20:35:08 EST · **Closed:** 2026-12-23 03:53:53 EST
**Plan:** [202612/usage\_trend\_forecast.md](https://github.com/sase-org/sase--plans/blob/main/202612/usage_trend_forecast.md)

## Description

report: switch the Markdown report to the chosen level, share one window selection helper across renderers, and update the reference docs.

## Notes

[2026-12-23T08:53:22Z · sase-23k.1.4] CONTRACT FOR THE BURN-STRIP PHASE AND LANDING. src/sase/stats/render/usage_windows.py now owns window selection: usage_group_windows, usage_low_window_notes, usage_focused_window, usage_provider_windows. Overview, Drilldown, Markdown, and the Admin Center pane (which held a fourth copy of the focus rule) all use it. Dropped the headline/is_headline window flags, which the core never sends; headline_window_key decides. usage_sparkline is Markdown-only, returns str, and draws the lowest % left per bucket: empty is the hatching mark, blank is before the first sample. CHOICES BEYOND THE PLAN: weekly Markdown also prints "Also low:" lines for the low secondary windows the terminal names under a chart; strips are aligned and start at the first reading any of them has; the ASCII heights no longer reuse the missing-sample mark. DOCS: docs/reference/providers/usage.md has a new "Reading The Chart" section; the burn-strip sentence belongs there.

[2026-12-23T08:53:32Z · sase-23k.1.4] PROPOSED FOLLOW-UP: just _lint-symvision fails in a workspace where sase-bob was never opened — it passes --external-repo-path sase/repos/linked/sase-bob, and when that directory is missing it reports five "external repository does not reference symbol" errors in agent/bead_binding.py and bead/approved_launch.py instead of naming the missing checkout. sase repo open sase-bob fixes it. The recipe should open the repo or say it is missing.

[2026-12-23T08:53:38Z · sase-23k.1.4] PROPOSED FOLLOW-UP: more evidence for existing flake bead sase-uz — tests/test_axe_lumberjack_tick.py::test_chops_run_concurrently exceeded its fixed 1.8 s ceiling in run faf3aca05e61a9fd415587131045b5fe under host load near 40, then passed 6 of 6 reruns on the same tree. It imports nothing this phase changed.

[2026-12-23T08:53:53Z · sase-23k.1.4] Overview, Drilldown, Markdown, and the Admin Center pane share one window selection module; Markdown strips show the lowest % left with empty buckets hatched; both reference pages describe the new charts. Verified on live data: Markdown lists the same windows as the terminal for the weekly, session, and all groups at 1h, 24h, 7d, and all. JSON keys unchanged and no JSON code touched. The three Usage goldens are unchanged, checked under local time and TZ=UTC. sase tool run check faf3aca05e61a9fd415587131045b5fe: every lint, docs, and validation gate passed; the test lane, its last stage, had 69397 passed and 1 failed. That failure is the known load flake sase-uz (test_chops_run_concurrently), which passed 6 of 6 reruns on the same tree.

## Dependencies

- **Depends on:** [sase-23k.1.3](sase-23k.1.3.md) ✓ · ⧖ 2026-12-22
- **Blocks:** [sase-23k.1.6](sase-23k.1.6.md) ✓ · ⧖ 2026-12-22

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-23k.1.4](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-23k.1.4/README.md) | [sase-23k.1.4](sase-23k.1.4.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`74037dd`](https://github.com/sase-org/sase/commit/74037ddc792b0b3434ffbe395e8e10fa9ae6e4c3) | feat(stats): report what is left in Markdown and share window selection | [sase-23k.1.4](sase-23k.1.4.md) | 2026-12-23 03:56:27 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-23k.1.4][1] | Need the phase scope and design file | 1 |
| read-by | [agent:sase-23k.1.6][2] | Check notes left for the burn-strip phase | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-23k.1.4/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-23k.1.6/README.md

<!-- sase:referenced-by:end -->
