# Bead: sase-yi — Eliminate artifact-link merge conflicts with immutable link events

[Bead Pages](../README.md) / sase-yi

**Status:** ✓ closed · **Resolution:** canceled · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.08o](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.08o.md) · **Assignee:** `sase-yi.land`
**Created:** 2026-09-08 12:36:45 EDT · **Closed:** 2026-09-08 13:59:04 EDT
**Plan:** [202609/artifact\_link\_event\_store.md](https://github.com/sase-org/sase--plans/blob/main/202609/artifact_link_event_store.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202609/artifact_link_event_store.md][1] | derived from the plan's `bead_id:` frontmatter field |

[1]: https://github.com/sase-org/sase--plans/blob/main/202609/artifact_link_event_store.md

<!-- sase:links:end -->

## Description

Automatic artifact-link writes never produce a merge conflict an agent must hand-resolve: link mutations become immutable, content-addressed events reduced deterministically in Rust core and published through the host-owned machine lane with durable retry, while a conservative semantic resolver auto-repairs legacy links/*.json conflicts during rollout.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [sase-yi.1](sase-yi.1.md) | Semantic resolver for link-index conflicts | ✓ closed | large | 2026-09-08 | 0 | 0 |
| [sase-yi.2](sase-yi.2.md) | Immutable link-event contract and reducer in Rust core | ✓ closed | large | 2026-09-08 | 0 | 0 |
| [sase-yi.3](sase-yi.3.md) | Durable operation identity in the link outbox | ✓ closed | medium | 2026-09-08 | 0 | 0 |
| [sase-yi.4](sase-yi.4.md) | Automatic link writes publish as events through the machine lane | ✓ closed | large | 2026-09-08 | 1 | 0 |
| [sase-yi.5](sase-yi.5.md) | Readers, projections, and maintenance consume reduced events | ✓ closed | large | 2026-09-08 | 0 | 0 |
| [sase-yi.6](sase-yi.6.md) | Fence, import legacy indexes, and cut over | ✓ closed | large | 2026-09-08 | 0 | 0 |
| [sase-yi.7](sase-yi.7.md) | Multi-clone acceptance suite and conflict-free guarantee | ✓ closed | medium | 2026-09-08 | 0 | 0 |

## Lineage

```mermaid
flowchart TD
    n0["sase-yi: Eliminate artifact-link merge conflicts with immutable link events [closed]"]
    n1["sase-yi.1: Semantic resolver for link-index conflicts [closed]"]
    n2["sase-yi.2: Immutable link-event contract and reducer in Rust core [closed]"]
    n3["sase-yi.3: Durable operation identity in the link outbox [closed]"]
    n4["sase-yi.4: Automatic link writes publish as events through the machine lane [closed]"]
    n5["sase-yi.5: Readers, projections, and maintenance consume reduced events [closed]"]
    n6["sase-yi.6: Fence, import legacy indexes, and cut over [closed]"]
    n7["sase-yi.7: Multi-clone acceptance suite and conflict-free guarantee [closed]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n0 --> n4
    n0 --> n5
    n0 --> n6
    n0 --> n7
    n1 -.-> n6
    n2 -.-> n3
    n2 -.-> n5
    n3 -.-> n4
    n3 -.-> n5
    n4 -.-> n6
    n5 -.-> n6
    n6 -.-> n7
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-yi.4](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-yi.4/README.md) | [sase-yi.4](sase-yi.4.md) | 0 |
| [bbugyi200.athena.sase-yi.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-yi.land/README.md) | [sase-yi](README.md) | 0 |
