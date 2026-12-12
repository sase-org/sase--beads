# Bead: sase-1xe.3 — Same-plan waits resolve when the producer settles (sase-11k)

[Bead Pages](../README.md) / [sase-1xe](README.md) / sase-1xe.3

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.6j.plan](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.research.6j.plan.md) · **Assignee:** `sase-1xe.3` · **Size:** medium
**Created:** 2026-12-12 10:09:02 EST · **Closed:** 2026-12-12 15:00:56 EST
**Plan:** [202612/ready\_bug\_beads\_sequential\_fix.md](https://github.com/sase-org/sase--plans/blob/main/202612/ready_bug_beads_sequential_fix.md)

## Description

wait_settlement: make logical same-plan waits on proc and agent units resolve at terminal settlement instead of launch, in sase-core plus the Python wait resolver, without hanging older callers (sase-11k).

## Notes

[2026-12-12T20:00:28Z · sase-1xe.3] TASK RESOLVED: sase-11k — A same-plan wait on a proc or agent unit now resolves when the producer settles, not when it launches. sase-core gains an opt-in `require_settled_waits` input on `next_admission_actions`: Eligible never resolves the wait, and Launched needs a resolved `logical` wait fact. Callers that omit the input keep launch-time waits (binding test covers an old caller). Python always passes it and emits the facts from the proc or agent record. Evidence: tests/test_launch_admission_settlement.py runs a real proc across a coordinator restart and the dependent does not start until the proc is terminal; 15 of its 18 original cases failed on the unfixed code. `sase tool run check` passed in sase (run 7e4a42be1004190fe325d09316fc195f) and sase-core (run e51cf124e90c50d54ec3282c25ff22f5).

[2026-12-12T20:00:33Z · sase-1xe.3] SCOPE NOTE: `_resolve_agent_wait` is shared with external agent waits and now looks at the whole agent session. Before, it resolved when the first turn ended, so a planner counted as done while its gate or coder was still running. External typed waits therefore also wait for the session, which matches the documented default. A named agent that crashes without a done marker still keeps its waiters parked, as external waits already did; an agent recorded only by PID settles as a failure when its process exits. An idle admission coordinator now backs off from 0.05s to 1s polls, because these waits can last hours.

[2026-12-12T20:00:39Z · sase-1xe.3] PROPOSED FOLLOW-UP: Same-plan waits on a remote (%dispatch) producer still resolve at launch — the launching machine has no local terminal record for that agent. Settlement would need the remote receipt or fleet state as a wait fact. Documented as an exception in docs/reference/macros/directive-syntax.md.

[2026-12-12T20:00:45Z · sase-1xe.3] PROPOSED FOLLOW-UP: A unit that carries %hold(future) and also waits on a sibling unit deadlocks until the hold TTL (2h default) — holds are armed before any unit starts and do not exempt siblings, so the dependent blocks the producer it waits for. Proc producers already had this. Agent producers are newly exposed by sase-1xe.3, because the dependent no longer starts at launch and releases the hold. Confirmed with a probe: after admission blocks, agent_hold_blocks_candidate matches the sibling agent. Likely fix: exempt the units a hold-carrying unit waits on.

[2026-12-12T20:00:50Z · sase-1xe.3] PROPOSED FOLLOW-UP: Typed admission agent waits ignore two rules the runner wait barrier follows — launched epics are not followed by default (LaunchUnitWire.wait_for_epics_of is planned in core but no Python admission code reads it), and a hijacked single-turn agent settles as failed instead of keeping its waiters parked. Both predate sase-1xe.3; found by code reading.

[2026-12-12T20:00:56Z · sase-1xe.3] Same-plan waits resolve at terminal settlement for proc and agent producers, across a coordinator restart; callers that omit the new core input keep launch-time waits. New regression tests fail on the unfixed code. sase tool run check passes in sase and sase-core.

## Dependencies

- **Depends on:** [sase-1xe.2](sase-1xe.2.md) ✓ · ⧖ 2026-12-12
- **Blocks:** [sase-1xe.4](sase-1xe.4.md) ✓ · ⧖ 2026-12-12

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-1xe.3](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1xe.3/README.md) | [sase-1xe.3](sase-1xe.3.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase-core | [`sase-core@10fc781`](https://github.com/sase-org/sase-core/commit/10fc781f86d57199f018c2bd3f2124ccc6e1a0c7) | feat(agent-launch): let callers require settled same-plan waits | [sase-1xe.3](sase-1xe.3.md) | 2026-12-12 15:01:56 EST |
| sase | [`40490f4`](https://github.com/sase-org/sase/commit/40490f4b33abb1177d7e1a7ea5071d988c7962a0) | fix(agent): resolve same-plan waits when the producer settles | [sase-1xe.3](sase-1xe.3.md) | 2026-12-12 15:03:06 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1xe.3][1] | Need the phase scope and design file | 2 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1xe.3/README.md

<!-- sase:referenced-by:end -->
