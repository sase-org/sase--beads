# Bead: sase-1yx.6.1.7.1.3 — Stamp plugin and CLI tasks and teach workers how to fix a refused close

[Bead Pages](../README.md) / [sase-1yx.6.1.7.1](sase-1yx.6.1.7.1.md) / sase-1yx.6.1.7.1.3

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1yx.6.1.7](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1yx.6.1.7.md) · **Assignee:** `sase-1yx.6.1.7.1.3` · **Size:** medium
**Created:** 2026-12-16 12:20:45 EST · **Closed:** 2026-12-16 18:39:25 EST
**Plan:** [202612/bead\_return\_enforcement.md](https://github.com/sase-org/sase--plans/blob/main/202612/bead_return_enforcement.md)

## Description

task-close: stamp the resolved close policy on every typed create, propagate direct close refusals with exit 2, and prove clean-tree, delegated and exempt closes on temporary stores.

## Notes

[2026-12-16T23:11:25Z · sase-1yx.6.1.7.1.3] PROPOSED FOLLOW-UP: [memory] sase_beads.md close semantics gap — the Closing section does not document return-enforcement refusals (done-close without a return exits 2 with the sase bead return remedy, exemptions for canceled/superseded/force non-done/already-closed, or delegated withheld parents); update sase/memory/sase_beads.md via /sase_memory_write so workers learn the remedy before closing.

[2026-12-16T23:39:25Z · sase-1yx.6.1.7.1.3] Stamped close RequiresReturn on typed create and mapped core refusal to exit 2 in close/update/apply-status. Verified: 7/7 new test_task_close pass, 34 return/type tests pass, 60 close/update/fast-path tests pass, and sase tool run check 02fcdc424dedf13e7b36ea02ef424e30 verdict pass (all lints, SASE validation, committed plans, docs build, scoped 1743-file lane exit 0). Docs updated in beads.md and bead-cli-records.md; sase_beads.md gap filed as PROPOSED FOLLOW-UP [memory]. No epic-symbol leftovers.

## Dependencies

- **Depends on:** [sase-1yx.6.1.7.1.2](sase-1yx.6.1.7.1.2.md) ✓ · ⧖ 2026-12-16
- **Blocks:** [sase-1yx.6.1.7.1.4](sase-1yx.6.1.7.1.4.md) ✓ · ⧖ 2026-12-16

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-1yx.6.1.7.1.3](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.6.1.7.1.3/README.md) | [sase-1yx.6.1.7.1.3](sase-1yx.6.1.7.1.3.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`b1cbeb0`](https://github.com/sase-org/sase/commit/b1cbeb07d690eacf11f7157d83bf4813489591dd) | feat(bead): stamp return policy on typed create and refuse done-closes with exit 2 | [sase-1yx.6.1.7.1.3](sase-1yx.6.1.7.1.3.md) | 2026-12-16 18:41:13 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1yx.6.1.7.1.3][1] | Need the phase scope and design file | 3 |
| read-by | [agent:sase-1yx.6.1.7.1.land][2] | Need the child scope and notes | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.6.1.7.1.3/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.6.1.7.1.land/README.md

<!-- sase:referenced-by:end -->
