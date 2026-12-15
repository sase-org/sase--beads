# Bead: sase-p5 — Commit finalizer stops failing agents whose work actually landed

[Bead Pages](../README.md) / sase-p5

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.05d](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.05d.md) · **Assignee:** `sase-p5.land`
**Created:** 2026-08-17 18:55:29 EDT · **Closed:** 2026-08-18 07:47:51 EDT
**Plan:** [202608/commit\_finalizer\_attribution.md](https://github.com/sase-org/sase--plans/blob/main/202608/commit_finalizer_attribution.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202608/commit_finalizer_attribution.md][1] | derived from the plan's `bead_id:` frontmatter field |
| related | [bead:sase-pn][2] | discovered by that epic's land agent while running 'just test' on the epic's combined tree. Not caused by sase-p5: git log -S shows the assertion and the rendered string were introduced together by the non-bead commit 445afde7c, and sase... |
| related | [bead:sase-pp][3] | the reporting epic (flag bead sase-pk, key commit_finalizer_shared_clone_exempt, created by phase sase-p5.4). The instance is closed: the definition landed in commit aaa09eba9 and 'tools/check_feature_flags' is green on master at af951d1... |

[1]: https://github.com/sase-org/sase--plans/blob/main/202608/commit_finalizer_attribution.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-pn/README.md
[3]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-pp/README.md

<!-- sase:links:end -->

## Description

An agent whose work is committed and pushed is never marked FAILED by the commit finalizer's discarded-work guard. Commit provenance survives conflict resolution, the finalizer decides attribution from evidence the run itself owns rather than from commit-message footers alone, and a concurrent agent's activity in a shared clone can no longer be misread as this agent discarding its work.

## Notes

[2026-08-18T10:53:31Z · 05l] DISCOVERED ISSUE: On 2026-08-18, an unrelated glossary-inference tree at HEAD bf7e2bca2 (no sase-p5.4 files) fails `just check` / `tools/check_feature_flags` every run with `rule 8: live flag bead 'sase-pk' has no definition (key 'commit_finalizer_shared_clone_exempt')`. The flag bead is live in the shared store (created by sase-p5.4 ~33m earlier) but this checkout has no matching flag definition, so every other agent's feature-flag lint is red until the definition is on the tree they use or the bead is not yet live. Not a flake: two consecutive runs failed identically. Related: sase-pk, sase-p5.4.

[2026-08-18T11:47:51Z · sase-p5.land] @/tmp/p5_close.md

[2026-08-18T22:50:01Z · 070] RECOVERED: the note above this one was stored as the literal token `@/tmp/p5_close.md` because `sase bead close -n` did not expand `@<path>`. This is that file's contents.

LANDED.

VERIFIED (step 1) — read every child note and the source, not just the reports. All
five phases closed done, each with a landed commit: sase-p5.1/22e5444bf (restamp),
sase-p5.2/1519d20f2 (ledger), sase-p5.3/0d3621714 (guard), sase-p5.4/aaa09eba9
(shared), sase-p5.5/af951d1f9 (hardening). Confirmed in the code at HEAD af951d1f9:
_restamp_missing_footer_tags runs before finalize_commit and aborts with HEAD
unpushed when it cannot restamp (workflow_resume.py:147-218); resolve_head_commit_sha/
resolve_head_tree_id are threaded through both write_result_marker call sites AND the
resume path after finalize_commit, closing the CONFLICT-originated "result": null gap
(workflow_resume.py:112-113, workflow.py:274-275/397-398/432-433,
commit_tracking.py:531-578); discarded_dirty_work_evidence now accepts footer OR
agents-sync TYPE OR a ledger SHA/tree match, degrading to footer-only on any unreadable
ledger (commit_finalizer_git_progress.py:313-430); _published_store_state_is_exempt
covers kind="external" as well as "sdd", treats a foreign SASE_AGENT footer as a race,
and drops the strict ahead==0 requirement, behind commit_finalizer_shared_clone_exempt
(default on, flag bead sase-pk, registry + schema entries present) with
_legacy_published_store_state_is_exempt retained as the kill switch; kind="main"/"sibling"
is still never exempt, so a genuine discard still fails. discarded_dirty_work_message
now names repo, HEAD before/after, each newly reachable commit with its attributed
agent, whether the ledger was consulted, and a reason-specific next step. Docs refreshed
(docs/commit_workflows.md resume step 4 + new "Discarded-Work Guard" section). Tests:
77 pass across the nine affected suites, including the three real-git end-to-end
regressions in test_commit_finalizer_resume_provenance_e2e.py.

VERIFIED (plan's own acceptance test) — replayed all nine recorded dirty_work_discarded
failures from the project's artifacts tree. Counts still match the plan exactly (3284
finalized/clean_after_pass, 55 dirty_after_max_passes, 9 dirty_work_discarded = 8
missing_agent_provenance + 1 head_not_advanced). Classified against the landed code:
five name the machine-wide agents sidecar and one names an sdd beads clone -> all six
are now race/published exemptions (Cluster B); the remaining two name the agent's own
"main:" workspace and both are method=resume runs whose commit_result.json recorded
result: null with no SHA -> exactly Cluster A, now covered by restamp plus the resume
ledger write. The single head_not_advanced case still produces evidence and still fails,
unchanged as the plan required. Live confirmation: every finalizer run since the epic
landed writes real commit_sha/commit_tree into commit_results.json (e.g. e4319dbb4,
aaa09eba9, 134839e82), and zero new dirty_work_discarded failures have been recorded
since 2026-08-17 17:43, before the first fix landed.

VERIFIED (step 2, integration) — reviewed all 48 non-epic commits landed since
22e5444bf. Only one touches any file this epic touched: 11fddd525 added the
epic_resume_gate member to feature_flags/registry.py, orthogonal to the
commit_finalizer_shared_clone_exempt member added by aaa09eba9; both are present and
correctly ordered. No commit duplicates or conflicts with the ledger, the guard, or the
restamp; nothing outside the finalizer reads commit_results.json's new fields yet; the
message-only git_log_commit_messages helper was fully replaced by git_log_commit_records
with no dangling callers. Nothing needed rewiring.

VERIFICATION GATES — just fmt-py-check clean; targeted suites 77/77; full just test
33079 passed, 12 skipped, 1 failed. The one failure and the one lint failure are both
pre-existing and unrelated (see below); did not run just check-full, since its symvision
gate is red on that same unrelated debt regardless of this epic. sase bead epic-symbols
sase-p5 is empty and the only remaining Justfile --epic-symbol entries are keyed to
sase-n4 / sase-n4.5, both still in progress, so no re-keying or cleanup was owed.

FOLLOW-UPS (every child PROPOSED FOLLOW-UP plus the epic's own DISCOVERED ISSUE,
resolved):
- sase-p5.1--1, sase-p5.1--2, sase-p5.3 all proposed removing stale --epic-symbol
  entries for closed bead sase-p1.2/sase-p1.6 (six Glossary* symbols). ALREADY FIXED by
  another agent before this landing; verified gone from the Justfile. No task filed.
- sase-p5.5 proposed fixing a just fmt-py-check failure on src/sase/amd/_memory.py:398-400.
  ALREADY FIXED; just fmt-py-check reports 6975 files already formatted. No task filed.
- sase-p5.5 proposed resolving two unused public symbols (long_memory_entry_path,
  normalize_long_memory_description_lines in src/sase/amd/_agents_doc.py). STILL LIVE and
  already filed by another agent as sase-pm; corroborated with an independent
  reproduction on this tree (+2 reports) rather than filing a duplicate.
- This epic's own DISCOVERED ISSUE (05l): live flag bead sase-pk had no definition on
  other agents' trees, reddening their feature-flag lint. The instance RESOLVED when
  aaa09eba9 landed (tools/check_feature_flags is green here). The underlying window
  recurs with every new flag and had been reported only as notes on four separate epics
  (sase-p5, sase-oo.2, sase-oo.3, sase-p3.10), so filed it as sase-pp (bug, medium).

ALSO FILED:
- sase-pn (ci, small) — tests/main/test_init_memory_glossary.py::
  test_memory_plan_renders_glossary_terms_block_in_tier2 fails deterministically on
  master; the assertion expects the unwrapped literal "Aliases follow in parentheses."
  but the rendered Tier 2 block wraps it. Introduced by the non-bead commit 445afde7c,
  not by this epic; reproduced twice (in the parallel lane and in isolation).
- sase-po (feature, medium) — the one plan item this epic did NOT deliver: the
  "Also tighten the resume identity check itself" paragraph of phase restamp. sase-p5.1
  shipped the footer restamp but left the subject-only gate at
  workflow_resume.py:63-78 unchanged and recorded no descoping note. Filed rather than
  finished here because it is outside this epic's goal statement (which is about the
  discarded-work guard's false failures, not about finalizing an unrelated commit), the
  loose gate predates the epic, and closing it needs a new VCS-agnostic
  upstream-containment primitive across the provider protocol, the git plugin, and the
  test fakes. Recorded in the bead that the restamp does raise the stakes: HEAD is now
  stamped with this run's provenance before the push, so a wrong HEAD that clears the
  subject gate is mis-attributed rather than merely unattributed.

NOT FILED / DECLINED: nothing else. No child proposal was declined on the merits; the
three stale-lint proposals were already resolved and are recorded above instead.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [sase-p5.1](sase-p5.1.md) | Make the SASE commit footer survive conflict resolution | ✓ closed | medium | 2026-08-17 | 1 | 1 |
| [sase-p5.2](sase-p5.2.md) | Record a run-owned commit ledger | ✓ closed | medium | 2026-08-17 | 1 | 1 |
| [sase-p5.3](sase-p5.3.md) | Decide attribution from run-owned evidence | ✓ closed | medium | 2026-08-17 | 1 | 1 |
| [sase-p5.4](sase-p5.4.md) | Stop blaming an agent for concurrent activity in shared clones | ✓ closed | medium | 2026-08-17 | 1 | 1 |
| [sase-p5.5](sase-p5.5.md) | Actionable diagnostics and regression coverage | ✓ closed | small | 2026-08-17 | 1 | 1 |

## Lineage

```mermaid
flowchart TD
    n0["sase-p5: Commit finalizer stops failing agents whose work actually landed [closed]"]
    n1["sase-p5.1: Make the SASE commit footer survive conflict resolution [closed]"]
    n2["sase-p5.2: Record a run-owned commit ledger [closed]"]
    n3["sase-p5.3: Decide attribution from run-owned evidence [closed]"]
    n4["sase-p5.4: Stop blaming an agent for concurrent activity in shared clones [closed]"]
    n5["sase-p5.5: Actionable diagnostics and regression coverage [closed]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n0 --> n4
    n0 --> n5
    n1 -.-> n2
    n2 -.-> n3
    n3 -.-> n4
    n4 -.-> n5
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-p5.1](https://github.com/sase-org/sase--agents/blob/main/families/bbugyi200.athena.sase-p5.1.md) | [sase-p5.1](sase-p5.1.md) | 1 |
| [bbugyi200.athena.sase-p5.2](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-p5.2/README.md) | [sase-p5.2](sase-p5.2.md) | 1 |
| [bbugyi200.athena.sase-p5.3](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-p5.3/README.md) | [sase-p5.3](sase-p5.3.md) | 1 |
| [bbugyi200.athena.sase-p5.4](https://github.com/sase-org/sase--agents/blob/main/families/bbugyi200.athena.sase-p5.4.md) | [sase-p5.4](sase-p5.4.md) | 1 |
| [bbugyi200.athena.sase-p5.5](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-p5.5/README.md) | [sase-p5.5](sase-p5.5.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`22e5444`](https://github.com/sase-org/sase/commit/22e5444bf29cdb1b964831c02678155911463689) | fix(commit): restamp dropped SASE footer tags on resumed commits | [sase-p5.1](sase-p5.1.md) | 2026-08-17 19:47:33 EDT |
| sase | [`1519d20`](https://github.com/sase-org/sase/commit/1519d20f27d69c164bf33e503e8af31ce65a4708) | feat(commit): record a run-owned commit ledger | [sase-p5.2](sase-p5.2.md) | 2026-08-17 21:02:26 EDT |
| sase | [`0d36217`](https://github.com/sase-org/sase/commit/0d36217142f100ab232b5567d0ad5e0c6fcc2706) | feat(commit): attribute discarded commits via run-owned ledger | [sase-p5.3](sase-p5.3.md) | 2026-08-17 21:24:04 EDT |
| sase | [`aaa09eb`](https://github.com/sase-org/sase/commit/aaa09eba9f945ac86cfd9faca2aae2e1d72159e4) | fix(llm\_provider): exempt shared-clone races from the discarded-work guard | [sase-p5.4](sase-p5.4.md) | 2026-08-18 06:48:02 EDT |
| sase | [`af951d1`](https://github.com/sase-org/sase/commit/af951d1f943a999c565f36fdc0301c2c576dd02e) | fix(llm\_provider): make the discarded-work guard's failure diagnostic actionable | [sase-p5.5](sase-p5.5.md) | 2026-08-18 07:17:02 EDT |
