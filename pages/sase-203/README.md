# Bead: sase-203 — Usage Statistics view and sase stats usage

[Bead Pages](../README.md) / sase-203

**Status:** ◐ in_progress · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.76.plan](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.research.76.plan.md) · **Assignee:** `sase-203.land`
**Created:** 2026-12-18 08:42:23 EST
**Plan:** [202612/usage\_stats\_view.md](https://github.com/sase-org/sase--plans/blob/main/202612/usage_stats_view.md)

## Description

Add durable forward-only subscription-allowance history and query reduction in sase-core, a shared offline loader and FiraCode-safe renderers in sase, the sase stats usage CLI, and the tenth Admin Center Statistics view (Usage).

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [sase-203.1](sase-203.1.md) | Add sase-core allowance history SQLite store and write hook | ◐ in_progress | medium | 2026-12-18 | 0 | 0 |
| [sase-203.2](sase-203.2.md) | Add sase-core read-only usage stats reducer, provider run filter, and PyO3 bindings | ◐ in_progress | medium | 2026-12-18 | 0 | 0 |
| [sase-203.3](sase-203.3.md) | Ratchet sase-core pin and add usage history config, shared loader, and envelope | ◐ in_progress | medium | 2026-12-18 | 0 | 0 |
| [sase-203.4](sase-203.4.md) | Add shared Rich/Markdown usage renderers and sase stats usage CLI | ◐ in_progress | medium | 2026-12-18 | 0 | 0 |
| [sase-203.5](sase-203.5.md) | Integrate Usage into Admin Center StatisticsPane, visual snapshots, and docs | ◐ in_progress | medium | 2026-12-18 | 0 | 0 |

## Lineage

```mermaid
flowchart TD
    n0["sase-203: Usage Statistics view and sase stats usage [in_progress]"]
    n1["sase-203.1: Add sase-core allowance history SQLite store and write hook [in_progress]"]
    n2["sase-203.2: Add sase-core read-only usage stats reducer, provider run filter, and PyO3 bindings [in_progress]"]
    n3["sase-203.3: Ratchet sase-core pin and add usage history config, shared loader, and envelope [in_progress]"]
    n4["sase-203.4: Add shared Rich/Markdown usage renderers and sase stats usage CLI [in_progress]"]
    n5["sase-203.5: Integrate Usage into Admin Center StatisticsPane, visual snapshots, and docs [in_progress]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n0 --> n4
    n0 --> n5
    n1 -.-> n2
    n2 -.-> n3
    n3 -.-> n4
    n4 -.-> n5
```
