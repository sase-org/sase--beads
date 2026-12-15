# Bead: sase-vf — #git: setup skips the sase-q0 occupancy guard and writes no occupant record, unlike its #gh: mirror

[Bead Pages](../README.md) / sase-vf

**Status:** ✓ closed · **Resolution:** canceled · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-vd.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-vd.land.md) · **Size:** medium
**Created:** 2026-08-28 21:52:59 EDT · **Closed:** 2026-09-18 14:52:08 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-qc][1] | Both close sase-q0 occupancy-guard gaps in destructive workspace preparation paths; sase-qc covered sase workspace open-clean, sase-vf covers the #git: setup step. |
| related | [bead:sase-vp][2] | Adjacent agents_sync/git setup defect surfaced in the same window; a worker touching the #git: setup path may collide with the _noninteractive_git_env change proposed here. |

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-qc/README.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-vp/README.md

<!-- sase:links:end -->

## Description

`#git:` setup and `#gh:` setup are documented mirrors, but only `#gh:` participates in
the sase-q0 workspace-occupancy guard. `src/sase/scripts/git_setup.py` never calls
`ensure_workspace_not_occupied` before the workflow's `prepare`/`checkout` steps and
never calls `write_occupant_record` after taking a claim, while
`sase-github/src/sase_github/scripts/gh_setup.py` does both. `git_setup` also lacks
gh_setup's `_materialize_or_release` wrapper, so a failure inside
`ensure_workspace_checkout` on the allocate branch leaks the claim it just took.

Consequence: the `#git:` workflow can be handed a checkout that a live agent still
occupies, and its `prepare` step stashes and rebases that tree unconditionally — the
exact destructive shape epic sase-q0 built the guard to stop. Because no occupant marker
is written either, only one of the guard's two sources of truth exists for `#git:`
workspaces.

FOUND BY: proposed by phase bead sase-vd.1 (epic sase-vd, "One workspace per agent
family") as note #1, and confirmed by the sase-vd land agent while verifying the epic.
The land agent fixed the other half of that note as epic work (commit on master: the
allocate and pinned branches now claim with `os.getppid()` and pass a `cl_name` plus a
`git-setup` caller tag, so the identity-checked release step from sase-vd.4 can free the
row it took). The occupancy-guard and occupant-record halves stayed out of the epic
because they close a pre-existing sase-q0 gap in `#git:`, not a hole this epic opened.

REMEDIATION: mirror gh_setup — run `ensure_workspace_not_occupied` in front of
`prepare`/`checkout` on every branch, releasing the slot the step just claimed when the
guard refuses; write an occupant record for `workspace_num > 1` on the non-pre-allocated
branches; and wrap the materialize step so a failed checkout releases the claim.

---

\## Bug

- **Location:** `src/sase/scripts/git_setup.py (mirror: sase-github src/sase_github/scripts/gh_setup.py)`

diff the two setup steps: `grep -n "ensure_workspace_not_occupied\|write_occupant_record" src/sase/scripts/git_setup.py` returns nothing, while the same grep in sase-github/src/sase_github/scripts/gh_setup.py returns the guard call, its release-on-refusal handler, and the occupant write. Run any `#git:` workflow against a numbered workspace a live agent occupies: setup succeeds and `prepare` stashes and rebases that agent's tree.

A `#git:` workflow can destructively prepare a checkout a live agent still holds, and leaves the sase-q0 guard with only one of its two sources of truth for git-provider projects.

## Lineage

```mermaid
flowchart TD
    n0["sase-vf: #git: setup skips the sase-q0 occupancy guard and writes no occupant record, unlike its #gh: mirror [closed]"]
```
