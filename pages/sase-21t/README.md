# Bead: sase-21t — Repair master CI and answer the SASE 0.19.1 qualification gate

[Bead Pages](../README.md) / sase-21t

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1pc--review](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.1pc.md) · **Assignee:** `sase-21t.land`
**Created:** 2026-12-20 16:49:49 EST · **Closed:** 2026-12-22 14:01:19 EST
**Plan:** [202612/repair\_master\_ci\_and\_answer\_qualification\_gate.md](https://github.com/sase-org/sase--plans/blob/main/202612/repair_master_ci_and_answer_qualification_gate.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/repair_master_ci_and_answer_qualification_gate.md][1] | derived from the plan's `bead_id:` frontmatter field |
| related | file:explicit:40ac07f245d2b71f59a7a043 | attached via sase artifact create --bead |
| related | file:explicit:97eeb8a4db3e5045d9c7593c | attached via sase artifact create --bead |

_Plus 4 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--plans/blob/main/202612/repair_master_ci_and_answer_qualification_gate.md

<!-- sase:links:end -->

## Description

Master Gate and the scheduled Full CI are green on a master tip that contains the repairs, and the sase-1zz.6.4.2 qualification gate has been answered with Recheck and verifiable evidence so qualification of PR 327 can resume.

## Notes

[2026-12-20T22:03:53Z · 1pb--code] DISCOVERED ISSUE: Independently reproduced both the macro literal and TUI budget failures covered by sase-21t.1 during forced-reuse verification at 76a9dce932. Tool run f3e1ec97a4d98da02c483f6d83ad6c70 reported 68,360 passed, 21 skipped and these two failures. Both failed again in isolation. The sole macro finding is the existing %xprompts_enabled:false literal with %clan(disabled, summary=[[off]]) in tests/test_directive_edit.py:302. tools/tui_import_closure --diff HEAD measured 11,907,433 bytes at HEAD and 11,907,472 with forced reuse, a 39-byte increase in _wipe_execute with no module changes. This fits the 6,250-byte margin measured by sase-21t.1.

[2026-12-21T22:35:17Z · sase-22a--code] DISCOVERED ISSUE: During independent implementation verification, SASE tool run 2b0956c51d922ba008497e3ea62bdf71 at workspace HEAD b1f2fd86fdc84416c6547ff4908b05031f2086ee stopped at two unrelated existing lint gates. Symvision reports private import _row_needs_live_watch in src/sase/ace/tui/actions/agents/_live_watch_coverage.py; docs contract reports reference/automation/scheduler-jobs.md at 6,058 words against the 6,000-word cap. The current change set touches neither file. Existing sase-21y tracks other TUI unused-public leftovers, while closed sase-1uw concerns notification-gates.md; neither covers these findings. Phase sase-21t.3 requires green Master Gate on the exact repaired tip, so these findings should be accounted for before its qualification recheck.

[2026-12-22T17:28:50Z · sase-21t.land] LAND AUDIT 1/3. Reviewed both epic notes, all 5 + 10 + 13 child notes, approved plan and full_ci_wait = full_ci. No NO COMMIT entries. The sole phase without a commit is verification-only .3 (expect_commit false). Confirmed ad4fc94acb and ff4ca2e262 on fetched master 03b6b8beb7. The original 24 compiler/CLI test functions and decorators match the split by AST and 55 cases collect today. Canonical markers, stat/lstat guard with cached labels and lazy resume/publication are intact. On 03b6b8beb7 all 285 targeted tests passed, TUI first paint 11,890,072 bytes vs unchanged strict 11,896,376 cap (epic #1). Both detail paints use the named-proc cache guard. Reviewed 72 other commits since ad4fc94acb. The renderer and update test splits, CLI legacy rejection, new BEAD lane and later jump chip already integrate with the repairs. Epic #2 resolved via 8b050c90ac (public live-watch consumer) and 50f51e322b (scheduler docs), with subsequent lint green. No epic-symbol entries. Outstanding image issues and proposal disposition follow.

[2026-12-22T17:28:57Z · sase-21t.land] LAND AUDIT 2/3 — reply-gate. Independently verified Master Gate https://github.com/sase-org/sase/actions/runs/50720541770 and scheduled Full CI https://github.com/sase-org/sase/actions/runs/50737905028 passed on ff4ca2e262 after one failed-job retry each. Historical evidence only. Proposals sase-21t.3 #4–8: decline duplicate wait or new lint task. Master moved, the two helpers were privatized by a0663e443d (sase-21y closed) and docs fixed in 50f51e322b. The owner independently answered custom-e5fb73ab-8088-4474-84d2-5a41f70d08d1 via Recheck at 2026-12-22T15:34:49Z. Verified answered, no execution failure or attention, follow-up sase-1zz.6.4.2--3 launched. The plan says stop if already answered. Superseded .3 properly left fresh CI and PR 327 to sase-1zz.6.4.2, with no claim of current green or authorization to release. #7 Copy flash filed as sase-239. #9 stray coverage resolved by 1ff351e809 (3.12 merge green in 51102059476), no duplicate. Confirmed existing sase-1zf and sase-20p evidence, added +1 to sase-1vf. #13 verified nested coverage error in 51102059476 job 157811725514 and shared cwd in test_run_pytest_shards.py. Appended DISCOVERED ISSUE on active bob-cli-125.1, origin phase .5 at 44d8f40fdc, no duplicate. Master Gate 51115231614 failed only the unrelated drain timeout, passed in isolation on the identical tip, corroborated sase-1us.

[2026-12-22T17:47:26Z · sase-21t.land] LAND AUDIT 3/3 — visual evidence, remaining integration and triage. sase-21t.1 #3 corroborated sase-20b (+1, existing external-clone bug, five references confirmed on linked sase-bob). sase-21t.2 #4 and #5 closed sase-20k (8) and sase-1ye (20) after checking every name against ff4ca2e262 and UTC captures 6665391e922147529214559936a72789 and 692f48e8a45a46fba28a1fa99fc27b8a at 03b6b8beb7. All 28 matched first time. 65 unchanged overall after one unrelated recapture. #6 corroborated sase-1nx and attached to active sase-1jz for .3. Reproduced the 14,077px weighted runner cards/jump race locally (file:explicit:874260f246840406cef65e39), matched after serial recapture. #7 bare-wait header filed as sase-23a. #8 raw remote ID from b4fe4a28b5 filed as sase-238 with screenshot. #9 retry golden from ff4ca2e262 freezes SKILLS and WORKSPACES on resolving and shows loading agents (file:explicit:97eeb8a4db3e5045d9c7593c). This violates the settled screenshot rule. Keep the fixture and Reply timeout in the landing tale, no separate task. sase-21t.3 #12 Flags SUNSET recapture filed as sase-23b. Archive drift after e78bbdc1be directly invalidates the epic's own refreshed PNG. Integrate in the same tale instead of creating a competing task. UTC run 262684c81e724f1ca74fef664da3ffa3 confirmed 51,477px after three captures. Inspected one-row right-column shift (file:explicit:40ac07f245d2b71f59a7a043). Latest fetched master 76402da3e1 adds Usage stats only, no overlapping snapshots or startup footprint change (73 non-epic commits reviewed). No parent bead. Keep sase-21t and its plan open until the two visual fixes and normal closeout.

[2026-12-22T19:01:19Z · sase-21t.land--code] LANDED. Repairs ad4fc94acb (sase-21t.1) and ff4ca2e262 (sase-21t.2) are ancestors of fetched origin/master 76402da3e1. All three phases are closed and there are no --epic-symbol entries.

CI and gate (historical evidence, not a claim about the current tip): Master Gate https://github.com/sase-org/sase/actions/runs/50720541770 and scheduled Full CI https://github.com/sase-org/sase/actions/runs/50737905028 both passed on ff4ca2e262 on their second attempts, as full_ci_wait = full_ci required. The owner independently answered custom-e5fb73ab-8088-4474-84d2-5a41f70d08d1 with Recheck at 2026-12-22T15:34:49Z, which launched sase-1zz.6.4.2--3, so sase-21t.3 closed superseded under the plan's stop-if-answered rule. The release wait is separate: fresh CI and PR 327 stay with the still-open sase-1zz.6.4.2. Nothing was answered, dispatched, rerun or merged here.

Retry screenshot: test_real_loader_plan_agent_session_retry_countdown_png_snapshot now completes the roster with a real full-history load and seeds a complete header summary before the session is first painted. The fixture has no artifact index, so startup only applied a bounded fallback scan, and tests do not run the countdown that would complete it. The test waits for the complete roster, the current non-partial Main document and the natural Reply selection together, then asserts no "resolving…" lane and no loading banner. Seeding before the first paint, not after it, is deliberate. In simulation a selection stranded on Context recovered from an after-paint seed at only one of four scroll positions, while a settled first paint lands at row 0 without scrolling. That is a plausible cause of the Reply timeout in Full CI 50625022743, not a proven one (the job log could not be fetched). No production change. The test fails if either the load or the seed is removed, and passed 8/8 with eight copies sharing two CPUs.

Archive help screenshot: recaptured for the split Clan/Session help rows from e78bbdc1be. It differs from the old golden by exactly the audited 51,477 pixels, one row in the right column. The Archive heading is still visible and its assertions are unchanged.

Checks: targeted fix-tui-screenshots updated 2, with 0 unstable and 0 skipped. --check was clean with exact matches locally and with TZ=UTC. just fix changed nothing else and git diff --check is clean. sase tool run check e3a9bc9bafa6ecf1ae711fffe51c3dc1 exited 0; its scoped lane escalated to the full suite.

Later drift: no commits on origin/master after 76402da3e1 at closeout. The audit reviewed the earlier 73.

Proposal outcomes (epic notes 3-5): filed sase-239 (Copy flash), sase-23a (bare-wait header), sase-238 (raw remote gate ID) and sase-23b (Flags SUNSET recapture). Corroborated sase-1vf, sase-20b, sase-1nx and sase-1us. Closed sase-20k and sase-1ye after all 28 named images matched. Recorded the nested coverage failure on active bob-cli-125.1. No duplicates were filed where the cause was already fixed or tracked: the lint findings (a0663e443d, 50f51e322b), stray coverage (1ff351e809), and the wait on master CI, which the owner's Recheck superseded. The retry and Archive images were fixed here because both PNGs came from this epic.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [sase-21t.1](sase-21t.1.md) | Repair the four deterministic Master Gate failures | ✓ closed | small | 2026-12-20 | 1 | 1 |
| [sase-21t.2](sase-21t.2.md) | Make the scheduled Full CI visual-test job green | ✓ closed | medium | 2026-12-20 | 1 | 1 |
| [sase-21t.3](sase-21t.3.md) | Verify green CI on the repaired master tip and answer the qualification gate | ✓ closed | small | 2026-12-20 | 1 | 0 |

## Lineage

```mermaid
flowchart TD
    n0["sase-21t: Repair master CI and answer the SASE 0.19.1 qualification gate [closed]"]
    n1["sase-21t.1: Repair the four deterministic Master Gate failures [closed]"]
    n2["sase-21t.2: Make the scheduled Full CI visual-test job green [closed]"]
    n3["sase-21t.3: Verify green CI on the repaired master tip and answer the qualification gate [closed]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n1 -.-> n2
    n1 -.-> n3
    n2 -.-> n3
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-21t.1](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-21t.1/README.md) | [sase-21t.1](sase-21t.1.md) | 1 |
| [bbugyi200.athena.sase-21t.2](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-21t.2/README.md) | [sase-21t.2](sase-21t.2.md) | 1 |
| [bbugyi200.athena.sase-21t.3](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-21t.3.md) | [sase-21t.3](sase-21t.3.md) | 0 |
| [bbugyi200.athena.sase-21t.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-21t.land.md) | [sase-21t](README.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`ad4fc94`](https://github.com/sase-org/sase/commit/ad4fc94acb6461d06fe43150424a3aede3adf8c3) | fix(ci): repair Master Gate tests and defer commit work on TUI startup | [sase-21t.1](sase-21t.1.md) | 2026-12-20 17:52:14 EST |
| sase | [`ff4ca2e`](https://github.com/sase-org/sase/commit/ff4ca2e262da8603fb1d517b008c7b9d28da9830) | fix(tui): repair Full CI visual-test and keep named procs off pending SASE CONTEXT lanes | [sase-21t.2](sase-21t.2.md) | 2026-12-20 22:20:52 EST |
| sase | [`3247772`](https://github.com/sase-org/sase/commit/3247772d76da4cb81902ae3e949f44b179427f5a) | test(ace): capture a settled retry session and current Archive help | [sase-21t](README.md) | 2026-12-22 14:04:17 EST |
| sase--plans | [`sase--plans@5a8ff17`](https://github.com/sase-org/sase--plans/commit/5a8ff17007c2104314fe104f686ddb6ebb63fab5) | docs(plans): mark the sase-21t master CI repair plan done | [sase-21t](README.md) | 2026-12-22 14:05:22 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:1pb--code][1] | Check for active repair of master CI, specifically the new macro terminology failure | 1 |
| read-by | [agent:sase-22a--code][2] | Check whether the active Master Gate repair epic owns the current SASE check blockers | 1 |
| read-by | [agent:toobig-bh.statistics_help_modal.0][3] | Assess whether the active Master Gate repair epic owns the unrelated Symvision failure reproduced during this turn. | 1 |
| read-by | [agent:toobig-bi.snipstop_facade.0][4] | Need whether master-CI epics caused the SDD unused-public leftovers | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.1pb.md
[2]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-22a.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.toobig-bh.statistics_help_modal.0/README.md
[4]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.toobig-bi.snipstop_facade.0/README.md

<!-- sase:referenced-by:end -->
