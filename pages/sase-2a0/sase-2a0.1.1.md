# Bead: sase-2a0.1.1 — The role line works in a session

[Bead Pages](../README.md) / [sase-2a0.1](sase-2a0.1.md) / sase-2a0.1.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-2a0.plan](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-2a0.plan.md) · **Assignee:** `sase-2a0.1.1` · **Size:** medium
**Created:** 2026-12-31 11:19:31 EST · **Closed:** 2027-01-01 09:29:43 EST
**Plan:** [202612/queue\_role\_kwarg.md](https://github.com/sase-org/sase--plans/blob/main/202612/queue_role_kwarg.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-2b6][1] | Phase notes 3 and 4 hold the original report |

_Plus 4 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-2b6/README.md

<!-- sase:links:end -->

## Description

line: parse role= in sase-core, look it up for each turn between the prompt and the roles config, save it for every later turn, and obey it wherever a turn asks for units.

## Notes

[2026-12-31T22:51:20Z · bryanbugyi34@gmail.com] NO COMMIT (unexplained): ended at --mon completed (follow-up not launched) (agent sase-2a0.1.1--mon)

[2027-01-01T14:29:09Z · sase-2a0.1.1] For phases reach, epics and show: sase.core.runner_slots.queue_roles holds read_queue_roles, merge_queue_roles and queue_role_lines. resolve_turn_queue_weight takes queue_roles= and borrowed_role=, and returns capacity_source and priority ("role_line" when the line set the value). AgentMetaWire, the compact list wire and the fleet summary carry queue_roles. The docs section is in directive-syntax.md#queue-role, because directive-launch.md is over its word budget and may not grow.

[2027-01-01T14:29:21Z · sase-2a0.1.1] PROPOSED FOLLOW-UP: an unknown keyword on %queue beside capacity= reports the wrong error — collect_queue_fields in src/sase/macro/queue_directive.py retries with runners= for wheels from before capacity= existed, because every unknown-keyword message mentions "capacity". Seen by reading the code, not reproduced.

[2027-01-01T14:29:36Z · sase-2a0.1.1] Reproduced the follow-up in note 3: "%q(capacity=3, foo=1)" is refused with "%queue(capacity=...) has been renamed. Use %queue(capacity=N)" instead of naming foo=.

[2027-01-01T14:29:43Z · sase-2a0.1.1] role= parses in sase-core with one set of fields per role, is looked up between the prompt and roles:, is saved in queue_roles for every later turn, and is used at admission. Verified: sase tool run check passed in sase (full suite) and in sase-core. tests/test_queue_role_lines.py covers the three release blockers: a planner that borrows worker ignores the line both at once and after queuing, its coder then queues with 0.5x, priority 20 and weight 2, and the line survives a question, a monitor and a gate. The planner record returns to planner and its old weight after a grant. Not done: a live session run, which the epic's landing step covers.

## Dependencies

- **Depends on:** [sase-29t.1.3](../sase-29t/sase-29t.1.3.md) ✓ · ⧖ 2026-12-30
- **Blocks:** [sase-2a0.1.2](sase-2a0.1.2.md) ✓ · ⧖ 2026-12-31
- **Blocks:** [sase-2a0.1.3](sase-2a0.1.3.md) ✓ · ⧖ 2026-12-31
- **Blocks:** [sase-2a0.1.4](sase-2a0.1.4.md) ✓ · ⧖ 2026-12-31

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-2a0.1.1](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-2a0.1.1/README.md) | [sase-2a0.1.1](sase-2a0.1.1.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase-core | [`sase-core@54d39af`](https://github.com/sase-org/sase-core/commit/54d39afc6abae0fdf093e669ef531e321ace8715) | feat(queue): parse role= on %queue and look it up for each turn | [sase-2a0.1.1](sase-2a0.1.1.md) | 2027-01-01 09:30:59 EST |
| sase | [`9821c26`](https://github.com/sase-org/sase/commit/9821c2697316ad70a4ef1bfa49be6057652bc69b) | feat(queue): keep queue settings for one role with %queue(role=...) | [sase-2a0.1.1](sase-2a0.1.1.md) | 2027-01-01 09:32:14 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-29t.1.4][1] | Overlapping role line work | 1 |
| read-by | [agent:sase-2a0.1.1][2] | Need the phase scope and design file | 2 |
| read-by | [agent:sase-2a0.1.2][3] | notes 1-2 | 2 |
| read-by | [agent:sase-2a0.1.3][4] | What phase 1 landed and its notes | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-29t.1.4/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-2a0.1.1/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-2a0.1.2/README.md
[4]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-2a0.1.3/README.md

<!-- sase:referenced-by:end -->
