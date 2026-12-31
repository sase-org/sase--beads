# Bead: sase-2ad — Cleanup kills instead of dismissing a session that ended on a stopped, timed-out or failed custom gate

[Bead Pages](../README.md) / sase-2ad

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-29w--code](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-29w.md) · **Size:** medium
**Created:** 2026-12-31 18:28:03 EST

## Description

A session that ended on a stopped, timed-out or failed custom gate shows the gate's own
stop label on its session row. Agents-tab cleanup compares that label with
`DISMISSABLE_STATUSES`, finds no match, and offers "Kill" when the row still has its old
PID. A gate that was answered with no follow-up is fine, because its session reads `DONE`.

Root cause: `agent_cleanup_status` in `src/sase/core/agent_cleanup_targets.py` maps a
settled monitor to `DONE` or `FAILED` by its state, but has no case for a settled custom
gate. Session rows that mirror a gate need the same mapping from `gate_state`, except
while a follow-up is requested, launching or unknown. All TUI cleanup paths already use
that helper. Found while implementing `sase-29w`, which fixed this for monitors.

---

\## Bug

- **Location:** `agent_cleanup_status in src/sase/core/agent_cleanup_targets.py`

Build a session root with a stale PID whose newest member is a custom gate with gate_state stopped, timeout or failed and no follow-up, run apply_status_overrides, then plan cleanup for the root. The planner returns a kill item for all three states and a dismiss item for answered.

Pressing x on a finished session asks to kill it and saves a user stop request for an agent that had already ended.

## Lineage

```mermaid
flowchart TD
    n0["sase-2ad: Cleanup kills instead of dismissing a session that ended on a stopped, timed-out or failed custom gate [open]"]
```
