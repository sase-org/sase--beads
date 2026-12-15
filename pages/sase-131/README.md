# Bead: sase-131 — Fix artifact\_link\_backfill hourly 300s SIGKILL

[Bead Pages](../README.md) / sase-131

**Status:** ✓ closed · **Resolution:** superseded · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.0n5](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.0n5.md) · **Assignee:** `sase-131.land`
**Created:** 2026-09-18 14:40:53 EDT · **Closed:** 2026-09-18 14:43:59 EDT
**Plan:** [202609/artifact\_link\_backfill\_timeout.md](https://github.com/sase-org/sase--plans/blob/main/202609/artifact_link_backfill_timeout.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202609/artifact_link_backfill_timeout.md][1] | derived from the plan's `bead_id:` frontmatter field |

[1]: https://github.com/sase-org/sase--plans/blob/main/202609/artifact_link_backfill_timeout.md

<!-- sase:links:end -->

## Description

The hourly artifact_link_backfill chop finishes every project inside its 240s budget, bead endpoint projection costs one store open per pass instead of one per endpoint, deadline expiry defers publication work cleanly instead of dying by SIGKILL, and the artifact-link outbox stops accumulating identical duplicate events.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [sase-131.1](sase-131.1.md) | Batched bead endpoint projection in sase-core | ✓ closed | medium | 2026-09-18 | 0 | 0 |
| [sase-131.2](sase-131.2.md) | One batched Rust call per apply pass | ✓ closed | medium | 2026-09-18 | 1 | 0 |
| [sase-131.3](sase-131.3.md) | Chop budget reaches every publication step | ✓ closed | medium | 2026-09-18 | 1 | 0 |
| [sase-131.4](sase-131.4.md) | Stop the duplicate and fairness amplification | ✓ closed | small | 2026-09-18 | 0 | 0 |
| [sase-131.5](sase-131.5.md) | Prove the hourly job converges on real state | ✓ closed | small | 2026-09-18 | 1 | 0 |

## Lineage

```mermaid
flowchart TD
    n0["sase-131: Fix artifact_link_backfill hourly 300s SIGKILL [closed]"]
    n1["sase-131.1: Batched bead endpoint projection in sase-core [closed]"]
    n2["sase-131.2: One batched Rust call per apply pass [closed]"]
    n3["sase-131.3: Chop budget reaches every publication step [closed]"]
    n4["sase-131.4: Stop the duplicate and fairness amplification [closed]"]
    n5["sase-131.5: Prove the hourly job converges on real state [closed]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n0 --> n4
    n0 --> n5
    n1 -.-> n2
    n2 -.-> n3
    n2 -.-> n5
    n3 -.-> n5
    n4 -.-> n5
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-131.2](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-131.2/README.md) | [sase-131.2](sase-131.2.md) | 0 |
| [bbugyi200.athena.sase-131.3](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-131.3/README.md) | [sase-131.3](sase-131.3.md) | 0 |
| [bbugyi200.athena.sase-131.5](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-131.5/README.md) | [sase-131.5](sase-131.5.md) | 0 |
| [bbugyi200.athena.sase-131.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-131.land/README.md) | [sase-131](README.md) | 0 |
