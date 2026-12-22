# Bead: sase-22l.3 — Release the code-swap lock once a strand escalation has launched

[Bead Pages](../README.md) / [sase-22l](README.md) / sase-22l.3

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1pj--review](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.1pj.md) · **Assignee:** `sase-22l.3` · **Size:** medium
**Created:** 2026-12-21 17:55:10 EST · **Closed:** 2026-12-21 19:20:35 EST
**Plan:** [202612/fix\_pressing\_recent\_task\_beads.md](https://github.com/sase-org/sase--plans/blob/main/202612/fix_pressing_recent_task_beads.md)

## Description

update-lock: make sase run adopt and release the guarded-exec lock handoff so escalation agents stop blocking sase update for their whole run (sase-22h).

## Notes

[2026-12-22T00:20:27Z · sase-22l.3] Evidence for sase-22h: launch_query (src/sase/main/query_handler/_launch.py) now adopts the guarded-exec handoff through code_swap_reader_lock when SASE_CODE_SWAP_LOCK_FD is present, holds it only for the launch, and releases it before any swap wait or re-exec. If the lock is refused, or a swap completed since boot, it releases, retries once, then exits 1 without spawning. A plain sase run takes no lock. Before the fix the new tests in tests/dev_update/test_sase_run_lock_handoff.py failed with the stand-in runner holding fd 3 on the lock and still carrying the marker; both pass now, including an exclusive lock taken while the runner is alive. The stand-in uses Popen(close_fds=False); the real sase-core spawner was not exercised end to end. Not addressed from the sase-22h suggestions: closing inherited descriptors in the sase-core spawner (out of scope in the plan, overlaps sase-228) and naming the holding process when no holder record exists. Escalation agents already running keep the lock until they exit.

[2026-12-22T00:20:35Z · sase-22l.3] sase run adopts and releases the guarded-exec code-swap lock handoff. New regression tests run the real bootstrap into launch_query: they failed before the fix (runner held the lock fd and marker) and pass after it. Also covered: no-marker path, launch failure, release before wait, refused lock, swap since boot. sase tool run check succeeded (run 37528d03937c430c51ae42645760252a). No epic-symbol entries remain.

## Dependencies

- **Depends on:** [sase-22l.1](sase-22l.1.md) ✓ · ⧖ 2026-12-21

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-22l.3](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-22l.3/README.md) | [sase-22l.3](sase-22l.3.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`db8f59f`](https://github.com/sase-org/sase/commit/db8f59fbe7ad0bc375db95fa0603ce3d8e59dd7f) | fix(run): release the code-swap lock once a guarded launch ends | [sase-22l.3](sase-22l.3.md) | 2026-12-21 19:22:21 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-22l.3][1] | Check for notes added while working | 2 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-22l.3/README.md

<!-- sase:referenced-by:end -->
