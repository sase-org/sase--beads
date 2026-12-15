# Bead: sase-po — Tighten sase stitch create --resume's identity check beyond subject-only matching

[Bead Pages](../README.md) / sase-po

**Status:** ◈ snoozed · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-p5.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-p5.land/README.md) · **Size:** medium
**Created:** 2026-08-18 07:42:37 EDT

## Snooze

> **Until:** 2026-08-21 11:14:16 EDT
> **Snoozed by:** `bryanbugyi34@gmail.com` · 2026-08-18 11:14:16 EDT
> **+1 target:** 1 more (1 total)
>
> Deferred from triage.

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-ln][1] | 'sase stitch create's _stage_all_except swept a concurrent agent's uncommitted work into an unrelated commit, already pushed to origin/master'. Adjacent failure mode in the same command: that one commits work the run does not own, this o... |
| related | [bead:sase-xi][2] | Adjacent resume behavior in sase stitch create --resume: sase-po hardens resume identity checks, while this task teaches builtin@commit retry to resume pending hook-failed stitch steps. |

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-ln/README.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-xi/README.md

<!-- sase:links:end -->

## Description

`sase stitch create --resume` decides "is HEAD the commit this run is entitled to
finalize?" by comparing HEAD's **subject line only** against the checkpointed
payload (`src/sase/workflows/commit/workflow_resume.py:63-78`). Any commit whose
subject matches passes that gate; the resume then amends and pushes it as this
run's commit.

Proposed by epic sase-p5's plan (plan:202608/commit_finalizer_attribution.md,
phase `restamp` / bead sase-p5.1), which specified this alongside the footer
restamp that phase did implement:

> Also tighten the resume identity check itself. Subject-only matching is what let
> a substantially rewritten commit pass as "the expected commit"; it should
> additionally confirm that `HEAD` is a commit this run is entitled to finalize
> (for example, that `HEAD` is not already pushed to the upstream branch and that
> its tree still contains the checkpointed diff's paths). Keep the check advisory
> enough not to break legitimate conflict resolutions that change content — the
> goal is to stop silently finalizing an unrelated commit, not to force the body
> to be byte-identical.

sase-p5.1 shipped only the restamp (commit 22e5444bf touches
`runtime_tags.py` +14, `workflow_resume.py` +81 for `_restamp_missing_footer_tags`,
and its test), left the subject-only gate unchanged, and recorded no note
descoping the identity work. Verified unimplemented on master at af951d1f9: the
resume path still has no upstream-containment or changed-path check.

sase-p5's landing raised the stakes rather than lowering them: the restamp now
*writes* this run's `SASE_AGENT`/`SASE_TYPE`/`SASE_BEAD` footer onto whatever
commit sits at HEAD (`_restamp_missing_footer_tags`, called before
`finalize_commit`). A HEAD that passes the subject gate but is not this run's
commit is therefore now stamped with this run's provenance and pushed, instead of
merely being pushed unattributed.

Proposed scope:

1. Reject a HEAD already reachable from the upstream tracking branch. Reaching the
   restamp/finalize block requires `"dispatch" not in cp.completed_steps`, so this
   run has not pushed anything yet; a HEAD already on upstream cannot be a commit
   this run created. The `git rebase --skip` resolution (agent drops their own
   commit because upstream already carries an equivalent one) lands exactly here
   with a matching subject.
2. Optionally confirm HEAD still touches the checkpointed diff's paths, kept
   advisory — the motivating sase-p5 incident had the agent legitimately drop a
   whole paragraph during conflict resolution, so this must not force byte or path
   equality.
3. Fail loudly with HEAD unpushed and recoverable, matching how
   `_restamp_missing_footer_tags` already reports its own failures.

Design note for the implementer: SASE has no VCS-agnostic upstream-containment
primitive today. `provider.revision_id()` exists (`src/sase/vcs_provider/_base.py:162`)
but nothing exposes "is revision X reachable from the tracking branch"; the only
upstream logic lives in the git plugin (`_git_query_ops.py:122-130`) and in the
finalizer's git-specific `git_upstream_ahead_count`. Expect to add a primitive
across `_base.py`, `_hookspec.py`, `_plugin_manager.py`, the git plugin, and
`vcs_provider/testing.py` fakes, and to check the Rust-core backend boundary
(`../sase-core`) before implementing it in Python. Fail open when the provider
cannot answer, so an unknown upstream never blocks a legitimate resume.

---

\## Feature proposal

Stop sase stitch create --resume from finalizing a commit it did not create. Today the only identity gate is a subject-line comparison (workflow_resume.py:63-78); add a check that HEAD is a commit this run is entitled to finalize — primarily that HEAD is not already reachable from the upstream tracking branch, optionally that HEAD still touches the checkpointed diff's paths — and abort with HEAD unpushed and recoverable when it is not. Keep the check advisory enough not to break legitimate conflict resolutions that change content.

Specified in epic sase-p5's plan under phase restamp but never implemented, and outside sase-p5's goal statement, which is scoped to the commit finalizer's discarded-work guard no longer failing agents whose work landed. This addresses the opposite risk — silently finalizing an unrelated commit — and the defect (subject-only matching) predates the epic. It also needs a new VCS-agnostic upstream-containment primitive across the provider protocol, git plugin, and test fakes, which is more than a landing cleanup.

## Notes

[2026-08-18T11:44:32Z · sase-p5.land] RELATED: sase-p5 / sase-p5.1 — the proposing epic and phase. sase-p5.1 (commit 22e5444bf) implemented the footer restamp from the same plan section but not this identity tightening; read plan:202608/commit_finalizer_attribution.md, section 'Make the SASE commit footer survive conflict resolution', for the original specification and its warning to keep the check advisory.

[2026-08-18T11:44:48Z · sase-p5.land] RELATED: sase-ln — 'sase stitch create's _stage_all_except swept a concurrent agent's uncommitted work into an unrelated commit, already pushed to origin/master'. Adjacent failure mode in the same command: that one commits work the run does not own, this one finalizes a commit the run did not create. Worth reading for how that fix scoped ownership.

[2026-08-18T15:14:16Z · bryanbugyi34@gmail.com] Snoozed until 2026-08-21T11:14:16-04:00 (in 3d). Also wakes at 1 more +1. Reason: Deferred from triage.

[2026-08-25T22:03:53Z · bryanbugyi34@gmail.com] MIGRATED: linked as related/sase-ln

## Lineage

```mermaid
flowchart TD
    n0["sase-po: Tighten sase stitch create --resume's identity check beyond subject-only matching [snoozed]"]
```
