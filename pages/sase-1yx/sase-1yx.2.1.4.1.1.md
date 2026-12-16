# Bead: sase-1yx.2.1.4.1.1 — Gate-owned processes are immune to non-gate kills

[Bead Pages](../README.md) / [sase-1yx.2.1.4.1](sase-1yx.2.1.4.1.md) / sase-1yx.2.1.4.1.1

**Status:** ◐ in_progress · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1yx.2.1.4](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1yx.2.1.4.md) · **Assignee:** `sase-1yx.2.1.4.1.1` · **Size:** medium
**Created:** 2026-12-15 20:09:27 EST
**Plan:** [202612/gate\_kill\_guard.md](https://github.com/sase-org/sase--plans/blob/main/202612/gate_kill_guard.md)

## Description

process-guard: gate members stop inheriting the creator's scratch key, decision runs and option commands carry a gate marker instead, and request_user_kill plus terminate_agent_processes never signal a gate-owned process (or anything below it) unless the kill targets that gate; sase agent kill of a gate member never signals the creator.

## Notes

[2026-12-16T01:45:30Z · sase-1yx.2.1.4.1.1] REPRO: tests/test_agent_gate_kill_guard.py (real fixture processes). Against the base tree (src/ stashed, base-API copy of the tests): 11 failed / 2 passed — creator termination killed the marked and the recorded (marker-less) decision run, option command, and parented follow-up; a gate-holder row pid was signalled (wait=False and wait=True); an option-command root and another gate's kill reached the tree; a legacy gate meta's inherited launch_scratch_key swept the creator; create_gate_turn_member recorded the creator key; the explicit gate kill swept the creator. The 2 base passes are the must-keep-working cases (immediate creator SIGTERM never reached the separate-session tree; the follow-up agent's own kill). With the fix: 15/15 pass.

## Dependencies

- **Blocks:** [sase-1yx.2.1.4.1.3](sase-1yx.2.1.4.1.3.md) ◐ · ⧖ 2026-12-15

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-1yx.2.1.4.1.1](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.2.1.4.1.1/README.md) | [sase-1yx.2.1.4.1.1](sase-1yx.2.1.4.1.1.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1yx.2.1.4.1.2][1] | Check sibling phase 1 status/notes | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.2.1.4.1.2/README.md

<!-- sase:referenced-by:end -->
