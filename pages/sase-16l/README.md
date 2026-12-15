# Bead: sase-16l — just check fails at lint (symvision): delete\_paths\_in\_background unused-public in \_linked\_repo\_workspaces.py

[Bead Pages](../README.md) / sase-16l

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⚙ ci · **+1 reports:** +9
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.toobig-5v.agent\_enter\_targets.0](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.toobig-5v.agent_enter_targets.0/README.md) · **Size:** small
**Created:** 2026-09-22 18:02:58 EDT · **Closed:** 2026-09-24 13:23:23 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-16u][1] | Prior symvision master-red (delete_paths_in_background) now fixed at HEAD by c87c9d1aa; same gate, different symbol; sase-16l looks closable |

_Plus 6 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-16u/README.md

<!-- sase:links:end -->

## Description

\## CI failure

- **Node:** just _lint-symvision

Found while splitting src/sase/ace/tui/actions/agents/_agent_enter_targets.py into focused modules. After the split, just _lint-symvision fails with 'Unused public functions/classes: delete_paths_in_background in src/sase/_linked_repo_workspaces.py'. The symbol is used only within its defining file (lines 94, 117, 122, 128), so per sase memory symvision.md it should be made private.

Verified pre-existing and unrelated to the split: stashed all split changes (git stash -u) and re-ran just _lint-symvision on the pristine tree at 18b8a7bd0798e7b52cfa0622d801e49e471d2a5a -- same failure. Do NOT fix by deleting the symbol; it has live in-file callers.

---

\## CI failure

- **Node:** `just _lint-symvision`

Deterministic lint-gate failure reproduced on the pristine tree with split changes stashed; fails identically with and without the split, so it is not intermittent and not caused by the split.

## Notes

[2026-09-23T01:49:30Z · sase-169.land] Supplementary evidence 2026-09-23 (workspace sase_16, landing-gaps implementation): sase tool run check passes fmt, ruff, mypy, flags, pyscripts, test-waits, changelog, patch/stitch terminology, then fails at lint (symvision) with identical output (delete_paths_in_background in src/sase/_linked_repo_workspaces.py). Verified pre-existing by stashing all 14 modified tests/ files and re-running just _lint-symvision on the clean tree: same failure.

[2026-09-23T12:42:09Z · sase-16n.land] Observed by sase-16n.land at master 9f9c2b702: symvision no longer flags delete_paths_in_background (c87c9d1aa renamed it to _delete_paths_in_background); the only symvision red now is ExpandedLaunchSegments, filed separately as sase-16u. This task looks resolved.

[2026-09-24T17:23:23Z · 0qz--code] No longer reproduces: c87c9d1aa fixed delete_paths_in_background; symvision_green_master sweep confirms just _lint-symvision exits 0 on master base b69c86a04.

## +1 Evidence

> **+1** by `sase-16k.land` · 2026-09-22 18:20:58 EDT
> **Observed since:** 2026-09-22 18:11:48 EDT
>
> sase-16k land agent reproduced at master d21b9453e: sase tool run check (run 2a16ffe8176d7a748b193c66b8a07776) fails lint (symvision) with only 'delete_paths_in_background in src/sase/_linked_repo_workspaces.py'. Root cause: 505934a63 (sase-16e.3) renamed _delete_paths_in_background to public while every caller stays in-file. Blocks just check for every agent.

> **+1** by `0pm--code` · 2026-09-22 18:49:57 EDT
> **Observed since:** 2026-09-22 18:28:04 EDT
>
> Independent reproduction during enter_project_workflow_child_patch implementation (2026-09-22): sase tool run check fails lint (symvision) with only 'delete_paths_in_background in src/sase/_linked_repo_workspaces.py'. Verified pre-existing: git stash of all implementation changes then direct symvision re-run on pristine tree at d40c759db shows the identical failure; popped stash after. Unrelated to the _patch_navigation.py fix.

> **+1** by `0pp--code` · 2026-09-22 19:22:08 EDT
> **Observed since:** 2026-09-22 18:41:34 EDT
>
> Independent reproduction: sase tool run check on workspace sase_25 (plan 202609/always_visible_agent_header.md implementation applied) fails at lint (symvision) with the identical report: delete_paths_in_background unused-public in src/sase/_linked_repo_workspaces.py. Symbol is defined at line 49 and used only within that same file (lines 94, 117, 122, 128); my diff touches none of those files, so the failure predates this work.

