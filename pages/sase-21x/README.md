# Bead: sase-21x — sase agent wait reports failure after a successful same-kind monitor retry

[Bead Pages](../README.md) / sase-21x

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-21w](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-21w/README.md) · **Size:** medium
**Created:** 2026-12-21 08:01:41 EST

## Description

On sase 02541b8b7a the retry rule in docs/reference/agents/agent-sessions.md and _is_superseded_terminal_turn_member applies to dependency resolution. The separate CLI wait watcher aggregates all historical member states and fails on any failure. That code predates the target switch and was untouched by 3d74d690a2. Align CLI session verdicts with same-kind retry semantics for monitor and gate turns. Keep an exact wait on the older turn failed, keep mixed kinds separate and continue waiting on a live retry. This case involves no failed agent, held handoff or readoption.

---

\## Bug

- **Location:** `src/sase/agent/wait_watch/_classify.py classify_wait_target and _aggregate_member_states`

At 02541b8b7a I called handle_agents_wait with tests.test_agent_wait_cli_target._args(names=["retry"], json_mode=True), env={}, install_signal_handlers=False and a snapshot_provider returning the same tests.test_agent_wait_watch._snapshot each time. Use three _record rows (timestamps 20261220120000 through 02) in session retry. retry--plan completed. Both children parented to the root have agent_session_role=monitor, their respective role suffix and matching AgentSessionTurnWire(kind="monitor", state=...) on meta and done, outcome monitored, no followup. retry--mon failed and retry--mon-0 completed. Observed member states succeeded/failed/succeeded but target failed and exit 1. Expect the session to succeed, exit 0.

Automation can incorrectly abandon a recovered session when the monitor is retried.

## Lineage

```mermaid
flowchart TD
    n0["sase-21x: sase agent wait reports failure after a successful same-kind monitor retry [open]"]
```
