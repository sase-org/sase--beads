# Bead: sase-221.5 — Worst-first single-file toobig\_split queue in bugyi-chops plus athena config

[Bead Pages](../README.md) / [sase-221](README.md) / sase-221.5

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.7h.plan](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.research.7h.plan.md) · **Assignee:** `sase-221.5` · **Size:** medium
**Created:** 2026-12-21 11:57:05 EST · **Closed:** 2026-12-21 12:38:12 EST
**Plan:** [202612/toobig\_split\_unwedge.md](https://github.com/sase-org/sase--plans/blob/main/202612/toobig_split_unwedge.md)

## Description

toobig-queue: in bugyi-chops, drop wait_on chaining, sort worst-first, add max_proposals, min_floor, and a (path, sha256) retry cooldown, use a strict > floor in %if, repair the four broken tests (sase-1gn); in chezmoi, move the job to run_every 10m with max_proposals 1 and refresh its descriptions.

## Notes

[2026-12-21T17:37:50Z · sase-221.5] PROPOSED FOLLOW-UP: max_proposals>1 is rejected because a bare %wait in a chop proposal still becomes a runner-level named wait on sase 0.17–0.19 — admission-order serialization without a named runner wait is required before multi-file scans are safe

[2026-12-21T17:37:57Z · sase-221.5] PROPOSED FOLLOW-UP: typed toobig_split admission-bridge tests skip when sase_core_rs lacks validate_task_dispatch (PyPI sase 0.18.1 / this workspace wheel) — re-enable once the published binding matches the sase Python that loads macros

[2026-12-21T17:38:12Z · sase-221.5] bugyi-chops toobig_split now sorts worst-first, emits one proposal (max_proposals default 1, wait_on omitted), filters with strict > min_floor, and cools (path, sha256) after 2 attempts in 24h. Rejects max_proposals>1 while bare %wait names a runner. chezmoi athena job is run_every 10m with max_proposals 1; not applied. Plugin just check green; PYTHONPATH tests vs workspace sase 0.19: 60 passed, 3 skipped. Folded sase-1gn. No leftover --epic-symbol entries.

## Dependencies

- **Blocks:** [sase-221.6](sase-221.6.md) ✓ · ⧖ 2026-12-21

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-221.5](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-221.5/README.md) | [sase-221.5](sase-221.5.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-221.5][1] | Need remaining notes and whether earlier agent left remainder | 5 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-221.5/README.md

<!-- sase:referenced-by:end -->
