# Bead: sase-1we — Average daily commits (commit pace) in the Projects report

[Bead Pages](../README.md) / sase-1we

**Status:** ◐ in_progress · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1j2](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.1j2.md) · **Assignee:** `sase-1we.land`
**Created:** 2026-12-02 10:00:23 EST
**Plan:** [202612/stats\_project\_commit\_pace.md](https://github.com/sase-org/sase--plans/blob/main/202612/stats_project_commit_pace.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/stats_project_commit_pace.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--plans/blob/main/202612/stats_project_commit_pace.md

<!-- sase:links:end -->

## Description

`sase stats project` and the Admin Center Statistics → Projects tab show the average number of commits per day over the selected range, backed by a daily sparkline. The number can be checked by hand, means the same thing in the CLI, TUI, Markdown, and JSON, and stays honest for all-time ranges, young projects, and sub-day ranges.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [sase-1we.1](sase-1we.1.md) | Rust core computes a pace block on every Output | ✓ closed | medium | 2026-12-02 | 1 | 1 |
| [sase-1we.2](sase-1we.2.md) | Render pace in the CLI, TUI, Markdown, docs, and goldens | ✓ closed | medium | 2026-12-02 | 1 | 1 |

## Lineage

```mermaid
flowchart TD
    n0["sase-1we: Average daily commits (commit pace) in the Projects report [in_progress]"]
    n1["sase-1we.1: Rust core computes a pace block on every Output [closed]"]
    n2["sase-1we.2: Render pace in the CLI, TUI, Markdown, docs, and goldens [closed]"]
    n0 --> n1
    n0 --> n2
    n1 -.-> n2
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-1we.1](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1we.1/README.md) | [sase-1we.1](sase-1we.1.md) | 1 |
| [bbugyi200.athena.sase-1we.2](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1we.2.md) | [sase-1we.2](sase-1we.2.md) | 1 |
| [bbugyi200.athena.sase-1we.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1we.land/README.md) | [sase-1we](README.md) | 0 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase-core | [`sase-core@72a1479`](https://github.com/sase-org/sase-core/commit/72a1479593172d01951085990bee03c85ef92fb6) | feat(project-stats): report commit pace per output | [sase-1we.1](sase-1we.1.md) | 2026-12-02 10:50:10 EST |
| sase | [`69671d7`](https://github.com/sase-org/sase/commit/69671d7b2316bb9fa566e543bcf8232423e59251) | feat(stats): render project commit pace | [sase-1we.2](sase-1we.2.md) | 2026-12-02 11:59:15 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1we.1][1] | Need parent epic decisions, notes, and design context for core_pace | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1we.1/README.md

<!-- sase:referenced-by:end -->
