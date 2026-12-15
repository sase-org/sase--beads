# Bead: sase-6y — Replace the Admin Center Telemetry tab with a Statistics tab

[Bead Pages](../README.md) / sase-6y

**Status:** ✓ closed · **Resolution:** (unrecorded) · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bryanbugyi34@gmail.com`
**Created:** 2026-07-18 18:31:59 EDT · **Closed:** 2026-07-18 21:03:22 EDT
**Plan:** [202607/statistics\_tab.md](https://github.com/sase-org/sase--plans/blob/main/202607/statistics_tab.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202607/statistics_tab.md][1] | derived from the plan's `bead_id:` frontmatter field |

[1]: https://github.com/sase-org/sase--plans/blob/main/202607/statistics_tab.md

<!-- sase:links:end -->

## Description

The Admin Center's Telemetry tab becomes a Statistics tab that answers concrete questions about historical SASE agent activity (runs, outcomes, commits, providers/models/efforts, skills, memories, workspaces, plans, runtime by tribe/clan/family/agent, and questions) over preset and custom time ranges, across multiple numeric views; telemetry infrastructure that is not useful for later debugging is removed.

## Notes

[2026-07-19T01:05:17Z · bryanbugyi34@gmail.com] COMMIT: 70d565f

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [sase-6y.1](sase-6y.1.md) | Rust core agent run statistics engine | ✓ closed | small | 2026-07-18 | 1 | 1 |
| [sase-6y.2](sase-6y.2.md) | Rust core activity log statistics | ✓ closed | small | 2026-07-18 | 1 | 1 |
| [sase-6y.3](sase-6y.3.md) | Python statistics facade and time ranges | ✓ closed | small | 2026-07-18 | 1 | 1 |
| [sase-6y.4](sase-6y.4.md) | Statistics tab in the Admin Center | ✓ closed | small | 2026-07-18 | 1 | 1 |
| [sase-6y.5](sase-6y.5.md) | Telemetry infrastructure slim-down | ✓ closed | small | 2026-07-18 | 1 | 1 |

## Lineage

```mermaid
flowchart TD
    n0["sase-6y: Replace the Admin Center Telemetry tab with a Statistics tab [closed]"]
    n1["sase-6y.1: Rust core agent run statistics engine [closed]"]
    n2["sase-6y.2: Rust core activity log statistics [closed]"]
    n3["sase-6y.3: Python statistics facade and time ranges [closed]"]
    n4["sase-6y.4: Statistics tab in the Admin Center [closed]"]
    n5["sase-6y.5: Telemetry infrastructure slim-down [closed]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n0 --> n4
    n0 --> n5
    n1 -.-> n2
    n1 -.-> n3
    n2 -.-> n3
    n3 -.-> n4
    n4 -.-> n5
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-6y.1](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-6y.1/README.md) | [sase-6y.1](sase-6y.1.md) | 1 |
| [bbugyi200.athena.sase-6y.2](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-6y.2/README.md) | [sase-6y.2](sase-6y.2.md) | 1 |
| [bbugyi200.athena.sase-6y.3](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-6y.3/README.md) | [sase-6y.3](sase-6y.3.md) | 1 |
| [bbugyi200.athena.sase-6y.4](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-6y.4/README.md) | [sase-6y.4](sase-6y.4.md) | 1 |
| [bbugyi200.athena.sase-6y.5](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-6y.5/README.md) | [sase-6y.5](sase-6y.5.md) | 1 |
| [bbugyi200.athena.sase-6y.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-6y.land/README.md) | [sase-6y](README.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase-core | [`sase-core@d17be7b`](https://github.com/sase-org/sase-core/commit/d17be7bbdd9a62769d36d2420c8eb73948c8464b) | feat(agent-stats): add run statistics aggregation (sase-6y.1) | [sase-6y.1](sase-6y.1.md) | 2026-07-18 18:51:12 EDT |
| sase-core | [`sase-core@b818b1d`](https://github.com/sase-org/sase-core/commit/b818b1d7ef71de230b85e7c0e4de2095890d80ad) | feat(agent-stats): aggregate durable activity logs (sase-6y.2) | [sase-6y.2](sase-6y.2.md) | 2026-07-18 19:05:23 EDT |
| sase | [`5a4c0ae`](https://github.com/sase-org/sase/commit/5a4c0aeb0fd90cb944f236547ba49aa0d6229d13) | feat(stats): add Python statistics facade (sase-6y.3) | [sase-6y.3](sase-6y.3.md) | 2026-07-18 19:29:14 EDT |
| sase | [`b85ca32`](https://github.com/sase-org/sase/commit/b85ca326a07248e82ad8bdf5fa5b4b837814b48b) | feat(ace)!: replace telemetry tab with statistics (sase-6y.4) | [sase-6y.4](sase-6y.4.md) | 2026-07-18 20:22:37 EDT |
| sase | [`81b946f`](https://github.com/sase-org/sase/commit/81b946fcc1805516a2da00ebc7366e0a3f96889c) | feat(telemetry)!: slim diagnostics infrastructure (sase-6y.5) | [sase-6y.5](sase-6y.5.md) | 2026-07-18 20:57:21 EDT |
| sase--plans | [`sase--plans@70d565f`](https://github.com/sase-org/sase--plans/commit/70d565f31f61eb2248aec51325e3804608e2427f) | chore(plans): mark statistics\_tab plan done (sase-6y) | [sase-6y](README.md) | 2026-07-18 21:05:17 EDT |
