# Bead: sase-yg — vcs\_finalize\_commit push failure records no unpushed-commit marker, unlike vcs\_create\_commit

[Bead Pages](../README.md) / sase-yg

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-y6.land--2](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-y6.land.md) · **Size:** small
**Created:** 2026-09-08 11:50:49 EDT · **Closed:** 2026-09-09 06:38:43 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-xi][1] | Adjacent finalizer-retry gap: sase-xi resumes pending hook-failure steps on retry; this bug leaves the unpushed-resume lane blind to a resumed commit whose push failed — fixes touch the same commit_state/commit_results recovery surface |
| related | [bead:sase-ye][2] | Same family of unowned failed-push commit: sase-ye strands artifact-link index commits after one push attempt; this bug strands a resumed main-repo commit without the marker the recovery lane needs |
| related | [bead:sase-yo][3] | Same class on the other side of the commit: sase-yg is a push failure that records no unpushed-commit marker; this is a before-commit hook failure that records no marker at all |

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-xi/README.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-ye/README.md
[3]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-yo/README.md

<!-- sase:links:end -->

## Description

A stitch resumed after conflict repair that commits locally but fails to push records no unpushed-commit marker, unlike the fresh-commit path, so the commit finalizer's unpushed-resume recovery lane cannot see the landed commit.

Found during a builtin commit-finalizer conflict-repair turn (2026-09-08, workspace sase_18): after resolving a rebase conflict and running `git rebase --continue`, `sase stitch create --resume` reached `finalize_commit`, the push to origin was rejected (`receive.denyCurrentBranch`: origin primary checkout had `master` checked out), and `commit_results.json` was never written in `$SASE_ARTIFACTS_DIR`. The paused checkpoint (`commit_state.json`) does survive because the resume returns FAILED before `checkpoint_delete()`, but the finalizer's `_resume_unpushed_already_clean_repos` lane in `src/sase/finalizers/commit.py` keys off unpushed markers via `_load_commit_results(artifacts)`, so a clean-tree repo with a locally landed-but-unpushed resumed commit presents no marker evidence to that recovery lane.

Root cause: commit 77b7e5ea0 ("fix(workspace): harden clone origins and push recovery") added `_record_unpushed_commit_marker` / `_format_unpushed_commit_failure` and wired them into `vcs_create_commit`'s push-failure return, but `vcs_finalize_commit`'s push-failure return was left as a bare `(False, err)`.

Likely fix shape: have `vcs_finalize_commit` route its push failure through `_format_unpushed_commit_failure(payload, cwd, err)` as `vcs_create_commit` does, and verify the marker + retained checkpoint interact sanely (no double resume attempt, no duplicate ledger identity) with the finalizer's unpushed-resume lane.

---

\## Bug

- **Location:** `src/sase/vcs_provider/plugins/_git_commit_dispatch.py:vcs_finalize_commit (push-failure return at ~569-571)`

Pause a stitch mid-rebase (conflict), resolve, git rebase --continue, then run 'sase stitch create --resume' against an origin that rejects the push (e.g. receive.denyCurrentBranch with the branch checked out): the commit lands locally, resume prints 'finalize_commit failed: git push failed after rebase retries', and no commit_results.json unpushed marker is written in SASE_ARTIFACTS_DIR

The finalizer's _resume_unpushed_already_clean_repos recovery lane keys off unpushed markers, so a resumed commit that lands locally but cannot push is invisible to it; recovery then depends solely on the retained commit_state.json checkpoint and manual retries

## Notes

[2026-09-09T10:38:43Z · sase-yh.4--1] Resumed push failures now use the same unpushed-marker path as create: vcs_finalize_commit calls _format_unpushed_commit_failure, checkpoints keep operation_id, and later success/retry markers settle older unpushed SHAs for that operation. Verified tests/test_vcs_provider_commit_first_rebase.py::test_finalize_commit_records_unpushed_marker_when_push_refused, tests/test_commit_workflow_resume_recovery.py::test_resume_push_failure_records_unpushed_marker, tests/test_commit_result_marker.py::test_success_marker_settles_earlier_unpushed_sha_for_same_operation. Implementation recovered from discarded sase-yh.2 tree; host stitch this turn lands it.

## Lineage

```mermaid
flowchart TD
    n0["sase-yg: vcs_finalize_commit push failure records no unpushed-commit marker, unlike vcs_create_commit [closed]"]
```
