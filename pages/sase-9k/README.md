# Bead: sase-9k — Make %wait(priority=N) effective, observable, and editable

[Bead Pages](../README.md) / sase-9k

**Status:** ✓ closed · **Resolution:** (unrecorded) · **Type:** ▸ plan · **Tier:** epic · **↺ Reopened:** ↺1
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bryanbugyi34@gmail.com` · **Assignee:** `sase-9k.land`
**Created:** 2026-07-25 10:38:22 EDT · **Closed:** 2026-07-26 09:55:45 EDT
**Plan:** [sase/repos/plans/202607/wait\_priority.md](https://github.com/sase-org/sase--plans/blob/main/sase/repos/plans/202607/wait_priority.md)

## Previously Closed

> ↺ Closed 2026-07-25T16:50:48Z · (unrecorded)
>
> (none)
>
> Reopened 2026-07-25T16:55:04Z by a status update

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202607/wait_priority.md][1] | derived from the plan's `bead_id:` frontmatter field |

[1]: https://github.com/sase-org/sase--plans/blob/main/202607/wait_priority.md

<!-- sase:links:end -->

## Description

A deprioritized agent (%wait with a priority above the default) reliably yields runner-slot capacity to normal-priority work that becomes runnable moments later, and the priority that decided a queue outcome is visible and editable from ACE.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [sase-9k.1](sase-9k.1.md) | Bounded deference window for deprioritized waiters | ✓ closed | medium | 2026-07-25 | 1 | 1 |
| [sase-9k.2](sase-9k.2.md) | wait\_priority\_explicit marker symmetry | ✓ closed | small | 2026-07-25 | 1 | 2 |
| [sase-9k.3](sase-9k.3.md) | Surface wait priority in ACE | ✓ closed | small | 2026-07-25 | 1 | 1 |
| [sase-9k.4](sase-9k.4.md) | Edit wait priority from the ACE wait modal | ✓ closed | medium | 2026-07-25 | 1 | 1 |

## Lineage

```mermaid
flowchart TD
    n0["sase-9k: Make %wait(priority=N) effective, observable, and editable [closed]"]
    n1["sase-9k.1: Bounded deference window for deprioritized waiters [closed]"]
    n2["sase-9k.2: wait_priority_explicit marker symmetry [closed]"]
    n3["sase-9k.3: Surface wait priority in ACE [closed]"]
    n4["sase-9k.4: Edit wait priority from the ACE wait modal [closed]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n0 --> n4
    n1 -.-> n2
    n2 -.-> n3
    n2 -.-> n4
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-9k.1](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-9k.1/README.md) | [sase-9k.1](sase-9k.1.md) | 1 |
| [bbugyi200.athena.sase-9k.2](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-9k.2/README.md) | [sase-9k.2](sase-9k.2.md) | 2 |
| [bbugyi200.athena.sase-9k.3](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-9k.3/README.md) | [sase-9k.3](sase-9k.3.md) | 1 |
| [bbugyi200.athena.sase-9k.4](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-9k.4/README.md) | [sase-9k.4](sase-9k.4.md) | 1 |
| [bbugyi200.athena.sase-9k.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-9k.land.md) | [sase-9k](README.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`43ba5da`](https://github.com/sase-org/sase/commit/43ba5daf72c0d112902fe4b33fbc9bc07e4a86c1) | fix(runner-slots): defer deprioritized admission (sase-9k.1) | [sase-9k.1](sase-9k.1.md) | 2026-07-25 11:06:09 EDT |
| sase | [`64ac40d`](https://github.com/sase-org/sase/commit/64ac40d38983ea26c6ed2d983813495e74058809) | fix(wait): persist wait priority explicitness (sase-9k.2) | [sase-9k.2](sase-9k.2.md) | 2026-07-25 11:34:11 EDT |
| sase-core | [`sase-core@e63f1ab`](https://github.com/sase-org/sase-core/commit/e63f1ab098dbdb95f9ef1bc644a1b4f97dabf787) | fix(agent-scan): carry wait priority explicitness (sase-9k.2) | [sase-9k.2](sase-9k.2.md) | 2026-07-25 11:34:55 EDT |
| sase | [`68723be`](https://github.com/sase-org/sase/commit/68723bedb8e0b29b53533200999f6a25f36b081e) | feat(ace): show explicit wait priorities (sase-9k.3) | [sase-9k.3](sase-9k.3.md) | 2026-07-25 12:17:50 EDT |
| sase | [`3a8540f`](https://github.com/sase-org/sase/commit/3a8540f321764da347f69c38eced0b96c1f0119f) | feat(ace): edit wait priority from wait modal (sase-9k.4) | [sase-9k.4](sase-9k.4.md) | 2026-07-25 12:21:34 EDT |
| sase | [`4b9281d`](https://github.com/sase-org/sase/commit/4b9281d3d7d92f0de8a03c8bdea802d28eea6901) | docs: document bounded runner-slot deference (sase-9k) | [sase-9k](README.md) | 2026-07-25 12:53:09 EDT |
