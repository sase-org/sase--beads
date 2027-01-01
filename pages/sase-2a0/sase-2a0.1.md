# Bead: sase-2a0.1 — Queue settings for one role, with %queue(role=...)

[Bead Pages](../README.md) / [sase-2a0](README.md) / sase-2a0.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-2a0.plan](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-2a0.plan.md) · **Assignee:** `sase-2a0.1.land`
**Created:** 2026-12-31 11:19:31 EST · **Closed:** 2027-01-01 17:34:49 EST
**Plan:** [202612/queue\_role\_kwarg.md](https://github.com/sase-org/sase--plans/blob/main/202612/queue_role_kwarg.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/queue_role_kwarg.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 2 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--plans/blob/main/202612/queue_role_kwarg.md

<!-- sase:links:end -->

## Description

One line such as %q(0.5x, role=worker) sets the capacity, priority and weight of every worker that a piece of work starts, in the session, in the epic it creates and in epics inside that epic, and never touches a planner that asks for the worker role.

## Notes

[2027-01-01T22:30:35Z · sase-2a0.1.land] LANDING TRIAGE of proposed follow-ups:
- sase-2a0.1.1 #3/#4 (unknown keyword beside capacity= reports a rename): new task sase-2b6. Older than this epic.
- sase-2a0.1.2 #1 (a cleared priority comes back on the next poll): new task sase-2b5. Older than this epic.
- sase-2a0.1.3 #1 (a tale coder outside its planner session loses the line): declined. Phase reach fixed it in _host_composed_attach_env, which sase plan approve and sase bead work <tale> both use, and test_a_coder_outside_the_planners_session_gets_its_line covers it.
- sase-2a0.1.3 #2 (symvision fails until sase-bob is opened): duplicate, +1 on sase-20b.
- sase-2a0.1.1 #1 NO COMMIT (unexplained): the phase did land later, in sase 9821c26973 and sase-core 54d39afc.
FOUND AND FIXED WHILE LANDING:
- Phase reach added 1,542 bytes to the TUI import closure, most of what had turned the import budget guard red (sase-29j). The directive editor now loads where it is used.
- sase-2at landed c<N>* row marks that skipped a limit from a role line on a running coder. The row, the clan badge and the Queue field now share one lookup.
- Two docs pages did not list role= among the keywords that complete on %queue.

[2027-01-01T22:34:49Z · sase-2a0.1.land] Verified: read all four phases, their notes and commits (sase 9821c26973, d88eac3e81, d019cee01d, 7590e75557; sase-core 54d39afc). Only the chosen branches are built: typed_reach yes, share_waits no, macros_note yes with macros.md the only note edited. Checked every row of the plan's first table against the parser, and sase bead work -q with real dry runs and refusals. Live session with the fakey provider in an isolated home, limit 4, line %q(0.5x, p=20, role=worker): the planner started at weight 1, the line survived an escalation and a gate, and its weight-2 coder queued at 0.5x and priority 20 although 3 units were free, then started when the blocker ended. Not run live: an epic launched under a line; test_work_queue_roles.py covers it. Integrated: the directive editor loads at use, which puts the TUI import guard back under its cap (sase-29j), and a running coder's row shows its role line's limit beside sase-2at's marks. Follow-ups: sase-2b5, sase-2b6, +1 on sase-20b, one declined (see the triage note). sase tool run check passed with the full suite (8a67a4b92720b9c53333d89bb10d1ff5).

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-2a0.1.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-2a0.1.land/README.md) | [sase-2a0.1](sase-2a0.1.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`2bde492`](https://github.com/sase-org/sase/commit/2bde492fe3ede5ff05666b2d4067f11f1137b76c) | fix(tui): mark a running coder's role line limit and load the prompt editor on use | [sase-2a0.1](sase-2a0.1.md) | 2027-01-01 17:38:51 EST |
| sase--plans | [`sase--plans@e3ab752`](https://github.com/sase-org/sase--plans/commit/e3ab752af805b72ef4d13f06f97b0cb87bb8aa2b) | docs(plans): mark the %queue(role=...) epic plan done | [sase-2a0.1](sase-2a0.1.md) | 2027-01-01 17:39:54 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-2a0.1.1][1] | check dependency landed | 1 |
| read-by | [agent:sase-2a0.1.3][2] | Sibling phase status and epic notes | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-2a0.1.1/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-2a0.1.3/README.md

<!-- sase:referenced-by:end -->
