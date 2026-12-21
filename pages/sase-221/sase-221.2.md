# Bead: sase-221.2 — Code-swap-aware and schema-safe launch-admission coordinator

[Bead Pages](../README.md) / [sase-221](README.md) / sase-221.2

**Status:** ◐ in_progress · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.7h.plan](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.research.7h.plan.md) · **Assignee:** `sase-221.2` · **Size:** medium
**Created:** 2026-12-21 11:57:04 EST
**Plan:** [202612/toobig\_split\_unwedge.md](https://github.com/sase-org/sase--plans/blob/main/202612/toobig_split_unwedge.md)

## Description

coordinator-swap: make the detached launch-admission coordinator pause at a safe boundary and re-exec itself after a code swap or a newer_schema index error (bounded retries), record its boot swap generation and lifecycle in started.json and coordinator.log, and reap only the runner PIDs it spawned.

## Notes

[2026-12-21T17:17:00Z · sase-221.2] PROPOSED FOLLOW-UP: sase-core double-fork spawn_prepared_detached_process so coordinators never need Python-side reaping (then ratchet sase-core-revision.txt)

## Dependencies

- **Blocks:** [sase-221.3](sase-221.3.md) ◐ · ⧖ 2026-12-21
- **Blocks:** [sase-221.6](sase-221.6.md) ◐ · ⧖ 2026-12-21

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-221.2](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-221.2/README.md) | [sase-221.2](sase-221.2.md) | 0 |
