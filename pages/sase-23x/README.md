# Bead: sase-23x — sase bead note -i says Stopped while a process that left the command's group keeps running

[Bead Pages](../README.md) / sase-23x

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-23l.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-23l.land/README.md) · **Size:** large
**Created:** 2026-12-23 11:14:17 EST

## Description

Found by sase-23l.11 (note 1), reproduced there with a real supervisor.

`sase bead note -i` says "Stopped" once the command's process group is empty. A process
that left the group, for example one started with `setsid`, is outside that check. It keeps
running while the agent starts again in the same workspace, so two writers can share it,
and the reply does not mention it.

This is a limit of the approved design, not a slip: the epic's plan defines the check by
process group, and `docs/reference/work-units/bead-changes.md` documents the limit.

**Options**

- Find what is left through the monitor's systemd scope where there is one. sase-1i7 needs
  the same owner signatures for its reaper.
- Look for `SASE_MONITOR_ID` in process environments. That also matches SASE's own
  background workers, so they have to be told apart.

Naming the leftover processes in the reply is probably safer than refusing to restart the
agent, because a daemon the command started on purpose is not an error.

---

\## Bug

- **Location:** `src/sase/monitor_interrupt.py:finish_interrupted_command`

Have an agent's monitor run a command that starts a child with setsid, then run sase bead note -i on its bead. The reply says Stopped, a new agent starts in the workspace, and the setsid child is still running.

Two writers can share one workspace after an interrupt. It needs a command that detaches a process, so it should be rare.

## Lineage

```mermaid
flowchart TD
    n0["sase-23x: sase bead note -i says Stopped while a process that left the command's group keeps running [open]"]
```
