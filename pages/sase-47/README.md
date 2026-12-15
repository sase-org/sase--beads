# Bead: sase-47 — Agent Group Save And Revival Plan

[Bead Pages](../README.md) / sase-47

**Status:** ✓ closed · **Resolution:** (unrecorded) · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bryanbugyi34@gmail.com`
**Created:** 2026-05-27 11:53:35 EDT · **Closed:** 2026-05-27 13:49:29 EDT
**Plan:** [202605/agent\_group\_revival.md](https://github.com/sase-org/sase--plans/blob/main/202605/agent_group_revival.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202605/agent_group_revival.md][1] | derived from the plan's `bead_id:` frontmatter field |

[1]: https://github.com/sase-org/sase--plans/blob/main/202605/agent_group_revival.md

<!-- sase:links:end -->

## Notes

[2026-05-27T17:55:02Z · bryanbugyi34@gmail.com] COMMIT: bd23967fe

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [sase-47.1](sase-47.1.md) | Phase 1 - Core Group Archive Contract | ✓ closed | small | 2026-05-27 | 1 | 2 |
| [sase-47.2](sase-47.2.md) | Phase 2 - Non-Killing S Save/Dismiss Flow | ✓ closed | small | 2026-05-27 | 1 | 1 |
| [sase-47.3](sase-47.3.md) | Phase 3 - Revival Panel UI | ✓ closed | small | 2026-05-27 | 1 | 1 |
| [sase-47.4](sase-47.4.md) | Phase 4 - Group Revival Execution | ✓ closed | small | 2026-05-27 | 1 | 1 |
| [sase-47.5](sase-47.5.md) | Phase 5 - Polish, Visual Coverage, And Regression Pass | ✓ closed | small | 2026-05-27 | 1 | 1 |

## Lineage

```mermaid
flowchart TD
    n0["sase-47: Agent Group Save And Revival Plan [closed]"]
    n1["sase-47.1: Phase 1 - Core Group Archive Contract [closed]"]
    n2["sase-47.2: Phase 2 - Non-Killing S Save/Dismiss Flow [closed]"]
    n3["sase-47.3: Phase 3 - Revival Panel UI [closed]"]
    n4["sase-47.4: Phase 4 - Group Revival Execution [closed]"]
    n5["sase-47.5: Phase 5 - Polish, Visual Coverage, And Regression Pass [closed]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n0 --> n4
    n0 --> n5
    n1 -.-> n2
    n1 -.-> n3
    n1 -.-> n4
    n2 -.-> n5
    n3 -.-> n4
    n3 -.-> n5
    n4 -.-> n5
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-47.1](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-47.1/README.md) | [sase-47.1](sase-47.1.md) | 2 |
| [bbugyi200.athena.sase-47.2](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-47.2/README.md) | [sase-47.2](sase-47.2.md) | 1 |
| [bbugyi200.athena.sase-47.3](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-47.3/README.md) | [sase-47.3](sase-47.3.md) | 1 |
| [bbugyi200.athena.sase-47.4](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-47.4/README.md) | [sase-47.4](sase-47.4.md) | 1 |
| [bbugyi200.athena.sase-47.5](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-47.5/README.md) | [sase-47.5](sase-47.5.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase-core | [`sase-core@bb1c26a`](https://github.com/sase-org/sase-core/commit/bb1c26a3829bc49edf6ec43b4fc458c0246304b6) | feat: add saved agent group archive backend (sase-47.1) | [sase-47.1](sase-47.1.md) | 2026-05-27 12:25:20 EDT |
| sase | [`c598016`](https://github.com/sase-org/sase/commit/c598016e7402de0348e8ceab6935c9008af8da4d) | feat: add saved dismissed-agent group facade (sase-47.1) | [sase-47.1](sase-47.1.md) | 2026-05-27 12:30:37 EDT |
| sase | [`5d20c67`](https://github.com/sase-org/sase/commit/5d20c67579a30de947d43b35619594f74554b05f) | feat: add non-killing agent group save flow (sase-47.2) | [sase-47.2](sase-47.2.md) | 2026-05-27 12:56:03 EDT |
| sase | [`566f400`](https://github.com/sase-org/sase/commit/566f4000e4b86bbb02a26403dcc205b996e64052) | feat: add saved agent group revival panel (sase-47.3) | [sase-47.3](sase-47.3.md) | 2026-05-27 13:08:15 EDT |
| sase | [`95be995`](https://github.com/sase-org/sase/commit/95be995801991946cab61d03546d93c8895e6b07) | feat: revive saved agent groups (sase-47.4) | [sase-47.4](sase-47.4.md) | 2026-05-27 13:28:44 EDT |
| sase | [`e416320`](https://github.com/sase-org/sase/commit/e416320f42bfa704c36286d7f424da3231ad42f9) | feat: complete saved agent group revival polish (sase-47.5) | [sase-47.5](sase-47.5.md) | 2026-05-27 13:43:50 EDT |
