# Bead: sase-b8 — Anchor agent commit provenance on the agent lane instead of the family member

[Bead Pages](../README.md) / sase-b8

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic · **↺ Reopened:** ↺1
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bryanbugyi34@gmail.com`
**Created:** 2026-07-30 10:32:31 EDT · **Closed:** 2026-07-30 18:35:18 EDT
**Plan:** [202607/family\_scoped\_agent\_provenance.md](https://github.com/sase-org/sase--plans/blob/main/202607/family_scoped_agent_provenance.md)

## Previously Closed

> ↺ Closed 2026-07-30T16:10:31Z · done
>
> Had to run a #coder
>
> Reopened 2026-07-30T16:39:54Z by a status update

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202607/family_scoped_agent_provenance.md][1] | derived from the plan's `bead_id:` frontmatter field |

[1]: https://github.com/sase-org/sase--plans/blob/main/202607/family_scoped_agent_provenance.md

<!-- sase:links:end -->

## Description

Commits made by an agent family member are published, tagged, and linked as their family (`foo`, not `foo--code`), solo agents keep their current behavior exactly, and no commit provenance is lost anywhere that previously relied on the member-name `SASE_AGENT=` tag.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [sase-b8.1](sase-b8.1.md) | Shared agent-lane vocabulary | ✓ closed | small | 2026-07-30 | 1 | 1 |
| [sase-b8.2](sase-b8.2.md) | Lane-scoped SASE\_AGENT commit tag | ✓ closed | small | 2026-07-30 | 1 | 1 |
| [sase-b8.3](sase-b8.3.md) | Lane-anchored sidecar publication requests | ✓ closed | small | 2026-07-30 | 1 | 1 |
| [sase-b8.4](sase-b8.4.md) | Family containers carry their lane commits | ✓ closed | medium | 2026-07-30 | 1 | 1 |
| [sase-b8.5](sase-b8.5.md) | Lane-keyed commit history in the sidecar inventory | ✓ closed | medium | 2026-07-30 | 1 | 1 |
| [sase-b8.6](sase-b8.6.md) | Lane-based plan and bead agent associations | ✓ closed | medium | 2026-07-30 | 1 | 1 |
| [sase-b8.7](sase-b8.7.md) | Remaining SASE\_AGENT tag readers and back-compat | ✓ closed | small | 2026-07-30 | 1 | 1 |
| [sase-b8.8](sase-b8.8.md) | Documentation refresh | ✓ closed | small | 2026-07-30 | 1 | 1 |

## Lineage

```mermaid
flowchart TD
    n0["sase-b8: Anchor agent commit provenance on the agent lane instead of the family member [closed]"]
    n1["sase-b8.1: Shared agent-lane vocabulary [closed]"]
    n2["sase-b8.2: Lane-scoped SASE_AGENT commit tag [closed]"]
    n3["sase-b8.3: Lane-anchored sidecar publication requests [closed]"]
    n4["sase-b8.4: Family containers carry their lane commits [closed]"]
    n5["sase-b8.5: Lane-keyed commit history in the sidecar inventory [closed]"]
    n6["sase-b8.6: Lane-based plan and bead agent associations [closed]"]
    n7["sase-b8.7: Remaining SASE_AGENT tag readers and back-compat [closed]"]
    n8["sase-b8.8: Documentation refresh [closed]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n0 --> n4
    n0 --> n5
    n0 --> n6
    n0 --> n7
    n0 --> n8
    n1 -.-> n2
    n1 -.-> n3
    n1 -.-> n4
    n2 -.-> n5
    n2 -.-> n6
    n2 -.-> n7
    n2 -.-> n8
    n4 -.-> n5
    n4 -.-> n8
    n5 -.-> n8
    n6 -.-> n8
    n7 -.-> n8
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-b8.1](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-b8.1/README.md) | [sase-b8.1](sase-b8.1.md) | 1 |
| [bbugyi200.athena.sase-b8.2](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-b8.2/README.md) | [sase-b8.2](sase-b8.2.md) | 1 |
| [bbugyi200.athena.sase-b8.3](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-b8.3/README.md) | [sase-b8.3](sase-b8.3.md) | 1 |
| [bbugyi200.athena.sase-b8.4](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-b8.4/README.md) | [sase-b8.4](sase-b8.4.md) | 1 |
| [bbugyi200.athena.sase-b8.5](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-b8.5/README.md) | [sase-b8.5](sase-b8.5.md) | 1 |
| [bbugyi200.athena.sase-b8.6](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-b8.6/README.md) | [sase-b8.6](sase-b8.6.md) | 1 |
| [bbugyi200.athena.sase-b8.7](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-b8.7/README.md) | [sase-b8.7](sase-b8.7.md) | 1 |
| [bbugyi200.athena.sase-b8.8](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-b8.8/README.md) | [sase-b8.8](sase-b8.8.md) | 1 |
| [bbugyi200.athena.sase-b8.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-b8.land/README.md) | [sase-b8](README.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`c537f7e`](https://github.com/sase-org/sase/commit/c537f7e03de7315d07f041def613cbba0bcde354) | feat(agents): add shared agent-lane vocabulary | [sase-b8.1](sase-b8.1.md) | 2026-07-30 10:51:14 EDT |
| sase | [`59b0ecd`](https://github.com/sase-org/sase/commit/59b0ecd227a23891e7c6ed0eb588376a9a3b7135) | feat(agents-sync): preserve family lane commits | [sase-b8.4](sase-b8.4.md) | 2026-07-30 11:12:22 EDT |
| sase | [`5f94aae`](https://github.com/sase-org/sase/commit/5f94aae4009ad5f260446a26d0f4d8e0c3f47e4e) | fix: tag family agent commits by lane | [sase-b8.2](sase-b8.2.md) | 2026-07-30 11:28:42 EDT |
| sase | [`1cd59c3`](https://github.com/sase-org/sase/commit/1cd59c3b11e16835ab23dc030f8234e871bb194e) | feat(agents): anchor sidecar publication requests on the agent lane | [sase-b8.3](sase-b8.3.md) | 2026-07-30 11:40:37 EDT |
| sase | [`c407b3f`](https://github.com/sase-org/sase/commit/c407b3f39e21af5c906eac128752474087d601e8) | fix(agents): match SASE\_AGENT commit tags by lane | [sase-b8.7](sase-b8.7.md) | 2026-07-30 11:49:56 EDT |
| sase | [`eefd432`](https://github.com/sase-org/sase/commit/eefd432bab1b6562947545e0f1c52a67ea48c5a3) | feat(agents-sync): attribute commit history to agent lanes | [sase-b8.5](sase-b8.5.md) | 2026-07-30 12:04:23 EDT |
| sase | [`78522a3`](https://github.com/sase-org/sase/commit/78522a318c48a33c3622d05b1885a8d045cbbbe0) | fix: normalize agent associations by lane | [sase-b8.6](sase-b8.6.md) | 2026-07-30 12:07:56 EDT |
| sase | [`b030a3b`](https://github.com/sase-org/sase/commit/b030a3b91085af677d76799b1d112185e6a5b692) | docs: describe lane-scoped commit provenance | [sase-b8.8](sase-b8.8.md) | 2026-07-30 12:24:46 EDT |
| sase--plans | [`sase--plans@9b5964b`](https://github.com/sase-org/sase--plans/commit/9b5964b543fc5fb59310b283384f6b6df6ed84ae) | docs(plans): mark family\_scoped\_agent\_provenance plan done (sase-b8) | [sase-b8](README.md) | 2026-07-30 13:08:50 EDT |
