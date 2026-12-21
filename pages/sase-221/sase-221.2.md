# Bead: sase-221.2 — Code-swap-aware and schema-safe launch-admission coordinator

[Bead Pages](../README.md) / [sase-221](README.md) / sase-221.2

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.7h.plan](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.research.7h.plan.md) · **Assignee:** `sase-221.2` · **Size:** medium
**Created:** 2026-12-21 11:57:04 EST · **Closed:** 2026-12-21 12:22:57 EST
**Plan:** [202612/toobig\_split\_unwedge.md](https://github.com/sase-org/sase--plans/blob/main/202612/toobig_split_unwedge.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-228][1] | sase-221.2 added the Python-side runner reaping this Rust fix would replace |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-228/README.md

<!-- sase:links:end -->

## Description

coordinator-swap: make the detached launch-admission coordinator pause at a safe boundary and re-exec itself after a code swap or a newer_schema index error (bounded retries), record its boot swap generation and lifecycle in started.json and coordinator.log, and reap only the runner PIDs it spawned.

## Notes

[2026-12-21T17:17:00Z · sase-221.2] PROPOSED FOLLOW-UP: sase-core double-fork spawn_prepared_detached_process so coordinators never need Python-side reaping (then ratchet sase-core-revision.txt)

[2026-12-21T17:22:44Z · sase-221.2] PROPOSED FOLLOW-UP: just check lint (symvision) fails identically on clean base - external sase-bob URI pragma drift for BeadBindingError etc, citing sase-21n.1/sase-21r/sase-21y

[2026-12-21T17:22:57Z · sase-221.2] coordinator-swap landed: swap-guard pause and re-exec with SASE_LAUNCH_ADMISSION_REEXECS bound (3), newer_schema skew flag, started.json swap_generation and coordinator.log lifecycle, targeted runner-PID reaping, coordinator_code_stale helper for batch-cli (allow-listed to sase-221.3). Verified: 40 tests pass (coordinator_swap 8 + coordinator 6 + settlement 26); ruff/mypy and all lints except pre-existing sase-bob symvision drift pass; symvision failure recorded as follow-up citing sase-21n.1/sase-21r

## Dependencies

- **Blocks:** [sase-221.3](sase-221.3.md) ✓ · ⧖ 2026-12-21
- **Blocks:** [sase-221.6](sase-221.6.md) ✓ · ⧖ 2026-12-21

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-221.2](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-221.2/README.md) | [sase-221.2](sase-221.2.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`1e0a539`](https://github.com/sase-org/sase/commit/1e0a539e6d4faf64605e76d34f17b98dee44ccc5) | feat(coordinator): make launch-admission coordinator swap-aware and schema-safe | [sase-221.2](sase-221.2.md) | 2026-12-21 12:24:38 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-221.2][1] | Need the phase scope and design file | 2 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-221.2/README.md

<!-- sase:referenced-by:end -->
