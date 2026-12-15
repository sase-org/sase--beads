# Bead: sase-1v0 — Session turns whose runner died without a recorded pid stay RUNNING on the Agents tab

[Bead Pages](../README.md) / sase-1v0

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1ux.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1ux.land.md) · **Size:** large
**Created:** 2026-11-22 15:34:46 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-1so][1] | Monitor-side analog: a pid-less proc-backed running monitor is never reconciled; same pid=None blind spot |

_Plus 2 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1so/README.md

<!-- sase:links:end -->

## Description

Proposed by phase sase-1ux.2 (PROPOSED FOLLOW-UP note #1) of epic sase-1ux, filed by the
sase-1ux land agent. The epic plan asked held-state to confirm or rule out, without
fixing, that a session agent turn whose runner died stays RUNNING on the Agents tab.

Audit result recorded by sase-1ux.2 against `_agent_loader_normalization.py`
(`_filter_dead_pids`) and `_compact_workflow_loaders.py` (dead-pid gate):

- Agent-kind session members with a recorded dead pid are dropped (`_filter_dead_pids`)
  or marked FAILED (workflow loaders). Ruled out for the common case.
- Agent-kind session members with `pid=None` stay RUNNING: the dead-pid gate never
  fires because there is no pid to probe.
- Monitor and gate session members are exempt from the gate because they inherit the
  starter's pid; with a dead inherited pid they keep their projected status. For an
  unheld `staged` monitor that is a phantom RUNNING until staged reconcile marks it held.

This is the same phantom-RUNNING class epic sase-1ux removed for held stages; the epic
left these two pid-less / inherited-pid paths unchanged by design.

---

\## Bug

- **Location:** `src/sase/ace/tui/models/_agent_loader_normalization.py (_filter_dead_pids); src/sase/ace/tui/models/_loaders/_compact_workflow_loaders.py (dead-pid gate)`

Create a session agent-turn member artifact dir (agent kind, no `pid` in agent_meta.json,
no done.json, workflow_state running) whose runner process is gone, then load the Agents
tab model (both the scan-wire and filesystem loaders). The row projects RUNNING with a
ticking clock indefinitely. Second shape: a `staged` monitor member without
`monitor_stage_held` whose inherited starter pid is dead, before staged reconcile runs.


A dead session turn reads RUNNING in the row, BY_STATUS, and count chips, hiding a stuck clan the same way incident tailnet-1e.6.1.8 did.

## Lineage

```mermaid
flowchart TD
    n0["sase-1v0: Session turns whose runner died without a recorded pid stay RUNNING on the Agents tab [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:research.6j.grk][1] | Need remaining candidate details after stale-CI filtering | 2 |
| read-by | [agent:sase-1ux.land][2] | Verify link and status after timed-out command | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.6j.grk/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1ux.land.md

<!-- sase:referenced-by:end -->
