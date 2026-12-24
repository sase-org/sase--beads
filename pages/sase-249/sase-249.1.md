# Bead: sase-249.1 — Canceling a bead stops its agents

[Bead Pages](../README.md) / [sase-249](README.md) / sase-249.1

**Status:** ◐ in_progress · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.sase-249.plan](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.research.sase-249.plan.md) · **Assignee:** `sase-249.1.land`
**Created:** 2026-12-23 19:13:59 EST
**Plan:** [202612/canceled\_bead\_stops\_agents.md](https://github.com/sase-org/sase--plans/blob/main/202612/canceled_bead_stops_agents.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/canceled_bead_stops_agents.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 5 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--plans/blob/main/202612/canceled_bead_stops_agents.md

<!-- sase:links:end -->

## Description

When a person cancels a bead, in SASE or by canceling its Obsidian task, every agent launched for that bead stops with its unfinished work saved, nothing new starts for it, and both SASE and Obsidian show what happened.

## Notes

[2026-12-24T22:35:03Z · tailnet-3n.1.land--code] DISCOVERED ISSUE: test_what_survived_a_kill_is_named (added in 6dc3dd8bca, now tests/test_bead_stop_runner_trees.py:126) fails with AttributeError on any Python built without signal.pidfd_send_signal, such as apollo's uv-managed CPython 3.14.4. It reads signal.pidfd_send_signal directly, while _user_kill_tree.py:400 uses getattr with a fallback. Reproduced twice at 7ea9854cdf on 2026-12-24, once on an unmodified tree. Impact: a red full test lane there. Skip the test, or cover the fallback path, when the function is missing. Found while finishing tailnet-3n.1.

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-249.1.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-249.1.land/README.md) | [sase-249.1](sase-249.1.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-249.1.1][1] | Need parent epic context | 1 |
| read-by | [agent:sase-249.1.3.1.1][2] | Need the wider epic context for cancel | 1 |
| read-by | [agent:sase-249.1.3.1.3][3] | Need parent epic decisions | 1 |
| read-by | [agent:sase-249.1.4][4] | Need epic notes and decisions | 1 |
| read-by | [agent:sase-249.1.5][5] | See epic notes | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-249.1.1/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-249.1.3.1.1/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-249.1.3.1.3/README.md
[4]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-249.1.4/README.md
[5]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-249.1.5/README.md

<!-- sase:referenced-by:end -->
