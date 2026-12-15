# Bead: sase-1j1.6 — Gated apollo gateway restart and measured verification

[Bead Pages](../README.md) / [sase-1j1](README.md) / sase-1j1.6

**Status:** ◐ in_progress · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.0yx](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.0yx.md) · **Assignee:** `sase-1j1.6` · **Size:** small
**Created:** 2026-10-09 09:31:13 EDT
**Plan:** [202610/apollo\_gateway\_snapshot\_stampede.md](https://github.com/sase-org/sase--plans/blob/main/202610/apollo_gateway_snapshot_stampede.md)

## Description

apollo-rollout-verify: confirm the fixes have landed and that apollo's install contains them. Probe apollo read-only. Propose the update and gateway restart only through a sase gate whose follow-up measures threads, index handles, CPU, RSS, WAL size and build logs against the pass criteria, and stops the gateway again if any criterion fails.

## Notes

[2026-10-09T18:04:59Z · sase-1j1.6] VERIFY EVIDENCE (2026-10-09, read-only probes): all 5 fixes on apollo. sase-core HEAD 6df3bed3 contains c02edc5b (single-flight), 1c08f097 (WAL hygiene), 6e56fd51 (worker backoff), d1275df2 (observability); sase HEAD 63a8f7a62 contains d7c4958551 (fleet-client-hardening). Installed sase-core-rs 0.37.2 with gateway entrypoint OK, so the sase_gateway shim runs fixed code; no reinstall needed (apollo sase update converged 13:33 EDT). Gateway proc stopped (desired stopped until next boot, restarts 0). No *-wal/*-shm files under ~/.sase (WAL effectively 0, passes <=64MiB); index main 86MB. Gateway output.log empty since 02:46. PROPOSING gate turn for restart + 10-min measured follow-up; bead stays open until follow-up measures and closes.

[2026-10-09T18:05:07Z · sase-1j1.6] PROPOSED FOLLOW-UP: Per-proc cgroup resource limits (MemoryHigh/MemoryMax, CPU weight) for service procs in the sase service host (research P2); in-process bounds in this epic are the primary containment.
PROPOSED FOLLOW-UP: Pool artifact-index connections and skip schema DDL on every open_index.
PROPOSED FOLLOW-UP: Move FleetLaunchStore::settled_unexpired (file lock + read) off the gateway async worker threads.
PROPOSED FOLLOW-UP: Reuse one FederationFacade/supervisor across TUI refreshes (optimization only now that worker preserves hosts).
PROPOSED FOLLOW-UP: Coalesce identical in-flight (host, cache_key) reads inside the federation worker.

[2026-10-09T18:08:24Z · sase-1j1.6] GATE PROPOSED (awaits human): custom-371e8c6e-faad-4620-b6c6-e3d41c903ca6, notification e0288187-44a5-4014-937b-c2092464edb5. Plain custom gate (not a gate turn, see bug note). restart option: WAL checkpoint-if-oversized then sase service proc start gateway on apollo via ssh; reject keeps gateway stopped. Reviewer action show_apollo_state available. After approval+restart, measurement still required before close: sample apollo ~1/min for >=10 min vs pass criteria, stop gateway on any failure, record results, run epic-symbols, then sase bead close sase-1j1.6. BEAD LEFT OPEN pending gate resolution + measurement.

[2026-10-09T18:08:30Z · sase-1j1.6] PROPOSED FOLLOW-UP: sase gate create --turn is broken in this checkout: _handle_gate_create routes to create_gate_turn only when data[shell] is a dict, but _merge_shell_cli_overrides normalizes every turn/shell block to turn, so all --turn invocations fail with missing_gate_turn_row (had to file the apollo restart as a plain gate).

[2026-11-08T12:40:02Z · sase-1s5.2] sase-1s5.2 landed batched dismissal-lineage resolution in sase-core (one lineage-column load per (project, workflow dir) pair, in-memory walk; covering_index = no). This phase's long-running-build criterion (presentation builds under SNAPSHOT_REFRESH_TIMEOUT 4 s, timed_out_waiters=0) can now be re-measured after apollo's reinstall+gateway restart proposed on sase-1s5.2. Closing sase-1j1.6 stays with this phase's owner.

[2026-11-09T12:21:00Z · 1a8--code] sase-1s5 landing re-measured apollo presentation fleet snapshot builds after the 2026-11-09 ~10:27 UTC hand reinstall and gateway restart: 89 builds from 10:29:14Z to 12:18:30Z, duration_ms 480–1243 (mean 604), all INFO, timed_out_waiters=0, 0 504s, catalog 0.556s. This phase's long-running-build criterion (presentation builds under SNAPSHOT_REFRESH_TIMEOUT 4s, timed_out_waiters=0) now has after-numbers. Closing sase-1j1.6 stays with this phase's owner.

## Dependencies

- **Depends on:** [sase-1j1.1](sase-1j1.1.md) ✓ · ⧖ 2026-10-09
- **Depends on:** [sase-1j1.2](sase-1j1.2.md) ✓ · ⧖ 2026-10-09
- **Depends on:** [sase-1j1.3](sase-1j1.3.md) ✓ · ⧖ 2026-10-09
- **Depends on:** [sase-1j1.4](sase-1j1.4.md) ✓ · ⧖ 2026-10-09
- **Depends on:** [sase-1j1.5](sase-1j1.5.md) ✓ · ⧖ 2026-10-09

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-1j1.6](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1j1.6/README.md) | [sase-1j1.6](sase-1j1.6.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:1a8--code][1] | Need status before F10 re-measure note | 2 |
| read-by | [agent:research.46.final][2] | Verify gateway restart prerequisite status for research.46 consolidation | 1 |
| read-by | [agent:sase-1s5.2][3] | Need current state so this phase can note that the long-running-build criterion can be re-measured | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.1a8.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.46.final/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1s5.2.md

<!-- sase:referenced-by:end -->
