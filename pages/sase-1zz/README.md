# Bead: sase-1zz — Fix release train, steward, and CI blockers and publish the next sase release to PyPI

[Bead Pages](../README.md) / sase-1zz

**Status:** ◐ in_progress · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1o2](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.1o2.md) · **Assignee:** `sase-1zz.land`
**Created:** 2026-12-17 16:41:34 EST
**Plan:** [202612/publish\_next\_sase\_release.md](https://github.com/sase-org/sase--plans/blob/main/202612/publish_next_sase_release.md)

## Description

Every blocking Master Gate and Full CI / qualification failure is fixed, the five release-train and steward defects across sase and sase-core are repaired, the burned v0.19.0 draft is abandoned by the live steward, sase-core publishes a complete release covering sase's pinned revision, release PR #327 (0.19.1) passes a full release.yml rehearsal and merges, the live steward train publishes and confirms the release on PyPI, and the published artifacts are independently verified and archived.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [sase-1zz.1](sase-1zz.1.md) | Abandon unrecoverable sealed candidates in sase-core's release steward policy | ◐ in_progress | medium | 2026-12-17 | 0 | 0 |
| [sase-1zz.2](sase-1zz.2.md) | Fix deterministic Master Gate and recurring Full CI / qualification failures | ◐ in_progress | medium | 2026-12-17 | 0 | 0 |
| [sase-1zz.3](sase-1zz.3.md) | Repair release.yml, steward draft/merge-commit handling, and bump sase-core pin | ◐ in_progress | medium | 2026-12-17 | 0 | 0 |
| [sase-1zz.4](sase-1zz.4.md) | Publish sase-core, abandon burned v0.19.0, refresh PR | ◐ in_progress | medium | 2026-12-17 | 0 | 0 |
| [sase-1zz.5](sase-1zz.5.md) | Merge release PR, publish through the steward train, and verify sase on PyPI | ◐ in_progress | medium | 2026-12-17 | 0 | 0 |

## Lineage

```mermaid
flowchart TD
    n0["sase-1zz: Fix release train, steward, and CI blockers and publish the next sase release to PyPI [in_progress]"]
    n1["sase-1zz.1: Abandon unrecoverable sealed candidates in sase-core's release steward policy [in_progress]"]
    n2["sase-1zz.2: Fix deterministic Master Gate and recurring Full CI / qualification failures [in_progress]"]
    n3["sase-1zz.3: Repair release.yml, steward draft/merge-commit handling, and bump sase-core pin [in_progress]"]
    n4["sase-1zz.4: Publish sase-core, abandon burned v0.19.0, refresh PR [in_progress]"]
    n5["sase-1zz.5: Merge release PR, publish through the steward train, and verify sase on PyPI [in_progress]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n0 --> n4
    n0 --> n5
    n1 -.-> n3
    n2 -.-> n4
    n3 -.-> n4
    n4 -.-> n5
```
