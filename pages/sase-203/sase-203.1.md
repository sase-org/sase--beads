# Bead: sase-203.1 — Add sase-core allowance history SQLite store and write hook

[Bead Pages](../README.md) / [sase-203](README.md) / sase-203.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.76.plan](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.research.76.plan.md) · **Assignee:** `sase-203.1` · **Size:** medium
**Created:** 2026-12-18 08:42:23 EST · **Closed:** 2026-12-18 09:17:32 EST
**Plan:** [202612/usage\_stats\_view.md](https://github.com/sase-org/sase--plans/blob/main/202612/usage_stats_view.md)

## Description

core-history-store: Implement the dedicated WAL-mode SQLite allowance history store (~/.sase/provider_usage_history.sqlite), extract per-window merge_window winners in sase_core::provider_usage::store, persist observations/cycles/events fail-open after releasing llm_provider_usage.lock, add opportunistic compaction with a 128 MiB cap and explicit prune helper, and pass sase tool run check in sase-core.

## Notes

[2026-12-18T14:17:32Z · sase-203.1] Implemented WAL SQLite ~/.sase/provider_usage_history.sqlite with merge_window winner extraction, fail-open history writes after releasing llm_provider_usage.lock, 90-day default retention, opportunistic compaction (128 MiB cap) and prune_provider_usage_history. Verified by provider_usage history tests plus sase tool run check 3375a9f9dbd95637fb3109725a934a71 (exit 0).

## Dependencies

- **Blocks:** [sase-203.2](sase-203.2.md) ✓ · ⧖ 2026-12-18

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-203.1](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-203.1/README.md) | [sase-203.1](sase-203.1.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase-core | [`sase-core@1f0d869`](https://github.com/sase-org/sase-core/commit/1f0d869f521882b98a055d311ef3d0705149bd7d) | feat(provider\_usage): add WAL SQLite allowance history store | [sase-203.1](sase-203.1.md) | 2026-12-18 09:18:54 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-203.1][1] | Confirm phase bead is closed after sase bead close | 3 |
| read-by | [agent:sase-203.2][2] | Read completed dependency phase 1 | 2 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-203.1/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-203.2/README.md

<!-- sase:referenced-by:end -->
