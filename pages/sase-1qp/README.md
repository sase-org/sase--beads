# Bead: sase-1qp — sase agent list hides live monitor follow-ups queued for runner capacity

[Bead Pages](../README.md) / sase-1qp

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1om.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1om.land.md) · **Size:** medium
**Created:** 2026-11-01 15:19:33 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-1om][1] | Discovered and routed during epic sase-1om; list-holder-parity (sase-1om.5) already sources holders from Rust accounting |
| related | [bead:sase-1qq][2] | sase-1qq retires the unweighted occupancy predicates; moving sase agent list child visibility to snapshot accounting here removes the last Python is_runner_slot_occupying_record caller |

_Plus 3 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1om/README.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1qq/README.md

<!-- sase:links:end -->

## Description

Proposed by agent 14t in DISCOVERED ISSUE note #2 on epic sase-1om (routed there as a
possible owner). Landing agent sase-1om.land confirmed the code path is unchanged on
master a19243cdf6 and that the gap predates the epic (queued branch from 9c167a595b9,
2026-09-06), so it is filed as a standalone bug rather than epic work.

\## Symptom

`sase agent list -j` omits a live monitor follow-up turn that is queued for runner
capacity, while `sase agent load` and the TUI capacity inspector (both fed by the Rust
capacity snapshot) list it as a waiter. Repro from 2026-10-27 11:35 EDT on athena:
sase-1ox.1--1 (artifacts ace-run/202610/27/20261027112244, pid alive, waiting.json
slot_requested_at set, agent_session_role=root, parent_timestamp=20261027105002,
launched by monitor te34f57zb1av as monitor_followup_agent) was waiter #1 of 3 in the
authoritative report but absent from `sase agent list -j`.

\## Root cause

`is_visible_runner_slot_child` (src/sase/agent/_running_listing_running.py) shows a
non-root record when it is occupying, or when it is queued AND
`is_runner_slot_user_agent_record(record)` is true. That admission predicate
(src/sase/core/runner_slots/_admission_predicates.py) returns False for every
non-parallel record with `parent_timestamp`, and its docstring still claims monitor
follow-ups ride the session slot and never wait. The Rust snapshot disagrees: after the
monitor releases the slot, the follow-up waits and is in `waiters`.

\## Suggested fix

`running_from_snapshot` already computes `runner_capacity_snapshot` (in
`_holding_artifact_dirs`). Derive non-root visibility from that snapshot instead of the
Python predicates: show a child row when its accounting state is `holding`,
`riding_claim`, or `waiting`. Then the listing's queued rows equal the report's waiters,
as sase-1om.5 already did for holders. Correct the stale docstring of
`is_runner_slot_user_agent_record`. Keep the TUI and CLI behavior for roots unchanged.
Add a regression test with a queued monitor follow-up record (non-parallel child,
`parent_timestamp`, live pid, `waiting.slot_requested_at`) asserting the list row
exists and matches the snapshot's waiters.

---

\## Bug

- **Location:** `src/sase/agent/_running_listing_running.py:is_visible_runner_slot_child (queued branch gated by src/sase/core/runner_slots/_admission_predicates.py:is_runner_slot_user_agent_record)`

Build a scan with a live non-parallel monitor follow-up record (parent_timestamp set, waiting.json slot_requested_at set, its monitor already released the slot); runner_capacity_snapshot lists it in waiters, but sase.agent.running_listing.running_from_snapshot omits it, so sase agent list -j hides it while sase agent load shows it queued.

Agents waiting on capacity vanish from sase agent list and its integrations, which then disagree with sase agent load and the TUI capacity inspector.

## Lineage

```mermaid
flowchart TD
    n0["sase-1qp: sase agent list hides live monitor follow-ups queued for runner capacity [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:research.4a.mus][1] | research next-7 ranking: candidate detail | 1 |
| read-by | [agent:research.6j.mus][2] | Review task beads for real bugs for epic ranking | 1 |
| read-by | [agent:sase-1qt.land--4][3] | Refresh current backlog and epic ownership review | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.4a.mus/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.6j.mus/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1qt.land.md

<!-- sase:referenced-by:end -->
