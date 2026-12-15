# Bead: sase-zm — Command capacity reservations and fleet load meters

[Bead Pages](../README.md) / sase-zm

**Status:** ✓ closed · **Resolution:** superseded · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.0jh](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.0jh.md) · **Assignee:** `sase-zm.land`
**Created:** 2026-09-11 11:21:37 EDT · **Closed:** 2026-09-17 15:30:44 EDT
**Plan:** [202609/command\_capacity.md](https://github.com/sase-org/sase--plans/blob/main/202609/command_capacity.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202609/command_capacity.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 3 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--plans/blob/main/202609/command_capacity.md

<!-- sase:links:end -->

## Description

Account for expensive commands through reliable shared admission, require explicit machine capacities, and make every enabled machine's load clear in Agents.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [sase-zm.1](sase-zm.1.md) | Establish integration prerequisites and acceptance fixtures | ✓ closed | medium | 2026-09-11 | 1 | 0 |
| [sase-zm.10](sase-zm.10.md) | Govern recipes before setup and make bootstrap safe | ✓ closed | medium | 2026-09-11 | 1 | 0 |
| [sase-zm.11](sase-zm.11.md) | Publish cached capacity for each enabled machine | ✓ closed | medium | 2026-09-11 | 1 | 0 |
| [sase-zm.12](sase-zm.12.md) | Render accessible machine badges and load meters | ✓ closed | medium | 2026-09-11 | 1 | 0 |
| [sase-zm.13](sase-zm.13.md) | Replace static workload weights and synchronize guidance | ✓ closed | medium | 2026-09-11 | 1 | 0 |
| [sase-zm.14](sase-zm.14.md) | Validate and activate the coordinated fleet rollout | ✓ closed | medium | 2026-09-11 | 1 | 0 |
| [sase-zm.2](sase-zm.2.md) | Define command reservations and ownership in Rust | ✓ closed | medium | 2026-09-11 | 1 | 0 |
| [sase-zm.3](sase-zm.3.md) | Supervise command reservations and recover their lifetime | ✓ closed | medium | 2026-09-11 | 1 | 0 |
| [sase-zm.4](sase-zm.4.md) | Admit agents and tool requests through one fair queue | ✓ closed | medium | 2026-09-11 | 1 | 0 |
| [sase-zm.5](sase-zm.5.md) | Integrate queued tools and independent monitor weights | ✓ closed | medium | 2026-09-11 | 1 | 0 |
| [sase-zm.6](sase-zm.6.md) | Deliver the tool command and useful admission diagnostics | ✓ closed | medium | 2026-09-11 | 1 | 0 |
| [sase-zm.7](sase-zm.7.md) | Require persistent machine capacity during initialization | ✓ closed | medium | 2026-09-11 | 1 | 0 |
| [sase-zm.8](sase-zm.8.md) | Price command plans from real verification work | ✓ closed | medium | 2026-09-11 | 1 | 0 |
| [sase-zm.9](sase-zm.9.md) | Connect pytest concurrency to the shared capacity grant | ✓ closed | medium | 2026-09-11 | 1 | 0 |

## Lineage

```mermaid
flowchart TD
    n0["sase-zm: Command capacity reservations and fleet load meters [closed]"]
    n1["sase-zm.1: Establish integration prerequisites and acceptance fixtures [closed]"]
    n2["sase-zm.10: Govern recipes before setup and make bootstrap safe [closed]"]
    n3["sase-zm.11: Publish cached capacity for each enabled machine [closed]"]
    n4["sase-zm.12: Render accessible machine badges and load meters [closed]"]
    n5["sase-zm.13: Replace static workload weights and synchronize guidance [closed]"]
    n6["sase-zm.14: Validate and activate the coordinated fleet rollout [closed]"]
    n7["sase-zm.2: Define command reservations and ownership in Rust [closed]"]
    n8["sase-zm.3: Supervise command reservations and recover their lifetime [closed]"]
    n9["sase-zm.4: Admit agents and tool requests through one fair queue [closed]"]
    n10["sase-zm.5: Integrate queued tools and independent monitor weights [closed]"]
    n11["sase-zm.6: Deliver the tool command and useful admission diagnostics [closed]"]
    n12["sase-zm.7: Require persistent machine capacity during initialization [closed]"]
    n13["sase-zm.8: Price command plans from real verification work [closed]"]
    n14["sase-zm.9: Connect pytest concurrency to the shared capacity grant [closed]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n0 --> n4
    n0 --> n5
    n0 --> n6
    n0 --> n7
    n0 --> n8
    n0 --> n9
    n0 --> n10
    n0 --> n11
    n0 --> n12
    n0 --> n13
    n0 --> n14
    n1 -.-> n7
    n2 -.-> n5
    n2 -.-> n6
    n3 -.-> n4
    n4 -.-> n5
    n4 -.-> n6
    n5 -.-> n6
    n7 -.-> n8
    n7 -.-> n12
    n8 -.-> n3
    n8 -.-> n9
    n9 -.-> n10
    n10 -.-> n5
    n10 -.-> n11
    n11 -.-> n13
    n12 -.-> n3
    n12 -.-> n13
    n13 -.-> n14
    n14 -.-> n2
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-zm.1](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-zm.1/README.md) | [sase-zm.1](sase-zm.1.md) | 0 |
| [bbugyi200.athena.sase-zm.10](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-zm.10/README.md) | [sase-zm.10](sase-zm.10.md) | 0 |
| [bbugyi200.athena.sase-zm.11](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-zm.11/README.md) | [sase-zm.11](sase-zm.11.md) | 0 |
| [bbugyi200.athena.sase-zm.12](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-zm.12/README.md) | [sase-zm.12](sase-zm.12.md) | 0 |
| [bbugyi200.athena.sase-zm.13](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-zm.13/README.md) | [sase-zm.13](sase-zm.13.md) | 0 |
| [bbugyi200.athena.sase-zm.14](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-zm.14/README.md) | [sase-zm.14](sase-zm.14.md) | 0 |
| [bbugyi200.athena.sase-zm.2](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-zm.2/README.md) | [sase-zm.2](sase-zm.2.md) | 0 |
| [bbugyi200.athena.sase-zm.3](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-zm.3/README.md) | [sase-zm.3](sase-zm.3.md) | 0 |
| [bbugyi200.athena.sase-zm.4](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-zm.4/README.md) | [sase-zm.4](sase-zm.4.md) | 0 |
| [bbugyi200.athena.sase-zm.5](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-zm.5/README.md) | [sase-zm.5](sase-zm.5.md) | 0 |
| [bbugyi200.athena.sase-zm.6](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-zm.6/README.md) | [sase-zm.6](sase-zm.6.md) | 0 |
| [bbugyi200.athena.sase-zm.7](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-zm.7/README.md) | [sase-zm.7](sase-zm.7.md) | 0 |
| [bbugyi200.athena.sase-zm.8](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-zm.8/README.md) | [sase-zm.8](sase-zm.8.md) | 0 |
| [bbugyi200.athena.sase-zm.9](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-zm.9/README.md) | [sase-zm.9](sase-zm.9.md) | 0 |
| [bbugyi200.athena.sase-zm.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-zm.land/README.md) | [sase-zm](README.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:research.2s.final][1] | Verify status of epics cited as precedents/coordination points in Goals epic-split reports | 2 |
| read-by | [agent:research.q.cld][2] | Check prerequisite/status for E6-E8 re-evaluation | 1 |
| read-by | [agent:research.q.grk][3] | Check original capacity epic disposition and E7/E8 prerequisite epics | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.2s.final/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.q.cld/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.q.grk/README.md

<!-- sase:referenced-by:end -->
