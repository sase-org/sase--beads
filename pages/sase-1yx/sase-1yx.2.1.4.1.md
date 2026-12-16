# Bead: sase-1yx.2.1.4.1 — Gate kill guard · killing an agent row never kills a live gate turn

[Bead Pages](../README.md) / [sase-1yx.2.1.4](sase-1yx.2.1.4.md) / sase-1yx.2.1.4.1

**Status:** ◐ in_progress · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1yx.2.1.4](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1yx.2.1.4.md) · **Assignee:** `sase-1yx.2.1.4.1.land`
**Created:** 2026-12-15 20:09:27 EST
**Plan:** [202612/gate\_kill\_guard.md](https://github.com/sase-org/sase--plans/blob/main/202612/gate_kill_guard.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/gate_kill_guard.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 2 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--plans/blob/main/202612/gate_kill_guard.md

<!-- sase:links:end -->

## Description

No kill of an agent, session, clan, group, panel, or marked set signals a gate turn's decision run, its option command, or the follow-up it launched; a running gate decision stops only through its own gate row

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-1yx.2.1.4.1.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.2.1.4.1.land/README.md) | [sase-1yx.2.1.4.1](sase-1yx.2.1.4.1.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1yx.2.1.4.1.1][1] | Need the parent epic decisions and phase list | 1 |
| read-by | [agent:sase-1yx.2.1.4.1.2][2] | Need epic decisions and sibling phases | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.2.1.4.1.1/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.2.1.4.1.2/README.md

<!-- sase:referenced-by:end -->