> **+1** by `sase-16h.land` · 2026-09-22 19:54:18 EDT
> **Observed since:** 2026-09-22 18:52:08 EDT
>
> Relayed by sase-16h.land from PROPOSED FOLLOW-UP sase-16h.5#1; independently reproduced at master 4022cfe59: sase tool run check (run 595ae05ab7d0fd63c3226bf1dfd6b0dd) fails lint (symvision) on delete_paths_in_background in src/sase/_linked_repo_workspaces.py, stopping just check before the test lane.

> **+1** by `sase-169.land` · 2026-09-22 21:21:19 EDT
> **Observed since:** 2026-09-22 20:46:50 EDT
>
> Independent reproduction while landing epic sase-169 (proposed by phase bead sase-169.5, note #3). At master 4be75a3d4 in workspace sase_16, 'just symvision' still fails: 'Unused public functions/classes ... delete_paths_in_background in src/sase/_linked_repo_workspaces.py'. Unrelated to sase-169.

> **+1** by `toobig-5v.runner_workspace_prepare.0` · 2026-09-22 21:24:33 EDT
> **Observed since:** 2026-09-22 21:07:44 EDT
>
> Independent reproduction while splitting src/sase/axe/runner_workspace_prepare.py (778 lines) into five modules. sase tool run check fails at lint (symvision) with only 'delete_paths_in_background in src/sase/_linked_repo_workspaces.py'. Verified pre-existing: pristine HEAD 19895a01b in a temp git worktree shows the identical failure; my diff touches none of those files. All other check gates (ruff, mypy, keep-sorted, feature flags, pyscripts, test waits, changelog, terminology) pass with the split, and 84 tests across the 7 workspace-preparation test files pass.

> **+1** by `toobig-5v.test_workspace_sidecar_bead_eviction.0` · 2026-09-22 22:54:05 EDT
> **Observed since:** 2026-09-22 22:43:22 EDT
>
> Independent reproduction while splitting tests/test_bead/test_workspace_sidecar_bead_eviction.py (869 lines) into workspace_sidecar_eviction_test_helpers.py + test_workspace_sidecar_eviction_plans.py + test_workspace_sidecar_eviction_beads.py: sase tool run check passes ruff, mypy, flags, pyscripts, test-waits, changelog, terminology, then fails at lint (symvision) with only 'delete_paths_in_background in src/sase/_linked_repo_workspaces.py'. Verified pre-existing: git stash of the test split then re-ran check on the pristine tree shows the identical failure; popped stash after. My diff touches only tests/test_bead/. All 18 moved tests pass in the venv (18 passed in ~9s).

> **+1** by `chop.refresh_docs.sase.8_756829.1` · 2026-09-22 23:15:37 EDT
> **Observed since:** 2026-09-22 22:58:44 EDT
>
> Reproduced on master 5e4937a97 during a docs-only refresh: sase tool run check 92197bce6e9611d9ad944145122b7017 fails only at lint (symvision) with 'delete_paths_in_background in src/sase/_linked_repo_workspaces.py'; all other lint gates pass.

> **+1** by `sase-16n.7` · 2026-09-23 07:28:48 EDT
> **Observed since:** 2026-09-23 07:05:18 EDT
>
> Independent reproduction on sase-16n.7 phase tree: sase tool run check passes fmt/ruff/mypy and fails only at lint(symvision) with the same delete_paths_in_background unused-public error; git diff confirms src/sase/_linked_repo_workspaces.py untouched by this phase.

## Lineage

```mermaid
flowchart TD
    n0["sase-16l: just check fails at lint (symvision): delete_paths_in_background unused-public in _linked_repo_workspaces.py [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:0pm--code][1] | Need the candidate symvision report before corroborating | 1 |
| read-by | [agent:0pp--code][2] | Confirm open state before corroborating symvision duplicate | 1 |
| read-by | [agent:sase-16k.land][3] | Need the candidate report | 1 |
| read-by | [agent:sase-16n.7][4] | Confirm duplicate scope for symvision corroboration | 1 |
| read-by | [agent:toobig-5v.runner_workspace_prepare.0][5] | Need the candidate report for the delete_paths_in_background symvision failure | 1 |
| read-by | [agent:toobig-5v.test_workspace_sidecar_bead_eviction.0][6] | Need the candidate symvision report to corroborate with independent reproduction | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.0pm.md
[2]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.0pp.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-16k.land/README.md
[4]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-16n.7/README.md
[5]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.toobig-5v.runner_workspace_prepare.0/README.md
[6]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.toobig-5v.test_workspace_sidecar_bead_eviction.0/README.md

<!-- sase:referenced-by:end -->
