# Bead: sase-7j — Complete the agent tribe terminology migration

[Bead Pages](../README.md) / sase-7j

**Status:** ✓ closed · **Resolution:** (unrecorded) · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bryanbugyi34@gmail.com`
**Created:** 2026-07-19 13:59:13 EDT · **Closed:** 2026-07-19 18:09:38 EDT
**Plan:** [202607/agent\_tribe\_terminology.md](https://github.com/sase-org/sase--plans/blob/main/202607/agent_tribe_terminology.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202607/agent_tribe_terminology.md][1] | derived from the plan's `bead_id:` frontmatter field |

[1]: https://github.com/sase-org/sase--plans/blob/main/202607/agent_tribe_terminology.md

<!-- sase:links:end -->

## Description

Agent tribes are named "tribe" throughout current source, APIs, persisted output, Rust/Python wire contracts, ACE, tests, and documentation, while existing tag-shaped tribe state remains safely readable at explicit legacy migration boundaries and unrelated tag concepts remain unchanged.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [sase-7j.1](sase-7j.1.md) | Canonical tribe persistence and wire contracts | ✓ closed | small | 2026-07-19 | 1 | 2 |
| [sase-7j.2](sase-7j.2.md) | Runtime and integration cutover | ✓ closed | small | 2026-07-19 | 1 | 1 |
| [sase-7j.3](sase-7j.3.md) | ACE tribe surfaces and behavior | ✓ closed | small | 2026-07-19 | 0 | 0 |
| [sase-7j.4](sase-7j.4.md) | Documentation, compatibility audit, and release validation | ✓ closed | small | 2026-07-19 | 1 | 1 |

## Lineage

```mermaid
flowchart TD
    n0["sase-7j: Complete the agent tribe terminology migration [closed]"]
    n1["sase-7j.1: Canonical tribe persistence and wire contracts [closed]"]
    n2["sase-7j.2: Runtime and integration cutover [closed]"]
    n3["sase-7j.3: ACE tribe surfaces and behavior [closed]"]
    n4["sase-7j.4: Documentation, compatibility audit, and release validation [closed]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n0 --> n4
    n1 -.-> n2
    n2 -.-> n3
    n3 -.-> n4
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-7j.1](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-7j.1/README.md) | [sase-7j.1](sase-7j.1.md) | 2 |
| [bbugyi200.athena.sase-7j.2](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-7j.2/README.md) | [sase-7j.2](sase-7j.2.md) | 1 |
| [bbugyi200.athena.sase-7j.4](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-7j.4/README.md) | [sase-7j.4](sase-7j.4.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase-core | [`sase-core@c1f46f1`](https://github.com/sase-org/sase-core/commit/c1f46f151a0e966521a58d504417adfdf32d3000) | feat(agent-tribes)!: canonicalize tribe wire contracts (sase-7j.1) | [sase-7j.1](sase-7j.1.md) | 2026-07-19 14:40:06 EDT |
| sase | [`9e786c9`](https://github.com/sase-org/sase/commit/9e786c9a8280522c0be1fe012a9a7ee43801719a) | feat(agent-tribes)!: add canonical tribe persistence contracts (sase-7j.1) | [sase-7j.1](sase-7j.1.md) | 2026-07-19 14:41:24 EDT |
| sase | [`16309d5`](https://github.com/sase-org/sase/commit/16309d54c82de4644fec99e313dc8571276a3137) | feat(agents)!: cut runtime over to tribe terminology (sase-7j.2) | [sase-7j.2](sase-7j.2.md) | 2026-07-19 16:01:07 EDT |
| sase | [`0138849`](https://github.com/sase-org/sase/commit/0138849d919e0136b6eedadbcfb28e603f2b58bb) | feat(agents)!: complete tribe terminology cutover (sase-7j.4) | [sase-7j.4](sase-7j.4.md) | 2026-07-19 17:38:55 EDT |
