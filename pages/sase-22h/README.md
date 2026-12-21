# Bead: sase-22h — Strand-escalation agents keep the code-swap lock for their whole run, so sase update stalls

[Bead Pages](../README.md) / sase-22h

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.k9](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.apollo.k9/README.md) · **Size:** medium
**Created:** 2026-12-21 16:45:25 EST

## Description

Strand escalations launch `sase run <prompt>` through the code-swap bootstrap, but `sase run` never adopts the lock the bootstrap hands it. The escalation agent runner inherits the open descriptor and holds the shared code-swap lock until it exits, so every `sase update` on that host waits for the whole agent run (TUI: 30 min limit, then "deferred").

Root cause:
- `launch_strand_escalation` (src/sase/agent/strand_escalation_launch.py:371) uses `guarded_exec_argv(["sase", "run", prompt])`. Added in 40c461f40d (2026-12-12).
- `code_swap_guarded_exec.py` publishes an inheritable fd through `SASE_CODE_SWAP_LOCK_FD`. Its docstring says the reader must consume the marker and restore close-on-exec, and that the marker must not reach agent execution.
- The only consumer is `code_swap_reader_lock`, called only from `sase bead work` (src/sase/bead/cli_work_entry.py:39). `sase run` has none.
- sase-core `spawn_prepared_detached_process` (crates/sase_core_py/src/agent_launch/mod.rs) uses Rust `Command`, which keeps inheritable descriptors, so the runner gets the fd.
- tests/test_strand_escalation_launch.py stubs `guarded_exec_argv`, so nothing tests the handoff.

Evidence on athena, 2026-12-21: runner 1807049 (`dev-1g--esc_7c7d4920`) has fd 3 open on `~/.sase/locks/code-swap-v2.lock`, still has `SASE_CODE_SWAP_LOCK_FD=3` in its environment, and its fdinfo shows the FLOCK READ entry. /proc/locks credits PID 1806103, which has exited. No blocking holder record exists, so the TUI shows "one or more active readers did not record their identity".

Two earlier updates match: 2026-12-20 08:54 waited 297 s and 2026-12-21 14:00 waited 702 s. Both waits ended within seconds of the escalation runner's done.json.

Suggested fix:
1. Make `sase run` adopt the handoff (`code_swap_reader_lock`) for the launch only, so the lock is released and the marker removed before the runner starts its work.
2. Add a regression test that runs the real bootstrap and asserts the runner has neither the fd nor the marker.
3. Consider closing inherited descriptors above 2 in the sase-core spawner as a second guard.
4. Consider naming the holding process when no holder record exists.

Already-running escalation agents keep the lock until they exit; the fix only helps later launches.

---

\## Bug

- **Location:** `src/sase/agent/strand_escalation_launch.py:371 (launch_strand_escalation)`

1. Let a strand escalation launch an agent (label "Strand escalation · <leaf>").
2. While it runs: `find /proc/[0-9]*/fd -lname '*code-swap-v2.lock'` lists the `run_agent_runner.py` process.
3. Start a TUI update that has editable checkouts to merge. It stops at "Waiting for one or more active readers did not record their identity to finish" until that agent exits or 30 minutes pass.

Isolated check with a temporary lock file: run `code_swap_guarded_exec.py <lock> -- <cmd>` where <cmd> starts a detached child with inherited descriptors. If <cmd> ignores the marker, an exclusive non-blocking flock fails while the child lives and succeeds after it exits. If <cmd> clears inheritance first, the flock succeeds straight away.


Any host running a strand escalation: updates stall for the length of the agent run, or get deferred after 30 minutes. Nothing is damaged.

## Lineage

```mermaid
flowchart TD
    n0["sase-22h: Strand-escalation agents keep the code-swap lock for their whole run, so sase update stalls [open]"]
```
