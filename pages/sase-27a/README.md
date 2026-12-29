# Bead: sase-27a — On the Mac, nearly all SASE jobs time out together for minutes at a time

[Bead Pages](../README.md) / sase-27a

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-26s.1.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-26s.1.land/README.md) · **Size:** large
**Created:** 2026-12-29 09:15:26 EST

## Description

Proposed by phase bead sase-26s.1.7 (notes 5 and 9), which saw escalation_chop and Bob's dispatch_tick time out. The sase-26s.1 land agent lined up all routine logs on the Mac and found that they are one event: in the same few minutes, jobs that share no code all hit their limits.

Windows seen on 2026-12-28 and 29 (EST): 19:47-19:56, 20:40-20:57, 21:28-21:29, 22:55-22:57, 23:35-23:36, 00:38-00:46. Jobs that timed out include escalation_chop, epic_liveness, epic_rearm (40 s), usage_refresh, suffix_transforms, bead_cancel_checks (90 s), bead_task_triage (120 s), dispatch_tick (180 s), sidecar_auto_sync and stale_running_cleanup. Normally escalation_chop takes about 2 s and dispatch_tick about 7 s. No timeout was logged from 00:47 to 09:08.

Not caused by sase-26s.1: most windows came before the Mac was updated at 23:30.

Not known yet. Leads: memory pressure (at 09:10 the 8 GiB Mac had 4.1 GiB in swap, and SASE holds about 2 GiB), remote Rust builds on the Mac, sase update, or a lock that all jobs wait for. One escalation_chop timeout at 23:46:59 fell inside a 30-minute window with no agents and no sleep.

First step: record load, swap and running builds at the moment a job times out, then compare.

---

\## Bug

- **Location:** `Mac: ~/.sase/axe/logs/lumberjack-*.log, lines with 'timed out after'`

On the Mac, list the 'timed out after' lines of all routine logs and sort them by minute. They cluster in the windows above.

Each window delays every routine by minutes: launches from Bob, epic recovery, sync and cleanup. The dispatch_tick at 00:45 took 214.7 s.

## References

- [plan:202612/mac\_cpu\_diet.md](https://github.com/sase-org/sase--plans/blob/main/202612/mac_cpu_diet.md)

## Lineage

```mermaid
flowchart TD
    n0["sase-27a: On the Mac, nearly all SASE jobs time out together for minutes at a time [open]"]
```
