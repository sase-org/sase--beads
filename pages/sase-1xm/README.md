# Bead: sase-1xm — Typed launch agent waits ignore launched epics and treat a hijack as a failure

[Bead Pages](../README.md) / sase-1xm

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1xe.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1xe.land.md) · **Size:** medium
**Created:** 2026-12-12 20:56:56 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-11k][1] | Remaining gaps in the agent settlement lookup that fix shares with external waits. |
| related | [bead:sase-1xy][2] | Both are gaps in how typed admission handles agents that wait on each other. |

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-11k/README.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1xy/README.md

<!-- sase:links:end -->

## Description

\## Bug

- **Location:** `src/sase/agent/launch_producer_settlement.py and src/sase/agent/launch_admission_runtime.py`

By code reading: (1) no Python admission code reads LaunchUnitWire.wait_for_epics_of, so a typed wait does not follow an epic the agent launched, although the runner wait barrier does. (2) named_agent_settlement maps the unknown outcome "hijacked" to failed for an agent with no session, so waiters resume as failed instead of staying parked for the successor.

A dependent unit can start early or see a false failure. Both gaps existed for external waits before sase-1xe.3; same-plan waits now share them.

## Lineage

```mermaid
flowchart TD
    n0["sase-1xm: Typed launch agent waits ignore launched epics and treat a hijack as a failure [ready]"]
```
