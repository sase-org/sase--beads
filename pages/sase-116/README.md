# Bead: sase-116 — Resolve full bead IDs across enabled projects for every bead command

[Bead Pages](../README.md) / sase-116

**Status:** ◐ in_progress · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.0l4](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.0l4.md) · **Assignee:** `sase-116.land`
**Created:** 2026-09-15 09:03:30 EDT
**Plan:** [202609/global\_bead\_id\_resolution.md](https://github.com/sase-org/sase--plans/blob/main/202609/global_bead_id_resolution.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202609/global_bead_id_resolution.md][1] | derived from the plan's `bead_id:` frontmatter field |
| related | [bead:sase-19y][2] | sase-116 resolves bead IDs across enabled projects for bead commands; the completion provider should resolve the store through the same project-aware path |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--plans/blob/main/202609/global_bead_id_resolution.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-19y/README.md

<!-- sase:links:end -->

## Description

Every existing-bead argument to sase bead resolves a full ID independently of the caller's directory and executes against the owning project's correct store and context.

## Notes

[2026-10-08T01:55:25Z · sase-1hf.land] DISCOVERED ISSUE (sase-1hf landing, master 3a4178b15a, 2026-10-07): Symvision's private-symbol rule returns before the unused-public rule. With the masking private error removed, `just symvision` reports route_bead_targets (src/sase/core/bead_target_routing_facade.py, df87d68dcb, sase-116.1) as an unused public symbol with no non-test consumer. Wire it up, privatize, or delete it per the symvision memory, or add an --epic-symbol row keyed to the open sase-116 phase that will consume it.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [sase-116.1](sase-116.1.md) | Shared Rust bead target resolution | ✓ closed | medium | 2026-09-15 | 1 | 2 |
| [sase-116.2](sase-116.2.md) | Route reads and writes through one explicit operation context | ✓ closed | medium | 2026-09-15 | 1 | 1 |
| [sase-116.3](sase-116.3.md) | Integrate lifecycle, relationship, and history commands | ✓ closed | medium | 2026-09-15 | 1 | 1 |
| [sase-116.4](sase-116.4.md) | Route work launches, pages, and epic symbol checks | ✓ closed | medium | 2026-09-15 | 1 | 1 |

## Lineage

```mermaid
flowchart TD
    n0["sase-116: Resolve full bead IDs across enabled projects for every bead command [in_progress]"]
    n1["sase-116.1: Shared Rust bead target resolution [closed]"]
    n2["sase-116.2: Route reads and writes through one explicit operation context [closed]"]
    n3["sase-116.3: Integrate lifecycle, relationship, and history commands [closed]"]
    n4["sase-116.4: Route work launches, pages, and epic symbol checks [closed]"]
    n5["sase-116.5: Finish global bead routing contracts and command acceptance [in_progress]"]
    n6["sase-116.5.1: Repair local-first routing and fail-closed owner operations [closed]"]
    n7["sase-116.5.2: Prove every existing-bead command through isolated owner fixtures [closed]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n0 --> n4
    n0 --> n5
    n5 --> n6
    n5 --> n7
    n1 -.-> n2
    n2 -.-> n3
    n2 -.-> n4
    n6 -.-> n7
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-116.1](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-116.1/README.md) | [sase-116.1](sase-116.1.md) | 2 |
| [bbugyi200.athena.sase-116.2](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-116.2/README.md) | [sase-116.2](sase-116.2.md) | 1 |
| [bbugyi200.athena.sase-116.3](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-116.3/README.md) | [sase-116.3](sase-116.3.md) | 1 |
| [bbugyi200.athena.sase-116.4](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-116.4/README.md) | [sase-116.4](sase-116.4.md) | 1 |
| [bbugyi200.athena.sase-116.5.1](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-116.5.1/README.md) | [sase-116.5.1](sase-116.5.1.md) | 1 |
| [bbugyi200.athena.sase-116.5.2](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-116.5.2/README.md) | [sase-116.5.2](sase-116.5.2.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`df87d68`](https://github.com/sase-org/sase/commit/df87d68dcbc6628e21bd4a4c75f8eb994cbf37ea) | feat(bead): route show targets through shared resolver | [sase-116.1](sase-116.1.md) | 2026-09-15 10:38:53 EDT |
| sase-core | [`sase-core@dd64c84`](https://github.com/sase-org/sase-core/commit/dd64c845aff247a9a74d00d50eac15a1ea827824) | feat(bead): add target routing policy | [sase-116.1](sase-116.1.md) | 2026-09-15 10:41:12 EDT |
| sase | [`dbe3cd4`](https://github.com/sase-org/sase/commit/dbe3cd4bcea0991d1a561be9465594173ef27c04) | feat(bead): route operations through explicit contexts | [sase-116.2](sase-116.2.md) | 2026-09-15 11:57:33 EDT |
| sase | [`0d5afc7`](https://github.com/sase-org/sase/commit/0d5afc77397d96e56fcf6d301da8f47cef1f0ba4) | feat(beads): route command targets by owner | [sase-116.3](sase-116.3.md) | 2026-09-15 13:05:14 EDT |
| sase | [`1954d0f`](https://github.com/sase-org/sase/commit/1954d0f1eb95f7c502f77ed8e419c40d1c76e464) | feat(beads): route full-id work contexts | [sase-116.4](sase-116.4.md) | 2026-09-15 13:20:56 EDT |
| sase | [`3f40e79`](https://github.com/sase-org/sase/commit/3f40e79dd0fa409c4cc946282fde39a04a46f338) | fix(beads): repair routed owner operations | [sase-116.5.1](sase-116.5.1.md) | 2026-09-15 14:36:28 EDT |
| sase | [`39a084f`](https://github.com/sase-org/sase/commit/39a084fc461a24cec532ad793486a82a517ea10e) | test(bead): expand command routing acceptance | [sase-116.5.2](sase-116.5.2.md) | 2026-09-15 15:19:33 EDT |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1hf.land][1] | Decide whether this bead can own its unmasked symvision unused-public symbols | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1hf.land/README.md

<!-- sase:referenced-by:end -->
