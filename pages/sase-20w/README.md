# Bead: sase-20w — Keep Bob launch status accurate while a SASE worker starts

[Bead Pages](../README.md) / sase-20w

**Status:** ◐ in_progress · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1ok](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.1ok.md) · **Assignee:** `sase-20w.land`
**Created:** 2026-12-19 08:42:24 EST
**Plan:** [202612/bob\_launch\_status.md](https://github.com/sase-org/sase--plans/blob/main/202612/bob_launch_status.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/bob_launch_status.md][1] | derived from the plan's `bead_id:` frontmatter field |

[1]: https://github.com/sase-org/sase--plans/blob/main/202612/bob_launch_status.md

<!-- sase:links:end -->

## Description

One approved request starts one worker, shows Queued during startup and Running once verified, and alerts only when launch remains uncertain.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [sase-20w.1](sase-20w.1.md) | Recognize live project workers and retain proof when retiring a grant | ✓ closed | medium | 2026-12-19 | 1 | 1 |
| [sase-20w.2](sase-20w.2.md) | Pin the core fixes and expose the active task launch to Bob | ◐ in_progress | medium | 2026-12-19 | 1 | 0 |
| [sase-20w.3](sase-20w.3.md) | Keep startup queued and reconcile stale Bob notes | ◐ in_progress | medium | 2026-12-19 | 1 | 0 |

## Lineage

```mermaid
flowchart TD
    n0["sase-20w: Keep Bob launch status accurate while a SASE worker starts [in_progress]"]
    n1["sase-20w.1: Recognize live project workers and retain proof when retiring a grant [closed]"]
    n2["sase-20w.2: Pin the core fixes and expose the active task launch to Bob [in_progress]"]
    n3["sase-20w.3: Keep startup queued and reconcile stale Bob notes [in_progress]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n1 -.-> n2
    n2 -.-> n3
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-20w.1](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-20w.1/README.md) | [sase-20w.1](sase-20w.1.md) | 1 |
| [bbugyi200.athena.sase-20w.2](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-20w.2/README.md) | [sase-20w.2](sase-20w.2.md) | 0 |
| [bbugyi200.athena.sase-20w.3](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-20w.3/README.md) | [sase-20w.3](sase-20w.3.md) | 0 |
| [bbugyi200.athena.sase-20w.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-20w.land/README.md) | [sase-20w](README.md) | 0 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase-core | [`sase-core@2ac0322`](https://github.com/sase-org/sase-core/commit/2ac03224a280b24faae9147e308ba78b8a2cfde0) | fix(core): recognize live project workers and prove in-progress reservations | [sase-20w.1](sase-20w.1.md) | 2026-12-19 09:34:32 EST |
