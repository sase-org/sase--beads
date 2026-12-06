# Bead: sase-1wq — Managed workspaces survive a lost origin without stranding or destroying work

[Bead Pages](../README.md) / sase-1wq

**Status:** ◐ in_progress · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1ko](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.1ko.md) · **Assignee:** `sase-1wq.land`
**Created:** 2026-12-06 15:09:49 EST
**Plan:** [202612/managed\_workspace\_origin\_loss.md](https://github.com/sase-org/sase--plans/blob/main/202612/managed_workspace_origin_loss.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/managed_workspace_origin_loss.md][1] | derived from the plan's `bead_id:` frontmatter field |

[1]: https://github.com/sase-org/sase--plans/blob/main/202612/managed_workspace_origin_loss.md

<!-- sase:links:end -->

## Description

A managed checkout whose origin was removed self-heals on next use, one bad slot never blocks claims or leases, a run can never finish with unpushed commits it cannot see, and no SASE path deletes or resets away local-only commits without a durable copy.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [sase-1wq.1](sase-1wq.1.md) | Restore a missing origin on managed checkouts | ✓ closed | medium | 2026-12-06 | 1 | 2 |
| [sase-1wq.2](sase-1wq.2.md) | Skip slots that fail materialization | ✓ closed | small | 2026-12-06 | 1 | 1 |
| [sase-1wq.3](sase-1wq.3.md) | Preserve local-only commits before replacing or resetting a checkout | ✓ closed | medium | 2026-12-06 | 1 | 1 |
| [sase-1wq.4](sase-1wq.4.md) | Fail closed when a managed checkout has no remote baseline | ◐ in_progress | medium | 2026-12-06 | 1 | 1 |

## Lineage

```mermaid
flowchart TD
    n0["sase-1wq: Managed workspaces survive a lost origin without stranding or destroying work [in_progress]"]
    n1["sase-1wq.1: Restore a missing origin on managed checkouts [closed]"]
    n2["sase-1wq.2: Skip slots that fail materialization [closed]"]
    n3["sase-1wq.3: Preserve local-only commits before replacing or resetting a checkout [closed]"]
    n4["sase-1wq.4: Fail closed when a managed checkout has no remote baseline [in_progress]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n0 --> n4
    n1 -.-> n4
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-1wq.1](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1wq.1.md) | [sase-1wq.1](sase-1wq.1.md) | 2 |
| [bbugyi200.athena.sase-1wq.2](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1wq.2/README.md) | [sase-1wq.2](sase-1wq.2.md) | 1 |
| [bbugyi200.athena.sase-1wq.3](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1wq.3/README.md) | [sase-1wq.3](sase-1wq.3.md) | 1 |
| [bbugyi200.athena.sase-1wq.4](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1wq.4.md) | [sase-1wq.4](sase-1wq.4.md) | 1 |
| [bbugyi200.athena.sase-1wq.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1wq.land/README.md) | [sase-1wq](README.md) | 0 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`54b6b0b`](https://github.com/sase-org/sase/commit/54b6b0b64322e5204e62fedaef7aca24b9a2cb4b) | fix(workspaces): skip slots after materialization failures | [sase-1wq.2](sase-1wq.2.md) | 2026-12-06 16:11:25 EST |
| sase | [`8c836e2`](https://github.com/sase-org/sase/commit/8c836e29fdc43345cb48a2d8afe7b52e5f88c7e3) | fix(workspace): preserve local commits before checkout replacement | [sase-1wq.3](sase-1wq.3.md) | 2026-12-06 16:27:30 EST |
| sase-core | [`sase-core@0a0f934`](https://github.com/sase-org/sase-core/commit/0a0f93414f97c48ce9c7c59115b5eecb4dd92a5f) | feat(managed-origin): restore missing origin from primary URL | [sase-1wq.1](sase-1wq.1.md) | 2026-12-06 16:52:59 EST |
| sase | [`916f8cd`](https://github.com/sase-org/sase/commit/916f8cd1a33982e49fd8add69a6eca76d434f0a2) | feat(workspace): restore missing origin on managed checkouts | [sase-1wq.1](sase-1wq.1.md) | 2026-12-06 16:53:59 EST |
| sase | [`1b704fa`](https://github.com/sase-org/sase/commit/1b704fa41f5ddda525ef05a1da0ca268da47ea30) | feat(commit): fail closed when a managed checkout has no remote baseline | [sase-1wq.4](sase-1wq.4.md) | 2026-12-06 18:40:53 EST |
