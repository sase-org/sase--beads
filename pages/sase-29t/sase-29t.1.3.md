# Bead: sase-29t.1.3 — Ask for a role in the middle of a turn

[Bead Pages](../README.md) / [sase-29t.1](sase-29t.1.md) / sase-29t.1.3

**Status:** ◐ in_progress · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-29t.plan](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-29t.plan.md) · **Assignee:** `sase-29t.1.3` · **Size:** medium
**Created:** 2026-12-30 23:09:55 EST
**Plan:** [202612/worker\_role\_requests.md](https://github.com/sase-org/sase--plans/blob/main/202612/worker_role_requests.md)

## Description

request: add `sase role request`, which grows the running turn's claim when it fits and otherwise stages a next turn that waits in the queue, and tell light agents to use it.

## Dependencies

- **Depends on:** [sase-29t.1.1](sase-29t.1.1.md) ✓ · ⧖ 2026-12-30
- **Blocks:** [sase-29t.1.4](sase-29t.1.4.md) ◐ · ⧖ 2026-12-30

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-29t.1.3](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-29t.1.3/README.md) | [sase-29t.1.3](sase-29t.1.3.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-29y][1] | Check phase status, notes, and whether it covers the stale dev checkout | 1 |
| read-by | [agent:sase-2a0.cld][2] | State of the request phase that the role line must agree with | 2 |
| read-by | [agent:sase-2a0.final][3] | Landed wire names for roles and grants | 1 |
| read-by | [agent:sase-2a0.gem][4] | Check phase 3 (sase role request) notes/status | 1 |
| read-by | [agent:sase-2a0.grk][5] | See which role phases are in progress before the role-queue design depends on them | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-29y/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-2a0.cld/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-2a0.final/README.md
[4]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-2a0.gem/README.md
[5]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-2a0.grk/README.md

<!-- sase:referenced-by:end -->
