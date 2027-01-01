# Bead: sase-2a0.1.2 — Swarms, edits and restarts keep the line

[Bead Pages](../README.md) / [sase-2a0.1](sase-2a0.1.md) / sase-2a0.1.2

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-2a0.plan](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-2a0.plan.md) · **Assignee:** `sase-2a0.1.2` · **Size:** medium
**Created:** 2026-12-31 11:19:31 EST · **Closed:** 2027-01-01 11:51:38 EST
**Plan:** [202612/queue\_role\_kwarg.md](https://github.com/sase-org/sase--plans/blob/main/202612/queue_role_kwarg.md)

## Description

reach: copy role lines to every swarm member, keep them through queue edits, restarts, retries and hijacks, and make clearing a queued agent's limit stick (sase-25u).

## Notes

[2027-01-01T16:51:14Z · sase-2a0.1.2] PROPOSED FOLLOW-UP: clearing the priority of a queued agent is undone by the next queue poll — same fault as sase-25u, for priority. marker_priority_state({"slot_requested_at": "x", "wait_priority_explicit": False}, 20) returns (20, True) instead of the default, so %q(p=20) or a role line priority comes back. A poll writes the same false flag, so the fix needs a mark of its own, as queue_capacity_cleared is for capacity.

[2027-01-01T16:51:24Z · sase-2a0.1.2] FOR THE LAND AGENT: sase-25u is fixed by this phase (marker_runner_condition_state returns (None, False) for a saved explicit false without a number; tests/test_queue_role_lines_edits.py polls three times after a clear). I left that bead open because my prompt allows closing only sase-2a0.1.2; close it at landing. Known limit: a full "sase agent restart" of a queued worker whose line limit was cleared starts with the line again, because the clear lives in waiting.json.

[2027-01-01T16:51:30Z · sase-2a0.1.2] For phases epics and show: sase.macro.queue_role_lines has take_queue_role_lines and add_queue_role_lines. sase.axe.queue_weight_stamp.queue_roles_env(meta) hands saved lines to a child launch in SASE_QUEUE_ROLES, below the child prompt own line. A monitor follow-up of a turn whose role has a line no longer repeats that turn plain capacity or priority.

[2027-01-01T16:51:38Z · sase-2a0.1.2] Role lines reach every swarm member (alone, embedded, several, nested, and Bob task swarms), survive prompt and queue edits, and are handed on by restart, retry, edited relaunch and hijack start-over. A prompt that continues a hijacked agent refuses them. A cleared limit stays cleared across polls for a typed limit and for a line, while a configured one still applies. A capacity edit keeps a typed priority. Verified: sase tool run check passed (run cb770271, full suite); the three release blockers are covered by tests/test_queue_role_lines_swarm.py, _edits.py and _relaunch.py. Not done: a live session run, which the epic landing step covers.

## Dependencies

- **Depends on:** [sase-2a0.1.1](sase-2a0.1.1.md) ✓ · ⧖ 2026-12-31

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-2a0.1.2](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-2a0.1.2/README.md) | [sase-2a0.1.2](sase-2a0.1.2.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`d88eac3`](https://github.com/sase-org/sase/commit/d88eac3e812535beb0c7cd9fcb6dd53559e1c220) | feat(queue): keep role lines through swarms, edits and restarts | [sase-2a0.1.2](sase-2a0.1.2.md) | 2027-01-01 11:53:27 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-2a0.1.2][1] | Need the phase scope and design file | 1 |
| read-by | [agent:sase-2a0.1.3][2] | Parallel phase overlap | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-2a0.1.2/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-2a0.1.3/README.md

<!-- sase:referenced-by:end -->
