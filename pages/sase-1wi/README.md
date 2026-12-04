# Bead: sase-1wi — Bound the ToolRun store WAL and stop refused monitor starts from failing sessions

[Bead Pages](../README.md) / sase-1wi

**Status:** ◐ in_progress · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1jw](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.1jw.md) · **Assignee:** `sase-1wi.land`
**Created:** 2026-12-04 07:11:37 EST
**Plan:** [202612/tool\_run\_store\_wal\_bound.md](https://github.com/sase-org/sase--plans/blob/main/202612/tool_run_store_wal_bound.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/tool_run_store_wal_bound.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--plans/blob/main/202612/tool_run_store_wal_bound.md

<!-- sase:links:end -->

## Description

The ToolRun store's WAL stays bounded, so cold opens no longer run a long WAL recovery that exceeds store busy budgets. `sase monitor start` joins survive brief store contention. A monitor refused during its starter's turn no longer reports the whole session as failed.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [sase-1wi.1](sase-1wi.1.md) | Keep the ToolRun store WAL bounded (sase-core) | ✓ closed | medium | 2026-12-04 | 1 | 1 |
| [sase-1wi.2](sase-1wi.2.md) | Give monitor-start ToolRun join operations a real busy budget (sase) | ✓ closed | small | 2026-12-04 | 1 | 1 |
| [sase-1wi.3](sase-1wi.3.md) | A monitor refused during its starter's turn does not fail the session (sase) | ◐ in_progress | medium | 2026-12-04 | 1 | 0 |

## Lineage

```mermaid
flowchart TD
    n0["sase-1wi: Bound the ToolRun store WAL and stop refused monitor starts from failing sessions [in_progress]"]
    n1["sase-1wi.1: Keep the ToolRun store WAL bounded (sase-core) [closed]"]
    n2["sase-1wi.2: Give monitor-start ToolRun join operations a real busy budget (sase) [closed]"]
    n3["sase-1wi.3: A monitor refused during its starter's turn does not fail the session (sase) [in_progress]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-1wi.1](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1wi.1/README.md) | [sase-1wi.1](sase-1wi.1.md) | 1 |
| [bbugyi200.athena.sase-1wi.2](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1wi.2/README.md) | [sase-1wi.2](sase-1wi.2.md) | 1 |
| [bbugyi200.athena.sase-1wi.3](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1wi.3/README.md) | [sase-1wi.3](sase-1wi.3.md) | 0 |
| [bbugyi200.athena.sase-1wi.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1wi.land/README.md) | [sase-1wi](README.md) | 0 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase-core | [`sase-core@9311bc4`](https://github.com/sase-org/sase-core/commit/9311bc4b1bff8dad8cc013484d2d988ae19ea163) | feat(tool-run): keep the ToolRun store WAL bounded | [sase-1wi.1](sase-1wi.1.md) | 2026-12-04 07:54:11 EST |
| sase | [`74494cc`](https://github.com/sase-org/sase/commit/74494cc12cc2c4f369c992b5787d77e5f0b762c4) | feat(monitor): give monitor-start ToolRun joins a real busy budget | [sase-1wi.2](sase-1wi.2.md) | 2026-12-04 08:02:19 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1wi.1][1] | Need epic scope and decisions | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1wi.1/README.md

<!-- sase:referenced-by:end -->
