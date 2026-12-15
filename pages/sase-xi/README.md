# Bead: sase-xi — Resume pending stitch hook-failure steps on commit-finalizer retry

[Bead Pages](../README.md) / sase-xi

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.0gt--code](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.0gt.md) · **Size:** medium
**Created:** 2026-09-06 14:58:44 EDT · **Closed:** 2026-09-09 06:39:08 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-po][1] | Adjacent resume behavior in sase stitch create --resume: sase-po hardens resume identity checks, while this task teaches builtin@commit retry to resume pending hook-failed stitch steps. |
| related | [bead:sase-ye][2] | Adjacent retry gap: sase-xi resumes pending stitch hook-failure steps on finalizer retry; this task's artifact-link push is never retried at all. A shared retry/aging mechanism could serve both. |
| related | [bead:sase-yg][3] | Adjacent finalizer-retry gap: sase-xi resumes pending hook-failure steps on retry; this bug leaves the unpushed-resume lane blind to a resumed commit whose push failed — fixes touch the same commit_state/commit_results recovery surface |
| related | [bead:sase-yo][4] | sase-xi resumes pending hook-failure steps when a commit already landed; this bug covers the before-commit case where nothing was committed and the bead is what is left stale |

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-po/README.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-ye/README.md
[3]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-yg/README.md
[4]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-yo/README.md

<!-- sase:links:end -->

## Description

Commit-finalizer retry currently treats a plain stitch_failed after-commit hook failure as a retryable finalizer failure, but the retry path starts a new stitch attempt instead of resuming the checkpoint left in commit_state.json. The conflict-repair path invokes run_stitch_resume for EXIT_CODE_CONFLICT; hook failures that occur after the commit lands leave completed_steps such as dispatch/file_hooks recorded and require manual 'sase stitch create --resume'.

---

\## Feature proposal

When builtin@commit retries after a plain stitch_failed result, detect a run-owned pending commit_state.json checkpoint for that repo and resume the pending stitch steps before starting a new stitch create. Preserve the existing conflict-repair resume path and fail closed if the checkpoint does not match the current run/repo.

This was discovered while fixing the retry-loop and already-clean proof bug from plan 202609/fix_commit_finalizer_retry_loop.md. The approved fix only guarantees the finalizer terminates and accepts a repo already committed by an earlier attempt of the same run; automatically completing the pending after-commit hook workflow is a separate behavior change.

## Notes

[2026-09-09T10:39:08Z · sase-yh.4--1] builtin@commit now resumes a run-owned pending commit_state.json checkpoint before clean acceptance or a new stitch: resume_owned_pending_checkpoint plus Rust decide_pending_commit_checkpoint_recovery fail closed on foreign/malformed/unproven checkpoints and consume attempt budget once. Verified tests/test_finalizers_commit_reconciliation.py::test_pending_checkpoint_resumes_before_clean_acceptance, tests/test_pending_commit_checkpoint.py, and cargo test -p sase_core pending_commit_checkpoint (8 passed). Host stitch this turn lands the recovered sase-yh.2 Python/Rust tree.

## Lineage

```mermaid
flowchart TD
    n0["sase-xi: Resume pending stitch hook-failure steps on commit-finalizer retry [closed]"]
```
