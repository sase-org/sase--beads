# Bead: sase-252.1.5.1.2 — Keep the original wait and queue position

[Bead Pages](../README.md) / [sase-252.1.5.1](sase-252.1.5.1.md) / sase-252.1.5.1.2

**Status:** ◐ in_progress · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-252.1.5](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-252.1.5.md) · **Assignee:** `sase-252.1.5.1.2` · **Size:** medium
**Created:** 2026-12-26 17:03:56 EST
**Plan:** [202612/recover\_waiting\_agents.md](https://github.com/sase-org/sase--plans/blob/main/202612/recover_waiting_agents.md)

## Description

clocks: persist timer bounds and preserve releases, dependencies and queue fields when a waiting runner boots again.

## Notes

[2026-12-26T22:41:32Z · sase-252.1.5.1.2] PROPOSED FOLLOW-UP: Clearing the capacity of a parked queue entry does not stick — after the edit writes queue_capacity_explicit=false without a queue_capacity, marker_runner_condition_state (src/sase/axe/run_agent_wait_slot_state.py) falls back to the launch-time %queue capacity, so the next poll writes the old limit back into waiting.json. Seen by reading and by calling the function; it predates this phase and happens without a reboot. The integer-to-multiplier edit had the same fault and is fixed here.

## Dependencies

- **Blocks:** [sase-252.1.5.1.6](sase-252.1.5.1.6.md) ◐ · ⧖ 2026-12-26

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-252.1.5.1.2](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-252.1.5.1.2/README.md) | [sase-252.1.5.1.2](sase-252.1.5.1.2.md) | 0 |
