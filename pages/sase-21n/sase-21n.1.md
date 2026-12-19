# Bead: sase-21n.1 — Zero-I/O first paint, Fast/Slow enrichment isolation, and cache integrity

[Bead Pages](../README.md) / [sase-21n](README.md) / sase-21n.1

**Status:** ◐ in_progress · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.7b.plan](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.research.7b.plan.md) · **Assignee:** `sase-21n.1` · **Size:** medium
**Created:** 2026-12-19 15:02:04 EST
**Plan:** [202612/main\_deck\_fast\_plans\_and\_decisions.md](https://github.com/sase-org/sase--plans/blob/main/202612/main_deck_fast_plans_and_decisions.md)

## Description

fast-enrichment: Keep `immediate_detail_header_summary` through the 150 ms full render, unify session-container plan-target selection with a bounded zero-I/O peek cache, carry `PlanDecisionSheetSnapshot` in `DetailHeaderSummary`, split `_AgentDetailHeaderEnrichmentService` into independent Fast-Lane and Slow-Lane executors with semantic deduplication, per-lane TTL timestamps, and direct Fast-Lane repaints, and add unit tests.

## Dependencies

- **Blocks:** [sase-21n.2](sase-21n.2.md) ◐ · ⧖ 2026-12-19
- **Blocks:** [sase-21n.3](sase-21n.3.md) ◐ · ⧖ 2026-12-19
