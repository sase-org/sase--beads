# Bead: sase-yy.8.6 — Finish artifact-link durable truth and publication recovery

[Bead Pages](../README.md) / [sase-yy.8](sase-yy.8.md) / sase-yy.8.6

**Status:** ◐ in_progress · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-yy.8.land--1](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-yy.8.land.md) · **Assignee:** `sase-yy.8.6.land`
**Created:** 2026-09-11 06:54:37 EDT
**Plan:** [202609/artifact\_link\_durable\_truth\_repairs.md](https://github.com/sase-org/sase--plans/blob/main/202609/artifact_link_durable_truth_repairs.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202609/artifact_link_durable_truth_repairs.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 8 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--plans/blob/main/202609/artifact_link_durable_truth_repairs.md

<!-- sase:links:end -->

## Description

Artifact-link operations retain replayable history, every projection converges from that history, synchronous retries verify publication, and the pinned core exposes every required API.

## Notes

[2026-09-11T14:32:49Z · sase-yy.8.6.land] LANDING AUDIT IN PROGRESS: Reviewed this epic (initially no notes), all six children and all 13 child notes, linked durable-truth plan, primary epic commits 2f9bef14c/49f4a5f9f/8f6e65361/06b23d9d7/e2c5c284a and Rust 18a78c8/b8ec0cb, plus intervening primary/core changes. Source inspection identifies remaining plan gaps: bead_history writes canonical payloads only to machine-local project/link-events via _install_local_receipt_events, not synchronized bead ownership; projection_convergence only compares desired row after receipt lookup and carries no causal frontier to reject stale subsets; acceptance still uses shared _cluster bead storage. Temporary independent-clone probes are prepared to verify these and bead-only unchanged-add push retry. Current pin 0a72d7d contains the epic Rust fixes but lacks later required sidecar-publication/repository-resolution bindings from 3153478/354dcd4; current installed 0.34.4 extension became stale when sanctioned sase-core open prepared 0.34.5. Rebuild and focused verification are next via monitor. No epic symbols remain. No close, force, ancestor status changes, live migration, or hidden-clone cleanup performed. Collected follow-ups: .1#1/.2#1/.3#1/.5#1/.6#1 overlap on live z6 and broader verification; .4#1 continuation_wire formatting appears already included in 06b23d9d7; .5#2 link-health monkeypatch drift stems from independent split 05df2e0ce. New-task skill registered and CI duplicate/recent-task plus active-epic sweeps performed; concrete dispositions still pending fresh reproduction. Existing tasks include zh, zi, zk; fleet and weighted release owner epics remain active. Must plan confirmed remaining epic work through sase_plan, then preserve this landing via parent_bead.

[2026-09-11T15:18:47Z · sase-yy.8.6.land--2] LANDING AUDIT COMPLETE — NOT READY TO CLOSE. Re-read this epic, all six children/all 13 notes and linked plan; checked implementation, epic commits and intervening primary/core drift. Corrected temporary fixture setup and confirmed four remaining product failures at their intended assertions: (1) independent fresh-home bead clone loses canonical operation IDs and the third read resets uses from 2 to 1; (2) stale document subset overwrites synchronized bead uses=2 with 1 while reporting receipt success; (3) unchanged bead-only add returns success after a failed push without retrying publication; (4) plan-inlet retry after failed push produces two immutable operations instead of retaining one. These violate this epic's governing plan and remain epic work, not unrelated tasks. Exact-pin integration also remains: tested source pins 0a72d7d but uses newer sidecar/repository APIs.

DURABLE AUDIT: file:explicit:1381f92b280929f65cf30e31 includes source roots, commits, corrected setup, baseline/final-fetch distinctions and every follow-up disposition. Probes file:explicit:fe203d73e5dd4ad330ddbdd1; four failures file:explicit:a771b898a7316ad94de9a045 (4 failed/3.45s); prior successful build/561-binding check and permanent-test results file:explicit:cde143710785378d59eaae39. That monitor had 64 passes plus 8 actual link-health failures and 3 scratch setup failures; it is not evidence that the three original probe assertions ran. Scratch tests are now archived and removed. No tracked source changes or live migration/cleanup.

ALL SEVEN PROPOSED FOLLOW-UP OUTCOMES, carry into eventual close note:
- .1#1: z6 reproduced and recorded on causal active sase-xe.16.11.7.14.6.7 (its .3 owns retirement). Declined a generic full-suite umbrella; concrete overlaps routed below and unenumerated historical failures require attribution if they persist in final combined verification.
- .2#1: same z6 route; exact private-import source corroboration added to existing sase-zk; link-health routed below. Targeted fleet-count contract now passes. No duplicate task for 36 historical failure counts.
- .3#1 and .5#1: same z6 evidence/owner, no duplicate.
- .4#1: declined as already fixed in delivered 06b23d9d7; ruff format --check continuation_wire.py passes on tested tree.
- .5#2: all eight link_health.resolve_cli_reference monkeypatch errors reproduced. Independent split 05df2e0ce is tagged sase-xe.16.11.7.14.5, so DISCOVERED ISSUE recorded on active parent sase-xe.16.11.7.14 as its maintenance integration work. No same-root task found.
- .6#1: z6/link-health as above; restart-audit independently reproduced and +1 recorded on sase-zi, then final fetch found e47d159b5 fixes its missing expected write_text (supplementary drift note added; no post-fix failure claimed). Installed research_swarm retired %wait(priority=...) failure reproduced and recorded on existing active owner sase-z4.6.5.4. Completion/help snapshots forwarded as historical evidence to existing sase-z8; no fresh snapshot run claimed. Declined an unverified generic task for the remaining unnamed ACE/env/help failures. Current required test-wait checker passes and zh already documents its source fix. Configured flag lint now also errors on z9; recorded on active creator epic sase-z8. No new task/flag mutations. Evidence file:explicit:2db66053158f5ee6290fb55a (2 failed, 5 passed) and file:explicit:acf16e3383aad64aaf3f2f99.

INTEGRATION/HANDOFF: primary tested 2b811499c and core 7f9a346/0.34.5; final fetch found primary 5428b9943 (launch/requester/replay) and core 949840f with newer required continuation APIs. Preserve these in the exact-pin phase; the four defective link paths were not changed by that drift. Remaining-work child draft sase_plan_artifact_link_synchronized_truth.md has parent_bead: sase-yy.8.6 and five dependent phases: exact binding baseline, synchronized canonical bead history, Rust causal projection safety, bead/inlet retries, independent production-path acceptance. validate --explain and revalidate without --explain both passed, zero warnings. Submitting via sase_plan; no ancestor close/symvision/status phase. epic-symbols is empty, but this epic, linked plan and ancestors stay open until real implementation and full required checks complete. No check-full success or ancestor readiness is claimed.

[2026-09-13T11:10:00Z · r] DISCOVERED ISSUE: sase artifact link add is fully blocked on apollo by the pre-cutover legacy/event overlap rejection. On 2026-09-13 (workspace sase_12, HEAD f3a39fa835), 'sase artifact link add research:202609/test_feedback_speedup_decision.md derives-from research:202609/test_feedback_cost_and_confidence/test_feedback_cost_and_confidence.md' exited 1 with 'artifact-link aggregate projection failed: artifact-link legacy/event overlap rejected before event cutover: directed plan:202607/agent_id_reference_syntax.md implements bead:sase-ap, ... plus 176 more' (~180 edges vs the 172 recorded by sase-zi note #1 on 2026-09-10, so the overlap set is growing). Unlike the sase-zi observation, no durable mutation occurred: sase artifact show on the source ref reports links: none afterward, so manual link writes are hard-blocked, not merely noisy. No retry, migration, or cleanup attempted. Evidence artifact: file:explicit:5abdb378c6bd4640277a27e9.

[2026-09-13T23:05:44Z · sase-zl.13.11.land--1] DISCOVERED ISSUE: `sase artifact link add bead:<a> related bead:<b> "<why>"` fails durably on athena with: "Error: plans: hidden clone has uncommitted or untracked changes; preserving /home/bryan/.sase/projects/gh_sase-org__sase/repos/plans" (exit 1). Reproduced 2/2 on 2026-09-13 ~22:55 UTC from workspace sase_13 while attaching related links to new flake task sase-10g; the links were never created and were preserved as a bead note instead. Prior independent observations of the same refusal: a note on sase-106 (2026-09-13, ~11h before this one — "No retry loop or hidden-clone cleanup") and a note on sase-ze (2026-09-10 — "sase artifact link add is currently failing on this host"), so the hidden plans clone has been wedged dirty for days and nothing reconciles it. Impact: every typed artifact-link publication on this host is refused, so agents silently lose relation records or degrade to prose notes. Causal link: the hidden host-owned clone lane is the machine artifact-link write lane (epics sase-y2/sase-y3), and this epic explicitly owns artifact-link publication recovery — a dirty hidden clone with no cleanup/retry path is exactly a publication-recovery gap. Routed here via /sase_new_task instead of a new task bead.

[2026-09-14T02:00:08Z · sase-zt.6.5.land] DISCOVERED ISSUE: PROPOSED BY sase-zt.6.5.3 note #6. Current selection-health reports tests/test_artifact_link_health.py::test_inspect_fix_repairs_historical_research_rename from dirty-tree full-lane records; it passed the phase final full test-cost run. No exact task matched. Routed here because this active epic owns artifact-link durable truth and recovery; this is historical gate evidence, not a fresh reproduction.

[2026-09-14T02:06:10Z · sase-zt.6.5.land] NODE-ID UPDATE for the sase-zt.6.5.3 note #6 proposal routed here: the current collectable ID is tests/main/test_artifact_cli_link_health.py::test_inspect_fix_repairs_historical_research_rename.

[2026-09-17T12:29:08Z · sase-11e.8.6.5.4.land] DISCOVERED ISSUE: Landing sase-11e.8.6.5.4 independently hit the pre-cutover artifact-link legacy/event overlap rejection on athena, 2026-09-17, SASE 4e9278048a. Command sase artifact create -p <audit-report> --bead sase-11e.8.6.5.4 saved file:explicit:72ce5e88a1d23411d3bc4881 but exited 1 during attachment: artifact-link aggregate projection failed; legacy/event overlap rejected before event cutover (agent_id_reference_syntax implements sase-ap, bead_work_from_plan_file implements sase-64, commit_vars_finalizer implements sase-be, plus 176 more). Subsequent artifact show confirms an exact/live snapshot and displays the related bead edge, so the attachment command reports failure even though some relation state is visible. Same causal migration/recovery issue as note #3; no migration, cleanup, or retry loop attempted

… and 8006 more characters

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-yy.8.6.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-yy.8.6.land.md) | [sase-yy.8.6](sase-yy.8.6.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:research.28.cld][1] | Check whether bead-endpoint link removal belongs to this in-progress artifact-link epic | 1 |
| read-by | [agent:research.3u.final][2] | Check whether the outbox collision-scan cost belongs to this epic's scope | 1 |
| read-by | [agent:research.5h.final][3] | Check whether the link-v2 cutover epic owns the fenced referenced-by write-back | 1 |
| read-by | [agent:research.a.final][4] | Epic description for causal routing | 2 |
| read-by | [agent:sase-196.6.land--1][5] | Need active descendant scope for legacy-index write follow-up | 1 |
| read-by | [agent:sase-1cx.land][6] | Landing sase-1cx: decide whether the plan-propose cutover RuntimeError reported by sase-1cx.1 belongs to this active artifact-link cutover epic | 2 |
| read-by | [agent:sase-1fs.land][7] | Need whether bob-cli operation_id reuse is already owned by this epic | 1 |
| read-by | [agent:sase-1wv.land][8] | Check whether the active link-v2 finishing epic covers Referenced By rendering docs | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.28.cld/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.3u.final/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.5h.final/README.md
[4]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.a.final/README.md
[5]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-196.6.land.md
[6]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1cx.land/README.md
[7]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1fs.land/README.md
[8]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1wv.land/README.md

<!-- sase:referenced-by:end -->
