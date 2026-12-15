# Bead: sase-16s — dispatch\_proc\_unit terminal check uses a stale proc row

[Bead Pages](../README.md) / sase-16s

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.0pn--code](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.0pn.md) · **Size:** small
**Created:** 2026-09-23 07:11:11 EDT

## Description

In src/sase/agent/launch_proc_runtime.py dispatch_proc_unit, current is read before _rebind_launch_hold_to_proc. A very fast command can finish before the rebind, and then the terminal check misses it, leaving the rebound proc: hold in the raw store until liveness pruning or TTL. Suggested fix: re-read with get_proc(...) after the rebind.

---

\## Bug

- **Location:** `src/sase/agent/launch_proc_runtime.py: dispatch_proc_unit terminal check (~lines 73-80)`

A very fast command can finish before _rebind_launch_hold_to_proc runs; the terminal check reads pre-rebind current, misses the terminal state, and leaves the rebound proc: hold in the raw store until liveness pruning or TTL. Suggested fix: re-read with get_proc(...) after the rebind.

Rebound proc: holds linger in the raw store; the existing end-to-end test's raw-store assertion (test_proc_dispatch_rebinds_launch_hold_and_settlement_releases_it) is the canary. Small: root cause is precise.

## Lineage

```mermaid
flowchart TD
    n0["sase-16s: dispatch_proc_unit terminal check uses a stale proc row [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:0pn--1][1] | verify follow-up: confirm new bead state for final summary | 1 |
| read-by | [agent:research.9.cld][2] | Understand %proc/tool related open work for %proc->%tool research | 1 |
| read-by | [agent:research.9.final][3] | Confirm stale-proc-row dispatch bug cited as related work | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.0pn.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.9.cld/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.9.final/README.md

<!-- sase:referenced-by:end -->
