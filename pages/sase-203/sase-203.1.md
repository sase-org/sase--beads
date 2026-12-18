# Bead: sase-203.1 — Add sase-core allowance history SQLite store and write hook

[Bead Pages](../README.md) / [sase-203](README.md) / sase-203.1

**Status:** ◐ in_progress · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.76.plan](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.research.76.plan.md) · **Assignee:** `sase-203.1` · **Size:** medium
**Created:** 2026-12-18 08:42:23 EST
**Plan:** [202612/usage\_stats\_view.md](https://github.com/sase-org/sase--plans/blob/main/202612/usage_stats_view.md)

## Description

core-history-store: Implement the dedicated WAL-mode SQLite allowance history store (~/.sase/provider_usage_history.sqlite), extract per-window merge_window winners in sase_core::provider_usage::store, persist observations/cycles/events fail-open after releasing llm_provider_usage.lock, add opportunistic compaction with a 128 MiB cap and explicit prune helper, and pass sase tool run check in sase-core.

## Dependencies

- **Blocks:** [sase-203.2](sase-203.2.md) ◐ · ⧖ 2026-12-18
