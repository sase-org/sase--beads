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

_Plus 5 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--plans/blob/main/202612/bob_launch_status.md

<!-- sase:links:end -->

## Description

One approved request starts one worker, shows Queued during startup and Running once verified, and alerts only when launch remains uncertain.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [sase-20w.1](sase-20w.1.md) | Recognize live project workers and retain proof when retiring a grant | ✓ closed | medium | 2026-12-19 | 1 | 1 |
| [sase-20w.2](sase-20w.2.md) | Pin the core fixes and expose the active task launch to Bob | ✓ closed | medium | 2026-12-19 | 1 | 1 |
| [sase-20w.3](sase-20w.3.md) | Keep startup queued and reconcile stale Bob notes | ✓ closed | medium | 2026-12-19 | 1 | 3 |

## Lineage

```mermaid
flowchart TD
    n0["sase-20w: Keep Bob launch status accurate while a SASE worker starts [in_progress]"]
    n1["sase-20w.1: Recognize live project workers and retain proof when retiring a grant [closed]"]
    n2["sase-20w.2: Pin the core fixes and expose the active task launch to Bob [closed]"]
    n3["sase-20w.3: Keep startup queued and reconcile stale Bob notes [closed]"]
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
| [bbugyi200.athena.sase-20w.2](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-20w.2/README.md) | [sase-20w.2](sase-20w.2.md) | 1 |
| [bbugyi200.athena.sase-20w.3](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-20w.3.md) | [sase-20w.3](sase-20w.3.md) | 3 |
| [bbugyi200.athena.sase-20w.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-20w.land/README.md) | [sase-20w](README.md) | 0 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase-core | [`sase-core@2ac0322`](https://github.com/sase-org/sase-core/commit/2ac03224a280b24faae9147e308ba78b8a2cfde0) | fix(core): recognize live project workers and prove in-progress reservations | [sase-20w.1](sase-20w.1.md) | 2026-12-19 09:34:32 EST |
| sase | [`23e1983`](https://github.com/sase-org/sase/commit/23e1983f94240011f9f7c2a6012900ecd3a76cff) | feat(bead): ratchet sase-core, refine launch proofs, and add launch\_proc\_status | [sase-20w.2](sase-20w.2.md) | 2026-12-19 11:07:32 EST |
| sase | [`ea0dfb1`](https://github.com/sase-org/sase/commit/ea0dfb157f0c683f13da0273efc7f53ac60ef0d2) | feat(bob-launch): keep startup Queued via host proc status and repair stale notes | [sase-20w.3](sase-20w.3.md) | 2026-12-19 11:38:54 EST |
| sase-bob | [`sase-bob@81d382c`](https://github.com/bobs-org/sase-bob/commit/81d382c4fb210fb81bea5c696c1810b61aba9ed6) | feat(bob-launch): keep startup Queued via host proc status and repair stale notes | [sase-20w.3](sase-20w.3.md) | 2026-12-19 11:42:02 EST |
| sase-bob | [`sase-bob@6b452e7`](https://github.com/bobs-org/sase-bob/commit/6b452e7be68a9a40cc14a7b278cdd3b46a5d4210) | fix(bob-launch): harden startup reconciliation and add real-binding replay tests | [sase-20w.3](sase-20w.3.md) | 2026-12-19 12:21:12 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1yx.land][1] | Confirm status of active launch-status follow-up epic sase-20w before finalizing closing report | 3 |
| read-by | [agent:sase-20w.1][2] | Need parent epic JSON including DECISIONS and design file | 2 |
| read-by | [agent:sase-20w.2][3] | Need parent epic scope, decisions, and notes | 1 |
| read-by | [agent:sase-20w.3][4] | Need parent epic decisions for phase work | 2 |
| read-by | [agent:sase-21g.1][5] | reconcile sase-20w phases | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.land/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-20w.1/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-20w.2/README.md
[4]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-20w.3.md
[5]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-21g.1/README.md

<!-- sase:referenced-by:end -->
