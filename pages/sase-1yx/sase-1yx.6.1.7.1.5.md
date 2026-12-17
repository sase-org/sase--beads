# Bead: sase-1yx.6.1.7.1.5 — Carry the return check through commit and checkpoint recovery

[Bead Pages](../README.md) / [sase-1yx.6.1.7.1](sase-1yx.6.1.7.1.md) / sase-1yx.6.1.7.1.5

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1yx.6.1.7](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1yx.6.1.7.md) · **Assignee:** `sase-1yx.6.1.7.1.5` · **Size:** medium
**Created:** 2026-12-16 12:20:47 EST · **Closed:** 2026-12-16 20:17:53 EST
**Plan:** [202612/bead\_return\_enforcement.md](https://github.com/sase-org/sase--plans/blob/main/202612/bead_return_enforcement.md)

## Description

recovery: use the same facts for stitch actions and prove a checkpoint-resumed close refusal reaches Failed without consuming the step or disturbing failed-close recovery.

## Notes

[2026-12-17T01:17:53Z · sase-1yx.6.1.7.1.5] Checkpoint-resumed close of a stamped return-required task without a return is RunResult.FAILED / stitch_failed: task stays open, close_bead is unconsumed, and a durable commit marker is not success. After recording a return, one resume closes the task with no duplicate commit. Store mutation still refuses after a stale-positive preflight. Failed-close recovery still treats only actual run-owned closes as recoverable. sase tool run check passed (b85e84bcc74f05b8a6012a4f2edde657).

## Dependencies

- **Depends on:** [sase-1yx.6.1.7.1.4](sase-1yx.6.1.7.1.4.md) ✓ · ⧖ 2026-12-16

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-1yx.6.1.7.1.5](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.6.1.7.1.5/README.md) | [sase-1yx.6.1.7.1.5](sase-1yx.6.1.7.1.5.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`4df43b5`](https://github.com/sase-org/sase/commit/4df43b5d33666637c15d237b130e86adb21289d1) | test(finalizer): prove checkpoint-resume close refuses missing returns | [sase-1yx.6.1.7.1.5](sase-1yx.6.1.7.1.5.md) | 2026-12-16 20:19:20 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1yx.6.1.7.1.5][1] | Need the phase scope, design file, notes, and DECISIONS | 3 |
| read-by | [agent:sase-1yx.6.1.7.1.land][2] | Need the child scope and notes | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.6.1.7.1.5/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.6.1.7.1.land/README.md

<!-- sase:referenced-by:end -->
