# Bead: sase-7h — Group-aware agent completion for %wait and

[Bead Pages](../README.md) / sase-7h

**Status:** ✓ closed · **Resolution:** (unrecorded) · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bryanbugyi34@gmail.com`
**Created:** 2026-07-19 12:50:46 EDT · **Closed:** 2026-07-19 13:47:50 EDT
**Plan:** [202607/agent\_group\_completion.md](https://github.com/sase-org/sase--plans/blob/main/202607/agent_group_completion.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202607/agent_group_completion.md][1] | derived from the plan's `bead_id:` frontmatter field |

[1]: https://github.com/sase-org/sase--plans/blob/main/202607/agent_group_completion.md

<!-- sase:links:end -->

## Description

Completion menus in the ACE prompt input and the xprompt LSP offer agents, agent families, agent clans, and @tribes for %wait and #fork, with each entry's kind unmistakable at a glance.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [sase-7h.1](sase-7h.1.md) | Kind-aware agent catalog and LSP completion | ✓ closed | small | 2026-07-19 | 1 | 2 |
| [sase-7h.2](sase-7h.2.md) | Group-aware prompt-input completion menu | ✓ closed | small | 2026-07-19 | 1 | 1 |

## Lineage

```mermaid
flowchart TD
    n0["sase-7h: Group-aware agent completion for %wait and [closed]"]
    n1["sase-7h.1: Kind-aware agent catalog and LSP completion [closed]"]
    n2["sase-7h.2: Group-aware prompt-input completion menu [closed]"]
    n0 --> n1
    n0 --> n2
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-7h.1](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-7h.1/README.md) | [sase-7h.1](sase-7h.1.md) | 2 |
| [bbugyi200.athena.sase-7h.2](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-7h.2/README.md) | [sase-7h.2](sase-7h.2.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase-core | [`sase-core@1c28bc2`](https://github.com/sase-org/sase-core/commit/1c28bc2ee2e6d3789ba3d91bbf74ea058d0b9742) | feat(editor): complete grouped agent references in the LSP (sase-7h.1) | [sase-7h.1](sase-7h.1.md) | 2026-07-19 13:19:35 EDT |
| sase | [`390a7f1`](https://github.com/sase-org/sase/commit/390a7f1ea528e2650375d8a9805396e1b2623658) | feat(editor): add kind-aware agent catalog entries (sase-7h.1) | [sase-7h.1](sase-7h.1.md) | 2026-07-19 13:20:12 EDT |
| sase | [`4d7c9aa`](https://github.com/sase-org/sase/commit/4d7c9aac3aa01947fe4e261c7cccbffa22614991) | feat(ace): add group-aware prompt target completion (sase-7h.2) | [sase-7h.2](sase-7h.2.md) | 2026-07-19 13:22:52 EDT |
