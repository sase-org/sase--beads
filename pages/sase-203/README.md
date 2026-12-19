# Bead: sase-203 — Usage Statistics view and sase stats usage

[Bead Pages](../README.md) / sase-203

**Status:** ◐ in_progress · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.76.plan](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.research.76.plan.md) · **Assignee:** `sase-203.land`
**Created:** 2026-12-18 08:42:23 EST
**Plan:** [202612/usage\_stats\_view.md](https://github.com/sase-org/sase--plans/blob/main/202612/usage_stats_view.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/usage_stats_view.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 2 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--plans/blob/main/202612/usage_stats_view.md

<!-- sase:links:end -->

## Description

Add durable forward-only subscription-allowance history and query reduction in sase-core, a shared offline loader and FiraCode-safe renderers in sase, the sase stats usage CLI, and the tenth Admin Center Statistics view (Usage).

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [sase-203.1](sase-203.1.md) | Add sase-core allowance history SQLite store and write hook | ✓ closed | medium | 2026-12-18 | 1 | 1 |
| [sase-203.2](sase-203.2.md) | Add sase-core read-only usage stats reducer, provider run filter, and PyO3 bindings | ✓ closed | medium | 2026-12-18 | 1 | 1 |
| [sase-203.3](sase-203.3.md) | Ratchet sase-core pin and add usage history config, shared loader, and envelope | ✓ closed | medium | 2026-12-18 | 1 | 1 |
| [sase-203.4](sase-203.4.md) | Add shared Rich/Markdown usage renderers and sase stats usage CLI | ✓ closed | medium | 2026-12-18 | 1 | 1 |
| [sase-203.5](sase-203.5.md) | Integrate Usage into Admin Center StatisticsPane, visual snapshots, and docs | ✓ closed | medium | 2026-12-18 | 1 | 1 |

## Lineage

```mermaid
flowchart TD
    n0["sase-203: Usage Statistics view and sase stats usage [in_progress]"]
    n1["sase-203.1: Add sase-core allowance history SQLite store and write hook [closed]"]
    n2["sase-203.2: Add sase-core read-only usage stats reducer, provider run filter, and PyO3 bindings [closed]"]
    n3["sase-203.3: Ratchet sase-core pin and add usage history config, shared loader, and envelope [closed]"]
    n4["sase-203.4: Add shared Rich/Markdown usage renderers and sase stats usage CLI [closed]"]
    n5["sase-203.5: Integrate Usage into Admin Center StatisticsPane, visual snapshots, and docs [closed]"]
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

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-203.1](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-203.1/README.md) | [sase-203.1](sase-203.1.md) | 1 |
| [bbugyi200.athena.sase-203.2](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-203.2/README.md) | [sase-203.2](sase-203.2.md) | 1 |
| [bbugyi200.athena.sase-203.3](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-203.3/README.md) | [sase-203.3](sase-203.3.md) | 1 |
| [bbugyi200.athena.sase-203.4](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-203.4.md) | [sase-203.4](sase-203.4.md) | 1 |
| [bbugyi200.athena.sase-203.5](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-203.5/README.md) | [sase-203.5](sase-203.5.md) | 1 |
| [bbugyi200.athena.sase-203.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-203.land/README.md) | [sase-203](README.md) | 0 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase-core | [`sase-core@1f0d869`](https://github.com/sase-org/sase-core/commit/1f0d869f521882b98a055d311ef3d0705149bd7d) | feat(provider\_usage): add WAL SQLite allowance history store | [sase-203.1](sase-203.1.md) | 2026-12-18 09:18:54 EST |
| sase-core | [`sase-core@e9aa65e`](https://github.com/sase-org/sase-core/commit/e9aa65e9126a4fa875851559ddd197c1ad8fa54d) | feat(provider\_usage): add read-only usage stats reducer, provider run filter, and PyO3 bindings | [sase-203.2](sase-203.2.md) | 2026-12-18 10:23:50 EST |
| sase | [`93822a2`](https://github.com/sase-org/sase/commit/93822a2202361c59ccf24a0762bb73712d297854) | feat(usage-stats): provider usage history query, retention, and stats view | [sase-203.3](sase-203.3.md) | 2026-12-18 12:33:48 EST |
| sase | [`f772da4`](https://github.com/sase-org/sase/commit/f772da448e55ecc4b768b3a158eed811a8a52a46) | feat(stats): add usage renderers and CLI | [sase-203.4](sase-203.4.md) | 2026-12-19 03:03:36 EST |
| sase | [`ecc5a0d`](https://github.com/sase-org/sase/commit/ecc5a0d152efc3dbe7e34bd63e8f8fbe0b35263a) | feat(stats,tui): add Usage Statistics view, visual snapshots, and docs | [sase-203.5](sase-203.5.md) | 2026-12-19 04:57:52 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-203.2][1] | Double-check final phase deliverables and decisions before running check | 2 |
| read-by | [agent:sase-203.3][2] | need epic scope | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-203.2/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-203.3/README.md

<!-- sase:referenced-by:end -->
