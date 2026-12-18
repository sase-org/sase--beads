# Bead: sase-205 — Restore research swarm agent pages in the agents sidecar

[Bead Pages](../README.md) / sase-205

**Status:** ◐ in_progress · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1o9](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.1o9.md) · **Assignee:** `sase-205.land`
**Created:** 2026-12-18 08:55:40 EST
**Plan:** [202612/fix\_research\_agent\_pages.md](https://github.com/sase-org/sase--plans/blob/main/202612/fix_research_agent_pages.md)

## Description

Research swarm agent pages publish reliably into per-swarm shards without exceeding snapshot size limits, foreign snapshot format errors cannot retire unrelated local outbox rows, legacy monolithic research hoods split losslessly and atomically, and full sync publishes eligible queued linked-scope research swarms.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [sase-205.1](sase-205.1.md) | Snapshot size guards, repository error scoping, and atomic deletions | ◐ in_progress | medium | 2026-12-18 | 0 | 0 |
| [sase-205.2](sase-205.2.md) | Per-swarm research sharding, legacy split migration, and linked-scope sync | ◐ in_progress | medium | 2026-12-18 | 0 | 0 |

## Lineage

```mermaid
flowchart TD
    n0["sase-205: Restore research swarm agent pages in the agents sidecar [in_progress]"]
    n1["sase-205.1: Snapshot size guards, repository error scoping, and atomic deletions [in_progress]"]
    n2["sase-205.2: Per-swarm research sharding, legacy split migration, and linked-scope sync [in_progress]"]
    n0 --> n1
    n0 --> n2
    n1 -.-> n2
```
