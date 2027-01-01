# Bead: sase-2a0.1 — Queue settings for one role, with %queue(role=...)

[Bead Pages](../README.md) / [sase-2a0](README.md) / sase-2a0.1

**Status:** ◐ in_progress · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-2a0.plan](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-2a0.plan.md) · **Assignee:** `sase-2a0.1.land`
**Created:** 2026-12-31 11:19:31 EST
**Plan:** [202612/queue\_role\_kwarg.md](https://github.com/sase-org/sase--plans/blob/main/202612/queue_role_kwarg.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/queue_role_kwarg.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--plans/blob/main/202612/queue_role_kwarg.md

<!-- sase:links:end -->

## Description

One line such as %q(0.5x, role=worker) sets the capacity, priority and weight of every worker that a piece of work starts, in the session, in the epic it creates and in epics inside that epic, and never touches a planner that asks for the worker role.

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-2a0.1.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-2a0.1.land/README.md) | [sase-2a0.1](sase-2a0.1.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-2a0.1.1][1] | check dependency landed | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-2a0.1.1/README.md

<!-- sase:referenced-by:end -->
