# Bead: sase-252.1.7.1.4 — Show paused agents everywhere

[Bead Pages](../README.md) / [sase-252.1.7.1](sase-252.1.7.1.md) / sase-252.1.7.1.4

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-252.1.7](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-252.1.7.md) · **Assignee:** `sase-252.1.7.1.4` · **Size:** medium
**Created:** 2026-12-27 15:08:32 EST · **Closed:** 2026-12-28 00:18:28 EST
**Plan:** [202612/reboot\_paused\_agents.md](https://github.com/sase-org/sase--plans/blob/main/202612/reboot_paused_agents.md)

## Description

labels: project the reboot label through agent list, TUI rows, mobile and fleet while preserving the existing recovery actions and stopped grouping.

## Notes

[2026-12-28T05:16:54Z · sase-252.1.7.1.4] PROPOSED FOLLOW-UP: Make Symvision resolve the current sase-bob checkout consistently (related to sase-20b) — check 0f0003bbf126fda705da0ec9d4d4eb96 reported six missing external consumers including bind_turn_bead and observe. After sase repo open sase-bob refreshed the link, the unmodified lint command passed on both clean c2ae808a12 and the working tree.

[2026-12-28T05:18:28Z · sase-252.1.7.1.4] Verified ⏻ PAUSED · reboot across CLI, mobile, ACE filesystem, full/compact scans and fleet. Checked stale errors and dead PIDs, personal and settled outcomes, session/clan and render caching, Enter recovery, parked waiters, dismissal and no kill action. Inspected the single updated golden and repeated its exact check locally and in UTC. sase-core check cc99f7d4366343c818af024c2d1f4414 passed. Main check 0f0003bbf126fda705da0ec9d4d4eb96 passed the full Python suite and every stage except Symvision, which passed in bca399c7279cf82008cf1ebce14ca3b8 after refreshing the linked checkout. No epic symbols remain.

## Dependencies

- **Depends on:** [sase-252.1.7.1.3](sase-252.1.7.1.3.md) ✓ · ⧖ 2026-12-27
- **Blocks:** [sase-252.1.7.1.9](sase-252.1.7.1.9.md) ✓ · ⧖ 2026-12-27

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-252.1.7.1.4](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-252.1.7.1.4/README.md) | [sase-252.1.7.1.4](sase-252.1.7.1.4.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase-core | [`sase-core@20ea2b8`](https://github.com/sase-org/sase-core/commit/20ea2b84169fa6a164d251d4a1e649823ea68e49) | feat(reboot): preserve pending pauses in status and fleet projections | [sase-252.1.7.1.4](sase-252.1.7.1.4.md) | 2026-12-28 00:19:53 EST |
| sase | [`8dd3b15`](https://github.com/sase-org/sase/commit/8dd3b15ebebf4ffbf6ee629d0aaf740f6c2e943d) | feat(reboot): show paused agents in ACE, CLI and mobile views | [sase-252.1.7.1.4](sase-252.1.7.1.4.md) | 2026-12-28 00:21:48 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-252.1.7.1.4][1] | Need the phase scope and design file | 2 |
| read-by | [agent:sase-252.1.7.1.land][2] | Need the child scope and notes | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-252.1.7.1.4/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-252.1.7.1.land/README.md

<!-- sase:referenced-by:end -->
