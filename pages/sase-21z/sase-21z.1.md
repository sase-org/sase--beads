# Bead: sase-21z.1 — Record every row a manual refresh fixes

[Bead Pages](../README.md) / [sase-21z](README.md) / sase-21z.1

**Status:** ◐ in_progress · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.7g.plan](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.research.7g.plan.md) · **Assignee:** `sase-21z.1` · **Size:** medium
**Created:** 2026-12-21 08:52:07 EST
**Plan:** [202612/agents\_tab\_auto\_refresh.md](https://github.com/sase-org/sase--plans/blob/main/202612/agents_tab_auto_refresh.md)

## Description

rr-witness: log one refresh.manual_fixed JSONL event per visible row that a manual "This tab" refresh changes, with root-cause attribution fields, and add rows_changed / max_staleness_ms to the refresh.auto_tick span and its bench.

## Notes

[2026-12-21T14:38:07Z · sase-21z.1--1] PROPOSED FOLLOW-UP: just check lint (symvision) leftover unused-public provider_badge_markup and projected_detail_row_version reproduce on clean master after sase-bob is opened — already tracked by sase-21y

[2026-12-21T14:38:17Z · sase-21z.1--1] PROPOSED FOLLOW-UP: first just check failed on sase-bob URI pragmas for BeadBindingError/bind_turn_bead/launch_proc_status until sase repo open sase-bob; Athena cache still frozen at f683b1e — already tracked by sase-20b

## Dependencies

- **Blocks:** [sase-21z.2](sase-21z.2.md) ◐ · ⧖ 2026-12-21
- **Blocks:** [sase-21z.3](sase-21z.3.md) ◐ · ⧖ 2026-12-21
- **Blocks:** [sase-21z.4](sase-21z.4.md) ◐ · ⧖ 2026-12-21

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-21z.1](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-21z.1.md) | [sase-21z.1](sase-21z.1.md) | 0 |
