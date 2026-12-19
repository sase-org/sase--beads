# Bead: sase-203.3 — Ratchet sase-core pin and add usage history config, shared loader, and envelope

[Bead Pages](../README.md) / [sase-203](README.md) / sase-203.3

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.76.plan](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.research.76.plan.md) · **Assignee:** `sase-203.3` · **Size:** medium
**Created:** 2026-12-18 08:42:24 EST · **Closed:** 2026-12-18 12:31:19 EST
**Plan:** [202612/usage\_stats\_view.md](https://github.com/sase-org/sase--plans/blob/main/202612/usage_stats_view.md)

## Description

usage-config-loader: Ratchet sase-core-revision.txt and update tools/validate_sase_core_rs, add llm_provider.usage_metrics.history_days to config and sase.schema.json, wire Python usage/stats facades, build the Textual-free src/sase/stats/usage/ loader and usage_stats_envelope, add Usage grouping/legend constants to stats/registry.py, branch view == "usage" early in stats/loader.py, and add unit tests.

## Notes

[2026-12-18T17:31:19Z · sase-203.3] Phase 3 done: ratcheted sase-core-revision.txt to e9aa65e (phases 1-2 HEAD, matches remote); validate_sase_core_rs requires the 3 new bindings plus wire-schema 1 with a read-only cold-start probe; history_days (default 90, 0 disables, invalid falls back) in default_config.yml, sase.schema.json, and UsageMetricsSettings; facades query_provider_usage_stats/prune_provider_usage_history re-exported; query_run_stats takes optional provider; registry UsageGroupBy/DEFAULT weekly/groupings/legends; new Textual-free src/sase/stats/usage/ loader+envelope models; StatisticsViewData.usage_stats with early view==usage branch ignoring project_filter; usage_stats_envelope (project_filter_applied false, null buckets, no merged %); 12 new loader/envelope/registry tests plus history_days config tests. Verified: targeted pytest (usage loader, envelope, config, registry, query, schema) green; sase tool run check ac37ede86037c3d8b472c4d72f49f111 succeeded (all lints incl. symvision, escalated full suite green); epic-symbols clean for 203.3 (usage_stats_envelope whitelisted under still-open 203.4).

## Dependencies

- **Depends on:** [sase-203.2](sase-203.2.md) ✓ · ⧖ 2026-12-18
- **Blocks:** [sase-203.4](sase-203.4.md) ✓ · ⧖ 2026-12-18

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-203.3](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-203.3/README.md) | [sase-203.3](sase-203.3.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`93822a2`](https://github.com/sase-org/sase/commit/93822a2202361c59ccf24a0762bb73712d297854) | feat(usage-stats): provider usage history query, retention, and stats view | [sase-203.3](sase-203.3.md) | 2026-12-18 12:33:48 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-203.3][1] | check notes and remaining work | 3 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-203.3/README.md

<!-- sase:referenced-by:end -->
