# Bead: sase-205 — Restore research swarm agent pages in the agents sidecar

[Bead Pages](../README.md) / sase-205

**Status:** ◐ in_progress · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1o9](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.1o9.md) · **Assignee:** `sase-205.land`
**Created:** 2026-12-18 08:55:40 EST
**Plan:** [202612/fix\_research\_agent\_pages.md](https://github.com/sase-org/sase--plans/blob/main/202612/fix_research_agent_pages.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/fix_research_agent_pages.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--plans/blob/main/202612/fix_research_agent_pages.md

<!-- sase:links:end -->

## Description

Research swarm agent pages publish reliably into per-swarm shards without exceeding snapshot size limits, foreign snapshot format errors cannot retire unrelated local outbox rows, legacy monolithic research hoods split losslessly and atomically, and full sync publishes eligible queued linked-scope research swarms.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [sase-205.1](sase-205.1.md) | Snapshot size guards, repository error scoping, and atomic deletions | ✓ closed | medium | 2026-12-18 | 1 | 1 |
| [sase-205.2](sase-205.2.md) | Per-swarm research sharding, legacy split migration, and linked-scope sync | ✓ closed | medium | 2026-12-18 | 1 | 1 |

## Lineage

```mermaid
flowchart TD
    n0["sase-205: Restore research swarm agent pages in the agents sidecar [in_progress]"]
    n1["sase-205.1: Snapshot size guards, repository error scoping, and atomic deletions [closed]"]
    n2["sase-205.2: Per-swarm research sharding, legacy split migration, and linked-scope sync [closed]"]
    n0 --> n1
    n0 --> n2
    n1 -.-> n2
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-205.1](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-205.1/README.md) | [sase-205.1](sase-205.1.md) | 1 |
| [bbugyi200.athena.sase-205.2](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-205.2/README.md) | [sase-205.2](sase-205.2.md) | 1 |
| [bbugyi200.athena.sase-205.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-205.land/README.md) | [sase-205](README.md) | 0 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`a3d2274`](https://github.com/sase-org/sase/commit/a3d227422b0d58e09d20f7398ceba7f1797f4593) | fix(agents\_sync): add snapshot size guards, repo error scoping, and atomic deletions | [sase-205.1](sase-205.1.md) | 2026-12-18 10:22:21 EST |
| sase | [`685afa3`](https://github.com/sase-org/sase/commit/685afa31c6dd0caceaf9a4099f31673dfdf197b3) | feat(agents-sync): shard research publications by swarm | [sase-205.2](sase-205.2.md) | 2026-12-18 13:07:33 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-205.1][1] | Need epic DECISIONS and context for sase-205.1 | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-205.1/README.md

<!-- sase:referenced-by:end -->
