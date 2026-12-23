# Bead: sase-23w — sase monitor stop, proc kills and timeouts can leave a child running after its group leader exits

[Bead Pages](../README.md) / sase-23w

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-23l.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-23l.land/README.md) · **Size:** medium
**Created:** 2026-12-23 11:14:07 EST

## Description

Found by sase-23l.9 (note 2) and confirmed in the source while landing epic sase-23l.

`sase monitor stop`, proc kills and timeouts send SIGTERM to the command's process group,
but the SIGKILL that follows 5 seconds later is sent only while the group's leader is
still alive. If the leader exits and a child ignores SIGTERM, the child keeps running and
the monitor reads as `stopped`. The child can go on writing to a workspace that SASE has
released to another agent.

Epic sase-23l closed this gap for `sase bead note -i` only, because its plan keeps
`sase monitor stop` as it was.

**Suggested fix:** run the same group check for every stop. `finish_interrupted_command`
in `src/sase/monitor_interrupt.py` already waits, sends SIGKILL to what is left and records
whether the group is empty; it returns early when there is no saved interrupt. Decide what
an ordinary stop reports when the group does not empty. The test
`test_an_ordinary_stop_still_starts_nothing` in `tests/monitor/test_monitor_interrupt.py`
pins today's behavior with the comment "The known gap" and has to change with it.

---

\## Bug

- **Location:** `src/sase/monitor/supervise_proc.py:SupervisorTermination.maybe_escalate and the same class in src/sase/procs/supervisor.py`

Start a monitor whose shell leaves a child that ignores SIGTERM, then run sase monitor stop. The shell exits, the child survives, and the monitor reads as stopped. tests/monitor/test_monitor_interrupt.py::test_an_ordinary_stop_still_starts_nothing asserts exactly this and passes on eccef815c9.

A process SASE reported as stopped can keep writing to a workspace that another agent then claims.

## Lineage

```mermaid
flowchart TD
    n0["sase-23w: sase monitor stop, proc kills and timeouts can leave a child running after its group leader exits [open]"]
```
