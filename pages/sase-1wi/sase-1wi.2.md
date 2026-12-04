# Bead: sase-1wi.2 — Give monitor-start ToolRun join operations a real busy budget (sase)

[Bead Pages](../README.md) / [sase-1wi](README.md) / sase-1wi.2

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1jw](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.1jw.md) · **Assignee:** `sase-1wi.2` · **Size:** small
**Created:** 2026-12-04 07:11:38 EST · **Closed:** 2026-12-04 08:00:37 EST
**Plan:** [202612/tool\_run\_store\_wal\_bound.md](https://github.com/sase-org/sase--plans/blob/main/202612/tool_run_store_wal_bound.md)

## Description

monitor_join_budget: Pass a 2 s busy budget to the monitor start, adopt, and cleanup ToolRun join, reserve, activate, and release calls, and add safe-retry guidance to store-busy refusals.

## Notes

[2026-12-04T12:51:34Z · sase-1wi.2] PROPOSED FOLLOW-UP: tests/ace/tui/test_refresh_warmup_gc.py and test_countdown_tick_gc.py failed under full `just check` load (2 failed, 64299 passed) but pass in isolation on this tree; look like load flakes, consider flake task beads.

[2026-12-04T13:00:37Z · sase-1wi.2] monitor_join_budget done: added MONITOR_TOOL_RUN_BUSY_TIMEOUT_MS=2000 (models.py, citing sase.tool.admission precedent) and passed it to all 6 ToolRun calls on start/adopt/cleanup paths (reserve_staged_join, join, release_join, activate_staged_join, both release_staged_join sites). Busy join/reserve failures now append transient-contention safe-retry guidance while keeping the show pointer and no-monitor-started report. Verified: new tests/monitor/test_monitor_tool_run_busy_budget.py (11 tests) passes; adjacent join/adopt/cleanup suites pass (60 total); ruff+format+mypy clean; full  lint gates all green with 64299 tests passed and only 2 TUI GC flakes that pass in isolation (recorded as follow-up).

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-1wi.2](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1wi.2/README.md) | [sase-1wi.2](sase-1wi.2.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`74494cc`](https://github.com/sase-org/sase/commit/74494cc12cc2c4f369c992b5787d77e5f0b762c4) | feat(monitor): give monitor-start ToolRun joins a real busy budget | [sase-1wi.2](sase-1wi.2.md) | 2026-12-04 08:02:19 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1wi.2][1] | Need the phase scope and design file | 3 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1wi.2/README.md

<!-- sase:referenced-by:end -->
