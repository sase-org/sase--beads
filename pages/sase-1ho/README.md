# Bead: sase-1ho — Cut post-wait admission latency from the ~11 s capacity-only runner-slot scan under the host-wide lock

[Bead Pages](../README.md) / sase-1ho

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1hf.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1hf.land/README.md) · **Size:** large
**Created:** 2026-10-07 21:39:13 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-1hf][1] | Proposed by the sase-1hf wait-lane repair epic (sase-1hf.5 PROPOSED FOLLOW-UP note #1); see its plan and telemetry keys |
| related | [bead:sase-zd][2] | sase-zd narrowed the capacity_only runner-slot scan; this task targets the remaining admission latency |

_Plus 4 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1hf/README.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-zd/README.md

<!-- sase:links:end -->

## Description

\## Feature proposal

Investigate and cut the post-release admission latency the research report flagged as a parallel track. After a wait releases, the runner waits for a runner slot through a capacity-only artifact scan under the host-wide slot lock (~11 s measured during research). sase-1hf added `admission_latency_s` (run_started_at − wait_completed_at) and `runner_slot_wait_s` (run_started_at − entry into `wait_for_runner_slot`) to agent_meta.json to quantify it.

1. After deploy, tally both keys over a representative window.
2. If the slot scan dominates, make the capacity check incremental or index-backed, or shrink the critical section under the host-wide lock (`src/sase/axe/run_agent_wait_slots.py`, `run_agent_wait_slot_candidate.py`, `_admit_and_launch` in `run_agent_runner.py`).

Related: sase-zd (closed) narrowed the capacity_only scan.

Proposed by phase bead sase-1hf.5 (lane-split) in PROPOSED FOLLOW-UP note #1, item 6. Filed by the sase-1hf land agent.


sase-1hf covered the wait-release lane only. Admission after release is a separate path (runner-slot capacity under the host-wide lock), and the research report scoped it as a parallel track.

## Lineage

```mermaid
flowchart TD
    n0["sase-1ho: Cut post-wait admission latency from the ~11 s capacity-only runner-slot scan under the host-wide lock [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:research.4a.cdx][1] | Compare data-integrity and systemic throughput alternatives against the priority shortlist | 1 |
| read-by | [agent:sase-1hf.land][2] | Verify which related links were recorded after a timed-out link batch | 1 |
| read-by | [agent:sase-1oi.2][3] | Verify prior clean-base evidence and whether an existing task tracks the capacity scan failures | 1 |
| read-by | [agent:sase-1ok.2][4] | Determine whether this existing capacity scan bead tracks the clean-base test failures | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.4a.cdx/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1hf.land/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1oi.2/README.md
[4]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1ok.2/README.md

<!-- sase:referenced-by:end -->
