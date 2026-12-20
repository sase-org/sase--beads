# Bead: sase-21s — Hardlinked Git mirror cache for on-demand repo opens

[Bead Pages](../README.md) / sase-21s

**Status:** ◐ in_progress · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.7e.plan](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.research.7e.plan.md) · **Assignee:** `sase-21s.land`
**Created:** 2026-12-20 16:16:48 EST
**Plan:** [202612/git\_mirror\_cache.md](https://github.com/sase-org/sase--plans/blob/main/202612/git_mirror_cache.md)

## Description

New on-demand opens never write below a host free-space floor. gh: and research opens materialize as standalone clones that hardlink one per-host bare mirror's packs, and the mirror can be evicted at any time. A matched Apollo measurement decides whether the cache stays on there.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [sase-21s.1](sase-21s.1.md) | Settle the superseded and stale beads | ◐ in_progress | xsmall | 2026-12-20 | 0 | 0 |
| [sase-21s.2](sase-21s.2.md) | Mirror key and eviction policy in sase-core | ◐ in_progress | medium | 2026-12-20 | 0 | 0 |
| [sase-21s.3](sase-21s.3.md) | Free-space floor and safe reuse in SASE | ◐ in_progress | medium | 2026-12-20 | 0 | 0 |
| [sase-21s.4](sase-21s.4.md) | Bare mirror cache for gh opens | ◐ in_progress | medium | 2026-12-20 | 0 | 0 |
| [sase-21s.5](sase-21s.5.md) | Research sidecar from the mirror | ◐ in_progress | medium | 2026-12-20 | 0 | 0 |
| [sase-21s.6](sase-21s.6.md) | Mirror accounting, eviction and default-on | ◐ in_progress | medium | 2026-12-20 | 0 | 0 |
| [sase-21s.7](sase-21s.7.md) | Machine floor on Apollo | ◐ in_progress | small | 2026-12-20 | 0 | 0 |
| [sase-21s.8](sase-21s.8.md) | Matched fan-out on Apollo | ◐ in_progress | medium | 2026-12-20 | 0 | 0 |

## Lineage

```mermaid
flowchart TD
    n0["sase-21s: Hardlinked Git mirror cache for on-demand repo opens [in_progress]"]
    n1["sase-21s.1: Settle the superseded and stale beads [in_progress]"]
    n2["sase-21s.2: Mirror key and eviction policy in sase-core [in_progress]"]
    n3["sase-21s.3: Free-space floor and safe reuse in SASE [in_progress]"]
    n4["sase-21s.4: Bare mirror cache for gh opens [in_progress]"]
    n5["sase-21s.5: Research sidecar from the mirror [in_progress]"]
    n6["sase-21s.6: Mirror accounting, eviction and default-on [in_progress]"]
    n7["sase-21s.7: Machine floor on Apollo [in_progress]"]
    n8["sase-21s.8: Matched fan-out on Apollo [in_progress]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n0 --> n4
    n0 --> n5
    n0 --> n6
    n0 --> n7
    n0 --> n8
    n1 -.-> n3
    n2 -.-> n4
    n3 -.-> n4
    n3 -.-> n7
    n4 -.-> n5
    n4 -.-> n6
    n5 -.-> n8
    n6 -.-> n8
    n7 -.-> n8
```
