# Bead: sase-1wi.2 — Give monitor-start ToolRun join operations a real busy budget (sase)

[Bead Pages](../README.md) / [sase-1wi](README.md) / sase-1wi.2

**Status:** ◐ in_progress · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1jw](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.1jw.md) · **Assignee:** `sase-1wi.2` · **Size:** small
**Created:** 2026-12-04 07:11:38 EST
**Plan:** [202612/tool\_run\_store\_wal\_bound.md](https://github.com/sase-org/sase--plans/blob/main/202612/tool_run_store_wal_bound.md)

## Description

monitor_join_budget: Pass a 2 s busy budget to the monitor start, adopt, and cleanup ToolRun join, reserve, activate, and release calls, and add safe-retry guidance to store-busy refusals.

## Notes

[2026-12-04T12:51:34Z · sase-1wi.2] PROPOSED FOLLOW-UP: tests/ace/tui/test_refresh_warmup_gc.py and test_countdown_tick_gc.py failed under full `just check` load (2 failed, 64299 passed) but pass in isolation on this tree; look like load flakes, consider flake task beads.

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-1wi.2](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1wi.2/README.md) | [sase-1wi.2](sase-1wi.2.md) | 0 |
