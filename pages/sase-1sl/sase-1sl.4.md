# Bead: sase-1sl.4 — Measured verification on athena and residual-leak attribution

[Bead Pages](../README.md) / [sase-1sl](README.md) / sase-1sl.4

**Status:** ◐ in_progress · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1c0](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.1c0.md) · **Assignee:** `sase-1sl.4` · **Size:** medium
**Created:** 2026-11-12 16:45:05 EST
**Plan:** [202611/capacity\_scan\_tui\_runaway.md](https://github.com/sase-org/sase--plans/blob/main/202611/capacity_scan_tui_runaway.md)

## Description

athena-soak: soak a TUI instance on athena for at least an hour under real agent load, verify CPU, rchar, RSS, GC-pause, and runner-CPU targets against the 2026-11-12 baseline, and attribute any residual RSS growth with the GC census.

## Notes

[2026-11-17T17:17:23Z · sase-1t3.9--2] CROSS-REF only (do not change this bead's status): sase-1t3.9 post-storm GC census is complete. Ranked surviving heap owners with code anchors are on epic sase-1t3; method, PIDs, dirs, and 10 min vs 2 h numbers are on sase-1t3.9.

2h idle dedicated soak (instance 39893a35 PID 1706747, dir /home/bryan/.sase/perf/sase-1t3.9/gc_census_20261117T145641Z): last census uptime 8141s, RSS 1.42–3.65 GB, gen-2 p50/p95 1.29s/2.03s, default_executor 32/16/queue 0/not saturated. Dominant survivors at ~2h: dict 379k/128 MB, list 685k/79 MB, PosixPath 278k, ArtifactFile stable 47.7k (= index cache), MemoryReadEvent 23.5k (= snapshot cache), AgentCatalogLinkFacets stable 17.9k, BeadTouch 16.3k (snapshot cache empty), FIFOCache only 7.7k on this 200x50 idle viewport (91k at 65 min on earlier soak 2e14b925). AgentArtifactRecordWire is not a chronic survivor. Diet work is sase-1t3.10 / sase-1t3.11.

[2026-11-24T16:56:44Z · toobig-ao.agent_session_members.0] DISCOVERED ISSUE: During the agent_session_members split verification, ToolRuns 141f8a083b1a5817c760634433084a39 and 1a1546de3afdf9ec321fa24d29015ac both failed tests/ace/tui/test_refresh_warmup_gc.py::test_auto_refresh_merge_live_hints_and_warmup_release_obsolete_payloads because _sase_garbage(report) found one sase.ace.tui.widgets._file_completion_worker_results.FinalizerInventoryWorkerResult. The second full check passed all split-related tests (11,189 passed) and reproduced only this node. The exact existing report is sase-1v2; I recorded an independent +1 there. This fits the residual-leak attribution scope; the failure is outside the files changed by the split.

## Dependencies

- **Depends on:** [sase-1sl.2](sase-1sl.2.md) ✓ · ⧖ 2026-11-12
- **Depends on:** [sase-1sl.3](sase-1sl.3.md) ✓ · ⧖ 2026-11-12

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:1f7][1] | Check whether finalizer completion garbage retention belongs to the active residual-leak phase | 1 |
| read-by | [agent:toobig-ao.agent_session_members.0][2] | Need the active residual-leak attribution phase scope before routing this repeated GC assertion there. | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.1f7/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.toobig-ao.agent_session_members.0/README.md

<!-- sase:referenced-by:end -->
