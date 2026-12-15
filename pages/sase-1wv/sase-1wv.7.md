# Bead: sase-1wv.7 — Shape the Future Work beat and fold monorepo scaling into the close

[Bead Pages](../README.md) / [sase-1wv](README.md) / sase-1wv.7

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.research.8p.plan` · **Assignee:** `sase-1wv.7` · **Size:** medium
**Created:** 2026-12-08 18:45:03 EST · **Closed:** 2026-12-08 20:06:18 EST
**Plan:** [202612/sase\_blog\_anchor\_fold\_cut.md](https://github.com/sase-org/sase--plans/blob/main/202612/sase_blog_anchor_fold_cut.md)

## Description

future-work: build the Future Work beat per future_work_shape, fold goals, files_not_tracked_by_a_vcs, and bead_lifecycle into it, check the @file privacy question, and fold monorepo into the close.

## Notes

[2026-12-09T01:05:55Z · sase-1wv.7] PROPOSED FOLLOW-UP: (bug) Launch-time @file: captures can publish private non-VCS files to the PUBLIC agents sidecar with no sensitive-path guard — A `@file:` ref whose source is outside every inventoried repo (or dirty) is byte-copied into the workspace `.sase/artifacts/pool/` by `stage_prompt_artifact` (src/sase/core/prompt_artifact_staging_stage.py); agent sync then copies it into the agents sidecar through `filter_publishable_pool_records` (src/sase/agents_sync/prompt_archive/protection.py, called from `prepare_prompt_archive` in preparation.py). For sase that sidecar is sase-org/sase--agents, a PUBLIC GitHub repo (`gh repo view`, 2026-12-08). Text objects only pass the fail-closed `attachment_scan_file` secret scan on a private staged copy, so the source path never reaches any check; binary objects are copied with no scan at all (`_copy_binary_object`); `sensitive_path` handling exists only under src/sase/bead/ (bead attachments keep sensitive paths and private provenance private, docs/reference/work-units/bead-attachments.md); and the record's `sidecar_visibility` is printed in the "Captured @file references" launch notice (src/sase/artifact_ref_prompt.py) but never gates publication. Example: `@file:~/bob/<private note>.md` (~/bob is not in sase's repo inventory) publishes the note's bytes unless a secret rule fires. Fix direction: apply the bead-attachment private-provenance / sensitive-path policy (or a private object store) to pooled prompt artifacts before publish, and scan or withhold binaries.

[2026-12-09T01:06:18Z · sase-1wv.7] Applied the future-work phase via bob records update only (decision future_work_shape = promote_in_future). bob_task_events: seed -> anchor (section future), with a verdict note citing Bryan's annotation (overrides the Research Swarms Rec; departs from his Conclusion phrasing per the decision) and carrying the 3 folds; a facts note (external_issue_mirror shipped 2026-08-11 in 265fdbed82; the only bead->agent path is the human-only TaskTriage Launch; mirrored beads are never ready; no Obsidian support in src/docs); and a PROPOSED CLAIM. files_not_tracked_by_a_vcs: seed -> fold -> Bob Task Events (future), with a precision note (sase artifact create, @file: VCS-provenance-or-pool capture, and automatic media capture ship; the gap is automatic read-time capture with access control), a privacy hedge, and a PROPOSED CLAIM. goals: seed -> fold -> Bob Task Events (future), with receipts [VERIFY on publish] (ledger and CLI shipped 2026-09-28; 0 goals across all 10 projects via `sase goal list -s all -a`; host binding is accepted but unbuilt per goals.md "binding is a later epic") and a PROPOSED CLAIM. bead_lifecycle: seed -> fold -> Bob Task Events (plan -> future), overriding its Later Rec at Bryan's request, with plan_mode_is_a_gate named as the alternative host; facts note (the triage lifecycle shipped, the auto-launch policy is missing); PROPOSED CLAIM. monorepo_tools_are_trending: seed -> fold -> SWEs Only Build Factories Now (project -> close), overriding its Cut Rec, with the Future Work and plugin alternatives named; receipts [VERIFY on publish] (sase: 17,379 commits since 2026-02-14, the gai -> sase migration, about 4.44M wc -l lines; sase-core: 1,804 commits and about 749K lines; about 19.2K combined); a VCS-agnostic note checked against plugins.md; PROPOSED CLAIM. Also refreshed the stale `future` section description with one guarded bob albums update envelope (ac7ed972f). @file privacy question CONFIRMED: recorded as a PROPOSED FOLLOW-UP (bug) on this bead. bob records check: 0 errors, 0 warnings over 74 records; bob albums check: only the expected album_tracks_stale warning (integration runs the sync). The vault is pushed and level with origin. No sase-repo changes; no epic symbols.

## Dependencies

- **Depends on:** [sase-1wv.6](sase-1wv.6.md) ✓ · ⧖ 2026-12-08
- **Blocks:** [sase-1wv.8](sase-1wv.8.md) ✓ · ⧖ 2026-12-08

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1wv.land][1] | Need the child scope and notes | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1wv.land/README.md

<!-- sase:referenced-by:end -->
