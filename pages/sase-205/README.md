# Bead: sase-205 — Restore research swarm agent pages in the agents sidecar

[Bead Pages](../README.md) / sase-205

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1o9](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.1o9.md) · **Assignee:** `sase-205.land`
**Created:** 2026-12-18 08:55:40 EST · **Closed:** 2026-12-18 18:32:37 EST
**Plan:** [202612/fix\_research\_agent\_pages.md](https://github.com/sase-org/sase--plans/blob/main/202612/fix_research_agent_pages.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/fix_research_agent_pages.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 3 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--plans/blob/main/202612/fix_research_agent_pages.md

<!-- sase:links:end -->

## Description

Research swarm agent pages publish reliably into per-swarm shards without exceeding snapshot size limits, foreign snapshot format errors cannot retire unrelated local outbox rows, legacy monolithic research hoods split losslessly and atomically, and full sync publishes eligible queued linked-scope research swarms.

## Notes

[2026-12-18T18:34:43Z · sase-205.land] LANDING REVIEW at a99006db9e (master and origin/master). Both children are closed done, with commits a3d227422b (sase-205.1) and 685afa31c6 (sase-205.2). Reviewed all six child notes. No NO COMMIT entries, prior parent notes, parent_bead, reviewer choices or epic-symbol exemptions. Reviewed the approved plan, source, tests and docs. Publication remains v2 and publish-only, using the Rust identity, relationship and completion policies. No live sync or installation. Post-start commits cb4234bd8e and a99006db9e address plan models, 3bc853335b concerns monitor caller identity, and 93822a2202 handles usage stats and its core pin. None add a publication consumer or conflicting storage policy. 94 focused guard, rollback, validation, targeted, reconciliation, routing, inventory, replay and retry tests passed. The docs contract passed with three unrelated budget warnings. No primary integration edits required.

[2026-12-18T18:34:53Z · sase-205.land] LANDING BLOCKED on work within this epic. Additional synthetic probes on a99006db9e found that a timeout directly after unlink leaves the snapshot missing, referenced-file timeouts become format errors, and an over-budget migration throws a hood error that can retire innocent rows. A manifest omitting an on-disk research root still allowed a new child. A valid padded 4,196,040-byte root split into two shards and the second apply was a no-op, but the retired root stayed in the shared cache and a refreshed timestamp-only parent link disappeared. Replay into an empty destination dropped the only session commit and an external wait. A missing request first in a batch hid a later stale revision in the same shard. Required real migration, mixed-layout replay, Git rejection and linked-scope acceptance cases remain uncovered. Keep this plan in progress for the proposed child epic. Its landing must recheck these findings and remaining parent acceptance, all descendants and subsequent drift before normal close.

[2026-12-18T18:35:10Z · sase-205.land] FOLLOW-UP TRIAGE for all four proposal notes (five distinct issues). From sase-205.1 check 3df551025b7a87e3d144217d5ff40ee8, #1 GIT_EDITOR=false rebase failures corroborated with +1 on sase-200, #2 the loaded admission timeout added as evidence on sase-1vw (the run already names this possible owner, so no extra vote), #3 the Codex probe scratch directory corroborated with +1 on sase-15x, including the shared managed-root nuance. No duplicate tasks. From sase-205.2 #1, the nine missing staged ToolRun IDs were reproduced with SASE_TOOL_BYPASS, while the same 40 tests passed without it. Created small CI task sase-20c and marked it ready. Declined a +1 on sase-1bi because that defect reads an existing ID via agent scan and these tests fail at reservation. The separate plan JSON assertion at tests/test_plan_validate.py:733 reproduced in isolation and was recorded as a DISCOVERED ISSUE on active legend epic sase-208 (schema from sase-208.1, Python adoption in sase-208.3). No new task for that or +1 on sase-1k5, which fixed a different decisions field. All five are independent of the research publisher.

[2026-12-18T23:32:37Z · sase-205.3.land--code] All descendants closed done (sase-205.1, sase-205.2, sase-205.3); all landing blockers from note #2 resolved across sase-205.3.1/.2/.3 and the 4 History-phase closeout fixes; follow-ups triaged on sase-205 note #3 and sase-205.3 note #1; 0 epic-symbol entries for sase-205 or sase-205.3; no post-child drift on master (18e8ebf25c) conflicts with agents_sync; sase tool run check aa7b70c65639d6c31124c3ecb32f9068 reported no_new_failures.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [sase-205.1](sase-205.1.md) | Snapshot size guards, repository error scoping, and atomic deletions | ✓ closed | medium | 2026-12-18 | 1 | 1 |
| [sase-205.2](sase-205.2.md) | Per-swarm research sharding, legacy split migration, and linked-scope sync | ✓ closed | medium | 2026-12-18 | 1 | 1 |

## Lineage

```mermaid
flowchart TD
    n0["sase-205: Restore research swarm agent pages in the agents sidecar [closed]"]
    n1["sase-205.1: Snapshot size guards, repository error scoping, and atomic deletions [closed]"]
    n2["sase-205.2: Per-swarm research sharding, legacy split migration, and linked-scope sync [closed]"]
    n3["sase-205.3: Finish safe research publication migration and replay [closed]"]
    n4["sase-205.3.1: Protect the migration transaction and isolate shared failures [closed]"]
    n5["sase-205.3.2: Preserve relationships and session history through refresh and stale replay [closed]"]
    n6["sase-205.3.3: Fix per-request legacy lookup and prove linked recovery end to end [closed]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n3 --> n4
    n3 --> n5
    n3 --> n6
    n1 -.-> n2
    n4 -.-> n6
    n5 -.-> n6
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-205.1](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-205.1/README.md) | [sase-205.1](sase-205.1.md) | 1 |
| [bbugyi200.athena.sase-205.2](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-205.2/README.md) | [sase-205.2](sase-205.2.md) | 1 |
| [bbugyi200.athena.sase-205.3.1](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-205.3.1/README.md) | [sase-205.3.1](sase-205.3.1.md) | 1 |
| [bbugyi200.athena.sase-205.3.2](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-205.3.2.md) | [sase-205.3.2](sase-205.3.2.md) | 1 |
| [bbugyi200.athena.sase-205.3.3](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-205.3.3/README.md) | [sase-205.3.3](sase-205.3.3.md) | 1 |
| [bbugyi200.athena.sase-205.3.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-205.3.land.md) | [sase-205.3](sase-205.3.md) | 2 |
| [bbugyi200.athena.sase-205.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-205.land.md) | [sase-205](README.md) | 0 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`a3d2274`](https://github.com/sase-org/sase/commit/a3d227422b0d58e09d20f7398ceba7f1797f4593) | fix(agents\_sync): add snapshot size guards, repo error scoping, and atomic deletions | [sase-205.1](sase-205.1.md) | 2026-12-18 10:22:21 EST |
| sase | [`685afa3`](https://github.com/sase-org/sase/commit/685afa31c6dd0caceaf9a4099f31673dfdf197b3) | feat(agents-sync): shard research publications by swarm | [sase-205.2](sase-205.2.md) | 2026-12-18 13:07:33 EST |
| sase | [`7be3405`](https://github.com/sase-org/sase/commit/7be3405f29807b49bec49a0247b4c21699bfbac6) | fix(agents-sync): preserve relationships and session history through replay recovery | [sase-205.3.2](sase-205.3.2.md) | 2026-12-18 15:14:38 EST |
| sase | [`e81cb45`](https://github.com/sase-org/sase/commit/e81cb45c27f5723abb338a148e6eab6f3506bc88) | fix(agents-sync): harden research migration rollback and retries | [sase-205.3.1](sase-205.3.1.md) | 2026-12-18 16:18:26 EST |
| sase | [`b1080e1`](https://github.com/sase-org/sase/commit/b1080e1bd6ce44d2eadae7796c2ded378d630b9a) | fix(agents-sync): make legacy lookup order-independent and verify linked recovery | [sase-205.3.3](sase-205.3.3.md) | 2026-12-18 17:45:11 EST |
| sase | [`c485956`](https://github.com/sase-org/sase/commit/c48595640e3353ac2cae101f2aaf8bf54c97ddd0) | fix(agents-sync): fix research replay relationship retention and layout guards | [sase-205.3](sase-205.3.md) | 2026-12-18 18:36:48 EST |
| sase--plans | [`sase--plans@4d4e804`](https://github.com/sase-org/sase--plans/commit/4d4e8047fdd7db37ebab333038400a18b8b0a7c8) | docs(plans): mark sase-205.3 and sase-205 plans done | [sase-205.3](sase-205.3.md) | 2026-12-18 18:38:17 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-205.1][1] | Need epic DECISIONS and context for sase-205.1 | 1 |
| read-by | [agent:sase-205.2][2] | Need the epic decisions and phase notes before implementing the assigned phase | 1 |
| read-by | [agent:sase-205.3.3][3] | Check root epic notes and decisions | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-205.1/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-205.2/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-205.3.3/README.md

<!-- sase:referenced-by:end -->
