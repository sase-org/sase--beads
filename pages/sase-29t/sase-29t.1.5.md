# Bead: sase-29t.1.5 — Move Bryan's config and three machines over

[Bead Pages](../README.md) / [sase-29t.1](sase-29t.1.md) / sase-29t.1.5

**Status:** ◐ in_progress · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-29t.plan](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-29t.plan.md) · **Assignee:** `sase-29t.1.5` · **Size:** medium
**Created:** 2026-12-30 23:09:56 EST
**Plan:** [202612/worker\_role\_requests.md](https://github.com/sase-org/sase--plans/blob/main/202612/worker_role_requests.md)

## Description

switch: replace `queue.role_weights` in the dotfiles with the worker capacity, then update athena, apollo and hypnos through one gate and check each one.

## Dependencies

- **Depends on:** [sase-29t.1.4](sase-29t.1.4.md) ◐ · ⧖ 2026-12-30

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-29t.1.5](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-29t.1.5/README.md) | [sase-29t.1.5](sase-29t.1.5.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-29y][1] | Check phase status, notes, and whether it covers the stale dev checkout | 1 |
| read-by | [agent:sase-2a0.final][2] | Landed wire names for roles and grants | 1 |
| read-by | [agent:sase-2a0.grk][3] | See which role phases are in progress before the role-queue design depends on them | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-29y/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-2a0.final/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-2a0.grk/README.md

<!-- sase:referenced-by:end -->
