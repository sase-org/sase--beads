# Bead: sase-203.2 — Add sase-core read-only usage stats reducer, provider run filter, and PyO3 bindings

[Bead Pages](../README.md) / [sase-203](README.md) / sase-203.2

**Status:** ◐ in_progress · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.76.plan](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.research.76.plan.md) · **Assignee:** `sase-203.2` · **Size:** medium
**Created:** 2026-12-18 08:42:24 EST
**Plan:** [202612/usage\_stats\_view.md](https://github.com/sase-org/sase--plans/blob/main/202612/usage_stats_view.md)

## Description

core-stats-query-bindings: Implement the strict SQLITE_OPEN_READ_ONLY usage stats query reducer (uniform bins with 120/60/30/15 width variants, jitter-tolerant reset detection, burned_pp, noise-guarded single-cycle pace, cycle ledger, and low-incident neighbours), add an additive optional provider filter to AgentRunStatsRequestWire, expose and register PyO3 bindings with round-trip tests, and pass sase tool run check in sase-core.

## Dependencies

- **Depends on:** [sase-203.1](sase-203.1.md) ✓ · ⧖ 2026-12-18
- **Blocks:** [sase-203.3](sase-203.3.md) ◐ · ⧖ 2026-12-18

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-203.2](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-203.2/README.md) | [sase-203.2](sase-203.2.md) | 0 |
