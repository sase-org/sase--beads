# Bead: sase-1sk — Reap finished or abandoned run\_agent\_runner processes instead of letting them poll for days

[Bead Pages](../README.md) / sase-1sk

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1c0](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.1c0.md) · **Size:** large
**Created:** 2026-11-12 16:31:33 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-1sh][1] | Staged-monitor adoption failures strand epic phases whose runners then poll forever; a runner liveness contract must treat this case |
| related | [bead:sase-1si][2] | Dead phase workers leave in_progress beads ownerless; their waiters are exactly the abandoned runners this reaper should exit |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1sh/README.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1si/README.md

<!-- sase:links:end -->

## Description

\## Feature proposal

run_agent_runner processes whose purpose is gone should exit on their own. On 2026-11-12 athena had 26+ runners alive (33 at report time, ~14 GB RSS): 27 WAITING + 2 QUEUED vs 5 RUNNING, five waiting since Nov 7 (sase-1r2.land, sase-1n6.11.land, the sase-1rq* land chain) and two QUEUED chop.refresh_docs.* burning 16-22% CPU each for a day. Proposal: give runners a liveness contract - a waiter periodically revalidates that its wait target (epic phase, gate, monitored command, queue slot) still exists and is still unsettled, and exits (releasing markers and slots) when the target is settled, canceled, or its bead/session is gone; optionally a host-side reaper audits runner PIDs against wait targets the same way. Any TTL must never kill an intentional long epic wait - target-revalidation, not wall-clock age, is the signal. Related stranding causes that leave runners orphaned: sase-1sh (staged monitor never adopted), sase-1si (dead phase worker leaves bead ownerless).

Discovered while verifying and planning the fix for the sase TUI/runner capacity-scan CPU runaway. That epic (bound the runner-slot capacity scan; GC duty cycle) deliberately only makes waiting cheap; runner lifecycle/exit semantics touch wait adoption and host completion and need their own planning.

## Lineage

```mermaid
flowchart TD
    n0["sase-1sk: Reap finished or abandoned run_agent_runner processes instead of letting them poll for days [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1sd.land][1] | Need the candidate report for epic sase-1sd follow-up triage | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1sd.land/README.md

<!-- sase:referenced-by:end -->
