# Bead: sase-74 — Clan-scoped Agent Cleanup

[Bead Pages](../README.md) / sase-74

**Status:** ✓ closed · **Resolution:** (unrecorded) · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bryanbugyi34@gmail.com`
**Created:** 2026-07-19 08:16:32 EDT · **Closed:** 2026-07-19 10:13:39 EDT
**Plan:** [202607/agent\_cleanup\_clan\_scope.md](https://github.com/sase-org/sase--plans/blob/main/202607/agent_cleanup_clan_scope.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202607/agent_cleanup_clan_scope.md][1] | derived from the plan's `bead_id:` frontmatter field |

[1]: https://github.com/sase-org/sase--plans/blob/main/202607/agent_cleanup_clan_scope.md

<!-- sase:links:end -->

## Description

The Agent Cleanup panel can target whole clans or individual clan members within the current tribe, with planner-backed previews, a beautiful clan chooser modal, and the same confirm/execute funnel that every other cleanup scope already uses.

## Notes

[2026-07-19T14:17:27Z · bryanbugyi34@gmail.com] COMMIT: d38f2e4

[2026-07-30T22:06:58Z · bryanbugyi34@gmail.com] [2026-07-19T14:16:57Z · bryanbugyi34@gmail.com] (restored 2026-07-30) COMMIT: 8c5af7c7c

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [sase-74.1](sase-74.1.md) | Clan scope in the cleanup planner core | ✓ closed | small | 2026-07-19 | 1 | 2 |
| [sase-74.2](sase-74.2.md) | Clan chooser modal and panel integration | ✓ closed | small | 2026-07-19 | 1 | 1 |
| [sase-74.3](sase-74.3.md) | End-to-end hardening and visual polish | ✓ closed | small | 2026-07-19 | 1 | 1 |

## Lineage

```mermaid
flowchart TD
    n0["sase-74: Clan-scoped Agent Cleanup [closed]"]
    n1["sase-74.1: Clan scope in the cleanup planner core [closed]"]
    n2["sase-74.2: Clan chooser modal and panel integration [closed]"]
    n3["sase-74.3: End-to-end hardening and visual polish [closed]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n1 -.-> n2
    n2 -.-> n3
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-74.1](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-74.1/README.md) | [sase-74.1](sase-74.1.md) | 2 |
| [bbugyi200.athena.sase-74.2](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-74.2/README.md) | [sase-74.2](sase-74.2.md) | 1 |
| [bbugyi200.athena.sase-74.3](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-74.3/README.md) | [sase-74.3](sase-74.3.md) | 1 |
| [bbugyi200.athena.sase-74.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-74.land.md) | [sase-74](README.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase-core | [`sase-core@9d561ea`](https://github.com/sase-org/sase-core/commit/9d561eaa69cd67b6fff0af3ce695982b5a1f3250) | feat(agent-cleanup): add clan planning scope (sase-74.1) | [sase-74.1](sase-74.1.md) | 2026-07-19 08:44:20 EDT |
| sase | [`dc0fa09`](https://github.com/sase-org/sase/commit/dc0fa09f9bb986d88ad22c67f91ab020ce1a63fd) | feat(agent-cleanup): mirror clan planning scope (sase-74.1) | [sase-74.1](sase-74.1.md) | 2026-07-19 08:45:17 EDT |
| sase | [`b14df54`](https://github.com/sase-org/sase/commit/b14df5461b865919395e07ca5639c6b2e25d5fe0) | feat(agent-cleanup): add clan cleanup chooser (sase-74.2) | [sase-74.2](sase-74.2.md) | 2026-07-19 09:33:10 EDT |
| sase | [`d4087b0`](https://github.com/sase-org/sase/commit/d4087b08e15cb52eb5a20650adf1e319d1224685) | fix(ace): polish clan cleanup guidance (sase-74.3) | [sase-74.3](sase-74.3.md) | 2026-07-19 09:54:10 EDT |
| sase | [`a9065c2`](https://github.com/sase-org/sase/commit/a9065c25eaaf49de3ad5f5b45bc46237e9db11d7) | docs: document clan-scoped agent cleanup (sase-74) | [sase-74](README.md) | 2026-07-19 10:17:05 EDT |
| sase--plans | [`sase--plans@8d470da`](https://github.com/sase-org/sase--plans/commit/8d470da8f03f2cca2dcf850c4f260c6cf051d060) | docs: mark clan cleanup epic complete (sase-74) | [sase-74](README.md) | 2026-07-19 10:17:27 EDT |
