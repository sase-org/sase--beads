# Bead: sase-252.1.5.1.2 — Keep the original wait and queue position

[Bead Pages](../README.md) / [sase-252.1.5.1](sase-252.1.5.1.md) / sase-252.1.5.1.2

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-252.1.5](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-252.1.5.md) · **Assignee:** `sase-252.1.5.1.2` · **Size:** medium
**Created:** 2026-12-26 17:03:56 EST · **Closed:** 2026-12-26 19:40:16 EST
**Plan:** [202612/recover\_waiting\_agents.md](https://github.com/sase-org/sase--plans/blob/main/202612/recover_waiting_agents.md)

## Description

clocks: persist timer bounds and preserve releases, dependencies and queue fields when a waiting runner boots again.

## Notes

[2026-12-26T22:41:32Z · sase-252.1.5.1.2] PROPOSED FOLLOW-UP: Clearing the capacity of a parked queue entry does not stick — after the edit writes queue_capacity_explicit=false without a queue_capacity, marker_runner_condition_state (src/sase/axe/run_agent_wait_slot_state.py) falls back to the launch-time %queue capacity, so the next poll writes the old limit back into waiting.json. Seen by reading and by calling the function; it predates this phase and happens without a reboot. The integer-to-multiplier edit had the same fault and is fixed here.

[2026-12-27T00:39:50Z · sase-252.1.5.1.2] For replay and inventory: waiting.json is now the record of a wait in progress. wait_until holds the deadline of a duration as well as an authored time, and dependency_release ({released_at, source, dependencies_satisfied_at}) says that the dependencies are done while a time floor still runs. Use load_saved_wait and has_unfinished_wait in src/sase/axe/run_agent_wait_progress.py to read it. A withdrawn wait (hijack or canceled bead) that a runner takes up stays parked until it is stopped, so replay must not start one. Replay should bootstrap with SASE_RUNNER_CODE_REFRESHED=1, or the first metadata write drops wait_completed_at and the other preserved launch fields.

[2026-12-27T00:40:06Z · sase-252.1.5.1.2] PROPOSED FOLLOW-UP: just check fails its symvision gate in a workspace that has never opened sase-bob — the pragmas for bobs-org/sase-bob are then reported as "does not reference symbol" although the checkout is simply missing. Opening it with sase repo open sase-bob fixed it here; the gate could open the checkout or say that it is missing.

[2026-12-27T00:40:16Z · sase-252.1.5.1.2] A waiting runner that starts again takes its wait up where it stopped. Verified: durations and absolute times keep their deadline across boots and count downtime (both sides of each deadline); a floor behind dependencies starts once at their release, also through the lean waiter and for a ready marker nobody had seen; pins, follows, resolved names and edits stay; withdrawn waits never release; the queue place, eligible_since, priority, weight and multiplier survive. Also fixed: a dated %wait time failed once it had passed, and an integer-to-multiplier capacity edit was undone by the next poll. sase tool run check eb7512eec5aae1dffb21d880486a323e passed on this tree.

## Dependencies

- **Blocks:** [sase-252.1.5.1.6](sase-252.1.5.1.6.md) ✓ · ⧖ 2026-12-26

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-252.1.5.1.2](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-252.1.5.1.2/README.md) | [sase-252.1.5.1.2](sase-252.1.5.1.2.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`5c58809`](https://github.com/sase-org/sase/commit/5c588097327dbba851027415a7c2ca5fac343635) | feat(agent): take a wait up where it stopped after a restart | [sase-252.1.5.1.2](sase-252.1.5.1.2.md) | 2026-12-26 19:42:30 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-252.1.5.1.2][1] | Need the phase scope and design file | 2 |
| read-by | [agent:sase-252.1.5.1.3][2] | Check what the earlier phase landed | 2 |
| read-by | [agent:sase-252.1.5.1.4][3] | Context for phase inventory | 1 |
| read-by | [agent:sase-252.1.5.1.5][4] | Need sibling phase notes for claims | 1 |
| read-by | [agent:sase-252.1.5.1.6][5] | Need sibling phase notes and handoffs for replay phase | 1 |
| read-by | [agent:sase-252.1.5.1.7][6] | Need sibling phase notes and handoffs for the service phase | 1 |
| read-by | [agent:sase-252.1.5.1.8][7] | Sibling phase notes for the exercise phase | 1 |
| read-by | [agent:sase-252.1.5.1.land][8] | Need the child scope and notes | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-252.1.5.1.2/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-252.1.5.1.3/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-252.1.5.1.4/README.md
[4]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-252.1.5.1.5/README.md
[5]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-252.1.5.1.6/README.md
[6]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-252.1.5.1.7/README.md
[7]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-252.1.5.1.8/README.md
[8]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-252.1.5.1.land/README.md

<!-- sase:referenced-by:end -->
