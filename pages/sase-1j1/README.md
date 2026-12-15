# Bead: sase-1j1 — Stop the fleet gateway snapshot stampede that melted apollo

[Bead Pages](../README.md) / sase-1j1

**Status:** ◐ in_progress · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.0yx](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.0yx.md) · **Assignee:** `sase-1j1.land`
**Created:** 2026-10-09 09:31:11 EDT
**Plan:** [202610/apollo\_gateway\_snapshot\_stampede.md](https://github.com/sase-org/sase--plans/blob/main/202610/apollo_gateway_snapshot_stampede.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202610/apollo_gateway_snapshot_stampede.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 8 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--plans/blob/main/202610/apollo_gateway_snapshot_stampede.md

<!-- sase:links:end -->

## Description

A slow fleet snapshot rebuild can no longer multiply into hundreds of concurrent index-scanning threads. The gateway runs at most one rebuild per scope, always keeps late results, backs off after failures, bounds its artifact-index work, and logs every build. The artifact index keeps its WAL bounded. Remote clients stop amplifying a slow host. apollo's gateway is restarted only after measurements show it stays healthy under athena's real polling.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [sase-1j1.1](sase-1j1.1.md) | Single-flight, back-off, and bounded index work in FleetReadService | ✓ closed | medium | 2026-10-09 | 1 | 1 |
| [sase-1j1.2](sase-1j1.2.md) | Artifact index WAL bounds and write batching | ✓ closed | medium | 2026-10-09 | 1 | 1 |
| [sase-1j1.3](sase-1j1.3.md) | Federation worker keeps host state and backs off slow hosts | ✓ closed | medium | 2026-10-09 | 1 | 1 |
| [sase-1j1.4](sase-1j1.4.md) | Gateway refresh telemetry and WAL housekeeping | ✓ closed | small | 2026-10-09 | 1 | 1 |
| [sase-1j1.5](sase-1j1.5.md) | sase fleet client stops amplifying slow hosts | ✓ closed | medium | 2026-10-09 | 1 | 1 |
| [sase-1j1.6](sase-1j1.6.md) | Gated apollo gateway restart and measured verification | ◐ in_progress | small | 2026-10-09 | 1 | 0 |

## Lineage

```mermaid
flowchart TD
    n0["sase-1j1: Stop the fleet gateway snapshot stampede that melted apollo [in_progress]"]
    n1["sase-1j1.1: Single-flight, back-off, and bounded index work in FleetReadService [closed]"]
    n2["sase-1j1.2: Artifact index WAL bounds and write batching [closed]"]
    n3["sase-1j1.3: Federation worker keeps host state and backs off slow hosts [closed]"]
    n4["sase-1j1.4: Gateway refresh telemetry and WAL housekeeping [closed]"]
    n5["sase-1j1.5: sase fleet client stops amplifying slow hosts [closed]"]
    n6["sase-1j1.6: Gated apollo gateway restart and measured verification [in_progress]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n0 --> n4
    n0 --> n5
    n0 --> n6
    n1 -.-> n4
    n1 -.-> n6
    n2 -.-> n4
    n2 -.-> n6
    n3 -.-> n6
    n4 -.-> n6
    n5 -.-> n6
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-1j1.1](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1j1.1/README.md) | [sase-1j1.1](sase-1j1.1.md) | 1 |
| [bbugyi200.athena.sase-1j1.2](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1j1.2/README.md) | [sase-1j1.2](sase-1j1.2.md) | 1 |
| [bbugyi200.athena.sase-1j1.3](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1j1.3/README.md) | [sase-1j1.3](sase-1j1.3.md) | 1 |
| [bbugyi200.athena.sase-1j1.4](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1j1.4.md) | [sase-1j1.4](sase-1j1.4.md) | 1 |
| [bbugyi200.athena.sase-1j1.5](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1j1.5.md) | [sase-1j1.5](sase-1j1.5.md) | 1 |
| [bbugyi200.athena.sase-1j1.6](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1j1.6/README.md) | [sase-1j1.6](sase-1j1.6.md) | 0 |
| [bbugyi200.athena.sase-1j1.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1j1.land/README.md) | [sase-1j1](README.md) | 0 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase-core | [`sase-core@6e56fd5`](https://github.com/sase-org/sase-core/commit/6e56fd514d0a1c1baee5c9edd347bb5921a99238) | fix(federation-worker): keep host state across replace\_config and back off slow hosts | [sase-1j1.3](sase-1j1.3.md) | 2026-10-09 10:18:34 EDT |
| sase-core | [`sase-core@1c08f09`](https://github.com/sase-org/sase-core/commit/1c08f09787ffcac991437a3b0cb9b3ea57091117) | feat(agent-scan): bound index WAL growth and batch self-heal repairs | [sase-1j1.2](sase-1j1.2.md) | 2026-10-09 10:30:00 EDT |
| sase-core | [`sase-core@c02edc5`](https://github.com/sase-org/sase-core/commit/c02edc5bbfa8875733c9f689eedee9fc240eda74) | feat(fleet-reads): bound refresh stampedes with single in-flight build and backoff | [sase-1j1.1](sase-1j1.1.md) | 2026-10-09 10:31:50 EDT |
| sase-core | [`sase-core@d1275df`](https://github.com/sase-org/sase-core/commit/d1275df2d06c0001fb5c7090d92e103b6e5d6fd4) | feat(gateway): log fleet snapshot builds and checkpoint oversized index WAL | [sase-1j1.4](sase-1j1.4.md) | 2026-10-09 11:06:53 EDT |
| sase | [`d7c4958`](https://github.com/sase-org/sase/commit/d7c495855154f1e3ff62beec3a16e56cd8b9de86) | fix(fleet): stop sase fleet client amplifying slow hosts | [sase-1j1.5](sase-1j1.5.md) | 2026-10-09 11:27:17 EDT |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:114--code][1] | Check whether the active artifact-index epic caused the marker-index call-count failure | 1 |
| read-by | [agent:12g][2] | Determine whether current log failures duplicate existing work or belong to its causal scope | 1 |
| read-by | [agent:research.46.cld][3] | Context for fleet refresh epic containing d7c4958551 for research report | 2 |
| read-by | [agent:research.46.grk][4] | Need existing remote Agents-tab parity scope, remaining fleet gaps, and resource-related beads before recommending MacBook TUI driver design | 2 |
| read-by | [agent:sase-1j1.1][5] | Need epic DECISIONS for phase work | 2 |
| read-by | [agent:sase-1j1.2][6] | epic decisions and scope | 1 |
| read-by | [agent:sase-1j1.3][7] | epic decisions | 2 |
| read-by | [agent:sase-1j1.5--1][8] | Need epic DECISIONS and plan scope | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.114.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.12g/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.46.cld/README.md
[4]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.46.grk/README.md
[5]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1j1.1/README.md
[6]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1j1.2/README.md
[7]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1j1.3/README.md
[8]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1j1.5.md

<!-- sase:referenced-by:end -->
