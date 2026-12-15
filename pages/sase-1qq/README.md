# Bead: sase-1qq — Retire sase-core's unweighted running\_agent\_slot\_count and is\_runner\_slot\_occupying\_record

[Bead Pages](../README.md) / sase-1qq

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1om.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1om.land.md) · **Size:** small
**Created:** 2026-11-01 15:19:47 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-1qp][1] | sase-1qq retires the unweighted occupancy predicates; moving sase agent list child visibility to snapshot accounting here removes the last Python is_runner_slot_occupying_record caller |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1qp/README.md

<!-- sase:links:end -->

## Description

Proposed by phase sase-1om.5 (PROPOSED FOLLOW-UP note #1) of epic sase-1om. The plan
told that phase to record it, not change it.

\## Proposal

Retire the unweighted Rust occupancy helpers `is_runner_slot_occupying_record` and
`running_agent_slot_count` in `crates/sase_core/src/agent_runtime.rs` of the linked
sase-core repo (`sase repo open sase-core`). At sase-core 16a3ed0 they have no non-test
callers. The weighted `runner_capacity` snapshot (claims, `occupied_lanes`, and per-record
`accounting`) now answers every occupancy question. The Python
`running_agent_slot_count` (src/sase/core/runner_slots/_admission.py) already delegates
to the Rust snapshot. Delete the Rust copies and their tests, or fold any unique
assertions into `runner_capacity/tests/`. Python's own `is_runner_slot_occupying_record`
is still used by `sase agent list` visibility; the related bug task about queued monitor
follow-ups moves that caller to snapshot accounting. Retire the Python predicate there,
or here once that lands.

\## Why out of scope

Epic sase-1om's list-holder-parity phase explicitly forbade changing these helpers. It
asked for a follow-up note instead, so the cleanup was never part of the epic's phases.

---

\## Feature proposal

Delete the unweighted Rust occupancy helpers in sase-core agent_runtime.rs (no non-test callers at sase-core 16a3ed0) now that the weighted runner_capacity snapshot and its per-record accounting answer every occupancy question; retire the Python is_runner_slot_occupying_record once sase agent list visibility moves to snapshot accounting.

Epic sase-1om's plan told phase sase-1om.5 to record this as a PROPOSED FOLLOW-UP and not change the helpers, so no epic phase owned it.

## Lineage

```mermaid
flowchart TD
    n0["sase-1qq: Retire sase-core's unweighted running_agent_slot_count and is_runner_slot_occupying_record [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1qt.land--4][1] | Refresh current backlog and epic ownership review | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1qt.land.md

<!-- sase:referenced-by:end -->
