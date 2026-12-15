# Bead: sase-16e — Self-healing agent workspace preparation

[Bead Pages](../README.md) / sase-16e

**Status:** ◐ in_progress · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.0pc](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.0pc.md) · **Assignee:** `sase-16e.land`
**Created:** 2026-09-22 12:13:28 EDT
**Plan:** [202609/self\_healing\_workspace\_prep.md](https://github.com/sase-org/sase--plans/blob/main/202609/self_healing_workspace_prep.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202609/self_healing_workspace_prep.md][1] | derived from the plan's `bead_id:` frontmatter field |
| related | [bead:sase-1p9][2] | Epic sase-16e.3 made setup failures release (not hold) the workspace; this cascade is the missing refusal memory on top of that release |

_Plus 6 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--plans/blob/main/202609/self_healing_workspace_prep.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1p9/README.md

<!-- sase:links:end -->

## Description

A new SASE agent launch into a numbered ephemeral workspace never fails because of state an earlier run left behind (unpublishable sidecar commits, merge/rebase conflicts, in-progress git operations, dirty or diverged checkouts). Old state is rescued durably outside the workspace on a best-effort basis, the workspace is healed or re-created from the primary checkout, and the bead-merge bug that triggered the original failure is fixed at its root.

## Notes

[2026-09-22T22:21:26Z · sase-16k.land] DISCOVERED ISSUE: 505934a63 (sase-16e.3) renamed _delete_paths_in_background to public delete_paths_in_background in src/sase/_linked_repo_workspaces.py, but all callers remain in-file, so just check fails at lint (symvision) on master d21b9453e (sase-16k land agent, tool run 2a16ffe8176d7a748b193c66b8a07776). Tracked as task sase-16l. If phase sase-16e.5 needs the public name, add an --epic-symbol entry; otherwise re-privatize.

[2026-09-22T23:59:37Z · sase-16h.land] DISCOVERED ISSUE: tests/test_agent_artifact_directory_operation_audit.py::test_artifact_directory_operation_sites_are_reviewed fails on master: the audit finds two unreviewed artifact-directory operation sites, src/sase/_linked_repo_workspaces.py:move_aside_for_background_delete and src/sase/workspace_provider/_utils_checkout.py:_remove_corrupt_checkout, both introduced by 505934a63 (sase-16e.3). Reproduced in Master Gate run 35793653133 (b5e112a2b, shard 6) and in the sase-16h land scoped lane at 4022cfe59 (tool run 88b57c647bf8edb75888d0ab82941a13). Remedy: review both sites and add them to the audit's reviewed-site set (or route them through a reviewed helper). Found by sase-16h.land.

[2026-09-23T01:24:07Z · sase-169.land] DISCOVERED ISSUE: (found by sase-169.land; proposed by phase bead sase-169.5, note #4) tests/test_agent_artifact_directory_operation_audit.py::test_artifact_directory_operation_sites_are_reviewed fails deterministically at master 4be75a3d4 (isolated run in workspace sase_16). Unreviewed sites src/sase/workspace_provider/_utils_checkout.py:_remove_corrupt_checkout and src/sase/_linked_repo_workspaces.py:move_aside_for_background_delete were both introduced by 505934a63 (SASE_BEAD sase-16e.3, feat(axe): re-create managed workspace with reclone), and the reviewed site _utils_checkout.py:ensure_git_clone_at no longer matches. Remedy: review the new directory-operation sites and update the audit's reviewed-site set in the same change. Related: sase-16l (symvision unused-public delete_paths_in_background in the same module).

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [sase-16e.1](sase-16e.1.md) | Durable rescue store and non-refusing sidecar eviction | ✓ closed | medium | 2026-09-22 | 1 | 1 |
| [sase-16e.2](sase-16e.2.md) | Self-healing checkout preparation for numbered workspaces | ✓ closed | medium | 2026-09-22 | 1 | 1 |
| [sase-16e.3](sase-16e.3.md) | Last-resort workspace re-creation and non-holding setup failures | ✓ closed | medium | 2026-09-22 | 1 | 1 |
| [sase-16e.4](sase-16e.4.md) | Order-preserving bead event stream merge in sase-core | ✓ closed | medium | 2026-09-22 | 1 | 1 |
| [sase-16e.5](sase-16e.5.md) | Bead sync rollback and wedged-clone healing | ◐ in_progress | medium | 2026-09-22 | 1 | 1 |
| [sase-16e.6](sase-16e.6.md) | Truthful setup-failure reporting | ✓ closed | small | 2026-09-22 | 1 | 1 |

## Lineage

```mermaid
flowchart TD
    n0["sase-16e: Self-healing agent workspace preparation [in_progress]"]
    n1["sase-16e.1: Durable rescue store and non-refusing sidecar eviction [closed]"]
    n2["sase-16e.2: Self-healing checkout preparation for numbered workspaces [closed]"]
    n3["sase-16e.3: Last-resort workspace re-creation and non-holding setup failures [closed]"]
    n4["sase-16e.4: Order-preserving bead event stream merge in sase-core [closed]"]
    n5["sase-16e.5: Bead sync rollback and wedged-clone healing [in_progress]"]
    n6["sase-16e.6: Truthful setup-failure reporting [closed]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n0 --> n4
    n0 --> n5
    n0 --> n6
    n1 -.-> n2
    n2 -.-> n3
    n4 -.-> n5
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-16e.1](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-16e.1/README.md) | [sase-16e.1](sase-16e.1.md) | 1 |
| [bbugyi200.athena.sase-16e.2](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-16e.2/README.md) | [sase-16e.2](sase-16e.2.md) | 1 |
| [bbugyi200.athena.sase-16e.3](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-16e.3/README.md) | [sase-16e.3](sase-16e.3.md) | 1 |
| [bbugyi200.athena.sase-16e.4](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-16e.4/README.md) | [sase-16e.4](sase-16e.4.md) | 1 |
| [bbugyi200.athena.sase-16e.5](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-16e.5/README.md) | [sase-16e.5](sase-16e.5.md) | 1 |
| [bbugyi200.athena.sase-16e.6](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-16e.6/README.md) | [sase-16e.6](sase-16e.6.md) | 1 |
| [bbugyi200.athena.sase-16e.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-16e.land/README.md) | [sase-16e](README.md) | 0 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase-core | [`sase-core@9ea034c`](https://github.com/sase-org/sase-core/commit/9ea034c8117ad63cdcd274416ac5be82200bb9bc) | fix(beads): order-preserving event-stream merge with pure-reorder tolerance | [sase-16e.4](sase-16e.4.md) | 2026-09-22 12:35:20 EDT |
| sase | [`ce730ca`](https://github.com/sase-org/sase/commit/ce730ca1b38f63fb90daaf8584625aad2dc20f69) | feat(beads): bead sync rollback and wedged-clone healing | [sase-16e.5](sase-16e.5.md) | 2026-09-22 13:04:23 EDT |
| sase | [`1a96a22`](https://github.com/sase-org/sase/commit/1a96a22f171c845da339870d6cf054828dbf655f) | fix(ace-runner): recorded errors beat synthetic fallback; truthful runner output ordering | [sase-16e.6](sase-16e.6.md) | 2026-09-22 13:05:22 EDT |
| sase | [`f42a6f9`](https://github.com/sase-org/sase/commit/f42a6f964af6ab0cfaf22dca5115585b92d966c4) | feat(workspace): durable rescue store and non-refusing sidecar eviction | [sase-16e.1](sase-16e.1.md) | 2026-09-22 14:44:03 EDT |
| sase | [`496bd7f`](https://github.com/sase-org/sase/commit/496bd7fbda22b867e246bf10d1f378815fb416cd) | feat(workspace): self-healing checkout preparation for numbered workspaces | [sase-16e.2](sase-16e.2.md) | 2026-09-22 16:00:21 EDT |
| sase | [`505934a`](https://github.com/sase-org/sase/commit/505934a639b318b995bab43a98925e67150e4705) | feat(axe): re-create managed workspace with reclone on preparation failure | [sase-16e.3](sase-16e.3.md) | 2026-09-22 17:02:04 EDT |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:64][1] | Check whether workspace self-healing changes causally own the attachment identity mismatch | 1 |
| read-by | [agent:sase-16e.3][2] | parent epic status | 1 |
| read-by | [agent:sase-16e.4][3] | Need parent epic plan and design context for sase-16e.4 | 1 |
| read-by | [agent:sase-16e.5][4] | Need parent epic scope for bead-sync phase | 1 |
| read-by | [agent:sase-16h.land][5] | Need the epic scope to attach a causally linked discovered issue | 2 |
| read-by | [agent:sase-16k.land][6] | Check whether epic that introduced delete_paths_in_background symvision failure is still active | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.64/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-16e.3/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-16e.4/README.md
[4]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-16e.5/README.md
[5]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-16h.land/README.md
[6]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-16k.land/README.md

<!-- sase:referenced-by:end -->
