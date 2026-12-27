# Bead: sase-25r.1 — Let a Bob task work on a bead that already exists

[Bead Pages](../README.md) / [sase-25r](README.md) / sase-25r.1

**Status:** ◐ in_progress · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.sase-25r.plan](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.research.sase-25r.plan.md) · **Assignee:** `sase-25r.1.land`
**Created:** 2026-12-27 12:28:39 EST
**Plan:** [202612/attach\_existing\_bead.md](https://github.com/sase-org/sase--plans/blob/main/202612/attach_existing_bead.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/attach_existing_bead.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 2 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--plans/blob/main/202612/attach_existing_bead.md

<!-- sase:links:end -->

## Description

Naming a bead with #for in a Bob task's sase block sends the agent to that bead: nobody else starts it while the run is open, it closes with the run when the work is done, and SASE, the Task Card and the Agent Card all show which run is working on it. The same task can be created from the bead with `sase bob add`.

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-25r.1.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-25r.1.land/README.md) | [sase-25r.1](sase-25r.1.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-25r.1.2][1] | Need epic state | 1 |
| read-by | [agent:sase-25r.1.3][2] | Need sibling phase state for the parent epic | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-25r.1.2/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-25r.1.3/README.md

<!-- sase:referenced-by:end -->
