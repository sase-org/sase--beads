# Bead: sase-204 — Explicit tale coder model routing, validation, and visibility

[Bead Pages](../README.md) / sase-204

**Status:** ◐ in_progress · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.77.plan](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.research.77.plan.md) · **Assignee:** `sase-204.land`
**Created:** 2026-12-18 08:46:59 EST
**Plan:** [202612/tale\_explicit\_model\_routing.md](https://github.com/sase-org/sase--plans/blob/main/202612/tale_explicit_model_routing.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/tale_explicit_model_routing.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--plans/blob/main/202612/tale_explicit_model_routing.md

<!-- sase:links:end -->

## Description

Honor optional top-level `model` on approved tale plans across `%auto`, live approval gates, and direct `sase plan approve` while keeping tale `size` restricted to `xsmall | small | medium`, guarding cross-tier epic-to-tale conversions, validating authored `model` fields against the live catalog, and surfacing tale coder models across TUI and CLI review views.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [sase-204.1](sase-204.1.md) | Tale model routing, cross-tier guard, and directive formatting | ✓ closed | medium | 2026-12-18 | 1 | 1 |
| [sase-204.2](sase-204.2.md) | Host-side authoring and approval-preflight model validation | ✓ closed | small | 2026-12-18 | 1 | 1 |
| [sase-204.3](sase-204.3.md) | TUI and CLI visibility for top-level plan models | ✓ closed | medium | 2026-12-18 | 1 | 1 |
| [sase-204.4](sase-204.4.md) | Authoring guidance, reference docs, and optional skill/memory updates | ◐ in_progress | small | 2026-12-18 | 1 | 1 |

## Lineage

```mermaid
flowchart TD
    n0["sase-204: Explicit tale coder model routing, validation, and visibility [in_progress]"]
    n1["sase-204.1: Tale model routing, cross-tier guard, and directive formatting [closed]"]
    n2["sase-204.2: Host-side authoring and approval-preflight model validation [closed]"]
    n3["sase-204.3: TUI and CLI visibility for top-level plan models [closed]"]
    n4["sase-204.4: Authoring guidance, reference docs, and optional skill/memory updates [in_progress]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n0 --> n4
    n1 -.-> n2
    n1 -.-> n3
    n2 -.-> n3
    n2 -.-> n4
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-204.1](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-204.1.md) | [sase-204.1](sase-204.1.md) | 1 |
| [bbugyi200.athena.sase-204.2](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-204.2.md) | [sase-204.2](sase-204.2.md) | 1 |
| [bbugyi200.athena.sase-204.3](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-204.3.md) | [sase-204.3](sase-204.3.md) | 1 |
| [bbugyi200.athena.sase-204.4](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-204.4.md) | [sase-204.4](sase-204.4.md) | 1 |
| [bbugyi200.athena.sase-204.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-204.land/README.md) | [sase-204](README.md) | 0 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`cb4234b`](https://github.com/sase-org/sase/commit/cb4234bd8e90dcfd94a5c15db3f68ba8142863e5) | feat(plan): honor tale plan.model in follow-up routing | [sase-204.1](sase-204.1.md) | 2026-12-18 10:17:03 EST |
| sase | [`a99006d`](https://github.com/sase-org/sase/commit/a99006db9e9e09a3f61eff91c70518765e24adfe) | feat(plan): validate plan frontmatter models at authoring and approval preflight | [sase-204.2](sase-204.2.md) | 2026-12-18 13:13:26 EST |
| sase | [`1a7b6da`](https://github.com/sase-org/sase/commit/1a7b6da530cde710bfdc859fa123110e78f0a022) | feat(plan): surface top-level tale model across TUI and CLI review views | [sase-204.3](sase-204.3.md) | 2026-12-18 16:14:12 EST |
| sase | [`6bc5963`](https://github.com/sase-org/sase/commit/6bc596313dc5eb99a38fee1b0d778a4c013dbd1b) | docs(plan): document tale model routing in explain, reference, skill, and sizes | [sase-204.4](sase-204.4.md) | 2026-12-18 16:52:05 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-204.3--1][1] | Need parent epic status and open phases for re-key decision | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-204.3.md

<!-- sase:referenced-by:end -->
