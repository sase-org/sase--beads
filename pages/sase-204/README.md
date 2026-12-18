# Bead: sase-204 — Explicit tale coder model routing, validation, and visibility

[Bead Pages](../README.md) / sase-204

**Status:** ◐ in_progress · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.77.plan](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.research.77.plan.md) · **Assignee:** `sase-204.land`
**Created:** 2026-12-18 08:46:59 EST
**Plan:** [202612/tale\_explicit\_model\_routing.md](https://github.com/sase-org/sase--plans/blob/main/202612/tale_explicit_model_routing.md)

## Description

Honor optional top-level `model` on approved tale plans across `%auto`, live approval gates, and direct `sase plan approve` while keeping tale `size` restricted to `xsmall | small | medium`, guarding cross-tier epic-to-tale conversions, validating authored `model` fields against the live catalog, and surfacing tale coder models across TUI and CLI review views.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [sase-204.1](sase-204.1.md) | Tale model routing, cross-tier guard, and directive formatting | ◐ in_progress | medium | 2026-12-18 | 0 | 0 |
| [sase-204.2](sase-204.2.md) | Host-side authoring and approval-preflight model validation | ◐ in_progress | small | 2026-12-18 | 0 | 0 |
| [sase-204.3](sase-204.3.md) | TUI and CLI visibility for top-level plan models | ◐ in_progress | medium | 2026-12-18 | 0 | 0 |
| [sase-204.4](sase-204.4.md) | Authoring guidance, reference docs, and optional skill/memory updates | ◐ in_progress | small | 2026-12-18 | 0 | 0 |

## Lineage

```mermaid
flowchart TD
    n0["sase-204: Explicit tale coder model routing, validation, and visibility [in_progress]"]
    n1["sase-204.1: Tale model routing, cross-tier guard, and directive formatting [in_progress]"]
    n2["sase-204.2: Host-side authoring and approval-preflight model validation [in_progress]"]
    n3["sase-204.3: TUI and CLI visibility for top-level plan models [in_progress]"]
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
