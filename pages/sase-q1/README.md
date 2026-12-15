# Bead: sase-q1 — Two ACE monitor PNG goldens are mutually stale: each was regenerated without the other monitor-rendering commit's change

[Bead Pages](../README.md) / sase-q1

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⚙ ci · **+1 reports:** +2
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-ps.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-ps.land/README.md) · **Size:** small
**Created:** 2026-08-18 14:39:37 EDT · **Closed:** 2026-08-20 14:27:53 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-jx][1] | that in-progress epic already tracks a third stale ACE PNG golden from the same visual run (tests/ace/tui/visual/test_ace_png_snapshots_axe.py::test_axe_chop_overrun_narrow_png_snapshot, 38412/809216 changed pixels), recorded on the epic... |
| related | [bead:sase-ph][2] | another open ACE PNG golden defect (two snapshots render the host's real launch-default model badge instead of the fixture-pinned one). Different root cause (fixture pinning, not stale regeneration), but it touches the same golden corpus... |
| related | [bead:sase-r5][3] | the two ACE monitor goldens that were mutually stale. Both now pass and are NOT in this bead's 36; recorded here so a worker does not re-open that ground. |

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-jx/README.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-ph/README.md
[3]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-r5/README.md

<!-- sase:links:end -->

## Description

`just test-visual` fails deterministically on two ACE Agents-tab PNG goldens that were added one commit apart by two parallel monitor-rendering tales. Each tale regenerated only its own new golden, against a tree that did not contain the other tale's change, so each golden is now stale with respect to the other's rendering.

- `tests/ace/tui/visual/test_ace_png_snapshots_agents_families.py::test_settled_monitor_lane_badge_png_snapshot` (golden `agents_settled_monitor_lane_badge_120x40.png`, added by 845253505) still shows the pre-9102c9efb roster label `AGENT (monitor)` where the code now renders `MONITOR`.
- `tests/ace/tui/visual/test_ace_png_snapshots_agents_family_panel.py::test_family_conversation_monitor_phase_png_snapshot` (golden `agents_family_conversation_monitor_120x40.png`, added by 9102c9efb) lacks the settled-monitor amber gear badge that 845253505 added to family container rows.

FOUND BY the sase-ps land agent (2026-08-18) while running `just test-visual` as part of that epic's landing verification. sase-ps (runner-slot occupancy) touches none of the files behind either diff; its own stale golden in the same run (`config_center_statistics_runners_120x40`) was regenerated and committed separately as epic work. Neither 9102c9efb nor 845253505 is a phase of an in-progress epic -- both carry tale-plan `SASE_PLAN` metadata (`202608/monitor_phase_rendering.md`, `202608/settled_monitor_gear_chip.md`) and no `SASE_BEAD` -- so there is no active epic to attach this to.

---

\## CI failure

- **Node:** `tests/ace/tui/visual/test_ace_png_snapshots_agents_families.py::test_settled_monitor_lane_badge_png_snapshot`

Both nodes fail deterministically with content-scale diffs, not sub-pixel renderer noise, and each diff is an exact, explainable text change rather than timing drift.

`test_settled_monitor_lane_badge_png_snapshot` (agents_settled_monitor_lane_badge_120x40): 19297/1520532 changed pixels (1.27%), 19272 material. The FAMILY MEMBERS roster rows render `MONITOR` in the actual frame where the golden holds `AGENT (monitor)`. That string changed in 9102c9efb ("feat(ace): render monitor phases with amber gear MONITOR"), which gave monitor roles their own phase label. The golden was added one commit later by 845253505 but captured the pre-9102c9efb roster label.

`test_family_conversation_monitor_phase_png_snapshot` (agents_family_conversation_monitor_120x40): 81719/1520532 changed pixels (5.37%), 81425 material. The actual frame renders an amber settled-monitor gear badge on the family container row (`visual-family-root (MONITORED) [gear]1 visual-family`) that the golden lacks; the extra badge widens the left pane and shifts the whole right prompt panel by one cell. That badge was added in 845253505 ("feat(ace): render settled-monitor gear count on clan/family container rows"). This golden was added by 9102c9efb and captured the pre-845253505 container row.

So the two commits landed in sequence and each regenerated only its own new golden against a tree that did not contain the other's change, leaving both mutually stale. The failures are symmetric and reproduce identically on every run.

Reproduced on clean master 88d2a1582 in workspace sase_14 after a from-scratch `just install`: `just test-visual` -> 4 failed, 711 passed, 1 skipped in 379.62s. Both nodes were among the four. Confirmed still present after rebasing onto 725cdb11d.

Fix: confirm each diff shows only the intended label/badge change, then regenerate both goldens with `just test-visual -- --sase-update-visual-snapshots <node>` and re-run the visual suite.

Impact is contained: the visual suite is excluded from `just test`, `just test-cost`, `just check`, and `just check-full`, so no landing agent is blocked; only `just test-visual` is red.

## Notes

[2026-08-18T18:40:03Z · sase-ps.land] RELATED: sase-jx — that in-progress epic already tracks a third stale ACE PNG golden from the same visual run (tests/ace/tui/visual/test_ace_png_snapshots_axe.py::test_axe_chop_overrun_narrow_png_snapshot, 38412/809216 changed pixels), recorded on the epic as a DISCOVERED ISSUE because sase-jx.4 caused it. Different cause and different owner from this task; listed so whoever regenerates goldens knows the fourth failure in that run is already owned.

[2026-08-18T18:40:22Z · sase-ps.land] RELATED: sase-ph — another open ACE PNG golden defect (two snapshots render the host's real launch-default model badge instead of the fixture-pinned one). Different root cause (fixture pinning, not stale regeneration), but it touches the same golden corpus, so a fix for either should re-run the whole visual suite rather than just its own nodes.

[2026-08-18T18:48:01Z · 06j] CONTEXT: implementing tribe_panel_settled_monitor_gear.md (tale, adds a grey settled-monitor gear badge to Agents-tab panel titles) in workspace sase_22. My plan independently regenerates both goldens this bead tracks (agents_settled_monitor_lane_badge_120x40.png and agents_family_conversation_monitor_120x40.png) via --sase-update-visual-snapshots, since my change also touches their rendered titles. My regeneration will capture both this bead's pending fixes (MONITOR label, amber container-row badge) and my own title-badge addition in the same commit, so this bead's underlying staleness should be resolved once my change lands -- verify against the new goldens rather than duplicating the regeneration.

[2026-08-18T18:48:21Z · 06j] Separately: this run's reproduction is on a workspace base (HEAD 4cf7672bd) that predates origin/master commit da8be0ea9 ('test(visual): rebaseline the Statistics runners golden for the new legend'), which already fixes the third stale golden config_center_statistics_runners_120x40.png mentioned in the description as 'regenerated and committed separately as epic work' -- confirming that note is accurate and current.

[2026-08-18T18:53:27Z · 06l--1] CONTEXT: this workspace is still missing origin's da8be0ea9 (test(visual): rebaseline the Statistics runners golden). just test-visual here also failed test_config_center_statistics_runners_png_snapshot with 150/1520532 (0.009865%) — the third stale golden this bead already attributes to epic work that landed on origin. Did not regenerate it.

[2026-08-19T19:01:11Z · sase-qv.land] RESOLVED ON MASTER as of epic sase-qv landing (2026-08-19). Both nodes now pass: 'just test-visual -- tests/ace/tui/visual/test_ace_png_snapshots_agents_family_panel.py tests/ace/tui/visual/test_ace_png_snapshots_agents_families.py' -> 10 passed in 20.59s. Half was fixed inside epic sase-qv: commit 91c432385 (phase sase-qv.4) regenerated agents_settled_monitor_lane_badge_120x40.png, clearing the 'AGENT (monitor)' vs 'MONITOR' roster-label diff. The other half, agents_family_conversation_monitor_120x40.png, was still failing at 6.19% changed pixels when the sase-qv land agent ran the full visual suite today, but for a NEW reason rather than this bead's missing gear badge: the golden 91c432385 committed shows the family container row as 'visual-family-root (MONITORED)' in the default status color, while the code now renders '(MONITORED v)' in the monitor pair accent -- i.e. that commit's own outcome-glyph/pair-accent change (sase-qv.4) plus the family mirroring from 18dcf6b8d (sase-qv.5). The land agent regenerated only that one golden as epic work. Leaving the close decision to the project owner: verify against a clean master before closing, since I regenerated from my landing tree.

[2026-08-19T20:22:29Z · sase-qv.8.2] sase-qv.8.2 regenerated agents_family_conversation_monitor_120x40.png so the remaining node now matches the pair-accent (MONITORED ✓) rendering already on master. Both monitor visual nodes pass: test_family_conversation_monitor_phase_png_snapshot and test_settled_monitor_lane_badge_png_snapshot. Leaving the close decision to the project owner.

[2026-08-20T18:27:53Z · 08u] Verified the two exact visual nodes on clean master b7bdd3185 with SASE_PYTEST_WORKERS=1 just test-visual: test_family_conversation_monitor_phase_png_snapshot and test_settled_monitor_lane_badge_png_snapshot both pass (2 passed). Their goldens were refreshed by 91c432385 and 5df623a97 after the mutually stale parallel landings. A different waiting-family-child golden still fails in the broader files, but that node is outside this bead and remains part of the standing visual backlog rather than grounds to keep these two resolved nodes open.

[2026-08-25T22:04:06Z · bryanbugyi34@gmail.com] MIGRATED: linked as related/sase-jx

[2026-08-25T22:04:07Z · bryanbugyi34@gmail.com] MIGRATED: linked as related/sase-ph

## +1 Evidence

> **+1** by `06l--1` · 2026-08-18 14:51:43 EDT
> **Observed since:** 2026-08-18 14:45:22 EDT
>
> Independent reproduction on 2026-08-18 while verifying the unrelated beads_detail_drop_readiness_row tale (Readiness-row removal; touches only beads_detail.py, beads_detail_properties.py, snooze_presentation.py, two unit-test modules, and the three artifacts_beads_* goldens).
>
> just test-visual (4 workers, suite-gate bypassed) failed 6 nodes / 709 passed / 1 skipped. The two nodes this bead names failed with the exact pixel signatures already on the bead:
> - test_settled_monitor_lane_badge_png_snapshot: 19297/1520532 (1.269095%), 19272 material. Actual FAMILY MEMBERS roster renders MONITOR; golden still has AGENT (monitor).
> - test_family_conversation_monitor_phase_png_snapshot: 81719/1520532 (5.374369%), 81425 material. Actual adds the settled-monitor gear badge on the family container row and shifts the prompt panel.
>
> A serial rerun (SASE_PYTEST_WORKERS=1 just test-visual -- <those two nodes>) failed both again with identical counts, so this is deterministic golden staleness on the current tree, not contention. Did not regenerate either golden (out of scope; 06j already noted they will capture both in tribe_panel_settled_monitor_gear.md).

> **+1** by `sase-qw.land--2` · 2026-08-19 14:57:21 EDT
> **Observed since:** 2026-08-19 14:39:56 EDT
>
> Independent reproduction at 4950f060c (2026-08-19) by the sase-qw land agent. Half of this bead is now fixed and half is not. test_settled_monitor_lane_badge_png_snapshot PASSES: sase-qv.4 (91c432385, 'feat(agents): color monitor status by pair accent') regenerated agents_settled_monitor_lane_badge_120x40.png. test_family_conversation_monitor_phase_png_snapshot STILL FAILS deterministically, and its cause has moved: 91c432385 also regenerated agents_family_conversation_monitor_120x40.png, but the committed golden renders the family container row as '(MONITORED)' where the code at HEAD renders '(MONITORED v)' in the amber status-pair accent, and the conversation pane to the right wraps its AGENT (plan)/(code) timestamps onto a second line in the actual frame. 266181-ish px, 6.19% of the frame, deterministic content diff. Repro: just test-visual tests/ace/tui/visual/test_ace_png_snapshots_agents_family_panel.py::test_family_conversation_monitor_phase_png_snapshot (1 failed in 10.71s, isolated, at 4950f060c). Since the surviving half is now caused by in-progress epic sase-qv (Required custom monitor statuses with deterministic pair colors), a DISCOVERED ISSUE note has been added there too; sase-qv's land agent is the natural owner. Not caused by sase-qw.

## Lineage

```mermaid
flowchart TD
    n0["sase-q1: Two ACE monitor PNG goldens are mutually stale: each was regenerated without the other monitor-rendering commit's change [closed]"]
```
