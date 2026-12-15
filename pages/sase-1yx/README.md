# Bead: sase-1yx — Bob → SASE agent loop · epics 2–5

[Bead Pages](../README.md) / sase-1yx

**Status:** ◐ in_progress · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1n5](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.1n5.md) · **Assignee:** `sase-1yx.land`
**Created:** 2026-12-15 15:40:19 EST
**Plan:** [202612/bob\_loop\_umbrella.md](https://github.com/sase-org/sase--plans/blob/main/202612/bob_loop_umbrella.md)

## Description

#agent on an open Bob task yields one named SASE worker and a truthful 20-second review; each loop epic is built unattended and goes live only through its own rollout gate

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [sase-1yx.1](sase-1yx.1.md) | Prep · supersede the dev hop-3 planner and give this epic one Bob chip | ✓ closed | small | 2026-12-15 | 0 | 0 |
| [sase-1yx.10](sase-1yx.10.md) | Epic 5 · delight, answer from the card, status counts, goals | ◐ in_progress | xlarge | 2026-12-15 | 0 | 0 |
| [sase-1yx.11](sase-1yx.11.md) | Go live · epic 5 delight | ◐ in_progress | small | 2026-12-15 | 0 | 0 |
| [sase-1yx.2](sase-1yx.2.md) | Rails · survive reboots and failed gates for a multi-week run | ◐ in_progress | large | 2026-12-15 | 0 | 0 |
| [sase-1yx.3](sase-1yx.3.md) | Pilot · identity live on every host, stuck agent notes settled | ◐ in_progress | medium | 2026-12-15 | 0 | 0 |
| [sase-1yx.4](sase-1yx.4.md) | Epic 2 · #agent dispatch: one tag becomes one named, gated worker | ◐ in_progress | xlarge | 2026-12-15 | 0 | 0 |
| [sase-1yx.5](sase-1yx.5.md) | Go live · epic 2 dispatch on athena | ◐ in_progress | medium | 2026-12-15 | 0 | 0 |
| [sase-1yx.6](sase-1yx.6.md) | Epic 3 · enforcement, approved launch, honest review, Agent Card actions | ◐ in_progress | xlarge | 2026-12-15 | 0 | 0 |
| [sase-1yx.7](sase-1yx.7.md) | Go live · epic 3 approved launch and the Agent Card | ◐ in_progress | medium | 2026-12-15 | 0 | 0 |
| [sase-1yx.8](sase-1yx.8.md) | Epic 4 · real mix, plan and research delegation, Delegate, Agents dash | ◐ in_progress | xlarge | 2026-12-15 | 0 | 0 |
| [sase-1yx.9](sase-1yx.9.md) | Go live · epic 4 plan and research modes | ◐ in_progress | small | 2026-12-15 | 0 | 0 |

## Lineage

```mermaid
flowchart TD
    n0["sase-1yx: Bob → SASE agent loop · epics 2–5 [in_progress]"]
    n1["sase-1yx.1: Prep · supersede the dev hop-3 planner and give this epic one Bob chip [closed]"]
    n2["sase-1yx.10: Epic 5 · delight, answer from the card, status counts, goals [in_progress]"]
    n3["sase-1yx.11: Go live · epic 5 delight [in_progress]"]
    n4["sase-1yx.2: Rails · survive reboots and failed gates for a multi-week run [in_progress]"]
    n5["sase-1yx.3: Pilot · identity live on every host, stuck agent notes settled [in_progress]"]
    n6["sase-1yx.4: Epic 2 · #agent dispatch: one tag becomes one named, gated worker [in_progress]"]
    n7["sase-1yx.5: Go live · epic 2 dispatch on athena [in_progress]"]
    n8["sase-1yx.6: Epic 3 · enforcement, approved launch, honest review, Agent Card actions [in_progress]"]
    n9["sase-1yx.7: Go live · epic 3 approved launch and the Agent Card [in_progress]"]
    n10["sase-1yx.8: Epic 4 · real mix, plan and research delegation, Delegate, Agents dash [in_progress]"]
    n11["sase-1yx.9: Go live · epic 4 plan and research modes [in_progress]"]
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
    n1 -.-> n6
    n2 -.-> n3
    n4 -.-> n8
    n5 -.-> n7
    n6 -.-> n7
    n6 -.-> n8
    n7 -.-> n9
    n8 -.-> n9
    n8 -.-> n10
    n9 -.-> n11
    n10 -.-> n2
    n10 -.-> n11
    n11 -.-> n3
```
