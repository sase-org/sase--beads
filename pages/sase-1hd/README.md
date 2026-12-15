# Bead: sase-1hd — wait\_checks resolves 883 dead-runner waiting.json markers every run (~29s), convoying the waits routine

[Bead Pages](../README.md) / sase-1hd

**Status:** ✓ closed · **Resolution:** superseded · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.40.final](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.40.final/README.md) · **Size:** medium
**Created:** 2026-10-07 13:46:55 EDT · **Closed:** 2026-10-07 21:54:16 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-1hb][1] | Both slow wait_checks: the blind trigger delays when it runs, and the dead-waiter scan makes each run ~29s; a fast pulse-driven cadence needs both fixed |
| related | [bead:sase-1hk][2] | sase-1hd asked whether bead_claim_checks' 33 s runtime has the same full-history cause; this task owns that question |
| related | [bead:sase-1hm][3] | sase-1hd's third fix item (archive dead waiting.json) was deferred by sase-1hf to this task |
| related | [bead:sase-jx][4] | Epic marking jobs that outrun their routine interval; the waits routine overruns (24.4s vs 10s) largely because of this scan |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1hb/README.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1hk/README.md
[3]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1hm/README.md
[4]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-jx/README.md

<!-- sase:links:end -->

## Description

\## Bug

- **Location:** `src/sase/scripts/_chop_wait_checks_run.py:88-135 (full-history waiter enumeration, no liveness filter)`

`wait_checks` walks every `ace-run` artifact directory in every project and resolves every
`waiting.json` without a `ready.json`, with no runner-liveness filter
(`src/sase/scripts/_chop_wait_checks_run.py:88-135`). Killed or abandoned runners leave
their `waiting.json` behind forever.

Reproduce on athena (2026-10-07):

- The `wait_checks` run at 13:34:52 took 29.2 s:
  `projects=37 artifacts=16858 waiting=907 already_ready=92 invalid=134 unresolved=680 ready_written=1`.
- A liveness check of every `waiting.json` against its `agent_meta.json` `pid`
  (`os.kill(pid, 0)`) gave 906 markers: 19 live runners, 883 dead, 4 with no PID, and
  884 older than 7 days.

Combined with the `waits` tick barrier (`lumberjack.py:227-235`), this ~29 s run (plus
`bead_claim_checks` at ~33 s and `sidecar_auto_sync` at ~15–25 s) stretches the 10 s
`waits` lane to a 24.4 s average cycle. There is "Tick overrun" nearly every cycle.

Suggested fix:

- Enumerate waiters from the artifact index (`write_waiting_marker` already updates it)
  instead of walking all history.
- Skip markers whose runner is dead, using PID plus start identity to avoid PID reuse.
- Add a housekeeping sweep that archives `waiting.json` for runners dead longer than N
  hours.

Verify first that revived or refreshed runners re-resolve before parking and record their
PID before they could be filtered. Check whether `bead_claim_checks`'s 33 s runtime has
the same full-history cause.


About 97% of each `wait_checks` run is wasted on agents that will never resume. The
resulting ~29 s runs convoy the whole `waits` routine (24.4 s cycles), which delays
dependency release and sidecar syncing for live waiters and burns host I/O on a machine
already at load ~20. This is a prerequisite for running `wait_checks` on a fast,
event-driven cadence.

## Notes

[2026-10-08T01:54:16Z · sase-1hf.land] Verified by sase-1hf.land on master 3a4178b15a. Dead-waiter cost: wait_checks now classifies each pending waiter with waiting_runner_liveness (pid + process_identity/boot-time PID-reuse guard, unknown fails open), skips provably dead ones, and skips the dependency-view build entirely when none are live (dead-only tick ~0.6 s vs ~24 s). Convoy: wait_checks moved to its own 2 s agent_waits routine and sidecar_auto_sync to a 30 s sidecar_sync routine. Refresh/revive safety was verified on sase-1hf.4 note #1. Deliberately not done: enumerating waiters from the artifact index (measured slower: walk 0.25 s vs index >=2.3 s). Moved to new tasks: the archive-dead-waiting.json sweep (sase-1hm) and the bead_claim_checks 33 s full-history index cause (sase-1hk).

## References

- file:explicit:61e0e3a4fe1ed7fbfd96ac1b

## Lineage

```mermaid
flowchart TD
    n0["sase-1hd: wait_checks resolves 883 dead-runner waiting.json markers every run (~29s), convoying the waits routine [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1hf.land][1] | Confirm sase-1hf landing covers this task's full scope before closing it | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1hf.land/README.md

<!-- sase:referenced-by:end -->
