# Bead: sase-a3 — Make the bead dependency graph readable and editable

[Bead Pages](../README.md) / sase-a3

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bryanbugyi34@gmail.com` · **Assignee:** `sase-a3.land`
**Created:** 2026-07-27 13:45:29 EDT · **Closed:** 2026-07-27 16:24:15 EDT
**Plan:** [202607/bead\_dep\_subcommands.md](https://github.com/sase-org/sase--plans/blob/main/202607/bead_dep_subcommands.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202607/bead_dep_subcommands.md][1] | derived from the plan's `bead_id:` frontmatter field |

[1]: https://github.com/sase-org/sase--plans/blob/main/202607/bead_dep_subcommands.md

<!-- sase:links:end -->

## Description

`sase bead dep` becomes a complete verb: every edge in the store is visible with the provenance that says who added it and when, the blocking graph can be walked in either direction with cycles and diamonds rendered honestly, and a wrong edge can be removed through an auditable event instead of storage surgery.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [sase-a3.1](sase-a3.1.md) | See every dependency edge and where it came from | ✓ closed | medium | 2026-07-27 | 1 | 1 |
| [sase-a3.2](sase-a3.2.md) | Remove a dependency edge as a recorded event | ✓ closed | medium | 2026-07-27 | 1 | 2 |
| [sase-a3.3](sase-a3.3.md) | Walk the blocking graph in either direction | ✓ closed | medium | 2026-07-27 | 1 | 1 |
| [sase-a3.4](sase-a3.4.md) | Land the three verbs as one documented contract | ✓ closed | small | 2026-07-27 | 1 | 1 |

## Lineage

```mermaid
flowchart TD
    n0["sase-a3: Make the bead dependency graph readable and editable [closed]"]
    n1["sase-a3.1: See every dependency edge and where it came from [closed]"]
    n2["sase-a3.2: Remove a dependency edge as a recorded event [closed]"]
    n3["sase-a3.3: Walk the blocking graph in either direction [closed]"]
    n4["sase-a3.4: Land the three verbs as one documented contract [closed]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n0 --> n4
    n1 -.-> n3
    n2 -.-> n4
    n3 -.-> n4
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-a3.1](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-a3.1/README.md) | [sase-a3.1](sase-a3.1.md) | 1 |
| [bbugyi200.athena.sase-a3.2](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-a3.2/README.md) | [sase-a3.2](sase-a3.2.md) | 2 |
| [bbugyi200.athena.sase-a3.3](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-a3.3/README.md) | [sase-a3.3](sase-a3.3.md) | 1 |
| [bbugyi200.athena.sase-a3.4](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-a3.4/README.md) | [sase-a3.4](sase-a3.4.md) | 1 |
| [bbugyi200.athena.sase-a3.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-a3.land/README.md) | [sase-a3](README.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`87bc8f7`](https://github.com/sase-org/sase/commit/87bc8f72f5c917ee898a1da18218ff4710d7b0a6) | feat(beads): list dependency graph edges (sase-a3.1) | [sase-a3.1](sase-a3.1.md) | 2026-07-27 14:33:28 EDT |
| sase-core | [`sase-core@d366547`](https://github.com/sase-org/sase-core/commit/d3665473b8df35d705dd5cc6f41a5934f1ff8536) | feat(bead): record dependency removals (sase-a3.2) | [sase-a3.2](sase-a3.2.md) | 2026-07-27 14:37:22 EDT |
| sase | [`786b672`](https://github.com/sase-org/sase/commit/786b6720e72cb520408b6e93e425406cbb092bda) | feat(bead): add dependency removal command (sase-a3.2) | [sase-a3.2](sase-a3.2.md) | 2026-07-27 14:41:46 EDT |
| sase | [`793887c`](https://github.com/sase-org/sase/commit/793887cf80f9e5491e4cd227682a344c4aece8ae) | feat(bead): add dependency tree command (sase-a3.3) | [sase-a3.3](sase-a3.3.md) | 2026-07-27 15:06:22 EDT |
| sase | [`830245c`](https://github.com/sase-org/sase/commit/830245c8cdf01ef0f60c3b86346fba02a0b6d68a) | fix(bead): require core dependency removal support (sase-a3.4) | [sase-a3.4](sase-a3.4.md) | 2026-07-27 15:56:57 EDT |
| sase--plans | [`sase--plans@27256c8`](https://github.com/sase-org/sase--plans/commit/27256c89e5dfc99611fd5247a518f1fde49b0a71) | docs: mark bead dependency plan done (sase-a3) | [sase-a3](README.md) | 2026-07-27 16:28:52 EDT |
