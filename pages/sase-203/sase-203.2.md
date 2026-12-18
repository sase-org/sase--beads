# Bead: sase-203.2 — Add sase-core read-only usage stats reducer, provider run filter, and PyO3 bindings

[Bead Pages](../README.md) / [sase-203](README.md) / sase-203.2

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.76.plan](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.research.76.plan.md) · **Assignee:** `sase-203.2` · **Size:** medium
**Created:** 2026-12-18 08:42:24 EST · **Closed:** 2026-12-18 10:22:54 EST
**Plan:** [202612/usage\_stats\_view.md](https://github.com/sase-org/sase--plans/blob/main/202612/usage_stats_view.md)

## Description

core-stats-query-bindings: Implement the strict SQLITE_OPEN_READ_ONLY usage stats query reducer (uniform bins with 120/60/30/15 width variants, jitter-tolerant reset detection, burned_pp, noise-guarded single-cycle pace, cycle ledger, and low-incident neighbours), add an additive optional provider filter to AgentRunStatsRequestWire, expose and register PyO3 bindings with round-trip tests, and pass sase tool run check in sase-core.

## Notes

[2026-12-18T15:22:54Z · sase-203.2] Implemented strict read-only query_provider_usage_stats reducer and wire contract (uniform 120/60/30/15 bins, jitter-tolerant reset detection, burned_pp, noise-guarded single-cycle pace, cycle ledger, low_neighbours), additive optional normalized provider filter on AgentRunStatsRequestWire, prune_provider_usage_history timestamp validation, and PyO3 bindings/tests in sase-core; verified with sase tool run check 45626cbe123484fd725111c9f2aa5079 (exit 0).

## Dependencies

- **Depends on:** [sase-203.1](sase-203.1.md) ✓ · ⧖ 2026-12-18
- **Blocks:** [sase-203.3](sase-203.3.md) ✓ · ⧖ 2026-12-18

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-203.2](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-203.2/README.md) | [sase-203.2](sase-203.2.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase-core | [`sase-core@e9aa65e`](https://github.com/sase-org/sase-core/commit/e9aa65e9126a4fa875851559ddd197c1ad8fa54d) | feat(provider\_usage): add read-only usage stats reducer, provider run filter, and PyO3 bindings | [sase-203.2](sase-203.2.md) | 2026-12-18 10:23:50 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-203.2][1] | Verify phase acceptance checklist before running sase tool run check | 3 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-203.2/README.md

<!-- sase:referenced-by:end -->
