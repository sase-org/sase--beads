# Bead: sase-1xa — Make Footprint's deletion list trustworthy before it opens on Dec 26

[Bead Pages](../README.md) / sase-1xa

**Status:** ◐ in_progress · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1m6](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.1m6.md) · **Assignee:** `sase-1xa.land`
**Created:** 2026-12-12 09:54:52 EST
**Plan:** [202612/footprint\_evidence\_fixes.md](https://github.com/sase-org/sase--plans/blob/main/202612/footprint_evidence_fixes.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/footprint_evidence_fixes.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 2 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--plans/blob/main/202612/footprint_evidence_fixes.md

<!-- sase:links:end -->

## Description

Before 2026-12-26, every catalogued TUI key is recorded under its own catalog ID, the Cold lens lists no feature whose use Footprint could not see, area cards show real usage, macros in generated prompts stop counting as yours, and an agent that invents a bead verb is told the right command.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [sase-1xa.1](sase-1xa.1.md) | Evidence rules and macro origin in sase-core | ✓ closed | medium | 2026-12-12 | 1 | 0 |
| [sase-1xa.2](sase-1xa.2.md) | Record every TUI key under its catalog ID | ✓ closed | medium | 2026-12-12 | 1 | 1 |
| [sase-1xa.3](sase-1xa.3.md) | Real area cards and bead verb hints | ✓ closed | small | 2026-12-12 | 1 | 1 |
| [sase-1xa.4](sase-1xa.4.md) | Re-baseline broken evidence, complete the catalog, and prove the Dec 26 list | ◐ in_progress | medium | 2026-12-12 | 1 | 0 |

## Lineage

```mermaid
flowchart TD
    n0["sase-1xa: Make Footprint's deletion list trustworthy before it opens on Dec 26 [in_progress]"]
    n1["sase-1xa.1: Evidence rules and macro origin in sase-core [closed]"]
    n2["sase-1xa.2: Record every TUI key under its catalog ID [closed]"]
    n3["sase-1xa.3: Real area cards and bead verb hints [closed]"]
    n4["sase-1xa.4: Re-baseline broken evidence, complete the catalog, and prove the Dec 26 list [in_progress]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n0 --> n4
    n1 -.-> n4
    n2 -.-> n4
    n3 -.-> n4
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-1xa.1](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1xa.1/README.md) | [sase-1xa.1](sase-1xa.1.md) | 0 |
| [bbugyi200.athena.sase-1xa.2](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1xa.2/README.md) | [sase-1xa.2](sase-1xa.2.md) | 1 |
| [bbugyi200.athena.sase-1xa.3](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1xa.3/README.md) | [sase-1xa.3](sase-1xa.3.md) | 1 |
| [bbugyi200.athena.sase-1xa.4](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1xa.4/README.md) | [sase-1xa.4](sase-1xa.4.md) | 0 |
| [bbugyi200.athena.sase-1xa.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1xa.land/README.md) | [sase-1xa](README.md) | 0 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`eacf94d`](https://github.com/sase-org/sase/commit/eacf94d417a5937b89de9c39b9ce20f7c84307ce) | fix(footprint): render real area cards and hint invented bead verbs | [sase-1xa.3](sase-1xa.3.md) | 2026-12-12 10:48:06 EST |
| sase | [`79ade3e`](https://github.com/sase-org/sase/commit/79ade3e406550776fc9255977bcac64c5793c180) | fix(footprint): record every TUI key under its catalog ID | [sase-1xa.2](sase-1xa.2.md) | 2026-12-12 11:21:49 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1xa.1][1] | Need epic context and notes | 1 |
| read-by | [agent:sase-1xa.3][2] | Parent epic context and notes | 2 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1xa.1/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1xa.3/README.md

<!-- sase:referenced-by:end -->
