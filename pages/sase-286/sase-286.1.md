# Bead: sase-286.1 — Let coders, phases, and landers weigh more than planners

[Bead Pages](../README.md) / [sase-286](README.md) / sase-286.1

**Status:** ◐ in_progress · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-286--review](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-286.md) · **Assignee:** `sase-286.1.land`
**Created:** 2026-12-29 18:30:46 EST
**Plan:** [202612/role\_queue\_weights.md](https://github.com/sase-org/sase--plans/blob/main/202612/role_queue_weights.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/role_queue_weights.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 2 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--plans/blob/main/202612/role_queue_weights.md

<!-- sase:links:end -->

## Description

One setting makes every coder, epic phase, and lander claim 4 capacity units, the approval panel can override it per launch, and Bryan's machines run on 4x limits with today's heavy-agent concurrency under the new role weights and default budgets.

## Notes

[2026-12-29T23:34:11Z · bob-dispatch] Bob task updated

\```text
+ Note: I forgot to mention that I do not agree with the previous agent's suggestion that large phases in an epic use the same weight of 4 as other phases. They are planner agents, so they should have a weight of 1 (if they propose a tale, the coder agent will use a weight of 4). The epic lander should correct this before landing.
\```

The Bob Task section of sase-286 is the current version.

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-286.1.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-286.1.land/README.md) | [sase-286.1](sase-286.1.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-286.1.2][1] | Need epic notes | 1 |
| read-by | [agent:sase-28c][2] | Confirm phases still open before publishing | 2 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-286.1.2/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-28c/README.md

<!-- sase:referenced-by:end -->
